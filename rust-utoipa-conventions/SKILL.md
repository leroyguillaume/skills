---
name: rust-utoipa-conventions
description: >-
  OpenAPI from Rust with `utoipa`, on `axum`.
  TRIGGER when: `utoipa` is in a `Cargo.toml`, or code uses `#[utoipa::path]`,
  `#[derive(OpenApi)]`, `ToSchema`, `IntoParams` or `OpenApiRouter`; adding or
  changing an endpoint of a service that does; an endpoint, a parameter or a
  schema is missing or wrong in its OpenAPI document.
  SKIP when: the project uses `aide` (`rust-aide-conventions`), or the handler
  itself rather than its documentation (`rust-http-conventions`).
---

# utoipa conventions

Applies on top of `rust-http-conventions` (handlers, validation, errors) and
`api-conventions` (where the document is served, what renders it).

**With utoipa, the document is what the annotations say, not what the handler
does.** A wrong status or parameter name compiles, and a missing one leaves a
hole that nobody sees. Annotate a handler in the change that writes it, and
read the resulting operation in the document.

## Setup

```toml
utoipa = { version = "<latest>", features = ["axum_extras", "chrono", "uuid"] }
utoipa-axum = "<latest>"
```

- **`axum_extras`** reads the path parameters, names and types, from the route
  template and the `Path` extractor, tuples included. Without it, a path
  parameter not listed in `params(…)` is absent from the document. It needs a
  named argument: `Path(_)` does not compile, write `Path(_id)`.
- **`uuid`, `chrono`** and the like give those types their schema.

## Routes

**Register a handler once, with `OpenApiRouter` and `routes!`** from
`utoipa-axum`. The route and its documentation then come from the same
`#[utoipa::path]`, and one cannot exist without the other:

```rust
let (router, api) = OpenApiRouter::with_openapi(ApiDoc::openapi())
    .nest("/v1", OpenApiRouter::new().routes(routes!(list_games, create_game)))
    .split_for_parts();
```

`routes!` groups the methods of one path; handlers on another path go in
another `.routes(…)` call. Health and metrics endpoints use plain
`route(…)`, which keeps them out of the document.

A project that lists its handlers twice, in an `axum::Router` and in
`#[openapi(paths(…))]`, keeps doing so until it migrates as a change of its
own. Every new handler then goes in **both** lists, and its `path` is checked
against the route: nothing else compares them.

## Annotating a handler

```rust
#[utoipa::path(
    post,
    path = "/games",
    tag = "games",
    request_body = CreateGameRequest,
    responses(
        (status = 201, description = "Game created", body = GameResponse),
        (status = 422, description = "Invalid field", body = ErrorResponse),
    ),
    security(("BearerAuth" = [])),
)]
```

- **List every status the handler returns**, errors included. Without
  `responses(…)`, the operation has an empty response list, whatever the
  return type is.
- **Name the `request_body`** when a custom extractor wraps the JSON body
  (`ValidatedJson<T>`): utoipa does not see through it.
- **Query parameters**: derive `IntoParams` on the struct, put
  `#[into_params(parameter_in = Query)]` on it, and list it in `params(…)`.
  Without `parameter_in`, its fields can be documented as *required path*
  parameters.
- **Schemas**: derive `ToSchema` on every DTO. The ones reached from a body or
  a response are collected, nested ones too, so `components(schemas(…))` is
  only for a type no operation mentions.
- **serde attributes are followed** (`rename_all`, `rename`, `Option`).
  **`validator` attributes are not**: repeat a constraint a client must know
  in `#[schema(min_length = 1)]`.
- **Authentication**: register the scheme once with a `Modify` implementation,
  then require it per operation with `security(…)`. A public operation has
  none.

  ```rust
  impl Modify for SecurityAddon {
      fn modify(&self, api: &mut utoipa::openapi::OpenApi) {
          let bearer = HttpBuilder::new()
              .scheme(HttpAuthScheme::Bearer)
              .bearer_format("JWT")
              .build();
          api.components
              .get_or_insert_default()
              .add_security_scheme("BearerAuth", SecurityScheme::Http(bearer));
      }
  }
  ```

## Versions

`utoipa-axum`, `utoipa-scalar` and the other viewers each depend on one major
of `utoipa`: bump them together. Two majors side by side make the `OpenApi`
types differ, and the error names two identical types.

**Never:**

- Never write or patch the OpenAPI document by hand, and never add `aide`
  beside utoipa.
- Never leave an operation without its error responses.
