# LegacyLoop Lite

A student and alumni placement platform: students find roles and ask alumni for referrals, alumni
refer and mentor, and the placement cell runs the whole season from one console.

This is a rebuild of LegacyLoop with the same features and a much smaller structure. It is meant
to be read: every class in it can be explained in a sentence, and nothing exists "for later".

---

## Running it

```bash
cp .env.example .env
docker compose up --build
```

Then open **http://localhost:3000**.

| Sign in as | Default Email (configurable in .env) | Default Password (configurable in .env) |
| --- | --- | --- |
| Administrator | `admin@legacyloop.local` | `AdminSecure123!` |
| Placement staff | `staff@legacyloop.local` | `StaffSecure123!` |

*Note: Student and Alumni accounts are not seeded by default. Real users should register normally.*

Nothing external is required. With no mail server the verification codes are printed to the
user-service log; with no Razorpay key checkout completes in stub mode; with no Gemini key the
resume analysis uses a built-in rule-based reviewer.

### Running without Docker

```bash
# infrastructure only
docker compose up mysql mongodb rabbitmq

cd backend && mvn clean package
java -jar api-gateway/target/*.jar       # :8080
java -jar user-service/target/*.jar      # :8081
java -jar career-service/target/*.jar    # :8082
java -jar social-service/target/*.jar    # :8083

cd frontend && npm install && npm run dev # :5173
```

The frontend reverse proxy / Vite dev server proxies all `/api` and `/ws` traffic to the API Gateway at `:8080`, which routes each request to the right backend microservice.

---

## The shape of it

```
                      ┌───────────────────────────┐
  browser  ──────────▶│  Nginx (or the Vite proxy)│
                      └────────────┬──────────────┘
                                   │ HTTP / WebSocket (:8080)
                      ┌────────────▼──────────────┐
                      │    api-gateway (:8080)    │
                      │   (Spring Cloud Gateway)  │
                      └────────────┬──────────────┘
              routes by path prefix│
        ┌──────────────────────────┼──────────────────────────┐
        ▼                          ▼                          ▼
┌───────────────┐        ┌──────────────────┐       ┌──────────────────┐
│ user-service  │        │  career-service  │       │  social-service  │
│    :8081      │◀──────▶│      :8082       │       │      :8083       │
│               │  HTTP  │                  │       │   + WebSocket    │
│  MySQL        │        │  MySQL           │       │  MongoDB         │
└───────┬───────┘        └────────┬─────────┘       └────────▲─────────┘
        │                         │                          │
        └────────── RabbitMQ: legacyloop.events ─────────────┘
                    (one exchange, one queue)
```

**api-gateway** — central Spring Cloud API Gateway handling unified CORS, route definitions, path predicates, WebSocket upgrades, and single entry point routing across all microservices.

**user-service** — accounts, JWT, roles, one-time codes, the audit trail, institutions, academic
master data, student and alumni profiles, and premium billing.

**career-service** — employers, postings, applications and their pipeline, referrals, resumes,
the AI features and the placement analytics.

**social-service** — the feed, connections, chat and notifications. This is the MongoDB service:
posts and conversations are documents read whole and never joined.

Services talk two ways. Synchronously over HTTP when one needs a fact it does not own — career-
service asking user-service for an applicant's name. Asynchronously over RabbitMQ when one has
news the others may care about — an application changing status becomes a notification, and the
publisher does not wait to find out.

### Centralized API Gateway Routing

All incoming frontend API requests (`/api/v1/...`) and real-time WebSocket connections (`/ws`) pass through the **Spring Cloud API Gateway** (`:8080`), which validates CORS headers and dynamically routes traffic downstream to `user-service`, `career-service`, or `social-service`.

---

## What was simplified, and why

The full list is in [`docs/SIMPLIFICATIONS.md`](docs/SIMPLIFICATIONS.md). The changes worth
knowing before you read the code:

| Original | Lite | Reason |
| --- | --- | --- |
| 8 Spring applications | 3 services + Nginx | Eureka, config server and the gateway existed to coordinate services; three fixed services need no coordination. |
| `Service` interface + `ServiceImpl` for each | One concrete class | Every interface had exactly one implementation. |
| MapStruct mappers | `static from()` on the record | The mapping is three lines and now sits next to the shape it builds. |
| 6 exception classes | One `ApiException` + `ErrorCode` | They differed only in the status they carried, so the status moved onto the enum. |
| JPA `Specification` classes | One `@Query` with null-tolerant parameters | The Specification's if-chain and the null checks say the same thing. |
| `Role` + `Permission` tables | `Set<String>` on the user | Four fixed roles do not need a database-driven permission model. |
| Department, Program, Branch, Batch | One `AcademicUnit` with a type | Four near-identical CRUD stacks, ~900 lines, became one parameterised one. |
| `login_history` table | The audit log, filtered | Same five columns, written twice. |
| Payment service + premium event | Billing inside user-service | Activating premium is now a field update in the same transaction, not a broker round trip. |
| `PaymentGateway` interface + 2 impls | A branch on "is a key configured" | That is the only question the abstraction ever answered. |
| `FileStorageService` + S3 + local impls | Local disk | The S3 implementation never ran. |
| Notification service | Merged into social-service | A fourth service whose only job was to write a document would need the same broker, socket and database as this one. |
| Reaction, saved-post, hashtag collections | Fields on the post document | Three extra queries and three counters to render one card. |
| 4 exchanges + DLQ + idempotency tables | 1 exchange, 1 queue, 1 event shape | Every consumer does the same thing: turn the event into a notification for one person. |
| Redux + 2 slices + 5 custom hooks | One `AuthContext` + React Query | Query caching already held everything except who is signed in. |
| 4 API client files + interceptor modules | One `lib/api.js` | One backend contract, one file describing it. |
| 12 `components/ui` files | One `ui.jsx` | Most of them were a `div` with two class names. |

40,497 lines of Java across 338 files became 10,603 across 120, and 97 frontend files
became 41. Two endpoints were genuinely dropped rather than merged — both are listed at the end
of `docs/SIMPLIFICATIONS.md`.

---

## Reading the code

Start at a controller, follow it into its service, and stop. That is the whole depth:

```
controller/  → HTTP, validation, who is allowed (@PreAuthorize)
service/     → the rules
repository/  → the queries
entity/      → the tables or documents
dto/         → request and response shapes, grouped by area
```

There is no `impl/` package, no mapper layer and no `util/` grab-bag. The shared module holds the
five things all three services genuinely share: the response envelope, the error model, JWT
verification, the security configuration and the event contract.

Interesting places to look:

- `common/SecurityConfig.java` — the entire security setup, once, for all three services.
- `user/entity/AcademicUnit.java` — the four-entities-into-one merge, with the trade-off stated.
- `career/entity/Enums.java` — `ApplicationStatus` owns its own transition rules.
- `career/service/AiService.java` — every AI feature has a rule-based fallback, which is the
  else-branch rather than a second class.
- `social/entity/Post.java` — why reactions are embedded and comments are not.

---

## API documentation

Swagger UI runs in each service and documents only endpoints the application actually calls:

- http://localhost:8081/swagger-ui.html — accounts, institutions, academics, profiles, billing
- http://localhost:8082/swagger-ui.html — jobs, applications, resumes, AI, analytics
- http://localhost:8083/swagger-ui.html — feed, network, chat, notifications

Every response has the same shape:

```json
{ "success": true, "message": "...", "data": { }, "timestamp": "..." }
```

and every failure the same one, with `error.code` a stable string such as `NOT_FOUND`.

RabbitMQ's management UI is at http://localhost:15672 (`guest` / `guest`) if you want to watch the
`legacyloop.notifications` queue during a demo.

---

## Features

**Accounts** — sign-up with email verification, sign-in with rotating refresh tokens, forgotten
and forced password resets, four roles, account approval and suspension, and an audit trail that
doubles as the sign-in history.

**Multi-tenancy** — each institution carries its own name, colour, logo and the rule for what a
student number looks like, so the sign-up form adapts without a code change.

**Jobs** — employers, drafts, publishing, eligibility rules by CGPA, backlogs and batch, and a
search that filters on whatever the caller supplies.

**Applications** — apply with a resume and a cover note, a status pipeline that refuses invalid
moves, interview scheduling, offers recorded onto the student's profile, and referral requests to
alumni at the company.

**Resumes and AI** — up to five uploads with text extracted on arrival, analysis against a job,
a resume-writing helper, generated interview questions and scored practice answers.

**Feed and network** — posts with hashtags, reactions, comments and replies, saved posts,
connection requests and suggestions two hops out.

**Chat and notifications** — one-to-one threads over a single WebSocket, unread counts, and an
inbox fed by both in-service events and the message queue.

**Premium** — plans, Razorpay checkout with signature verification, subscriptions that extend
rather than replace, and a nightly job that lapses expired memberships.

**Analytics** — a dashboard that shows a student their own funnel and staff the cohort's, plus
CSV exports of applications and the placement register.
