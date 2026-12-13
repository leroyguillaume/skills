---
name: event-driven-conventions
description: >-
  Event-driven code in any language: event naming, envelope, publishing,
  idempotent consumers, schema evolution, testing.
  TRIGGER when: defining or changing an event or message type; publishing to
  or consuming from a broker or stream (Kafka, NATS, RabbitMQ, SQS, SNS,
  Pub/Sub, Redis Streams, EventBridge) or an in-process event bus; writing a
  subscriber, consumer or event handler; sending or receiving a webhook;
  adding an outbox table, an event log or an event store; user asks about
  event-driven design, event sourcing, the outbox, idempotency, dead letters
  or event versioning.
  SKIP when: UI or DOM events; Kubernetes watch events and reconcile loops
  (`kubernetes-operator-conventions`); a job or task queue carrying commands
  (Celery, Sidekiq, BullMQ, RQ), where only the consumer rules apply.
---

# Event-driven conventions

Applies to every event a component emits for others to react to, whether it
crosses a broker or an in-process channel. The language skills give the
mechanics; this skill gives an event its shape and a consumer its guarantees.
A webhook received from a third party is an event whose shape you don't
control: the consumer rules below apply to it all the same.

Adopting events is a design choice, not a default. Putting a broker into a
system adds a component, so it gets an ADR (`adr-conventions`); a call that
needs an answer now stays a call (`api-conventions`, `rest-conventions`) and
is never dressed up as a request event waiting for a reply event.

## An event is a fact

- **An event states something that happened, in the past tense**:
  `OrderPlaced`, `PaymentRefused`, `InvoiceSent`. A name in the imperative
  (`PlaceOrder`, `SendInvoice`) is a **command**: it has one recipient, which
  may refuse it. An event has any number of subscribers, none of which can
  refuse it. Don't publish commands on an event channel, and don't rename a
  job queue's commands into the past tense to make them look like events.
- **The producer never knows its consumers.** It publishes and moves on; it
  does not call a consumer afterwards, wait for one, or shape an event for a
  single one. A new reaction is a new subscriber, with no change to the
  producer.
- **An event is immutable.** Once published it is never edited or deleted; a
  correction is a new event (`OrderAmountCorrected`).
- **It carries the facts of the change and the ids to find the rest**: what
  changed, the values a typical consumer acts on, and the ids of the entities
  involved. Not a snapshot of the whole entity, which ties every consumer to
  the producer's model. A consumer that needs more reads it from the owner.
- **No personal data in an event, only ids.** An immutable event cannot honour
  a request to erase someone; the owner's store can. In an event store, where
  personal data must be part of the history, encrypt it with a key per data
  subject and delete the key on erasure (crypto-shredding).
- **Never serialise a domain or persistence type as an event.** Each event is
  a dedicated type, converted explicitly from the domain, for the same reason
  `api-conventions` gives for DTOs: renaming a column never changes a contract
  others depend on.

## One closed type, one port

- **All the events of a component are one closed type** — an enum, a sealed
  class, a discriminated union — in one module of the domain. A new event is a
  new variant, so every `match` that must handle it fails to compile until it
  does, and the module is the catalogue: no list of events is copied into the
  docs (`documentation-conventions`).
- **Components talk only through events and ports.** Publishing goes through
  an interface (a trait, a protocol) owned by the domain; the transport — an
  in-process channel, an append-only file, a broker client — is an adapter
  behind it, and tests use an in-memory adapter. A component moves to its own
  process by swapping the adapter, provided its handlers already follow the
  consumer rules below: a handler written for an in-memory channel that never
  redelivers breaks the day a broker does.
- **Start in-process.** A broker earns its place when components actually run
  in separate processes or must survive one another's restarts; until then the
  port and an in-process adapter give the same decoupling for nothing.
- **A bare in-memory channel is at most once**: a crash loses what it holds.
  A reaction that must not be lost reads from the outbox or the event log,
  not from the channel.

## The envelope

Every event travels in the same envelope, with the
[CloudEvents](https://github.com/cloudevents/spec/blob/main/cloudevents/spec.md)
attribute names. Serialised, it uses structured JSON mode: one self-describing
document on every transport, and the outbox row is exactly what gets
published. In-process, the event struct has the same fields.

```json
{
  "specversion": "1.0",
  "id": "0193c1f0-5c2a-7b1e-9d4f-3a8e2c1b7f60",
  "source": "/shop/orders",
  "type": "com.example.shop.order.placed",
  "subject": "order/8412",
  "time": "2026-03-02T10:15:30.123Z",
  "correlationid": "0193c1ef-f2d0-7a44-8c11-5b9e0d3a2e18",
  "causationid": "0193c1ef-f2d0-7a44-8c11-5b9e0d3a2e18",
  "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
  "datacontenttype": "application/json",
  "data": {
    "orderId": "8412",
    "version": 1,
    "customerId": "c-311",
    "totalCents": 4590,
    "currency": "EUR"
  }
}
```

- **`id`** is a UUIDv7, minted once, when the event is written to the outbox
  or the log, and stored with it: a re-publish reuses it, and it is the key
  consumers deduplicate on.
- **`type`** is `<reverse DNS of the producer>.<entity>.<verb in the past
  tense>[.v<N>]`, lowercase, dot-separated; it maps one-to-one to a variant of
  the closed type.
- **`subject`** names the entity the event is about, `<entity>/<id>`, and is
  the broker's ordering key (the Kafka key, the SQS FIFO `MessageGroupId`, the
  Pub/Sub `orderingKey`). That orders publication, not delivery: a redelivery
  can still bring an older event after a newer one (below).
- **`time`** is when it happened, set by the producer in UTC (RFC 3339).
  Business logic never uses the time the broker received or delivered it.
- **`correlationid`** and **`causationid`**, from the CloudEvents
  [correlation extension](https://github.com/cloudevents/spec/blob/main/cloudevents/extensions/correlation.md):
  the first is always set, to the id of the request or event that started the
  chain, and copied onto every event published in reaction; the second is the
  id of the event that directly caused this one. The story of one request is
  a filter on `correlationid`, its causal tree follows `causationid`, and the
  story of one entity is a filter on `subject`.
- **`traceparent`** is the W3C trace context at the moment the event was
  created, per the CloudEvents
  [distributed tracing extension](https://github.com/cloudevents/spec/blob/main/cloudevents/extensions/distributed-tracing.md),
  which forbids rewriting it at each hop: the relay copies the stored value,
  each hop propagates its own context through the transport's headers, and a
  consumer's span *links* to the creation context, as the OpenTelemetry
  [CloudEvents conventions](https://opentelemetry.io/docs/specs/semconv/cloudevents/cloudevents-spans/)
  describe.
- **`data`** fields are `camelCase`, as in every JSON body
  (`api-conventions`), and the ids of the entities involved are top-level
  fields of `data`, never nested. An event that carries an entity's state
  carries its per-entity **`version`**, incremented by the producer on each
  change of that entity.

## One truth, written down

Decide which store is the truth, and say so in `ARCHITECTURE.md`
(`architecture-conventions`):

- **State is the truth, events are notifications and history.** The default.
  The database holds the current state; events tell others it changed, and an
  append-only event log may keep the history. The log is never replayed to
  rebuild state.
- **The log is the truth (event sourcing).** State is a projection, rebuilt by
  replaying the log, and nothing writes it directly. Only when the history
  itself is the requirement — an audit trail with legal weight, questions
  about the past state, projections added after the fact — and with an ADR:
  every event becomes permanent, every projection needs a rebuild path.

Never both: two truths drift the first time someone edits the state by hand.
Either way, the log is append-only, and a record a crash left half-written
must not corrupt what follows: a file-based log truncates or terminates a
partial last record when the writer opens it, and readers skip a record that
fails to parse, with a `warn`.

## Publishing: the outbox

Changing the state and publishing the event are two writes. Commit then
publish, and a crash between them loses the event; publish then commit, and a
rollback leaves an event for something that never happened.

- **Write the event to an `outbox` table in the same transaction as the state
  change**, with its `id` and a sequence column the database assigns. A relay
  reads the outbox in that sequence order — not by `id`, which an earlier
  transaction can commit after a later one — publishes, and marks each row
  sent. One relay runs at a time (or one per `subject` partition), since
  several relays taking rows in parallel reorder them. After a crash it may
  publish a row twice, which consumers absorb (below). See the
  [transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html).
- **When the state lives in a system you can't enlist in a transaction** (a
  third-party API, a SaaS), emit the event after that system confirmed the
  change, and treat the event as history: the next reconciliation reads the
  state back from the system, not from the event.
- Never publish from inside a transaction that may still roll back.

## Consuming: at least once, idempotent, order-safe

Every transport worth using delivers **at least once**, and a redelivery, a
retry or a DLQ replay can arrive after newer events. Exactly once and in
order are properties your handler builds, not ones the broker gives.

- **Every handler is idempotent.** Prefer an effect that is idempotent by
  nature — set a state, upsert by key — over one that accumulates (increment,
  append, send). When the effect accumulates in your database, record the
  event `id` in a `processed_events` table in the same transaction as the
  effect, skip an `id` already there, and keep the rows at least as long as a
  message can still be redelivered: the broker's retention plus the DLQ
  replay window.
- **An external effect gets the event `id` as its idempotency key** (an
  email, a payment, a third-party call, a webhook sent): pass it as the
  `Idempotency-Key` header (`rest-conventions`) or the provider's equivalent.
  Where the provider offers none, the effect is at least once, and the handler
  says so, the way a best-effort reaction does (below).
- **Idempotent is not order-safe.** A handler that sets state applies an
  event only when its `version` is newer than the one it holds, and ignores it
  otherwise; A, B, then a redelivered A must leave the entity at B. Never rely
  on order across entities.
- **Acknowledge after the effect is committed**, never before: a crash in
  between then redelivers instead of losing the event.
- **Tell transient from permanent failures.** A timeout or an unavailable
  dependency is retried, a bounded number of times, with exponential backoff
  and jitter, then goes to the **dead-letter queue**. A payload that cannot be
  deserialised or breaks an invariant goes there straight away: retrying it
  only delays the alert.
- **A dead letter is an alert, not a bin.** A metric someone watches counts
  the DLQ, and the DLQ can be replayed into the main queue once the cause is
  fixed; the version check above keeps a replay from rolling state back.
- **A best-effort reaction says so.** A notification that is not worth a
  retry (a chat message) may drop a failed delivery, but that choice is made
  explicitly — in the handler's name or in `ARCHITECTURE.md` — never by a
  swallowed error.
- **Unknown types are skipped, not fatal.** A consumer deserialises into the
  closed type plus a catch-all for types it does not know, logs those at
  `debug` and acknowledges them: a producer adding an event must not crash its
  existing consumers.
- **Shutdown stops pulling and drains in-flight events** before exit
  (`signal-handling-conventions`); an event cut off mid-handler is redelivered,
  which idempotency makes harmless.

## Schema evolution

A published event type is a public contract, read by consumers you don't
know, and the broker may still hold messages written months ago.

- **Only additive changes in place**: a new optional field, a new event type.
  Consumers ignore fields they don't know (tolerant reader), so neither side
  needs a coordinated deploy. An event type never rejects unknown fields — no
  `#[serde(deny_unknown_fields)]`, no pydantic `extra="forbid"`.
- **Never rename or remove a field, or change its type or its meaning.**
  That is a new version: a new type suffixed `.v2`
  (`com.example.shop.order.placed.v2`), published alongside the old one for a
  deprecation period announced to consumers, then the old one stops. In an
  event store the old versions stay forever: the reader upcasts them to the
  current type on read.
- **The schema is generated from the code** — JSON Schema from the event type
  (`schemars`, pydantic) — never written by hand. When events cross a
  repository boundary, each producer release attaches it as a release asset,
  and the events reference it in `dataschema`.

## Logging

Log every publish and every handled event at `debug`, and every failure at
`warn` (retried) or `error` (dead-lettered), with `event_id`, `event_type`,
`subject` and `correlation_id` as structured fields (`logging-conventions`) —
never the whole `data`.

## Testing

The given/when/then shape (`test-conventions`) fits events directly:

- **A producer test**: given a state, when a command runs, then the list of
  events it emitted — asserted on the in-memory publisher, by value, in order.
  An event is the producer's output; test it like a return value.
- **An idempotency test for every handler that has an effect**: given an
  event already handled once, when it is delivered again, then the effect
  happened once.
- **A stale-event test for every handler that sets state**: given an entity
  at version 2, when version 1 is delivered, then the state stays at 2.
- **A contract test per event type**: a serialised sample of each version,
  committed as a fixture, still deserialises into the current type. A breaking
  change then fails a test instead of a consumer in production.
- **An unknown-type test per consumer**: given an event type it does not know,
  when it is delivered, then it is acknowledged and nothing else happens.
