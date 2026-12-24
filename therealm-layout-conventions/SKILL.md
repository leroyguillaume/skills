---
name: therealm-layout-conventions
description: >-
  GitOps repositories following the THEREALM GitOps layout: where a file
  goes, plain-manifest directories, catalogue and platform revisions, the
  `therealm-layout-argocd` chart, `trlctl`.
  TRIGGER when: a repository holds `clusters/<cluster>/cluster.yaml` or an
  `apps/<app>/app.yaml` whose root key is `app`; editing `app.yaml`,
  `argocd.yaml`, `cluster.yaml`, `extra-manifests/` or an instance's
  `manifests/`; adding or removing an app, env, cluster or instance there;
  running `trlctl`; setting the `therealm-layout-argocd` chart's values; user
  asks about the THEREALM layout or its specification.
  SKIP when: a GitOps repository with a layout of its own
  (`argocd-conventions`).
---

# THEREALM GitOps layout conventions

The [specification](https://github.com/therealm-tech/layout-spec/blob/main/SPEC.md)
says where every file goes and what it means; read the section a change
touches rather than guessing, at the tag of the version the repository
follows, and cite it (`§6.8`) in a review. This skill covers what the
specification leaves open, the traps, and the tooling. Argo CD objects outside
the layout — the AppProjects, the bootstrap root app — follow
`argocd-conventions`.

Three things implement a version of the specification, and stay on the same
one: the specification itself (tags `v<MAJOR>.<MINOR>`), the
[`therealm-layout-argocd`](https://github.com/therealm-tech/layout-spec/tree/main/charts/therealm-layout-argocd)
chart, whose README names the version it implements, and
[`trlctl`](https://trlctl.therealm.tech), whose `--version` prints it: the
`trlctl` a repository pins tells which version it follows. A MAJOR bump of the
specification is a migration of the repository: bump the chart and `trlctl` in
the same change, and let `trlctl validate` list what to move.

## Plain-manifest directories: one folder per kind, one file per object

**In every directory of plain manifests — `apps/<app>/extra-manifests/` and an
instance's `manifests/` — each object gets its own file, named after the
object, in a folder named after its kind**, the kind in singular kebab-case:

```text
apps/<app>/extra-manifests/
  network-policy/
    default-deny-ingress.yaml
    allow-ingress-controller.yaml
  config-map/
    app-settings.yaml
clusters/<cluster>/envs/<env>/apps/<app>/<instance>/manifests/
  external-secret/
    oidc-client.yaml
  cluster-external-secret/
    registry-pull-secret.yaml
```

- **One object per file**, even where the specification allows several YAML
  documents in one (§8.3). The path then answers "where is the NetworkPolicy
  `default-deny-ingress`?" without opening anything, a diff names the object
  it changes, and `git log` on one file is that object's history.
- **The kind folder is the kind as written in the manifest**, lowercased with
  `-` between words, never pluralised: `pod-disruption-budget/`,
  `horizontal-pod-autoscaler/`, `service-monitor/`. No grouping by purpose
  (`security/`, `networking/`): a kind has one folder, a purpose has many.
- **The file is `metadata.name`**, `.yaml` — never `.yml`, which nothing reads
  (§6.8, §7.3).
- **A header comment, when one is needed, sits at the top of the file of the
  object it explains** — not in a sibling, not in a README of the folder.

Argo CD reads the subfolders: the chart's sources use `directory.recurse:
true` with `include: extra-manifests/*.yaml` and `manifests/*.yaml`, and an
Argo CD include glob has no path separator, so `*` crosses `/`. The
specification says the same: both directories are read at any depth.

**An `apps/<app>/manifests/` source is different.** A plain-manifests source
deploys only the `.yaml` files directly in it (§8.3, rule 3): a kind folder
there is silently never deployed. Keep the same folders and file names, and
add a `kustomization.yaml` at its top listing every file under `resources:`;
the source is then Kustomize (§8.3, rule 1). A file left out of `resources:`
is not deployed — `trlctl render` shows it missing from the diff.

## Where a file goes

- **True for every instance of the app → `apps/<app>/extra-manifests/`**,
  once. Never one copy per instance under its `manifests/`: a fix then reaches
  every instance in one change (§6.8). Leave `metadata.namespace` out, so each
  copy lands in its instance's namespace (§8.4) — which every instance must
  then set. An instance that must not
  get them sets `extraManifests: false`.
- **Specific to one cluster, env or instance → that instance's
  `manifests/`**: a secret's remote key, a cluster's issuer, a quota sized for
  that cluster.
- **The same object never comes from two places**: the source, the extra
  manifests and the instance's `manifests/` must not declare it twice
  (§6.8, §7.3). To change one field of an object the chart renders, use the
  chart's values, not a second manifest.
- **Values follow the levels**: the catalogue's `values.yaml` holds what every
  deployment shares, the workloads' `revisionHistoryLimit: 0` included
  (`argocd-conventions`); `envs/<env>/apps/<app>/` what an env shares;
  `clusters/<cluster>/apps/<app>/` what every instance on one cluster shares,
  whatever its env; the instance what is left. Write a value at the least
  specific level where it is true, and nowhere else.
- **Nothing under `apps/` or `lib/` names an env or a cluster**: no hostname,
  CIDR, capacity, secret — in values, manifests or a README (§13.1). The
  catalogue may be public; the platform is where those live.
- **Argo CD settings go in `argocd.yaml`**, never in `app.yaml`, which has the
  single root key `app` and ignores anything else (§8.1, §12.3).

## Merging across levels

- A **sequence replaces** the one below it: `syncOptions` or
  `ignoreDifferences` set at a level must repeat every entry it keeps —
  `CreateNamespace=true` included. Labels under `managedNamespaceMetadata` and
  entries under `dependencies` merge key by key (§10.2, §12.3).
- **`key:` with nothing after it is null, and null removes**: `app:` alone
  discards every less specific `app.yaml`; `<dep>:` drops that dependency.
  Write `{}` when you mean empty (§8.1, §8.5).
- **Quote a version YAML would read as a number**: `revision: "1.10"` (§8.1).
- `syncOptions` every instance needs — `ServerSideApply=true`,
  `ServerSideDiff=true` (`argocd-conventions`) — go once, in the chart's
  `application.syncPolicy.syncOptions`, which are added to each effective
  `argocd.yaml` rather than merged by level.

## Names, and removing an instance

- The chart names the Application `<cluster>-<env>-<app>-<instance>` and the
  Helm release `<app>`, both cut past 53 characters with a digest suffix
  (§8.4, §12.1). **Two instances of a chart app on one cluster need distinct
  namespaces**, or their releases collide on the same release name.
- **Renaming an instance, env or cluster directory renames the Application**:
  treat it as a removal plus an addition.
- **Removing an instance leaves its resources running.** Deleting its
  `app.yaml` makes the ApplicationSet delete the Application
  (`applicationsSync: sync`), and `preserveResourcesOnDeletion: true` keeps
  every workload it deployed. Cleaning them up is a separate, deliberate
  deletion in the cluster; say so in the PR that removes the instance. Never
  add `resources-finalizer.argocd.argoproj.io` to `application.finalizers` to
  make removal cascade: one deleted file would then delete what it ran.
- **No automated sync**: leave the chart's `application.syncPolicy.automated`
  empty (`argocd-conventions`).

## Revisions: a catalogue tag, the platform at `main`

`cluster.yaml` picks the revision each role is read at (§9). A production
cluster may read the catalogue at a tag and the platform at `main`:

```yaml
repo:
  catalog:
    url: https://git.example.com/platform/gitops.git
    revision: v1.4.0
  platform:
    url: https://git.example.com/platform/gitops.git
    revision: main
```

What it buys: a catalogue change — a chart bump, an extra manifest, a
catalogue value — reaches that cluster only when someone moves the tag there,
and moving it back is the rollback. What it costs, to say in the
repository's `ARCHITECTURE.md` (`architecture-conventions`):

- **A change spanning both roles is not atomic on that cluster.** The platform
  half lands at once; the catalogue half waits for the tag. Release the
  catalogue first, then bump `repo.catalog.revision` in the same PR as the
  platform values that need it.
- **An instance of an app the tag lacks deploys nothing, and nothing
  reports it** (§7.3): the ApplicationSet finds no `apps/<app>/app.yaml` at
  that revision and generates no Application.
- **`trlctl` reads one catalogue checkout for every cluster** (`--catalog`),
  whatever `repo.catalog.revision` says: a pinned cluster is checked against
  `main`. Checking it against its tag is a run with `--catalog` on a checkout
  of that tag, reading only that cluster's findings and its `<cluster>/`
  render.
- `extra-manifests/`, the catalogue's `argocd.yaml` and `values.yaml` move
  with the tag too, not just the sources (§4).

## Tooling

- **`trlctl validate` on every commit**: a `repo: local` hook with `language:
  system` (`pre-commit-conventions`), so CI runs it through `task lint`. It is
  offline and fails on any violation.

  ```yaml
  repos:
    - repo: local
      hooks:
        - id: trlctl-validate
          name: trlctl validate
          entry: trlctl validate
          language: system
          pass_filenames: false
          files: ^(apps|lib|envs|clusters)/
  ```

- **`trlctl render` in CI, to show what a PR deploys**: render the base and
  the head into two directories and `diff -r` them; one file per object makes
  the diff read per object. It fetches charts and Git sources with the
  credentials Helm and Git already hold, so it needs the network and stays out
  of pre-commit. Give it the cluster's `--kube-version` and `--api-versions`;
  it renders with the default release name, so a repository overriding
  `application.helm.releaseName` does not get a faithful render.
- **Render with the tools Argo CD runs**: pin `helm` and `kustomize` in
  `mise.toml` to the versions the deployed Argo CD release bundles (its
  `hack/tool-versions.sh`), and `go-jsonnet` to the one in its `go.mod`. A
  newer Helm renders a different diff from the one the cluster gets. Bump
  them in the same PR as Argo CD.
- **`trlctl` is pinned in `mise.toml`** as `"github:therealm-tech/trlctl"`
  (`mise-conventions`), and `validate`, `render` and the render diff are
  `Taskfile.yml` tasks (`task-conventions`), so CI and contributors run the
  same commands.
- **A new cluster starts from `trlctl init --cluster <cluster>`**, which
  writes its `cluster.yaml` with the repository's URLs from `origin`.

**Never:**

- Never put several objects in one plain-manifest file, nor a file outside its
  kind folder.
- Never nest folders in a plain `apps/<app>/manifests/` source without a
  `kustomization.yaml` listing them.
- Never copy a manifest into each instance when it belongs in
  `extra-manifests/`.
- Never write an env or cluster fact under `apps/` or `lib/`.
- Never pin a cluster's catalogue to a tag without checking the platform
  against that tag.
- Never expect removing an instance to delete what it deployed.
