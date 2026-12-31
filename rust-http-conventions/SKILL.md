---
name: rust-http-conventions
description: >-
  Rust HTTP services on `axum`: handlers, extractors, input validation with
  `validator`, errors, limits, shutdown.
  TRIGGER when: editing a Rust HTTP handler, router, extractor, middleware or
  DTO; adding an endpoint to a Rust service; wiring `axum`, `tower-http` or
  `validator`; mapping an error to an HTTP response; user asks about
  multipart, body limits, timeouts or input validation in Rust.
  SKIP when: no HTTP surface (`rust-conventions`), or language-agnostic API
  design (`api-conventions`). Load `rust-aide-conventions` or
  `rust-utoipa-conventions` alongside for the OpenAPI document.
---

# Rust HTTP conventions

Applies on top of `rust-conventions` (language and tooling) and
`api-conventions` (wire contract: dedicated DTOs, casing, pagination, the
OpenAPI document).

## Stack

- **`axum`**, and no other web framework.
- **Every endpoint is documented in an OpenAPI document generated from the
  code**, never hand-written. A new service uses `aide`
  (`rust-aide-conventions`). A project already on `utoipa` keeps it
  (`rust-utoipa-conventions`): never both, and never a migration as part of
  another change.
- **`validator`** for field-level validation, and no other validation crate.

## Handlers

**A handler translates, it does not decide**: extract the input, call the
service, map the result to a response DTO. A business rule in a handler can
only be tested through HTTP, and is missing from every other entry point.

- Return `Result<impl IntoResponse, ApiError>`, or the concrete response type
  the OpenAPI generator needs, and use `?`.
- Shared dependencies come from `State`, which holds services, not
  configuration read from the environment.
- The extractor that consumes the body goes last: axum rejects any other order
  with an unreadable `Handler` bound error. `#[axum::debug_handler]` names the
  cause; remove it afterwards.

## Validating the input

**One extractor deserialises and validates**, and every handler with a JSON
body takes it, so that no handler can forget the second step:

```rust
pub struct ValidatedJson<T>(pub T);

impl<T, S> FromRequest<S> for ValidatedJson<T>
where
    T: DeserializeOwned + Validate,
    S: Send + Sync,
{
    type Rejection = ApiError;

    async fn from_request(request: Request, state: &S) -> Result<Self, Self::Rejection> {
        let Json(value) = Json::<T>::from_request(request, state).await?;
        value.validate()?;
        Ok(Self(value))
    }
}
```

- `ApiError` has a `From<JsonRejection>` that keeps `rejection.status()`: axum
  tells malformed JSON (`400`) from a missing field (`422`), a wrong content
  type (`415`) and a body over the limit (`413`). Flattening them into `400`
  loses that.
- Its `From<ValidationErrors>` gives a `422` naming each field.
- Put `#[derive(Validate)]` on the DTO, with the built-in validators
  (`length`, `range`, `email`, `url`, `nested`, …) where they fit, and
  `#[validate(custom(function = path::to::fn))]` for the rest. The function
  takes `&T` and returns `Result<(), validator::ValidationError>`; since
  `validator` 0.19, `function` is a **bare path**, not a string literal.
- `validator` covers the shape of a field only. A check that needs another
  entity or the database ("this id must belong to that parent") stays in the
  service.

## Errors

**One error type implements `IntoResponse` for the whole API**, so every
failure has the same body. Domain errors do not know HTTP: they are converted
with `From`.

- **An unexpected error answers `500` with a fixed message.** Its cause goes
  to the log, never to the body: a database error names tables, and an
  upstream one can hold a URL or a token.
- Match the domain error **exhaustively**, without `_ =>`: a new variant then
  has to choose its status instead of becoming a `500`.

## Limits

- **A request timeout** on the whole router, with
  `TimeoutLayer::with_status_code(StatusCode::SERVICE_UNAVAILABLE, …)` from
  `tower-http`. Without one, a stuck dependency holds connections until the
  server stops answering. Its duration is a setting (`config-conventions`).
- **The body limit** is 2 MiB by default, for the extractors that buffer the
  body (`Json`, `Form`, `String`, `Bytes`, `Multipart`). Raise it on the one
  route that needs more, with `.layer(DefaultBodyLimit::max(N))`, never on the
  whole API.
- **A layer covers only the routes added before it**: add the shared ones
  last.
- **Uploads** take axum's `Multipart` extractor, one field per file.

## Shutdown

Pass the shutdown future from `rust-conventions` to
`axum::serve(..).with_graceful_shutdown(shutdown_signal())`.

## Tests

Test the HTTP mapping by calling the router in process, with
`tower::ServiceExt::oneshot`: no port, no server to wait for. Those tests cover
statuses, bodies and access control; business rules are tested on the service
(`test-conventions`).
