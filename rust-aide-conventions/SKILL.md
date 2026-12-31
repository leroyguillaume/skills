---
name: rust-aide-conventions
description: >-
  OpenAPI from Rust with `aide` and `schemars`, on `axum`.
  TRIGGER when: `aide` is in a `Cargo.toml`, or code uses `ApiRouter`,
  `api_route`, `OperationInput`, `OperationOutput` or derives `JsonSchema` for
  an HTTP DTO; adding OpenAPI to a new Rust HTTP service; an
  `OperationHandler` bound fails.
  SKIP when: the project documents its API with `utoipa`
  (`rust-utoipa-conventions`), or the handler itself rather than its
  documentation (`rust-http-conventions`).
---

# aide conventions

Applies on top of `rust-http-conventions` (handlers, validation, errors) and
`api-conventions` (where the document is served, what renders it).

- **Build the router with `aide`'s `ApiRouter`**, its drop-in for
  `axum::Router`, and register every operation with `api_route`: a route added
  with plain `route` is missing from the document.
- **Derive `schemars::JsonSchema`** on every request and response DTO.
- **No hand-written OpenAPI**, and no second generator beside this one.

## Wiring, learned the hard way

Most of these surface as a cryptic `OperationHandler` bound failure, or as an
endpoint that compiles and documents nothing.

- Enable the `aide` features `axum, axum-json, macros` — the base `axum`
  feature does **not** make `axum::Json` an `OperationInput`/`Output`, so
  without `axum-json` no JSON handler satisfies `OperationHandler`.
- Call `aide::generate::extract_schemas(true)` once before building the
  router so types are emitted as reusable `#/components/schemas` `$ref`s.
- Implement `aide::OperationOutput` (a no-op `type Inner = ()` is enough) for
  your error type so `Result<_, AppError>` is a valid documented return.
- Document path/query parameters with **named structs** (`Path<GamePath>`,
  not `Path<Uuid>` / `Path<(Uuid, Uuid)>`); `aide` derives parameter names
  from the struct fields, so bare/tuple extractors document no parameters.
  Give those structs `#[serde(rename_all = "camelCase")]` so `job_id` binds
  and documents as the `{jobId}` the route declares.
- The `(StatusCode, Json<T>)` tuple documents **no** response; declare the
  success status of creates explicitly with
  `post_with(handler, |op| op.response::<201, Json<XxxResponse>>())`.
- Pin the `schemars` version `aide` re-exports (the version `aide` depends on: `cargo tree -i schemars`) and add
  its `chrono04` / `uuid1` features for `DateTime`/`Uuid` fields.
- `OperationInput` for `Query<T>` is behind `aide`'s **`axum-query`** feature.
  A handler taking `Query<_>` fails the `OperationHandler` bound (cryptically)
  until you enable it, so the feature set is usually
  `axum, axum-json, axum-query, macros`. A custom extractor likewise needs a
  (no-op) `impl OperationInput`.
- For file uploads, take axum's `Multipart` extractor (`multipart/form-data`,
  one field per file → supports several files in one request). Enable
  **`axum-multipart`** on `aide`: it provides `Multipart`'s `OperationInput`
  (else the `OperationHandler` bound fails) and turns on axum's `multipart`
  feature itself. axum's default request body limit is only **2 MiB**, far too
  small for PDFs — raise it per route with
  `post_with(handler, …).layer(DefaultBodyLimit::max(N))`
  (`aide`'s `ApiMethodRouter` has `.layer`, so the limit stays scoped to the
  upload route rather than the whole API).
- Add an `example` to a request/response schema with
  `#[schemars(extend("example" = serde_json::json!({...})))]` — the
  auto-generated placeholder (`"string"`, `null`) reads poorly in Scalar.
- Keep infrastructure endpoints (liveness/health probe, metrics, …) **out of
  the OpenAPI document**: register them with plain `route(...)`, not
  `api_route(...)`. The documented surface is the product API, not the ops
  plumbing.
- If the API has authentication, **document it in OpenAPI**: register the
  scheme once
  ```rust
  router.finish_api_with(&mut api, |t| {
      t.security_scheme(
          "BearerAuth",
          aide::openapi::SecurityScheme::Http {
              scheme: "bearer".into(),
              bearer_format: Some("JWT".into()),
              description: None,
              extensions: Default::default(),
          },
      )
  })
  ```
  and require it per protected operation with
  `op.security_requirement("BearerAuth")`. Leave public operations (login,
  public reads) without a requirement. This makes Scalar show the lock icon
  and a token input.
