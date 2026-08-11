# What changed, and why

Every decision below removed something. The test applied each time was: *if I take this out, does
any user-facing behaviour change?* Where the answer was yes, it stayed.

This document is written so it can be read out in a viva. Each entry says what the original did,
what the Lite version does, and the reason — the reason is the part worth remembering.

---

## Architecture

### Eight applications became three

The original ran `eureka-server`, `config-server`, `api-gateway`, `auth-service`, `core-service`,
`feed-service`, `payment-service` and `notification-service`.

Lite runs `user-service`, `career-service` and `social-service`, with Nginx in front.

- **Eureka** answers "where is service X?" With three services at fixed names in one compose file,
  the compose file already answers it.
- **Config server** answers "what is the configuration?" Environment variables answer it, and
  there is no second environment to diverge from.
- **Gateway** answers "which service handles this path?" Every path begins with the name of the
  thing it touches, so a prefix match in Nginx answers it — and Nginx is already there serving the
  frontend.

### Where each original service went

| Original | Now in | Note |
| --- | --- | --- |
| auth-service | user-service | Accounts, JWT, roles, audit |
| core-service (profiles, institutions, academics) | user-service | These read and write the same user rows |
| core-service (jobs, applications, resumes, AI, analytics) | career-service | These are one workflow end to end |
| payment-service | user-service | Premium is a flag on a user; see below |
| feed-service | social-service | Unchanged in substance |
| notification-service | social-service | Same database, same socket, same broker |

### Payments moved next to the user

In the original, payment-service confirmed a payment, published `UserPremiumChangedEvent`, and
auth-service consumed it to set `premium = true`. That is a broker round trip, an idempotency
table and an eventual-consistency window in order to set a boolean.

In Lite, `BillingService.activate()` writes the subscription and sets the flag in the same
transaction. The event is still published — social-service turns it into a notification — but
nothing depends on it arriving.

### Notifications moved next to the socket

A notification is a document, delivered over a WebSocket, created either directly or from a queue
message. Social-service already had the database, the socket and a broker connection. A separate
service needed all three to do one insert.

---

## Java structure

### One class per job, not one interface per class

Every `XService` / `XServiceImpl` pair had exactly one implementation. An interface with one
implementation is a second file to open before reaching the code. Lite has concrete services.

### One exception, one error code enum

The original had `ResourceNotFoundException`, `BadRequestException`, `ConflictException`,
`ForbiddenException`, `UnauthorizedException` and `ValidationException`. They differed only in the
HTTP status they carried. Lite has `ApiException` plus an `ErrorCode` enum that carries the status,
and static factories so call sites read the same: `throw ApiException.notFound("Job", id)`.

### `static from()` instead of MapStruct

MapStruct generated implementations of two mapper interfaces at build time. The mapping is three
lines of field copying, and putting it on the record as `UserResponse.from(user)` means the shape
and its construction sit together. One less build-time dependency, and nothing generated.

### Null-tolerant queries instead of Specifications

`UserSpecification` and `JobSpecification` built predicates conditionally: *add this clause unless
the field is null.* A single `@Query` whose parameters are compared with `(:param is null or ...)`
says the same thing in one readable block, and the SQL is visible rather than assembled.

### Roles without a permission model

`User → user_roles → Role → role_permissions → Permission` supported four fixed roles. Lite stores
roles as an element collection of strings, and `@PreAuthorize("hasRole('STUDENT')")` reads better
than a permission lookup. If roles ever become data an administrator edits, the tables come back —
they are not needed for four constants.

### Four academic entities became one

`Department`, `Program`, `Branch` and `Batch` had four entities, four repositories, four services
and four controllers between them, roughly nine hundred lines saying "named thing, optional
parent, active flag" four times.

`AcademicUnit` has a `type` enum and a `parentId`. The URL carries the type
(`/api/v1/academics/batches`), so one controller serves all four. The cost: three batch-only
columns are null for the other types. That is the whole trade-off, and it buys three quarters of
the code back.

### Login history folded into the audit log

Both tables held who, when, from where, and what happened. The login-history screen now reads the
audit log filtered to `LOGIN_SUCCESS` and `LOGIN_FAILED`.

### Payment tables merged

`payment_orders` one-to-one `payments`, plus `webhook_events`. One `PaymentOrder` row per checkout
attempt holds the same facts and makes "was this paid?" a field rather than a join.

---

## Abstractions that had one implementation

Each of these was an interface, two implementations and a factory choosing between them on a
Spring profile. In every case the real question was *is this configured?*

- **`PaymentGateway`** → `if (stubMode())` in `BillingService`. Signature verification is a private
  method in the same class.
- **`FileStorageService`** (S3 + local) → local disk. The S3 implementation never ran.
- **`GeminiClient`** (live + stub) → one client that returns null when no key is set, and callers
  that fall back to a rule-based result.

The fallbacks are worth noting on their own: with no API key, resume analysis still scores a CV by
matching required skills against its text and checking which sections it has. The feature works
offline, which is why there is no separate stub class — the fallback *is* the else-branch.

---

## Messaging

The original had four topic exchanges, a dead-letter exchange, per-service retry policies and a
`processed_events` table in each service to de-duplicate deliveries.

Lite has one exchange (`legacyloop.events`), one durable queue (`legacyloop.notifications`), one
binding (`event.#`) and one event record (`PlatformEvent`) with the same six fields for every event
type — because every consumer does the same thing with it: create a notification for one user.

Redelivery is harmless here (a duplicate notification, not a duplicate charge), so the
de-duplication tables went. `EventPublisher` swallows broker failures: a queue that is down must
never fail the business transaction that triggered the event.

---

## MongoDB documents

### Reactions and saves embedded, comments not

The original had `reactions`, `saved_posts` and `hashtags` collections. Rendering one post card
meant three extra queries plus counters that could drift.

- **Reactions** are a `Map<userId, type>` on the post. The count is the map size, so it cannot
  disagree with reality.
- **Saves** are a set of user ids on the post, indexed, so "my saved posts" is one query.
- **Hashtags** are extracted when the post is written and stored on the document. Trending is
  counted over recent posts on demand.
- **Comments stay separate.** A popular post can gather hundreds, and an unbounded document is the
  one thing a document store handles badly.

That is the rule the whole schema follows: embed what is bounded and always read with its parent;
separate what grows.

### Connection requests and connections are one document

A pending request and an accepted connection are the same pair of ids with a different status.
Two collections meant copying a row on acceptance and keeping them in step; one document means
acceptance is a field update.

---

## Frontend

### Redux removed

Two slices held the signed-in user and some UI flags. React Query already caches everything that
comes from the server, so the only genuinely global state is *who is signed in* — which is one
context with four functions.

### Five custom hooks became one

`useDebounce`, `useDownload`, `usePagination`, `useInstitutionTheme` and `useRealtime` are now just
`useRealtime`, which subscribes to a STOMP topic. Downloads are an `<a href>`, pagination is two
`useState` calls, and the theme is a CSS variable.

### Two WebSockets became one

The original opened one SockJS connection for chat and another for notifications. There is one
endpoint now, `/ws`, and the two feeds are separated by topic. SockJS went too — the browser has
WebSocket, and stompjs reconnects on its own.

### Twelve UI files became one

Most of `components/ui/*` was a `div` with two class names. `ui.jsx` holds the ten primitives that
actually repeat. Anything used on one screen lives on that screen.

### Four API files became one

`authApi`, `coreApi`, `feedApi`, `paymentApi`, `apiClient` and `apiError` are one `lib/api.js`:
one axios instance, one refresh rule, and the endpoints grouped by feature.

---

## The two things that were actually dropped

Everything else on this page is a merge or a rewrite — the behaviour survived in a different
shape. These two did not, and they are called out separately so nobody has to discover them.

### The Razorpay webhook (`POST /api/v1/webhooks`)

The original accepted a server-to-server callback from Razorpay in addition to the browser's
verification call, so a payment captured after the customer closed the tab was still recorded.

Lite confirms payments only through `POST /api/v1/payments/verify`, called by the browser after
checkout. In stub mode this is moot, and with real keys the browser path covers the normal case —
but a payment captured while the tab is closing would need reconciling by hand. Restoring it is
one controller method that verifies the same HMAC and calls the same `activate()`.

### The presence heartbeat (`GET /api/v1/conversations/presence/heartbeat-seconds`)

This told the client how often to poll so chat could show who was online. Lite has no online
indicator: the WebSocket connection is the only presence signal, and nothing displays it. This is
a small feature loss, not a merge, and it is the one place where the Lite version does less than
the original.

### Endpoints that look missing but are not

Four academic types (`/academics/departments`, `/programs`, `/branches`, `/batches`) are served by
`/academics/{type}`. Both CSV exports are served by `/analytics/export/{report}`. Creating a
conversation moved from `POST /conversations/with/{userId}` to `GET` on the same path, because it
is a "get or create" and the client treats it as a read. `GET /api/v1/jobs` and `GET /api/v1/posts`
existed in the original but were never called by the frontend, so they are gone under the
remove-unused-endpoints rule.

---

## What deliberately did *not* change

- **Every endpoint path.** The URLs are the ones the original frontend called.
- **The response envelope.** `{success, message, data, error, timestamp}`, unchanged.
- **Every feature.** Nothing a user could do before is missing.
- **JWT with refresh rotation.** Same security model, less configuration.
- **Both databases.** MySQL for relational data, MongoDB for documents — the split is real, not
  decorative.
- **RabbitMQ.** Still genuinely asynchronous where asynchrony is the right answer.
- **Bean validation, `@PreAuthorize`, pagination, soft deletes, audit logging.** All kept.
