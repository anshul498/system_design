

# API Design Foundations

---
# REST API Design: Resource-Based APIs and a Uniform Interface

## What REST Really Means

REST (Representational State Transfer) is a way to design APIs by modeling your system around **resources**.  
A resource is simply a *thing* in your system, usually expressed as a noun:

- users
- orders
- payments
- products

Each resource is identified by a **stable URL**, and clients interact with it using a **small, fixed set of HTTP methods**.  
This consistency creates a clear and predictable contract between clients and servers.

## Resources and HTTP Methods

In REST, you don’t invent new actions. Instead, you reuse standard HTTP verbs, each with a well-defined meaning:

| Method | Purpose | Key Property |
|--------|---------|--------------|
| GET    | Read data | Safe and cacheable |
| POST   | Create new resource | Not idempotent |
| PUT    | Replace entire resource | Idempotent |
| PATCH  | Update part of a resource | Requires version checks |
| DELETE | Remove resource | Idempotent |

### Why This Matters
Because every API follows the same rules, developers can understand a new REST API very quickly without reading long documentation.



## Safety, Idempotency, and Predictability

### Safe Requests
- **GET** must never change server state.
- Calling GET multiple times should have no side effects.

### Idempotent Requests
- **PUT** and **DELETE** can be retried safely.
- Calling them once or ten times leads to the same final result.

### Non-Idempotent Requests
- **POST** creates new resources.
- Retrying POST without protection can create duplicates.

This behavior is critical for retries, failures, and distributed systems.



## Caching: REST’s Biggest Strength

REST works extremely well with caching because GET requests are:

- Stateless
- Side-effect free
- Predictable

This allows browsers, CDNs, and proxies to cache responses automatically.

### Conditional Requests with ETags

Servers attach an **ETag** (version identifier) to responses.  
Clients send it back later to ask: *“Has this changed?”*

- If unchanged → server returns **304 Not Modified**
- No response body is sent

#### Real-World Impact
A repository sync that normally transfers **5 MB** might transfer only **a few hundred bytes** when nothing has changed.

GitHub’s REST API heavily relies on this mechanism to scale efficiently.



## Where REST Starts to Struggle

REST enforces uniformity, but that comes with trade-offs.

### The Round-Trip Problem
Complex screens often need data from multiple resources.

Example: Social feed screen
- 1 request for user
- 1 request for posts
- 10 requests for comments (one per post)

**Total: 12 network calls**

On a 50 ms network:
- 12 × 50 ms ≈ **600 ms latency**
- Even before rendering starts

### Real-World Example: Netflix
Netflix mobile apps originally made dozens of REST calls per screen.  
They solved this by introducing **Backends For Frontends (BFFs)** that aggregate data and return it in 1–2 calls.



## When REST Is a Great Choice

Use REST when:

- Your domain maps cleanly to resources
- CRUD operations dominate
- Caching is important
- Many different clients consume the API
- Stability and simplicity matter more than flexibility

Avoid REST when:

- Clients need highly customized responses
- You need deep, nested aggregations
- Low-latency internal service calls are critical



## Handling Updates Safely with PATCH

PATCH allows partial updates, but it introduces concurrency risks.

### The Problem
Two clients update the same resource at the same time → one update may overwrite the other.

### The Solution
Use **optimistic locking**:
- Server returns a version (ETag)
- Client sends it back using `If-Match`
- Server rejects outdated updates with `409 Conflict`

This prevents lost updates in concurrent environments.

## Key Takeaways

- REST models systems as **resources with stable URLs**
- Standard HTTP methods provide clear, universal semantics
- GET requests enable aggressive caching and can reduce bandwidth by **up to 95%**
- PUT and DELETE are idempotent; POST is not
- PATCH requires version checks to prevent overwrite bugs
- Multiple round trips can severely hurt performance
- REST excels at CRUD and caching, but struggles with complex aggregations

## Practical Examples

### Example 1: Conditional GET with ETag
```http
GET /users/12345
ETag: "abc123"

Later:

GET /users/12345
If-None-Match: "abc123"

Response:
304 Not Modified

Result: No payload, faster response, less bandwidth.
```

### Example 2: Safe Payment Creation with POST
POST /payments
Idempotency-Key: req_xyz

Retry sends the same key
Server returns the same payment ID

Prevents duplicate charges

### Example 3: Concurrent PATCH Protection
PATCH /orders/789
If-Match: "v5"

If server version is "v6" → request fails with 409 Conflict, avoiding data loss.

### Example 4: Netflix API Evolution
Original: 20+ REST calls per screen
After BFFs: 1–2 tailored calls
App startup time dropped from 8s to 2s

#### Final Thought
REST is powerful because it is boring, predictable, and simple.
When your system fits that model, it scales beautifully.
When it doesn’t, you’ll need complementary patterns to keep performance and developer experience high.

---
# gRPC and RPC Design: Fast, Binary APIs for Internal Systems

## What Is gRPC?

gRPC is a **Remote Procedure Call (RPC)** framework where APIs feel like calling a normal function, except the function runs on another service over the network.

Instead of sending text-based JSON like REST APIs, gRPC uses **Protocol Buffers (Protobuf)**:
- A strongly typed schema language
- Compiles into client and server code for **10+ languages**
- Uses a compact **binary format**

This makes gRPC very efficient and predictable, especially for internal service-to-service communication.

## Why Binary Beats JSON

### Smaller Payloads
Binary encoding is much more compact than JSON:
- Payload size is **30–80% smaller**
- Less data sent over the network
- Lower bandwidth usage

### Faster Parsing
- JSON parsing is relatively slow and string-heavy
- Protobuf parsing is **5–10× faster**

This matters a lot when services handle **millions or billions of requests per second**.

## Latency: Where gRPC Really Shines

### REST Latency Breakdown
A typical REST call often includes:
- TCP connection setup
- TLS handshake
- HTTP headers
- JSON parsing

This results in **~50 ms per request**, even before business logic runs.

### gRPC Latency Advantage
gRPC uses **HTTP/2** with:
- Persistent connections
- Request multiplexing
- No repeated handshakes

After the first connection:
- Each call costs **less than 1 ms**
- Requests share the same connection

### Real-World Usage
Google uses gRPC internally for:
- Search ranking services
- Ad bidding engines
- Systems where **every millisecond counts**

## Streaming: One Connection, Continuous Data

gRPC supports **bidirectional streaming**, which REST does not handle well.

This allows:
- Client and server to send data continuously
- No repeated request-response cycles
- One long-lived connection

### Perfect For:
- Real-time telemetry
- Log streaming
- Live updates
- Event feeds

## Tradeoffs and Limitations

### Not Web-Native
gRPC is not designed for browsers:
- Browsers don’t speak native gRPC
- Requires **gRPC-Web**, which adds complexity and overhead

### Limited Caching
- CDNs and HTTP/1.1 proxies can’t inspect gRPC frames
- Traditional HTTP caching doesn’t work
- Most setups rely on:
  - Layer 4 (TCP) load balancing
  - Or specialized proxies like **Envoy**

### Tooling Is Different
- curl and Postman don’t work out of the box
- Debugging is harder without generated clients

### Error Handling Differences
- gRPC status codes don’t map cleanly to HTTP
- Example: `UNAVAILABLE` ≠ clean HTTP 503
- Requires custom retry and circuit breaker logic

## When to Use gRPC

### Use gRPC If:
- Communication is **internal**
- You control both client and server
- Latency is critical
- You need streaming
- Strong typing is important
- Scale is high

### Avoid gRPC If:
- API is public-facing
- Clients are browsers or unknown consumers
- You rely on HTTP caching and standard tools
- Simplicity and debuggability matter more than speed

## REST vs gRPC Comparison

| Aspect | REST + JSON | gRPC + Protobuf |
|--||-|
| Payload Size | ~2.5 KB | ~0.6 KB |
| Parsing Time | ~8 ms | ~1 ms |
| Per-Call Overhead | ~50 ms | <1 ms |
| Streaming | No | Yes |
| Caching | Easy | Complex |
| Tooling | curl, browser | Specialized tools |

## Key Takeaways

- Protobuf binary format drastically reduces payload size and parsing cost
- HTTP/2 persistent connections eliminate repeated setup overhead
- gRPC enables sub-millisecond service-to-service calls
- Streaming is a first-class feature
- Loss of HTTP tooling and caching adds operational complexity
- Strong typing catches API contract issues at compile time, not production


## Practical Examples

### Example 1: Search Ranking Service
- Request: 200-byte Protobuf
- Response: 5 KB
- End-to-end latency: **<3 ms (p99)**

Equivalent JSON:
- Larger payload
- Slower parsing
- Higher CPU usage

### Example 2: Ride Dispatch System
- Rider service calls driver matching service **1,000× per second**
- gRPC reuses one HTTP/2 connection
- Saves ~40 ms per call by avoiding TLS handshakes

This enables real-time matching at scale.

### Example 3: Streaming Telemetry
- Telemetry collector opens streams to 100 servers
- Each server sends metrics every second
- One connection stays open for hours

REST polling would require **hundreds of thousands of connections per hour**.

### Example 4: Error Handling Complexity
- Service overload returns gRPC `UNAVAILABLE`
- No direct HTTP equivalent
- Client libraries must implement retries, backoff, and circuit breakers explicitly

## Final Thought

gRPC is designed for **speed, scale, and precision**, not universality.  
When you control the environment and need extreme performance, it’s a powerful choice.  
For public APIs and browser-heavy ecosystems, REST still wins on simplicity and reach.

---

# GraphQL Explained: Flexible Data Fetching Made Simple

## What Is GraphQL?

GraphQL is an API approach where **the client decides what data it wants**, instead of the server sending a fixed response.

- The server defines a **schema** (types and how data is connected).
- The client sends a **query** describing exactly which fields it needs.
- The server returns **only that data**, nothing more, nothing less.

Think of GraphQL like ordering food:
- REST is a fixed combo meal.
- GraphQL is a custom plate where you pick only what you want.

## How GraphQL Changes API Design

### REST Style (Server-Driven)
In REST:
- The server defines endpoints.
- Each endpoint returns a fixed shape of data.
- Clients often make **many requests** to build one screen.

### GraphQL Style (Client-Driven)
In GraphQL:
- There is usually **one endpoint**.
- Clients fetch **multiple related pieces of data in one request**.
- Data can be **nested and combined** naturally.

## Example: Loading a Product Page

### Using REST
To load a single product page, the client might need:

GET /product/123
GET /inventory/123
GET /related/123
GET /reviews/123


- **Total requests**: 4  
- **Total time**: ~300 ms  
- **Bandwidth used**: ~45 KB  



### Using GraphQL
With GraphQL, everything comes in one query:

```graphql
query {
  product(id: 123) {
    name
    inventory
    related
    reviews
  }
}
```

Total requests: 1

Total time: ~80 ms

Bandwidth used: ~12 KB

✅ Faster load time
✅ Less data sent over the network

## Why GraphQL Is Powerful
1. No Over-Fetching
REST might return 20 fields when you only need 3.
GraphQL lets you say:

“Give me only the fields I will actually show.”

This is especially helpful on mobile networks, where bandwidth is limited.

2. No Under-Fetching
With REST, you often need multiple calls to assemble one screen.
GraphQL allows:

Fetching related data (user → posts → comments)

In a single round trip
This reduces latency and simplifies frontend code.

### Real-World Example: Shopify
Shopify’s Storefront API serves millions of online stores.
A product page needs:
Product details
Variants and inventory
Related products
Reviews

REST: 4 API calls, ~300 ms
GraphQL: 1 query, ~80 ms


📉 Mobile clients also save around 70% bandwidth by requesting only the fields they render.

### The Trade-Offs of GraphQL
GraphQL is powerful, but it comes with costs.
1. More Server Complexity
The server must:
Parse queries
Validate them against the schema
Resolve each field (possibly calling different databases or services)
Combine everything into one response

This is more work than returning a static REST response.

2. Caching Is Harder

GraphQL requests are usually POST requests
Traditional CDN caching (based on URLs) does not work
To cache effectively, teams often use:
Persisted queries (query hash → stored query)
Client-side caching (e.g., Apollo Client)
Field-level caching inside resolvers

3. Risk of Expensive Queries
Clients can write queries that are:
Very deep (many nested levels)
Very wide (many fields at each level)
This can explode into thousands or even millions of backend calls.

### Preventing Abuse: Cost-Based Rate Limiting
To protect servers, platforms like Shopify use query cost limits.

How It Works:

Each field has a cost

Simple field: 1 point

Expensive field (external call): 10+ points

Each query has a maximum allowed cost

Clients get a budget that refills over time

Example Cost Calculation

product.title → 1

product.variants → 3

variant.inventory → 10 (external service)

Querying:

Product

5 variants
Inventory for each variant

Total cost:
1 + 3 + (5 × 10) = 54 points

If the limit is 1000, this query is allowed.

### When You Should Use GraphQL
#### Use GraphQL When:

You have multiple frontends (web, mobile, tablets)
Data needs change frequently
Bandwidth is expensive (mobile users)
You want strong typing and API introspection

#### Avoid GraphQL When:

The API is simple CRUD
CDN caching is critical
You cannot invest in query monitoring and limits
REST already works well and is stable

#### Practical Examples
1. Shopify Storefront API
Fetches everything needed for a product page in one query:

Title
Variants
Inventory
Related products


⏱ ~80 ms vs ~300 ms with REST

2. GitHub GraphQL API
query {
  viewer {
    repositories(first: 10) {
      nodes {
        name
        issues(first: 5) {
          totalCount
        }
      }
    }
  }
}

This single query replaces:

1 REST call for repositories
10 REST calls for issue counts

3. Example of a Dangerous Query
{
  user {
    posts {
      comments {
        author {
          posts {
            comments {
              ...nested 20 levels deep
            }
          }
        }
      }
    }
  }
}

This can trigger exponential database calls and crash the system if not controlled.

### Key Takeaways

✅ One GraphQL request can replace many REST calls
✅ Faster page loads by reducing network round trips
✅ Huge bandwidth savings by fetching only required fields

⚠️ Query complexity must be controlled to avoid outages
⚠️ Caching requires custom strategies, not simple CDNs

GraphQL shines when flexibility and performance matter—but it must be used with care.

---
# API Reliability Patterns: Building APIs That Survive the Real World

Production APIs don’t run in perfect conditions. Networks fail, requests time out, clients retry, multiple users update the same data at once, and attackers constantly test limits. Because of this, **reliability is not optional**. It must be designed in from day one.

This document explains the most important API reliability patterns in a simple, practical way.

## 1. Idempotency: Safe Retries Without Side Effects

### The Problem
Imagine a client sends a request to charge a credit card:

- The server processes the payment.
- The network times out after 5 seconds.
- The client doesn’t know whether the payment succeeded.
- The client retries the request.

Without protection, this retry could **charge the customer twice**.



### The Solution: Idempotency Keys
Idempotency ensures that **repeating the same request does not repeat the effect**.

How it works:
- The client sends a unique `Idempotency-Key` with the request.
- The server processes the request once.
- The result is stored for a fixed time.
- Any retry with the same key returns the stored result.

### Real Example: Stripe Payments
Stripe requires an `Idempotency-Key` for payment requests.

- First request with a key → payment is processed.
- Result is stored for 24 hours.
- Retries with the same key → same response returned.
- Customer is charged **only once**, even if the client retries many times.

## 2. Rate Limiting: Protecting Your System From Overload

### Why Rate Limiting Matters
Rate limiting protects:
- Your backend from traffic spikes
- Other users in multi-tenant systems
- Downstream dependencies from overload
- Your API from abuse and bots

### Token Bucket Rate Limiting (Most Common)

Think of a bucket that holds tokens.

- **Bucket capacity**: maximum tokens (burst limit)
- **Refill rate**: tokens added per second
- **Each request**: costs 1 token

Example configuration:
- Capacity: 100 tokens
- Refill rate: 10 tokens per second

### How It Behaves
Scenario: Client sends 150 requests instantly

- First 100 requests → allowed (bucket drains)
- Next 50 requests → rejected with `429 Too Many Requests`
- After 5 seconds → 50 tokens refilled
- Client can now send 50 more requests

This allows:
- Short bursts
- Controlled long-term usage

### Real Example: GitHub API
GitHub allows:
- 5,000 requests per hour per authenticated user
- Roughly 1.4 requests per second sustained
- Bursts are allowed as long as tokens are available

Clients are expected to monitor rate limit headers and slow down when needed.

### Leaky Bucket (Alternative)
- Requests are processed at a fixed rate
- Extra requests are queued or dropped
- Better for protecting downstream services
- Worse for client experience (no bursts)

## 3. Optimistic Concurrency: Preventing Lost Updates

### The Problem
Two clients update the same resource at the same time:

1. Client A reads version 5
2. Client B reads version 5
3. Client A updates → version becomes 6
4. Client B updates → overwrites A’s changes

Result: **data loss**

### The Solution: Version Checks
Optimistic concurrency assumes conflicts are rare and checks for them explicitly.

How it works:
- `GET` returns a version or ETag
- `PATCH` must include that version (e.g. `If-Match`)
- If the version changed, the update fails

### What Happens on Conflict
- Server returns `409 Conflict`
- Client must fetch the latest data
- Client retries with the new version

This prevents silent data corruption.

### Real Example: Amazon DynamoDB
DynamoDB uses version attributes with conditional updates.

- Each item has a version field
- Updates succeed only if the version matches
- If another client updated first, the write fails immediately

## 4. Timeouts, Retries, and Failure Containment

### Timeouts: Never Wait Forever
Every request should have a timeout.

Example:
- Slack slash commands must respond within **3 seconds**
- Longer work must be done asynchronously

If your API blocks too long:
- Threads get exhausted
- Latency spreads
- The system collapses under load

### Retries: Be Careful
Retries should use:
- **Exponential backoff** (wait longer each time)
- **Jitter** (random delay to avoid retry storms)

Never retry aggressively in a tight loop.

### Circuit Breakers: Stop Cascading Failures
Circuit breakers prevent calling a dependency that is already failing.

Typical behavior:
- After 5 consecutive failures → circuit opens
- Requests fail fast instead of calling the dependency
- After 30 seconds → try again
- If successful → close the circuit

This protects:
- Thread pools
- Databases
- Entire systems from collapse

## 5. Pagination and Payload Limits

### Why Pagination Is Mandatory
Unbounded queries can:
- Return massive responses (10+ MB)
- Blow up memory on clients
- Saturate networks

### Best Practices
- Always require pagination parameters
- Enforce maximum page sizes
- Reject oversized requests

Examples:
- GitHub caps page size at **100 items**
- Oversized requests return `413 Payload Too Large`

## Token Bucket Rate Limiting Summary

**Configuration Example**
- Bucket capacity: 100 tokens
- Refill rate: 10 tokens per second
- Max burst: 100 requests instantly
- Sustained rate: 10 requests per second

## Key Takeaways

- ✅ Idempotency keys prevent duplicate side effects during retries  
- ✅ Token bucket rate limiting allows bursts while protecting systems  
- ✅ Optimistic concurrency prevents silent data loss  
- ✅ Circuit breakers stop failures from spreading  
- ✅ Pagination and payload limits protect memory and networks  

Reliable APIs are not about one feature—they are about **layers of protection working together**.

## Practical Examples

### 1. Stripe Payment Retry
- Request: `POST /v1/charges`
- Header: `Idempotency-Key: req_abc123`
- First request times out
- Client retries with same key
- Server returns the original charge ID
- Customer is charged **once**

### 2. DynamoDB Conditional Update
- Update requires `version = 5`
- Another client already updated to version 6
- Update fails immediately
- Prevents lost updates

### 3. GitHub Rate Limit Headers
Typical response headers:
- `X-RateLimit-Limit: 5000`
- `X-RateLimit-Remaining: 4850`
- `X-RateLimit-Reset: <timestamp>`

Clients pause when remaining hits zero and re
---
# API Evolution and Backward Compatibility Strategies

APIs are long-term contracts. Once published, clients rely on your exact field names, types, error codes, and semantics. Breaking these can disrupt multiple teams and external customers, making coordination extremely difficult. To avoid this, APIs should be **designed to evolve safely** from day one.



## 1. Additive Evolution: Safe Changes

Additive changes are **non-breaking modifications** that improve your API without affecting existing clients. These include:

- Adding **optional fields**
- Introducing **new endpoints**
- Adding **new enum values**

### Key Practices
- Clients must **ignore unknown fields**.
- Provide **default values** for missing inputs.
- **Never repurpose existing fields**.

### Real Example: Shopify
- Shopify continuously adds new fields to their GraphQL APIs.
- Old clients ignore these new fields.
- Old fields remain stable for years.
- When removing fields is necessary:
  - Mark them as **deprecated** in the schema.
  - Emit **warnings in responses**.
  - Document a **sunset timeline** (usually 12–24 months).
  - Monitor usage before final removal.



## 2. Versioning: Handling Breaking Changes

Sometimes changes **cannot be additive**, such as:

- Changing a field type (e.g., string → integer)
- Removing a field clients depend on
- Changing the meaning of a field or status code

### Versioning Strategies

#### URI Versioning
- Examples: `/v1/users` vs `/v2/users`
- Pros: Explicit and easy to route
- Cons: Splits code paths and caches

#### Header Versioning
- Example: `Accept: application/vnd.myapi.v2+json`
- Pros: Keeps URLs clean
- Cons: Less discoverable for clients

### Real Example: Stripe
- Uses **dated versions**: e.g., `2023-10-16`
- Old versions remain supported for years
- Clients **opt-in** to new versions



## 3. Compatibility Metrics and Budgets

### Why Measure Compatibility
- Determine what **percentage of clients would break** if you deployed a change.
- Maintain a **compatibility budget**:
  - Max **0.1% of clients** broken per release
  - Max **1% total** across all supported versions

### Tools
- **Contract testing** against production traffic
- **Schema linters** to prevent accidental breaking changes:
  - No required fields added
  - No endpoints removed
  - No response types changed

### Real Example: Google Protocol Buffers
- Field removal is an error
- Changing types requires a new field number
- Compiler enforces backward compatibility



## 4. Deprecation Timeline

A safe process for retiring fields:

| Month | Action |
|-|--|
| 0     | Add new field, keep old field |
| 6     | Mark old field deprecated, emit warnings |
| 18    | Remove old field if usage drops below 1% |

**Rule:** Don’t remove a field until old usage is below 1%. If usage remains high, extend the timeline or keep the field indefinitely.



## Key Takeaways

- ✅ **Additive changes are safe:** Optional fields, new endpoints, new enum values.
- ✅ **Deprecation cycle protects clients:** Announce, warn, monitor, remove when usage drops below 1%.
- ✅ **URI versioning is explicit:** Easy routing but splits code paths. Stripe uses dated versions with multi-year support.
- ✅ **Schema linters prevent mistakes:** Stop accidental breaking changes during code review.
- ✅ **Compatibility budgets enforce limits:** Max 0.1% clients broken per release, max 1% across all versions.



## Practical Examples

1. **Shopify GraphQL Field Addition**
   - `product.metafields` added in 2020
   - Old clients ignore it, new clients query it
   - Result: Zero breaking changes, seamless rollout

2. **Stripe Version Migration**
   - Client using version `2022-11-15` continues to work
   - New features only in version `2023-10-16`
   - Clients opt in via version header, can test side by side

3. **Breaking Change Done Wrong**
   - API changes `user.age` from string `"25"` to integer `25`
   - Clients parsing as string crash

---

# Choosing the Right API Style: REST vs gRPC vs GraphQL

Choosing an API style isn’t about personal preference—it’s about matching **technical constraints to architectural goals**. Each approach has strengths and trade-offs depending on your clients, performance needs, and operational complexity.

## 1. REST: The Default for Public APIs

### Why REST Works Well
- Leverages the **HTTP ecosystem**: caching via CDNs and browsers
- Universal client support: curl, Postman, mobile SDKs
- Human-readable JSON makes debugging easy

### When to Choose REST
- Public-facing APIs with diverse clients (web, mobile, scripts)
- CRUD operations dominate
- Stability and compatibility matter more than absolute performance

### Real Example: GitHub
- Serves millions of third-party integrations
- Provides stable URLs, caching via ETags, and simple tooling
- Clients rely on predictable behavior and transparency

## 2. gRPC: High-Performance Internal Microservices

### Why gRPC Excels
- Uses **binary Protobuf**: reduces payload size by ~80%
- HTTP/2 multiplexing avoids per-request connection setup (~50ms saved)
- Supports **bidirectional streaming** for real-time data

### When to Choose gRPC
- Internal services under your control
- Microsecond latency required
- Throughput > 10,000 requests/second per service
- High-performance pipelines or real-time communication

### Trade-Offs
- Requires Layer 7 load balancers or service meshes (e.g., Istio)
- Monitoring and tracing for binary protocols is specialized
- Client libraries must be generated and maintained

### Real Example: Google
- Internal microservices exchange billions of requests daily
- Gains sub-millisecond overhead and smaller payloads across services

## 3. GraphQL: Solving Mobile and Frontend Aggregation

### Why GraphQL Helps
- Lets clients **request exactly what they need**
- Reduces multiple backend calls into **one tailored query**
- Saves bandwidth and improves performance on slow networks

### When to Choose GraphQL
- Multiple client types with varying data requirements
- Mobile bandwidth is limited or expensive
- UI requirements change faster than backend endpoints
- Ability to monitor and control query complexity

### Real Example: Netflix
- Personalized homepages for 230M subscribers across TVs, phones, and browsers
- REST required 20+ backend calls → 8s load time on slow networks
- GraphQL BFF collapsed requests to 1–2 queries → 2s load time, 70% bandwidth saved

## 4. Hybrid Architectures

In practice, many organizations use **all three API styles**:

- **REST** for public-facing APIs: simplicity, caching, compatibility
- **gRPC** for internal microservices: high throughput, low latency
- **GraphQL BFFs** for frontend aggregation: reduce round trips, optimize bandwidth

### Real Example: Amazon
- External partners use REST
- Internal microservices communicate via gRPC
- Mobile apps use GraphQL BFFs that orchestrate dozens of internal calls

## Key Takeaways

- ✅ **REST for public APIs**: stable URLs, universal caching, simple tools
- ✅ **gRPC for internal microservices**: small payloads, sub-millisecond latency, high throughput
- ✅ **GraphQL for client aggregation**: reduce multiple calls into one, save bandwidth
- ✅ **Hybrid architectures** are common: choose the right tool for each layer
- ✅ **Decision drivers are concrete metrics**:
  - Client diversity → REST
  - Latency (<5ms p99) → gRPC
  - Aggregated calls → GraphQL

## Practical Examples

1. **GitHub**
   - Public REST API with 5,000 requests/hour
   - Internal services use gRPC for low-latency communication (e.g., code search ↔ repository storage)

2. **Netflix**
   - External partner API: REST
   - Device-specific homepages: GraphQL BFF aggregates 50+ gRPC calls per device type

3. **Uber**
   - Rider app: GraphQL query `{ user location, nearby drivers, pricing, payment methods }` in 150ms
   - Driver backend: gRPC at 10,000 requests/sec with 2ms p99 latency

4. **Shopify**
   - Merchants: REST Admin API for bulk operations
   - Storefronts: GraphQL for product pages with variants, inventory, reviews
   - Warehouse: gRPC for real-time inventory updates

---
