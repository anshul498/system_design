# Cache Patterns

## Cache-Aside Pattern (Lazy Loading)

Cache-aside is the **most common caching pattern** you’ll see in real production systems.  
The idea is straightforward:

> **The application decides when to read from cache, when to read from the database, and when to invalidate cached data.**

The cache is helpful, but it is **never the source of truth**.

## 1. Big Picture: Who Is in Control?

In cache-aside:
- The **database** owns correctness
- The **application** manages the cache
- The **cache** is only an accelerator

The cache does *not* automatically stay in sync with the database.  
Instead, the application explicitly controls when data enters or leaves the cache.

This design keeps things predictable and debuggable.

## 2. How Reads Work (Step by Step)

When a request comes in, the application follows this flow:

1. **Look in the cache first**
   - If data is found (cache hit), return it immediately
   - Typical latency: **~1 ms**

2. **If cache is empty (cache miss)**
   - Query the database
   - Typical latency: **5–50 ms**

3. **Store result in cache**
   - Add a TTL (expiration time)
   - Return data to the caller

So reads are:
- Fast most of the time
- Slow only when the cache misses

This is why cache-aside works best for **read-heavy systems**.

## 3. Why TTL Exists (And Why It’s a Trade-Off)

TTL answers the question:

> *How long is it okay to serve slightly old data?*

- Short TTL (e.g., 30 seconds):
  - Fresher data
  - More cache misses
  - Higher database load

- Long TTL (e.g., 1 hour):
  - Fewer database hits
  - More stale reads after updates

Most production systems start around:
- **5 to 15 minutes**, then tune based on usage

### TTL Jitter (Small but Important)
Instead of all keys expiring at the same time:
- Add random variation (±10–20%)
- Prevents many keys expiring together
- Avoids sudden database spikes (“thundering herd”)

## 4. How Writes Work (The Most Important Rule)

When data changes, follow this order **every time**:

1. **Write to the database**
2. **Delete the cache entry**

Do **not** update the cache directly.

Why?
Because deleting forces the **next reader** to fetch fresh data from the database.

## 5. Why You Delete Instead of Updating Cache
Updating cache on write sounds tempting — but it’s dangerous.

### Example Race Condition
- Two requests update the same record
- Request A writes old value
- Request B writes newer value
- Due to timing:
  - B updates cache first
  - A updates cache later with stale data

Now:
- Database is correct
- Cache is wrong
- Cache stays wrong until TTL expires

Deleting avoids this entire class of bugs.

> **Delete-on-write is safer than update-on-write.**

## 6. Why Cache-Aside Scales So Well

Cache-aside allows:
- Independent scaling of cache and database
- Simple failure handling (cache can go down, DB still works)
- Clear ownership of correctness

That’s why companies like **Meta and Netflix** use this pattern at massive scale.

## 7. Real-World Example: Social Media Profiles

Imagine a user profile service:

- Reads: millions per second
- Writes: relatively rare

Flow:
- Profile reads hit cache most of the time
- Profile updates write to DB, then delete cache
- Next read refreshes cache automatically

Users might briefly see old data, but the system:
- Stays fast
- Avoids correctness bugs
- Avoids complex distributed transactions

## 8. When Cache-Aside Is a Great Fit

Cache-aside works best when:
- Reads greatly outnumber writes (10:1 or more)
- Slight staleness is acceptable
- Cache and DB scale independently
- Data can be recomputed or reloaded safely

It’s especially effective when:
- Caching precomputed or denormalized data
- Different entities need different TTLs
- You want simple failure behavior

## 9. Mental Model to Remember

Think of cache-aside like a notebook beside a textbook:

- The **textbook (DB)** is always correct
- The **notebook (cache)** helps you read faster
- If notes are wrong, you throw them away and reread the textbook

You never rewrite the textbook based on the notebook.

## 10. Read & Write Flow Summary

### Read Flow
1. Check cache
2. If miss → read database
3. Store in cache with TTL
4. Return result

### Write Flow
1. Write database
2. Delete cache entry

## Key Takeaways

- Cache-aside puts the application in full control
- Reads are fast on cache hits, slower on misses
- Writes always go to the database first
- Cache entries are deleted, not updated, on writes
- TTL balances freshness vs database load
- Ideal for read-heavy systems with eventual consistency

## One-Line Interview Answer

> **Cache-aside keeps the database as the source of truth, uses cache only to speed up reads, and relies on delete-on-write plus TTLs to manage staleness safely.**

---

## Read-Through Cache — Let the Cache Do the Work

Read-through caching flips one key responsibility:

> **Instead of the application knowing how to fetch data, the cache knows how to fetch data.**

The application talks only to the cache.  
The cache talks to the database when needed.

This makes the cache a **smart middle layer**, not just a key–value store.

## 1. The Core Idea

With read-through caching:
- The app always asks the cache for data
- If the cache already has it → return immediately
- If the cache does *not* have it → the cache itself loads it from the database, stores it, and returns it

From the application’s point of view:
- There is **no “cache miss” logic**
- There is **no database fallback code**

The cache hides all of that complexity.

## 2. Why This Feels Simpler for Application Teams

Think about cache-aside:
- Every service must implement:
  - cache lookup
  - DB fallback
  - error handling
  - TTL logic

If 20 services read the same data:
- You now have 20 versions of the same logic
- Bugs get duplicated
- Fixes must be rolled out everywhere

Read-through changes this:
- Cache layer implements fallback logic **once**
- All services benefit automatically
- New services “just work” without custom code

This is especially helpful when many teams consume the same data.

## 3. A Simple Read Flow

From the application’s perspective:

1. Call `cache.get(key)`
2. Get data back

That’s it.

Internally, the cache does:
- Check its local storage
- If miss → fetch from DB
- Save result with TTL
- Return value

The app doesn’t care how the data arrived.

## 4. The Big Win: Request Coalescing

This is the **killer feature** of read-through caching.

### The Problem
When popular data expires:
- Thousands of requests arrive at once
- All see a miss
- All hit the database

This can crush the database.

### What Read-Through Does Instead
- First request triggers a DB fetch
- Other requests wait for that same fetch
- Result is shared with everyone

So:
- 10,000 requests → **1 database query**
- Not 10,000 queries

This is how systems survive traffic spikes.

## 5. Why This Matters in Real Life

Imagine a homepage banner read by:
- Mobile apps
- Web apps
- Backend services

When cache expires:
- Cache-aside → every service floods DB
- Read-through → cache fetches once, everyone waits briefly

That short wait (50–200 ms) is far cheaper than a database meltdown.

## 6. Keeping Cache Always Warm: Refresh Ahead

Smart read-through caches don’t wait for expiry.

Instead:
- When a key is *close* to expiring
- Cache refreshes it in the background
- Old value continues serving meanwhile

From the user’s perspective:
- Cache never feels empty
- Latency stays flat
- No sudden slowdowns

This is how:
- CDNs stay fast
- Hot keys stay hot forever

## 7. Why CDNs Love Read-Through

CDNs are classic read-through systems:
- Client requests file
- Edge cache checks locally
- If missing → fetches from origin
- Stores result
- Serves future requests instantly

With refresh-ahead:
- Popular content never “misses”
- Even if origin is slow, users don’t feel it

## 8. The Trade-Off: Smarter Cache, Heavier Responsibility

Read-through shifts complexity away from apps — but someone must own it.

The cache now needs to:
- Know how to talk to databases
- Handle authentication
- Understand queries
- Deal with DB failures

This means:
- Cache bugs affect everyone
- Schema changes require coordination
- Cache team must be very careful

You also need:
- Circuit breakers
- Backpressure
- Fallback behavior when DB is slow or down

## 9. When Read-Through Is a Good Fit

Read-through works best when:
- Many services read the same data
- Centralized data platforms exist
- You want uniform caching behavior
- Latency consistency is critical

It’s less common in:
- Highly independent microservices
- Systems where teams want isolation
- Simple applications with few consumers

## 10. Mental Model That Helps

Think of read-through like a **smart receptionist**:

- You always ask the receptionist
- If they know the answer, they reply instantly
- If not, they go find it and remember it for next time
- You never need to know where the answer came from

## Key Takeaways

- Applications only talk to cache, never directly to DB
- Cache handles loading data on misses
- Request coalescing prevents database overload
- Refresh-ahead keeps hot data always available
- Cache becomes more complex and more critical
- Best suited for shared platforms and CDN-style systems

## One-Line Interview Answer

> **Read-through caching moves miss handling into the cache itself, centralizing logic, preventing thundering herds, and keeping latency predictable at scale.**

---
## Write-Back Cache (Write-Behind) — Speed First, Safety Second

Write-back caching is all about **making writes feel instant** by delaying durability.

The key idea is simple:

> **The application writes to the cache and gets an immediate “OK”.  
> The cache writes to the database later, in the background.**

This delivers extremely fast write performance — but it comes with real risk.

## 1. What Changes Compared to Other Patterns

In write-back:
- The cache is the **first stop** for writes
- The database is updated **asynchronously**
- The application does *not* wait for disk, replication, or commits

So from the user’s perspective:
- The write “succeeds” almost instantly
- Actual durability happens a bit later

This is why write-back is also called **write-behind**.

## 2. Why Write-Back Feels So Fast

Let’s compare latencies:

- Writing to a database:
  - Network round trip
  - Disk write
  - Transaction commit
  - Replication
  - **~5–20 ms**

- Writing to a cache:
  - Network round trip
  - Memory update
  - **~1 ms**

Write-back returns after the cache update, cutting perceived write time by **80–95%**.

For user-facing features like counters or live dashboards, this difference is very noticeable.

## 3. Batching: The Hidden Superpower

Write-back doesn’t just reduce latency — it **reduces work**.

### Example: High-Frequency Counter
- 10,000 increments per second
- Direct DB writes → 10,000 DB updates per second

With write-back:
- Cache collects updates for 1 second
- Combines them into one change
- DB sees **1 update instead of 10,000**

This turns write-heavy workloads from “impossible” into “easy”.

## 4. The Big Risk: Data Can Be Lost

Here’s the trade-off you must never forget:

> **If the cache crashes before flushing, those writes are gone.**

No retry.
No recovery.
No magic.

Your data loss window equals:
- The time between cache flushes

Examples:
- Flush every 1 second → lose up to 1 second of data
- Flush every 10 seconds → lose up to 10 seconds of data

This is acceptable for some data — catastrophic for others.

## 5. Ordering Problems (Subtle but Dangerous)

Another danger is **out-of-order updates**.

Example:
- Update A sets value to 5
- Update B sets value to 10
- Due to timing:
  - DB receives 10 first
  - Then receives 5

Now the database is wrong.

To prevent this:
- Updates must carry versions or sequence numbers
- Database must reject older writes
- Or apply changes using merge logic (e.g., increments)

Write-back *forces* you to think about ordering.

## 6. Making Write-Back Safer in Production

Real systems don’t rely on memory alone.

They add safety nets:

### Write-Ahead Logs (WAL)
- Before acknowledging a write:
  - Record it on disk
- On crash:
  - Replay pending writes

### Replicated Buffers
- Writes stored on multiple cache nodes
- Loss requires multiple failures

### Bounded Queues
- Limit how long writes can sit in memory
- Slow or reject writes if queue grows too large

These measures reduce risk — but never remove it entirely.

## 7. Monitoring Is Mandatory

If you use write-back, you must watch:

- How long writes stay in the buffer
- Flush success rate
- Queue depth growth
- Recovery replay time after restarts

If these metrics drift, **data loss is coming**.

## 8. When Write-Back Makes Sense

Write-back works well when:
- Data is append-only or mergeable
- Losing a small amount of data is acceptable
- Write volume is extremely high

Good examples:
- Metrics
- View counts
- Analytics events
- Logs

Bad examples:
- Payments
- Orders
- Inventory
- Account balances

Rule of thumb:
> If a missing write costs money, don’t use write-back.

## 9. Simple Flow to Remember
Application
↓
Cache (ACK immediately)
↓ (async, batched)
Durable buffer / WAL
↓
Database

Risk:
- Cache crash before flush = lost data

## Key Takeaways

- Write-back gives the fastest possible write latency
- Cache acknowledges writes before DB durability
- Batching massively reduces database load
- There is a real risk of data loss on cache failure
- Production systems add WALs, replication, and backpressure
- Suitable only for data that can tolerate loss

## One-Line Interview Answer

> **Write-back caching prioritizes write speed by acknowledging writes in memory and persisting later, making it ideal for high-volume, loss-tolerant data but dangerous for transactional workloads.**

---

## Write-Through: Always Read What You Just Wrote

### What it means

With **write-through**, every write goes to:
1. the **cache**
2. the **database**
before the user gets a success response.

So the cache and database are always in sync for that data.

If you write something and immediately read it back, the cache already has it.

### Why people use it

This pattern guarantees **read-after-write consistency**.

Examples where this matters:
- You post a comment and refresh the page → you *must* see your comment
- Inventory updates → selling an out-of-stock item is unacceptable
- Login/session data → stale reads can log users out or break auth

In these cases, a cache miss right after a write would feel like a bug.

### The cost

Write-through is slower than other write patterns.

Typical numbers:
- Cache write: **1–2 ms**
- Database write: **5–20 ms**
- Total write latency: **6–22 ms**

Even if cache and DB writes are done in parallel, you still wait for the slower one.

So:
- ✅ Very strong consistency
- ❌ Higher write latency

### Real-world example

**User comments (write-through)**  
1. User submits a comment  
2. Server writes to cache and database  
3. User refreshes the page  
4. Comment is served instantly from cache (no miss)

This is why systems like **DynamoDB DAX** use write-through—it guarantees fresh reads via the cache.

## Write-Around: Keep the Cache Clean

### What it means (in simple terms)

With **write-around**, writes:
- go **directly to the database**
- **skip the cache entirely**

The cache only gets populated later, **if and when someone reads the data**.

### Why this is useful

This avoids **cache pollution**.

Cache pollution happens when:
- you write huge amounts of data
- but almost nobody reads it
- and those writes push out valuable, frequently-read entries

### When this shines

Imagine:
- 100,000 log events per second
- Almost nobody reads recent logs
- Meanwhile, user profiles are read thousands of times per second

If you used write-through:
- logs would constantly overwrite cache entries
- hot user profiles would get evicted

With write-around:
- logs go straight to the database
- cache stays focused on hot data

### The trade-off

The **first read after a write will miss the cache**.

That means:
- database fetch: **5–50 ms**
- cache gets populated only after that read

This is fine when:
- most writes are never read
- or reads happen much later

### Real-world example

**Bulk metadata ingestion (write-around)**  
1. New catalog data is imported in bulk  
2. Writes go straight to the database  
3. Cache keeps serving popular titles  
4. First user request for new content misses cache → DB fetch → cache fill  
5. All future reads are cache hits

Netflix-style metadata pipelines often work like this.

## Mixing Both Patterns (What Real Systems Do)

In production, **you rarely pick just one pattern globally**.

Instead, you decide **per data type**:

- **Hot, user-facing data** → write-through  
- **Cold, write-heavy data** → write-around  

Example:
- Comments → write-through (users read immediately)
- Background counters or batch updates → write-around

A useful signal is **cache write amplification**:
cache writes / cache reads


If you see:
- **10 cache writes for every 1 read**
that’s a strong sign write-through is wasting cache space and should switch to write-around.

## Visual Summary

### Write-Through
App
→ Cache
→ Database
→ ACK

- Slower writes
- Always fresh reads

### Write-Around
App
→ Database
→ ACK

(first read later → cache miss → DB → cache)

- Faster writes
- First read is slower

---

## Key Takeaways

- **Write-through**  
  - Cache and DB updated together  
  - Guarantees “read your own write”  
  - Higher write latency  
  - Best for user-facing, consistency-critical data  

- **Write-around**  
  - Writes bypass cache  
  - Prevents cache pollution  
  - First read after write is slower  
  - Best for high-volume, rarely-read data  

- **Real systems mix both**, based on access patterns  
- Watch **cache write amplification** to detect wasteful caching

---

# Caching Patterns — Side-by-Side Comparison 

## 1. High-Level Comparison Table

| Pattern | Read Path | Write Path | Who Manages Cache? | Data Loss Risk | Typical Use |
|------|--------|---------|-----------------|---------------|------------|
| **Cache-Aside** | App → Cache → DB | App → DB → Cache | Application | Low | Most APIs |
| **Read-Through** | App → Cache → DB | App → Cache | Cache | Low | Platform teams |
| **Write-Through** | App → Cache | App → Cache → DB | Cache | Very Low | Strong correctness |
| **Write-Back** | App → Cache | App → Cache (async DB) | Cache | High | Metrics, analytics |

## 2. Cache-Aside (Lazy Loading)

### How It Works
The application is fully in control.

#### Read Flow
App → Cache
→ (miss) DB
→ Cache
→ App


#### Write Flow
App → DB
App → Cache (update or invalidate)

### Example: User Profile API
- User requests profile
- Cache miss → DB hit → cache result
- Later updates invalidate cache

### Strengths
- Simple
- Very flexible
- Easy to debug
- No hidden behavior

### Weaknesses
- Cache miss storms
- App must handle invalidation correctly
- More code in application layer

### Failure Scenarios
| Failure | Result |
|------|-------|
| Cache down | App reads DB directly |
| DB down | Reads fail |
| App bug | Stale cache |

### When Interviewers Expect This
> “Most common pattern in production systems.”

Good answer for:
- REST APIs
- Microservices
- User-facing systems

## 3. Read-Through Cache

### How It Works
The cache fetches data automatically on a miss.

#### Read Flow
App → Cache
→ (miss) Cache → DB
→ Cache → App


#### Write Flow
App → Cache (which writes DB)

### Example: Feature Flag Service
- App only talks to cache
- Cache transparently fetches from DB

### Strengths
- Cleaner application code
- Centralized caching logic
- Easier standardization

### Weaknesses
- Harder debugging
- Cache becomes more complex
- Less flexibility

### Failure Scenarios
| Failure | Result |
|------|-------|
| Cache down | Entire system unavailable |
| DB slow | Cache blocks reads |

### Interview Insight
> Use when **platform teams own caching**, not app teams.

## 4. Write-Through Cache

### How It Works
Writes go **through cache to DB synchronously**.

#### Write Flow

### Example: Feature Flag Service
- App only talks to cache
- Cache transparently fetches from DB

### Strengths
- Cleaner application code
- Centralized caching logic
- Easier standardization

### Weaknesses
- Harder debugging
- Cache becomes more complex
- Less flexibility

### Failure Scenarios
| Failure | Result |
|------|-------|
| Cache down | Entire system unavailable |
| DB slow | Cache blocks reads |

### Interview Insight
> Use when **platform teams own caching**, not app teams.

## 4. Write-Through Cache

### How It Works
Writes go **through cache to DB synchronously**.

#### Write Flow
App → Cache → DB

#### Read Flow
App → Cache

### Example: Account Balance Service
- Every write updates DB immediately
- Cache always reflects DB state

### Strengths
- Strong consistency
- No stale cache on writes
- Easy correctness reasoning

### Weaknesses
- Slower writes
- DB is still on critical path
- Cache adds little write benefit

### Failure Scenarios
| Failure | Result |
|------|-------|
| DB down | Writes fail |
| Cache down | Writes fail |

### Interview Tip
> Choose write-through when correctness > performance.

Used for:
- Payments
- Orders
- Inventory

## 5. Write-Back (Write-Behind)

### How It Works
Writes hit cache first, DB later.

#### Write Flow
App → Cache (ACK)
Cache → DB (async)

### Example: Page View Counter
- Thousands of increments/sec
- Cache batches writes
- DB updated once per second

### Strengths
- Extremely fast writes
- Massive DB load reduction
- Perfect for high-volume data

### Weaknesses
- Data loss risk
- Ordering problems
- Complex recovery logic

### Failure Scenarios
| Failure | Result |
|------|-------|
| Cache crash | Data lost |
| Flush lag | Stale DB |
| Reordering | Wrong state |

### Interview Red Flag
> Never use for money-related data.

## 6. Correctness Strategy (Interview Gold)

Interviewers love this question:

> “How do you keep cache and DB consistent?”

| Pattern | Correctness Owner |
|------|----------------|
| Cache-Aside | Application |
| Read-Through | Cache |
| Write-Through | Cache + DB |
| Write-Back | WAL + Monitoring |

## 7. Debugging Stale Reads (Real Production)

### Cache-Aside
- Compare cache vs DB directly
- Check invalidation logic

### Read-Through
- Inspect cache loader
- Look for blocking DB calls

### Write-Through
- Rare staleness
- Usually DB latency

### Write-Back
- Check flush queue
- Check WAL replay
- Check crash timestamps


## 8. One-Line Interview Summary

> **Cache-aside gives control, read-through gives abstraction, write-through gives correctness, and write-back gives performance — but correctness risk increases as performance increases.**

---

# How Companies Safely Mix Caching Patterns (Real-World View)

In real systems, **no serious company uses only one caching pattern everywhere**.

Instead, systems are designed so that:
> **Each type of data uses the caching pattern that matches its risk and usage.**

This avoids both:
- slow systems (overusing safe but slow patterns)
- dangerous systems (overusing fast but risky patterns)

## Core Principle

> **Critical data favors correctness.  
High-volume or low-risk data favors speed.**

This is how companies safely mix cache-aside, read-through, write-through, and write-back.


## Pattern 1: Cache-Aside for Critical Reads

### Where it is used
- User profiles
- Account settings
- Order history
- Product metadata

### Why
- Easy to reason about
- Database is always the source of truth
- Application controls fallback behavior

### Typical Flow
Read request
→ Check cache
→ Cache miss → Read DB → Populate cache


### Why companies like it
- Simple
- Predictable
- Failures are isolated per service

Most business data starts with **cache-aside**.

## Pattern 2: Read-Through for Shared, Read-Heavy Data

### Where it is used
- Feature flags
- Configuration
- Reference data
- CDN content
- Shared lookup tables

### Why
- Many services need the same data
- Centralizing logic avoids duplication
- Prevents thundering herd problems

### Typical Flow
Application → Cache → (Cache fetches DB if needed)


### Safety Benefit
- One implementation of miss logic
- Request coalescing prevents DB overload
- Refresh-ahead keeps hot data warm

Companies use **read-through** when:
> “Many teams depend on the same data and we want consistent behavior.”

## Pattern 3: Write-Through for Business-Critical Writes

### Where it is used
- Orders
- Payments
- Inventory updates
- Account balances

### Why
- No data loss allowed
- Cache and DB stay in sync
- Failures are immediately visible

### Typical Flow
Write → Cache → Database → ACK


### Trade-off
- Slower writes
- Higher latency
- Lower throughput

Companies accept this cost because:
> **Correctness is more important than speed**

## Pattern 4: Write-Back for High-Volume, Low-Risk Writes

### Where it is used
- Metrics
- Counters
- Page views
- Logs
- Event streams

### Why
- Massive performance gain
- Batched database writes
- Users get instant response

### Typical Flow
Write → Cache (ACK)
→ Async batch flush → Database


### Safety Controls
- Write-ahead logs (WAL)
- Replicated buffers
- Short flush intervals
- Backpressure

Companies **never** use write-back for money or inventory.

## Real System: Mixed Patterns Example

### Example: E-Commerce Platform

| Data Type | Pattern Used | Reason |
|---------|-------------|-------|
| Product catalog | Read-through | Shared, read-heavy |
| User profile | Cache-aside | Simple & safe |
| Shopping cart | Cache-aside + TTL | Temporary data |
| Inventory count | Write-through | No overselling |
| Orders | Write-through | Financial correctness |
| Page views | Write-back | High volume, low risk |
| Metrics & logs | Write-back | Loss acceptable |

This mix keeps the system:
- fast
- safe
- scalable

## Why This Mixing Is Safe

### Separation of Concerns
- Critical paths stay conservative
- Fast paths stay optimized

### Failure Isolation
- Cache failures don’t corrupt money
- Metrics loss doesn’t affect users

### Different SLAs
- Payments care about correctness
- Feeds care about latency
- Analytics care about throughput

## Interview-Friendly Rule of Thumb

> **Money, inventory, and identity → strong consistency & durability**  
> **Clicks, views, metrics, and logs → speed & batching**

If a mistake requires refunds or legal action:
→ **Never use write-back**

## Key Takeaways

- No single caching pattern fits all data
- Companies mix patterns per data type
- Critical writes use write-through
- Shared reads use read-through
- Simple reads use cache-aside
- High-volume writes use write-back
- Safety comes from choosing the right pattern per risk level

## One-Line Summary

> **Great systems are fast where they can be, and safe where they must be.**

---

# Cache Failure Modes in Production  
## What Actually Breaks (and How Systems Collapse)

Caches make systems fast — but when they fail, they often fail **loudly and catastrophically**.  
Most major outages caused by caching are **not bugs**, but **predictable failure patterns** that weren’t designed for.

Each caching pattern has its own weak points. Knowing these in advance is what separates “it went slow” from “the site is down”.

## 1. Thundering Herd (Cache Stampede)

### What happens
A **popular key expires**, and suddenly **everyone misses at the same time**.

Imagine:
- One key gets **10,000 requests per second**
- Cache TTL expires at the same moment everywhere
- Every server says: “cache miss → hit the database”

The database, which normally handles maybe **100 QPS** (because cache absorbs the rest), suddenly gets **10,000 concurrent queries**.

Result:
- DB CPU spikes
- Connections exhaust
- Queries timeout
- Failures cascade upward
- Entire service becomes unavailable

This often happens during:
- TTL expiration
- Mass cache invalidation
- Cache restarts or cold starts

### Why it’s dangerous
Caches hide database fragility. When cache disappears suddenly, the database usually **cannot handle full traffic**.

### How production systems prevent it
The goal is to **stop everyone from fetching at once**:

- **Single-flight / lease locks**
  - One request is allowed to fetch
  - Others wait briefly for the result
- **TTL jitter**
  - Expiry time randomized (±10–20%)
  - Prevents synchronized expiration
- **Early refresh**
  - Refresh before TTL ends, in the background
  - Users never see a miss

## 2. Stale Data Race (Slow Reader Overwrites Fresh Data)

### What happens
A slow read can accidentally **put old data back into cache**.

Timeline:
- Thread A starts a slow DB read (takes 100 ms)
- Thread B updates the data and writes fresh value
- Cache now contains **new value**
- Thread A finishes and blindly updates cache
- Cache now contains **old value**

Now users see stale data until TTL expires — possibly minutes or hours.

### Why it’s subtle
No errors.
No crashes.
Just silently wrong data.

### Correct production approach
- **Never update cache directly on writes**
- Use **write DB → delete cache**
- Force the next read to reload fresh data

Extra protection:
- **Versioned values**
  - Each cache entry has a version
  - Cache refuses to accept older versions

If cache has version 7 and someone tries to write version 5 → rejected.

## 3. Write-Back Data Loss (Speed vs Durability)

### What happens
Write-back systems store writes **temporarily in** cache buffers**.

If the cache node crashes **before flushing**, the data is gone.

Example:
- Flush interval = 5 seconds
- Cache node crashes
- You lose **up to 5 seconds of writes**

For counters receiving 1,000 updates/sec:
- That’s **5,000 lost updates**

### Why this is expected (not a bug)
Write-back explicitly trades **durability for speed**.

### How systems reduce the blast radius
- **Write-Ahead Logs (WAL)** stored on disk
- **Replicated write buffers**
- **Idempotent writes** so replay is safe

Even with all protections:
> Write-back should **never** be used for money, orders, or inventory.

## 4. Cold Cache Cascade (After Restart or Deploy)

### What happens
Cache is empty.
Every request misses.
Database gets full traffic instantly.

If the DB was sized assuming cache absorbs 90% of reads:
- It collapses
- Requests timeout
- Cache never refills because DB is overloaded
- System enters a **death spiral**

This commonly occurs after:
- Deployments
- Cache node restarts
- Region failures

### How teams prevent this
- **Cache warming**
  - Preload critical keys before serving traffic
- **Gradual traffic ramp-up**
  - Slowly increase load over 5–10 minutes
- **Request shedding**
  - Drop low-priority traffic first
  - Protect core user flows

## 5. Invalidation Loss (Silent Staleness)

### What happens
Cache invalidation message fails due to:
- Network issue
- Timeout
- Partial outage

Cache keeps serving old data **until TTL expires**.

### Why it’s dangerous
You don’t see errors — only incorrect behavior.

### Mitigations
- Short maximum TTL caps
- At-least-once invalidation delivery
- Periodic reconciliation with source of truth

## Visual Failure Scenarios

### Thundering Herd
10,000 clients
→ cache TTL expires
→ 10,000 DB queries at once


**Fix:** single-flight / lease → only one DB fetch

### Stale Write Race
t0: Slow read starts (v1)
t1: Write updates DB + cache (v2)
t2: Slow read finishes → overwrites cache with v1


**Fix:** delete-on-write + version checks

## Key Takeaways

- **Thundering herd**: synchronized cache misses overload DB  
  → fix with leases, jitter, early refresh
- **Stale write races** silently corrupt cache  
  → fix with delete-on-write and versioning
- **Write-back loses data by design**  
  → bound loss with WALs and replication
- **Cold cache can crash healthy systems**  
  → warm caches and ramp traffic gradually
- **Invalidation is unreliable**  
  → TTLs and reconciliation are mandatory
- **No single defense is enough**  
  → production systems layer protections

## Real-World Examples

### 1. Meta (Facebook)
- Uses per-key lease tokens
- Only one server loads hot key from DB
- Others wait briefly and retry cache

### 2. Versioned Cache Writes
- Cache entries carry versions
- Late writers with older versions are rejected
- Prevents stale overwrites entirely

### 3. Write-Back Crash Recovery
- WAL replay on restart
- Idempotency table prevents double-apply
- Order preserved, duplicates ignored

**Bottom line:**  
Caching failures are predictable.  
Outages happen when teams assume caches “just work” instead of designing for how they fail.

---
# Production Caching in the Real World  
## Multiple Layers, Mixed Patterns, and Operational Reality

In real production systems, caching is **never just one cache with one pattern**.  
Large-scale systems combine **multiple cache layers** and **different caching strategies**, depending on how the data is used.

Understanding how these pieces fit together is critical—not just for interviews, but for running systems without outages.

## The Usual Multi-Tier Cache Setup

Most production systems use **three layers** of data access, each trading speed for scope and durability.

### L1: In-Process Cache (Fastest, Smallest)
- Lives inside the application process
- Examples: Caffeine, Guava
- Access time: **tens of microseconds**
- Pros:
  - Extremely fast
  - No network call
- Cons:
  - Only visible to one server
  - Lost on restart
  - Limited memory

### L2: Distributed Cache (Shared, Still Fast)
- Shared across all servers
- Examples: Redis, Memcached
- Access time: **0.5–2 ms**
- Pros:
  - Shared state
  - Survives app restarts
- Cons:
  - Network hop
  - Still memory-bound

### L3: Database (Slowest, Source of Truth)
- Examples: MySQL, Postgres, DynamoDB
- Access time: **5–50 ms**
- Pros:
  - Durable
  - Correct
- Cons:
  - Slow
  - Expensive under load

## How a Read Actually Flows

Every request walks down the stack:
L1 cache → L2 cache → Database


Possible outcomes:
- **L1 hit** → ~50 microseconds
- **L1 miss, L2 hit** → ~2 milliseconds
- **Miss both, hit DB** → ~30 milliseconds + cache fill

Even modest hit rates make a huge difference:
- L1 hit rate: **30–50%**
- L2 hit rate: **80–90%**

That means only **5–15% of requests hit the database**.

For a service doing 100,000 requests/sec:
- Without cache → 100,000 DB queries/sec
- With caching → **5,000–15,000 DB queries/sec**

That’s the difference between stability and meltdown.

## Netflix EVCache: A Real Production Example

Netflix uses **EVCache**, a Memcached-based system, to handle millions of requests per second.

Key design choices:
- **Client-side sharding** using consistent hashing  
  → evenly spreads keys across cache nodes
- **Cross–Availability Zone replication (2–3 copies)**  
  → if one AZ goes down, cache traffic doesn’t overload the database
- **Automatic failover**  
  → unhealthy nodes are removed without manual intervention

Latency profile:
- Same AZ cache hit: **sub-millisecond**
- Cross-AZ replication: **+1–2 ms**, but much higher resilience

TTL strategy:
- Frequently changing data (recommendations): **seconds to minutes**
- Mostly static data (movie details): **hours to days**

Instead of deleting millions of keys on schema change, Netflix uses **key versioning**:
movie:123:v6 → old
movie:123:v7 → new

Old keys naturally expire without mass invalidation storms.

## Different Data → Different Cache Patterns

Production systems **do not use one cache pattern everywhere**.

They choose based on how data behaves.

### Common combinations

- **User-facing, hot data**
  - Examples: profiles, settings, sessions
  - Pattern: **cache-aside + write-through**
  - Reason: users expect to read what they just wrote

- **High-volume background data**
  - Examples: logs, analytics events
  - Pattern: **write-around**
  - Reason: avoids polluting cache with rarely-read data

- **Counters and aggregates**
  - Examples: views, likes
  - Pattern: **write-back**
  - Reason: batching reduces load; small inconsistency is acceptable

The key questions to ask **per data type**:
- How often is it written?
- How soon is it read after writing?
- Is stale data acceptable?
- Is data loss acceptable?

Your answers point directly to the right pattern.

## Observability: You Can’t Run Blind

Caching at scale **requires constant monitoring**.

### Core metrics to track

- **Hit ratio**
  - Overall and per keyspace
  - Read-heavy workloads usually expect **80–95%**
- **Latency percentiles**
  - p50, p95, p99 for cache hits
  - Spikes often indicate hot keys or node trouble
- **Miss penalty**
  - Time to fetch from DB
  - Shows how much the cache is saving you
- **Eviction rate**
  - High eviction = cache too small or TTL too aggressive

### Write-specific metrics

- Write-back queue lag
- Cache invalidation success rate
- Cache population time after misses

Capacity planning rules of thumb:
- Size cache for target hit ratio
- Keep **20–30% memory headroom**
- Avoid eviction cascades during traffic spikes

## Consistency Expectations Must Be Explicit

Each keyspace should have documented guarantees, such as:
- Read-after-write delay (e.g., <200 ms in-region)
- Maximum staleness (e.g., 30–60 seconds)
- Durability window for write-back (e.g., up to 5 seconds of loss)

If these aren’t written down, incidents turn into arguments.

## Key Takeaways

- Production caching uses **multiple layers**:
  - L1 (in-process, microseconds)
  - L2 (distributed, milliseconds)
  - L3 (database, tens of milliseconds)
- Combining modest L1 and L2 hit rates reduces DB load by **10–20×**
- Large systems (like Netflix) replicate cache across zones to survive failures
- **Different data needs different cache patterns**
- TTLs vary widely by data type; jitter avoids stampedes
- You must monitor hit ratio, latency, evictions, and miss penalties continuously

## Practical Examples

### 1. Multi-level read
- L1 hit → 100 µs
- L2 hit → 1 ms
- DB miss → 10–30 ms
- Multiget batches reduce network overhead

### 2. Hit ratio alert
- Target: 90%
- Alert if 5-minute average drops below 85%
- Investigate: evictions, TTL changes, traffic spikes, deployments

### 3. Mixed write behavior
- User profiles → write-through
- Analytics events → write-around
- Validate decisions using **write amplification** metrics

---

# Cache Eviction in Practice: Why LRU and LFU Alone Don’t Work

## What Is a Cache Eviction Policy?
A cache has limited space. When it fills up, the system must decide **which existing data to remove** to make room for new data.  
This decision is made by the **eviction policy**, and it directly affects:
- Cache hit rate
- Backend load
- Overall latency

The main goal is to keep the **most valuable data** in memory.

## What Makes Data “Valuable”?
In real systems, value is not based on just one thing. A good eviction decision considers **multiple factors**:

1. **Recency**  
   How recently was the item accessed?  
   (Based on the idea that recently used items may be used again soon.)

2. **Frequency**  
   How often is the item accessed over time?  
   (Some data is consistently popular.)

3. **Object Size**  
   How much memory does this item consume?  
   (Evicting a huge object may free more space than many small ones.)

4. **Miss Penalty**  
   How expensive is it to fetch this item again if it’s missing?  
   (Database calls, network latency, CPU cost, etc.)

Focusing on only one of these leads to poor results in production.

## Why Pure LRU and Pure LFU Fail in Practice

### Problems with Pure LRU (Least Recently Used)
- Adapts quickly when traffic changes
- **Fails badly during sequential scans**
  - Example: reading a large table once
  - Each new key pushes out useful cached data
- Result: hit rate can drop close to zero

### Problems with Pure LFU (Least Frequently Used)
- Keeps long-term popular items
- **Adapts very slowly**
  - Old items that were once popular may stay forever
- Without decay, stale data blocks new hot items

👉 Real workloads mix bursts, scans, and long-term popularity. Simple policies can’t handle all of them.

## How Production Caches Actually Work (Layered Design)

Modern caching systems combine **three separate mechanisms**:

### 1. Admission Policy — *Should we cache this at all?*
- Prevents “one-hit wonders” from entering the cache
- Example: TinyLFU filters out scan traffic

### 2. Eviction Policy — *What should we remove when space is needed?*
- Often LRU-like but segmented or hybrid
- Balances fast adaptation with protection from cache pollution

### 3. Expiration / TTL — *When does data become invalid?*
- Ensures correctness, independent of memory pressure
- Removes stale data even if the cache isn’t full

This layered approach makes caches resilient to many workload patterns.

## Real-World Constraints That Shape Design

### Performance Constraints
- Eviction decisions must be **O(1)** or amortized O(1)
- At millions of requests per second, anything slower causes latency spikes

### Memory Constraints
- Metadata matters
- Example:
  - 10 million entries × 50 bytes metadata
  - = **500 MB used just for bookkeeping**

### Concurrency Constraints
- Lock contention must be minimized
- Techniques used:
  - Sharding by key hash
  - Lock-free or low-lock data structures

### Workload Reality
Caches must handle:
- Bursty traffic
- Power-law (Zipfian) access patterns
- Large sequential scans

This is why **approximate and hybrid algorithms** dominate in production.

## Key Takeaways

- A good eviction policy balances:
  - Recency
  - Frequency
  - Object size
  - Miss penalty
- Production caches use **admission + eviction + TTL**, not a single policy
- Pure LRU breaks under scans
- Pure LFU adapts too slowly without decay
- O(1) operations and low metadata overhead are mandatory at scale
- Even small hit-rate improvements save massive backend resources

## Why Small Improvements Matter (Concrete Impact)

Example:
- Traffic: 100,000 QPS
- Miss penalty: 10 ms
- Miss rate reduced from 20% → 16%

Result:
- 4,000 fewer backend calls per second
- ~40 seconds of backend CPU saved **per second** across the fleet

At scale, tiny percentages matter a lot.

## Real-World Examples

### Amazon DynamoDB Accelerator (DAX)
- Uses **TTL + LRU eviction**
- TTL ensures data correctness
- LRU handles memory pressure
- Microsecond reads at millions of requests per second
- Small hit-rate gains eliminate tens of thousands of DB calls per second

### Meta (Facebook) Memcache
- Serves **billions of requests per day**
- Tens of millions of operations per second
- Uses:
  - LRU-like eviction per slab (fixed-size buckets)
  - LRU crawler to remove expired data
  - Slab rebalancing to avoid memory fragmentation

This design keeps latency low while operating at extreme scale.

## Bottom Line
Cache eviction is not about choosing LRU *or* LFU.  
It’s about combining smart admission, efficient eviction, and correctness guarantees to survive real-world traffic without collapsing performance.

---
# Recency vs Frequency in Cache Eviction: LRU, LFU, and Segmented Approaches

When a cache becomes full, it must decide **which item to remove**. Most eviction strategies are based on one key question:

> *Which data is most likely to be used again in the future?*

There are two classic ways to answer this:
- **Recency**: “What was used most recently?”
- **Frequency**: “What has been used the most over time?”

Modern cache designs usually combine both.

## Recency-Based Eviction: Least Recently Used (LRU)

### How LRU Works
LRU removes the item that has **not been accessed for the longest time**.  
The assumption is simple: if something was used recently, it’s likely to be used again soon.

### Strengths
- Reacts **very quickly** to changing access patterns
- A few recent accesses immediately protect an item
- Works well when the “hot data” changes often

### Weakness: Scan Pollution
LRU performs poorly during **sequential scans**.

Example:
- A service scans a large table once
- Each new key pushes out older cached data
- The real working set gets completely evicted

Result: cache hit rate can drop to almost zero.

### Cost of Exact LRU
- Requires a hashmap + doubly linked list
- Metadata overhead: **~24–48 bytes per entry** on 64-bit systems
- Can be expensive at millions of cache entries

## Frequency-Based Eviction: Least Frequently Used (LFU)

### How LFU Works
LFU tracks **how often** each item is accessed and evicts the item with the lowest count.  
The assumption: long-term popularity predicts future use.

### Strengths
- Excellent for **stable workloads**
- Popular items stay cached even if there are short pauses
- Resistant to one-time scans

### Weakness: Slow Adaptation
Without special handling:
- Items that were popular long ago may stay forever
- The cache adapts very slowly to new trends

### Fix: Counter Decay
To avoid stale data:
- Access counters are periodically reduced (for example, halved)
- Keeps history bounded
- Prevents counter overflow in small (e.g., 8-bit) counters

### Implementation Cost
- Counters (often ~1 byte per entry)
- Frequency buckets to group items by count
- Slightly more complex than LRU

## Combining Both: Segmented Designs (SLRU / 2Q)

Pure LRU and pure LFU both fail in mixed workloads.  
**Segmented designs** combine recency and frequency to get the best of both worlds.

## Segmented LRU (SLRU / 2Q)

### Core Idea
Use **two LRU queues** instead of one:

#### 1. Probation Segment
- New items start here
- Evictions happen here first
- Filters out one-hit wonders and scans

#### 2. Protected Segment
- Items that were accessed at least twice
- Holds the real working set
- Shielded from scans

### Typical Size Split
- Probation: ~20% of cache
- Protected: ~80% of cache

### How Items Move
- Cache miss → insert into probation
- Hit in probation → promote to protected
- Hit in protected → move to front
- Eviction → remove from probation first

### Why This Works
Sequential scans pass through probation and get evicted quickly,  
while frequently used data stays safe in the protected segment.

## CLOCK: A Lightweight LRU Approximation

CLOCK mimics LRU behavior with **lower overhead**.

### How It Works
- Uses a circular buffer
- Each entry has a reference bit
- A “clock hand” sweeps and evicts entries with cleared bits

### Benefits
- Less metadata than exact LRU
- Better concurrency
- O(1) operations

### Tradeoff
- Sweep rate must be tuned carefully
- Too slow → behaves like FIFO
- Too fast → wastes CPU

## Modern Hybrid: W-TinyLFU

Used in production systems like **Caffeine**, W-TinyLFU combines:
- A tiny **window LRU** (1–2%) for sudden bursts
- Segmented LRU (probation + protected) for steady data
- **TinyLFU admission filtering** to block low-value entries

Result:
- **10–30% higher hit rates** than plain LRU
- Same memory budget
- Excellent performance under skewed workloads

## Key Takeaways

- **LRU**
  - Fast adaptation
  - Vulnerable to scans
  - High metadata cost

- **LFU**
  - Protects long-term popular data
  - Needs counter decay to avoid staleness
  - More complex to implement

- **Segmented LRU (SLRU / 2Q)**
  - Combines recency and frequency
  - Protects working set from scans
  - Simple and very effective

- **CLOCK**
  - Approximate LRU with lower overhead
  - Requires careful tuning

- **W-TinyLFU**
  - Best of all worlds
  - Strong default for production caches

## Choosing the Right Policy

- **High churn, fast-changing traffic** → LRU or SLRU
- **Stable hot sets** → LFU with decay
- **Scan-heavy or mixed workloads** → Segmented designs + admission control
- **High concurrency, low overhead needs** → CLOCK or approximate policies

There is no single “best” eviction policy—only the one that best matches your workload.

---

# Admission Policies and W-TinyLFU: Keeping the Cache Clean

Caches fail not because they are small, but because they store the **wrong data**.  
Admission policies solve this by acting as a **gatekeeper**—they decide whether a new item should be cached at all.

## Why Admission Policies Matter

Without admission control, every cache miss is treated the same:
- A new item is inserted
- An existing item is evicted

This causes **cache pollution**:
- **One-hit wonders** (accessed once, never again)
- **Sequential scans** (large key ranges read once)

These items push out valuable data that would have been reused.

### The Core Idea
Before inserting a new item, ask:
> *Is this item more valuable than what I would evict?*

If the answer is **no**, the cache stays unchanged.

## How Admission Policies Decide “Value”

Good admission policies estimate **how hot an item is**, meaning:
- How often it has been accessed recently

Because tracking exact counts for millions of keys is expensive, systems use **approximate frequency tracking** over a sliding time window.

Only items that appear hotter than the eviction candidate are allowed into the cache.

## W-TinyLFU: A Practical Admission + Eviction Design

W-TinyLFU (Window Tiny Least Frequently Used) is a widely used design that combines:
- Approximate frequency tracking
- Short-term burst handling
- Scan-resistant eviction

It is used in production systems because it delivers high hit rates with low overhead.

## Component 1: Count-Min Sketch (CMS)

Count-Min Sketch (CMS) is a **probabilistic data structure** designed to answer one question efficiently:

> *How frequently has this key been accessed recently?*

It does **not** try to be perfectly accurate. Instead, it trades a small, controlled amount of error for **huge gains in memory efficiency, speed, and scalability**—which is exactly what cache admission policies need.


### What CMS Does
A Count-Min Sketch tracks **approximate access frequencies** for all recently seen keys using a small, fixed amount of memory.


### What Problem CMS Solves

In a real system:
- You may see **millions or tens of millions of distinct keys**
- Tracking an exact counter per key would require:
  - A hashmap
  - Memory per key
  - Locks or synchronization
- This quickly becomes too slow and too large

CMS avoids storing per-key state entirely.

### How CMS Is Structured

A CMS is a **2D array of counters**:

- **Depth (d)** = number of hash functions
- **Width (w)** = number of counters per hash function

Visually:
Hash 1 → [ c0 c1 c2 c3 ... c9999 ]
Hash 2 → [ c0 c1 c2 c3 ... c9999 ]
Hash 3 → [ c0 c1 c2 c3 ... c9999 ]
Hash 4 → [ c0 c1 c2 c3 ... c9999 ]

Each row uses a **different hash function**.


### How Updates Work (On Every Access)

When key `K` is accessed:

1. Hash `K` with each of the `d` hash functions
2. Each hash maps `K` to one counter in its row
3. Increment all `d` counters

So one access updates **4 counters**, not a per-key record.

### How Frequency Is Estimated

To estimate the frequency of key `K`:

1. Hash `K` using the same `d` hash functions
2. Read the corresponding `d` counters
3. Take the **minimum** of those values

freq(K) = min(c1, c2, c3, c4)

#### Why Take the Minimum?
- Hash collisions can only **increase** counts
- They never decrease counts
- Taking the minimum minimizes overestimation

This guarantees:
> **CMS never underestimates frequency**  
> It may slightly overestimate—but that’s safe for admission decisions.

### Why CMS Is Space Efficient

#### Example Configuration
- Width = 10,000
- Depth = 4
- Counter size = 1 byte

Memory usage:
10,000 × 4 × 1 byte = 40,000 bytes ≈ 40 KB
That’s it.

#### Why This Is Powerful
- 40 KB can represent **millions of keys**
- No per-key objects
- No pointers
- No hash tables

Compare that to exact counting:
- 10 million keys
- Even 8 bytes per counter = 80 MB minimum
- Plus hashmap overhead

CMS is orders of magnitude smaller.

### Why CMS Is Fast

#### Update Cost
- `O(d)` = constant time (e.g., 4 increments)
- No memory allocation
- No locks per key

#### Lookup Cost
- `O(d)` reads
- Simple integer comparisons

This makes CMS fast enough to run on **every cache access**, even at millions of QPS.

### Why CMS Scales to Millions of Keys

CMS does **not grow with the number of keys**.

- Memory is fixed at creation time
- Whether you see:
  - 10,000 keys
  - 1 million keys
  - 100 million keys  
  → memory usage stays the same

This property is critical for:
- Long-running services
- Unbounded key spaces
- High-cardinality workloads

### Understanding the Error Rate (1–2%)

#### Where Error Comes From
- Different keys may hash to the same counter
- Their counts get merged
- This causes **overestimation**

#### Why Error Is Small
- Multiple hash functions reduce collision probability
- Taking the minimum filters most noise
- With width = 10,000 and depth = 4:
  - Relative error is usually under 1–2%

#### Why Overestimation Is Acceptable
In cache admission, we compare:
freq(candidate) vs freq(victim)

If CMS slightly overestimates:
- A cold key might occasionally look warmer
- But truly cold items almost always lose
- Truly hot items almost always win

The decision remains correct **most of the time**, which is enough to dramatically improve hit rate.


### Keeping It Fresh
To avoid old access history dominating decisions:
- Counters are periodically aged
- Example: halve all counts every N accesses

This ensures the sketch reflects **recent behavior**, not ancient popularity.

## Component 2: Window Segment (Burst Absorber)

Some items are accessed in short bursts but haven’t built up frequency yet.

To handle this:
- 1–2% of the cache is reserved as a **window**
- Uses simple LRU
- Absorbs sudden spikes without needing frequency history

## Component 3: Segmented Main Cache

The rest of the cache is split into two LRU-managed regions:

### Probation Segment (~20%)
- Newly admitted items go here
- Evicted first
- Acts as a trial area

### Protected Segment (~80%)
- Items that prove their value with repeated hits
- Holds the true working set
- Resistant to scans

## How W-TinyLFU Makes an Admission Decision

When a cache miss occurs:

1. The requested key becomes a **candidate**
2. CMS estimates the candidate’s frequency
3. The eviction victim’s frequency is also checked
4. Frequencies are compared

### Decision Rule
- If `freq(candidate) > freq(victim)` → **Admit candidate**
- Otherwise → **Reject candidate**

If rejected:
- No eviction happens
- Cache remains unchanged

### Why This Filters Pollution
- Scan items have very low frequency
- One-hit wonders lose the comparison
- Valuable data stays protected

## Example Admission Flow

- Cache miss for key `K`
- CMS reports:
  - `freq(K) = 8`
  - `victim freq = 3`

Result:
- `8 > 3` → Admit `K`, evict victim

If instead:
- `freq(K) = 2`
- `2 ≤ 3` → Reject `K`, keep victim

## Benefits of W-TinyLFU

- Dramatically reduces cache churn
- Protects the working set from scans
- Adapts to workload changes
- Requires minimal extra memory

### Performance Impact
- 10%–30% higher hit rates than plain LRU
- Same cache size
- Massive backend savings at scale

Example:
- 100,000 QPS
- 10 ms backend latency
- Improving hit rate by 10% saves **10,000 backend calls per second**

## Memory Overhead

- CMS: a few MB even for tens of millions of keys
- Per-entry metadata: similar to segmented LRU (24–48 bytes)
- Total memory increase: typically **under 1%** of cache size

## Key Takeaways

- Admission policies prevent low-value data from entering the cache
- Count-Min Sketch enables fast, space-efficient frequency estimation
- W-TinyLFU combines:
  - Burst handling (window LRU)
  - Scan resistance (segmented LRU)
  - Smart filtering (TinyLFU admission)
- Small hit-rate gains translate to huge backend savings
- W-TinyLFU is a strong default for production caches

## Real-World Examples

### Caffeine Cache
- High-performance Java caching library
- Used at companies like Google, Netflix, and Amazon services
- Real workload traces show:
  - 10%–30% improvement over LRU
  - 5%–15% improvement over plain segmented LRU

### Production Impact Example
- 100,000 QPS
- 20% miss rate → 20,000 backend calls/sec
- After W-TinyLFU:
  - Miss rate drops to 15%
  - Backend calls drop to 15,000/sec
  - Saves 5,000 requests/sec and 50 seconds of backend latency per second

## Bottom Line
Eviction decides **what to remove**.  
Admission decides **what deserves to be cached**.

W-TinyLFU succeeds because it answers both questions intelligently.

---

# Size- and Cost-Aware Cache Eviction: Making Better Use of Memory

Not all cached data is equal.

Some items are **large**, some are **tiny**.  
Some are **cheap to fetch**, others are **very expensive**.

Traditional eviction policies ignore this and treat every entry the same.  
Size- and cost-aware eviction fixes that mistake.

## Why Request Hit Ratio Is Not Always the Right Goal

Most caches optimize for **request hit ratio**:
> *What percentage of requests are served from cache?*

This works only when:
- All objects are similar in size
- All cache misses cost roughly the same

In real systems, this is rarely true.

## When Hit Ratio Becomes Misleading

### Example 1: Byte Efficiency
- Cache keeps **one 10 MB object**
- Evicts **100 objects of 10 KB each**

Result:
- Request hit ratio looks bad
- **Byte hit ratio is excellent**
- Backend bandwidth is greatly reduced

### Example 2: Backend Cost
- Cache keeps many small, cheap objects
- Evicts a few large, expensive-to-fetch ones

Result:
- High request hit ratio
- Higher backend latency and cost
- Worse overall system performance

👉 The cache is “winning” on paper but losing in reality.

## What Size- and Cost-Aware Policies Optimize

Instead of counting requests, these policies optimize for:
- **Bytes served from cache**
- **Backend cost saved**
- **Latency avoided**

The key question becomes:
> *How much value does this item provide per byte of cache space?*

## GreedyDual Size Frequency (GDSF)

GDSF is a well-known size- and cost-aware eviction policy used in:
- CDNs
- Media caches
- ML feature stores

It explicitly balances:
- How often an item is used
- How expensive it is to fetch
- How much space it consumes

## How GDSF Calculates Priority

Each cached item gets a **priority score**:
(priority from recency or frequency + fetch cost) / object size


Interpretation:
- **Numerator** → value provided by keeping the item
- **Denominator** → memory consumed by the item

The cache evicts the item with the **lowest score**.

This maximizes:
> **Value per byte of cache memory**

## Concrete Example

### Object A
- Size: 1 MB
- Accesses: 10
- Fetch cost: 100 ms

### Object B
- Size: 10 KB
- Accesses: 100
- Fetch cost: 10 ms

Even though Object B is accessed more often:
- Object A is larger
- Object A is much more expensive to fetch

GDSF weighs these trade-offs directly instead of blindly counting hits.

## Estimating Fetch Cost

Fetch cost doesn’t need to be perfect—just reasonable.

Common signals include:
- Backend latency (p50, p95, p99)
- Database query cost
- Remote call duration
- Explicit cost annotations

Even approximate cost estimates dramatically improve eviction quality.

## Pitfalls of Naive Size-Aware Eviction

### Starvation of Large Objects
- Very large objects may never be admitted
- They always lose against smaller ones

### Cache Monopolization
- One huge, hot object consumes most of the cache
- Leaves little room for diversity

## Practical Mitigations

Real systems use safeguards such as:

- **Size class partitions**
  - Separate regions for small and large objects
- **Cost normalization**
  - Cap cost-to-size ratios
- **Dedicated large-object area**
  - Small portion of cache with its own policy
- **Dual metrics**
  - Track both request hit ratio and byte hit ratio
  - Alert when they diverge significantly

These techniques prevent extreme behavior while preserving benefits.

## Accounting for Real Memory Usage

Eviction decisions must consider **true memory footprint**, not just value size.

### Example Breakdown
- 10 million entries
- Average value size: 200 bytes
- Key size: 50 bytes
- Metadata: 32 bytes

Total memory per entry:
200 + 50 + 32 = 282 bytes

Total memory:
10,000,000 × 282 bytes ≈ 2.82 GB

A size-aware cache must evict based on **total bytes**, not entry count.

## Where Size-Aware Eviction Is Essential

Size- and cost-aware policies are critical when object sizes vary widely:

- **CDNs**
  - Images, videos, large media files
- **Object storage caches**
  - Files range from KBs to GBs
- **ML feature stores**
  - Scalars vs embedding vectors
- **Analytics and data platforms**
  - Variable payload sizes

## Real-World Examples

### Varnish Cache
- Popular HTTP cache and CDN component
- Uses size-aware eviction
- Tracks byte hit ratio separately from request hit ratio
- Helps reduce origin bandwidth costs

### ML Feature Serving Cache
- Feature sizes range from 1 KB to 10 MB
- Plain LRU causes large embeddings to evict many small features
- Switching to GDSF:
  - Retains expensive large features
  - Evicts cheap small ones
  - Reduces backend load by ~40%

## Key Takeaways

- Request hit ratio alone can be misleading
- Size- and cost-aware eviction optimizes **real system efficiency**
- GDSF balances popularity, size, and fetch expense
- Safeguards are required to avoid starvation and monopolization
- Byte-aware eviction is mandatory for modern, heterogeneous workloads

## Bottom Line

A cache is not just about *how often* data is used.  
It’s about **how much value each byte of memory delivers**.

Size- and cost-aware eviction ensures your cache spends its memory wisely.

---
# Cache Eviction Failure Modes and Edge Cases

Even the most carefully designed cache eviction policies can fail under certain conditions.  
These failures are often **not bugs**, but predictable reactions to specific traffic patterns or poor configuration choices.

Understanding these edge cases is critical for:
- Reliability
- Capacity planning
- Preventing cascading outages

## Scan Pollution: When One-Time Reads Destroy the Cache

### What Happens
A **sequential scan** (for example, analytics or batch processing) touches a large number of keys only once.

Under **pure LRU**:
- Each scanned key is inserted
- Each insert evicts something useful
- The real working set gets wiped out

### Impact
- Cache hit rate drops from ~80% to almost 0%
- Backend traffic spikes suddenly
- Latency increases and downstream systems suffer

### Why This Is Dangerous
The scan may last minutes or hours, meaning:
- Sustained backend overload
- Timeouts
- Cascading failures

### How to Mitigate Scan Pollution

- **Admission filtering**
  - TinyLFU rejects low-frequency scan keys
- **Segmented recency (SLRU / 2Q)**
  - Scans stay in probation
  - Protected data survives
- **Traffic separation**
  - Route scans to a separate cache
  - Or bypass cache entirely for known scan endpoints

## Thundering Herd on Expiration

### What Happens
When many cached keys share the **same TTL**, they expire at the same moment.

At expiration time:
- All clients see a miss
- All clients hit the backend simultaneously
- The database gets overwhelmed

### Timeline Example

- `t = 0` → 10,000 keys cached with TTL = 300 seconds  
- `t = 300` → All keys expire together  
- Result → 10,000 concurrent backend requests

This creates a sudden traffic spike that most systems cannot handle.

### Mitigations for Expiration Stampedes

- **TTL jitter**
  - Example: `TTL = 300 + random(0, 30)`
  - Spreads expiration across 30 seconds
- **Soft TTLs**
  - Serve slightly stale data
  - Refresh asynchronously in the background
- **Request coalescing**
  - Multiple identical misses trigger only one backend request

## Hot Key Eviction and Request Stampedes

### What Happens
A very popular item is evicted due to memory pressure.

Immediately after:
- Thousands of clients request it
- All miss at once
- Backend gets flooded

### How to Reduce the Blast Radius

- **Probabilistic early refresh**
  - Refresh before eviction
- **Refresh-ahead strategies**
  - Refill hot items proactively
- **Admission + protection**
  - Prevent hot keys from being evicted easily

## Slab Fragmentation in Fixed-Size Allocation Systems

Systems like **Memcache** divide memory into fixed-size slabs.

### Failure Scenario

- 128-byte slab: 95% full, frequent evictions
- 256-byte slab: 30% used, mostly empty

Memory exists—but in the wrong place.

### Consequences
- Elevated eviction rates
- Increased tail latency
- Poor cache utilization

### Mitigations

- **Slab rebalancing daemons**
  - Move memory between slab classes
- **Monitoring**
  - Track per-slab utilization and eviction rates
- **Careful sizing**
  - Avoid too many fine-grained slab classes

## Count-Min Sketch (CMS) Edge Cases in Admission Policies

### Hash Collisions

CMS approximates frequency using hashing.
If the sketch is too small:
- Multiple keys map to the same counters
- Cold keys appear hotter than they really are
- Admission decisions become noisy

### Safe Configuration

- Width ≈ 10,000
- Depth ≈ 4
- Error typically under 1–2%

Undersized sketches degrade rapidly.

### Stale History Without Reset

If CMS counters are never aged:
- Old popular items dominate forever
- Cache stops adapting to new patterns

### Fix
- Periodically reset or decay counters
- Maintain a sliding window of history

## LFU Without Decay: The “Stale Heavy” Problem

### What Happens
- An item is popular once
- Its frequency stays high forever
- It resists eviction even when unused

### Result
- Cache becomes rigid
- New hot items struggle to enter

### Solution
- Periodic counter halving
- Windowed frequency tracking (TinyLFU)

## Multi-Tenant Cache Interference

### The Problem
In shared caches:
- One tenant becomes extremely hot
- Their traffic evicts other tenants’ working sets

### Symptoms
- Uneven hit rates
- Complaints from low-volume tenants
- Hard-to-debug performance issues

### Mitigations

- Per-tenant cache partitions
- Dynamic memory reservations
- Per-tenant admission filters
- Fair-share eviction policies

## Key Takeaways

- Scan pollution can wipe out a cache in minutes under pure LRU
- Synchronized TTLs cause coordinated miss storms
- Fixed-size slabs can strand memory and increase evictions
- CMS must be sized and aged correctly to remain effective
- LFU requires decay to avoid stale dominance
- Multi-tenant caches need fairness controls

## Real-World Incidents

### Batch Analytics vs Production Cache
A Memcache cluster lost 50% hit rate nightly due to analytics scans.
Solution:
- Detect scan traffic
- Route it to a separate cache tier
- Or bypass caching entirely

### E-Commerce TTL Stampede
An online store cached 100,000 product entries with a 1-hour TTL.
Every hour:
- All entries expired
- 100,000 backend queries fired in under a second
- Database timeouts followed

Fix:
- Add `random(0, 300)` seconds of jitter
- Spread expiration over 5 minutes
- Peak load dropped from 100,000 QPS to ~333 QPS

## Bottom Line

Cache eviction failures are predictable, not mysterious.

Most outages happen because:
- Traffic patterns were ignored
- Edge cases were not planned for

Designing for these failure modes upfront is the difference between a fast cache and a fragile one.
---

# Approximate Cache Eviction: Making Caching Work at Massive Scale

When caches grow large and traffic reaches millions of requests per second, **perfect eviction policies stop being practical**.  
This section explains *why exact policies break down*, *how approximate eviction works*, and *why small inaccuracies are usually worth the performance gains*.

## Why Exact LRU and LFU Don’t Scale

### The Core Problem
True **LRU (Least Recently Used)** and **LFU (Least Frequently Used)** need **global data structures** to work correctly:

- LRU → a single ordered list of all keys
- LFU → shared frequency counters or buckets

Every cache read or write must update these structures.

### What Goes Wrong at High Traffic
At high request rates:
- Every access requires locking shared structures
- Threads wait on locks instead of doing useful work
- CPU usage rises sharply
- Tail latency (p95 / p99) explodes

At millions of QPS, **lock contention becomes the main cost**, not the cache lookup itself.

## The Key Idea: Approximate Eviction

Instead of being perfectly accurate, **approximate eviction** aims to be:
- *Fast*
- *Predictable*
- *Good enough*

The idea is simple:
> Accept a tiny loss in hit rate to gain massive improvements in throughput and latency.

## Sampling-Based Eviction (Redis Approach)

### How It Works
Instead of tracking a full global order:
1. When eviction is needed, pick a **small random sample** of keys (usually 5–10)
2. Compare only those keys
3. Evict the “worst” one (least recent or least frequent)

No global list. No reordering on every access.

### Why This Works
Real-world traffic often follows **power-law (Zipfian) patterns**:
- A small number of keys are very hot
- Most keys are cold

Sampling is usually enough to find a bad candidate.

### Results
- Hit rate is usually within **1–3% of true LRU/LFU**
- Eviction cost becomes constant and predictable
- CPU usage drops dramatically

Redis uses this approach for both **LRU and LFU**.

## Sharding: Breaking the Cache into Pieces

### The Problem with a Single Cache Structure
A single global cache still means:
- Shared locks
- Contention under load

### The Solution: Shard by Key Hash
Split the cache into many independent shards:
- 64 or 128 shards are common
- Each shard has:
  - Its own metadata
  - Its own locks
  - Its own eviction policy

Requests to different shards run **in parallel**.

### Choosing the Right Number of Shards

There is a tradeoff:
- Too few shards → lock contention
- Too many shards → metadata and memory overhead

A good rule of thumb:
- Monitor lock wait times
- If p99 lock wait exceeds a few microseconds, increase shard count

## Admission Control with TinyLFU and Count-Min Sketch

### Why Admission Matters
Eviction alone is not enough.
You also want to **block bad entries from entering the cache** in the first place.

### Count-Min Sketch (CMS)
CMS is a probabilistic data structure that:
- Estimates how often keys are accessed
- Uses only a few MB of memory
- Has small, bounded error (typically under 1–2%)

TinyLFU uses CMS to decide:
> “Is this key popular enough to deserve cache space?”

### Avoiding Bottlenecks in CMS
A single global sketch can still become a hot lock.

Solution:
- Use **striped sketches** (one per shard)
- Periodically merge them
- This spreads contention and keeps updates cheap

## Decoupling Eviction from the Request Path

### Meta Memcache Example
Meta’s Memcache does not evict synchronously on requests.

Instead:
- Background crawler threads scan memory
- Old or idle items are expired asynchronously
- Request latency stays stable

This keeps eviction **off the critical path**, which is crucial at scale.

## Why Approximate Eviction Is the Right Tradeoff

### Measuring the Trade
When evaluating approximate policies:
- Replay real production traffic
- Compare hit rate vs exact algorithms
- Measure backend load and CPU savings

In practice:
- A **1% drop in hit rate**
- That **cuts eviction CPU by 50%**
is often a very good deal.

Especially if the backend can handle the small increase in misses.

## What You Should Monitor in Production

To ensure approximation is still working well:
- Eviction CPU time
- Lock wait percentiles
- Cache hit rate over time
- Miss penalty (cost of a miss on backend)

If these drift, approximation error may be becoming significant.

## Key Takeaways

- Exact LRU/LFU require global ordering and do not scale under high concurrency
- Sampling-based eviction avoids global locks and keeps eviction fast
- Redis uses sampling to achieve near-LRU/LFU hit rates at massive throughput
- Sharding the cache reduces lock contention and improves parallelism
- Count-Min Sketch enables frequency-based admission with minimal memory
- Background eviction keeps request latency predictable
- Small accuracy losses are often worth large performance gains

## Real-World Examples

### Redis at Scale
Using a 10-key sample:
- Hit rate within ~2% of exact LRU
- Over 90% reduction in eviction CPU
- Sustains millions of ops/sec with sub-millisecond p99 latency

### Cache Sharding in Production
A service moved from:
- Single global cache lock
to
- 128 hash-based shards

Results:
- p99 lock wait dropped from 50µs to 2µs
- Throughput increased by 10×
- Same hardware, dramatically better performance

## Bottom Line

Perfect eviction looks good on paper, but **approximate eviction wins in the real world**.

At scale, the best cache is not the most accurate one —  
it’s the one that stays fast, predictable, and stable under load.

---

# Cache Invalidation: Keeping Data Fresh Without Losing Speed

## What Is Cache Invalidation?

Caching helps systems respond quickly by storing copies of data closer to users, instead of fetching it from the main database every time.  
However, once data is cached, a new problem appears: **the cached copy can become outdated** when the original data changes.

**Cache invalidation** is the practice of deciding:
- **when** cached data should be considered outdated
- **how** it should be refreshed or removed

The goal is to strike a balance:
- Keep data cached long enough to stay fast ⚡
- Refresh or remove it often enough to stay correct ✅

This balance—**speed vs freshness**—is the core challenge of cache invalidation.

## Why Cache Invalidation Is Hard

If you invalidate too aggressively:
- You lose performance benefits
- Your database gets overloaded

If you invalidate too slowly:
- Users see stale or incorrect data
- You may leak private or sensitive information

Good cache invalidation is about finding the *acceptable level of staleness* for your use case.

## The Three Key Decisions in Cache Invalidation

Every cache invalidation strategy can be understood along **three main dimensions**.

## 1. Timing: When Does Cached Data Expire?

### a) Time-Based Invalidation (TTL)

Each cache entry has a **Time To Live (TTL)**.
- After the TTL expires, the entry is considered invalid
- The next request fetches fresh data and repopulates the cache

**Example**
- Cache a product page for 5 minutes
- After 5 minutes, the cache automatically expires

**Pros**
- Simple
- Predictable
- No extra coordination needed

**Cons**
- Data can be stale until TTL expires

### b) Event-Driven Invalidation

The cache is invalidated **immediately when data changes**.
- Often triggered after a database write completes
- Very common for correctness-critical data

**Example**
- User updates their password
- Cached user profile is deleted right away

**Pros**
- Strong freshness guarantees
- Prevents serving incorrect or private data

**Cons**
- Requires reliable invalidation events
- Can cause high fan-out if many keys are affected

### c) Validate-on-Access

The cache checks with the source of truth **on every read**.
- If data is outdated, it refreshes

**Example**
- Cache entry includes a version number
- Version is compared with the database before serving

**Pros**
- Always correct

**Cons**
- Extra latency
- Often defeats the purpose of caching

## 2. Data Flow: How Does Data Move Between Cache and Database?

### a) Cache-Aside (Lazy Loading)

The application controls the cache.

**Read flow**
1. Check cache
2. If missing or expired → read from database
3. Store result in cache

**Write flow**
- Write to database
- Explicitly invalidate or update cache

**Pros**
- Simple and flexible
- Most commonly used pattern

**Cons**
- Requires careful invalidation logic

### b) Write-Through Cache

Writes go through the cache first.
- Cache updates the database synchronously

**Pros**
- Cache is always up to date
- Reads are always fresh

**Cons**
- Slower writes
- Cache is on the critical path

### c) Write-Behind (Write-Back)

Writes update the cache immediately.
- Database update happens asynchronously later

**Pros**
- Very fast writes
- Good for high-throughput workloads

**Cons**
- Risk of data loss
- More complex failure handling

## 3. Granularity: How Much Do You Invalidate?

### a) Per-Key Invalidation

Invalidate a single cache entry.

**Example**
- Delete `user:123` from cache after profile update

**Pros**
- Precise
- Minimal side effects

**Cons**
- Hard when one change affects many keys

### b) Tag-Based Invalidation

Multiple keys share a tag.
- Invalidate everything with that tag

**Example**
- All cache entries tagged with `product:456`

**Pros**
- Easier bulk invalidation

**Cons**
- More complex cache implementation

### c) Generational / Namespace Invalidation

Use a version number in the cache key.
- Bumping the version invalidates *everything* in that namespace

**Example**
product:v3:456


Change `v3` → `v4` to invalidate all old entries.

**Pros**
- Avoids mass delete storms
- Very efficient

**Cons**
- Old entries linger until eviction

## How Real Systems Do It (Hybrid Approach)

In practice, **no large system uses a single strategy**.

Most production systems combine:
- **Cache-aside reads**
- **TTL as a safety net**
- **Event-driven invalidation for critical updates**
- **Generational namespaces to avoid mass deletes**

This hybrid approach balances performance, correctness, and operational safety.

## Real-World Scale Benchmarks

To understand what “good” looks like at scale:

- **Meta (Facebook)**
  - Handles over **1 billion cache lookups per second**
  - Median latency is **under 1 millisecond** within a region

- **CDN Providers**
  - Fastly: global invalidations in ~**150 ms (median)**
  - Cloudflare: **sub-second global purges**

These numbers show that fast invalidation *is possible*, but requires careful design.

## Examples from Real Systems

### 1. Meta (Facebook)

- Uses cache-aside reads
- Short TTLs for many entities
- Explicit delete-on-write invalidations after database commits
- Accepts small cross-region staleness for massive performance gains

### 2. Pinterest

- Multi-tier caching
- Long TTLs for static assets
- Event-driven invalidation for privacy-sensitive changes
- Targets sub-second to low-second invalidation for correctness

### 3. E-Commerce Product Pages

- 5-minute TTL for browsing traffic
- Immediate invalidation on price or inventory changes
- Combines performance optimization with strict correctness where needed

## What Happens If You Get Cache Invalidation Wrong?

- ❌ Users see outdated or incorrect data
- ❌ Private data may leak
- ❌ Thundering herd problems overload databases
- ❌ Partial cache failures cause inconsistent user experiences

## Key Takeaways

- Cache invalidation manages the **trade-off between freshness and performance**
- Three decisions define your strategy:
  - **Timing** (TTL, events, validation)
  - **Data flow** (cache-aside, write-through, write-behind)
  - **Granularity** (key, tag, generation)
- Real systems use **hybrid approaches**
- At scale, well-designed caches deliver **sub-millisecond reads** and **sub-second invalidations**
- Poor invalidation strategies cause correctness bugs and system instability

---

# Time-Based Cache Invalidation  
## TTL, Stale-While-Revalidate, and Expiry Strategies

Time-based cache invalidation decides **when cached data should expire based on time**, not on whether the original data actually changed. This approach is widely used because it is **simple, predictable, and stable**, even though it may sometimes serve slightly outdated data.

## 1. What Is Time-Based Invalidation?

In time-based invalidation, every cached item has a **clock attached to it**.

- Once time runs out, the cache treats the data as outdated.
- The cache may delete the entry or refresh it with newer data.
- The system does **not track every update** in the database.

This means:
- You **may serve stale data for a short time**
- But you avoid complex coordination across distributed systems

This tradeoff favors **operational simplicity over perfect freshness**.

## 2. Time To Live (TTL)

### What Is TTL?

**Time To Live (TTL)** defines how long a cached item remains valid.

When you store data in cache, you specify:
- **Absolute expiry** → expires at a fixed timestamp  
- **Sliding expiry** → expiry time resets every time the item is accessed

Once the TTL expires:
- The entry is marked stale
- It is either removed or refreshed

### Absolute vs Sliding Expiry

| Type | Behavior | When to Use |
|----|----|----|
| Absolute Expiry | Expires at a fixed time no matter how often it is accessed | Prevents hot keys from living forever |
| Sliding Expiry | Expiry resets on each access | Keeps frequently used data fast |

⚠️ Sliding expiry can accidentally cache rarely updated but popular data **indefinitely**.

## 3. Why TTL Works (and Its Tradeoff)

### Benefits
- Easy to reason about
- Predictable cache behavior
- No need to track every data change
- Scales well in distributed systems

### Limitation
There is always a window where:
- Data has changed
- But cache has not yet expired

This means **some staleness is unavoidable**.

## 4. Stale-While-Revalidate (SWR)

### The Problem With Naive TTL

With normal TTL:
- Cache expires
- User request blocks while fresh data is fetched
- Latency spikes (especially p95 / p99)

### The SWR Solution

**Stale-While-Revalidate** improves this by doing two things:
1. **Serve stale data immediately**
2. **Refresh cache asynchronously in the background**

Users stay fast, while data updates quietly.


### Two Time Windows in SWR

1. **Fresh Period**
   - Serve cached data directly
2. **Stale Grace Period**
   - Serve stale data
   - Trigger background refresh
3. **Fully Expired**
   - Block request and fetch fresh data

#### Example Timeline
0–60s → Serve from cache (fresh)
60–90s → Serve stale + refresh in background

90s → Block and fetch fresh data


**Result:**  
- Stable latency  
- Reasonably fresh data  
- No traffic spikes to origin

### Real-World Usage

Large CDNs like **Cloudflare and Fastly** rely heavily on SWR to:
- Keep p95 / p99 latencies within **200–500 ms**
- Avoid overload during origin refreshes

## 5. Choosing the Right TTL Values

TTL values depend on two things:
- **How often data is read vs written**
- **How much staleness is acceptable**

### Common Guidelines

#### Read-Heavy, Rarely Changing Data
Examples:
- Blog posts
- Product images

Recommended TTL:
- **5 to 60 minutes**

Benefits:
- 95%+ cache hit rates
- Huge reduction in backend load
- Staleness rarely matters

#### Frequently Updated Data
Examples:
- Inventory counts
- Feeds
- Counters

Recommended TTL:
- **1 to 10 seconds**

Notes:
- Accepts small staleness
- Often combined with event-driven invalidation

## 6. Preventing Thundering Herds (TTL Jitter)

### The Problem

If thousands of cache entries:
- Are created at the same time
- Share the same TTL

They may **expire simultaneously**, causing:
- Sudden traffic spikes
- Backend overload

### The Fix: Random Jitter

Add randomness to TTL:
- **5–10% variation**

Example:
- Base TTL = 300 seconds
- Actual TTL = 285–315 seconds

This spreads expiry over time and avoids synchronized refresh storms.

## 7. Failure Mode of TTL-Only Systems

TTL-based caching **cannot guarantee correctness**.

Why?
- Data can change right after caching
- Cache will continue serving old data until TTL expires

Because of this, TTL alone is **not sufficient** for:
- Permissions
- Financial balances
- Inventory availability

Such systems usually require:
- Event-driven invalidation
- Or TTL as a safety fallback

## 8. Key Takeaways

- **TTL** limits staleness by time, not by tracking changes, favoring simplicity and predictable behavior
- **Stale-While-Revalidate** serves expired data instantly while refreshing asynchronously, keeping tail latencies flat
- **TTL selection matters**:
  - 5–60 minutes for static, read-heavy data
  - 1–10 seconds for frequently updated data
- **TTL jitter (5–10%)** prevents thundering herd problems
- **Absolute vs sliding expiry** affect cache lifetime differently
- **TTL-only caching will serve stale data** and should not be used alone for correctness-critical systems

## 9. Practical Examples

### Example 1: CDN Image Caching
- TTL: 1 hour
- Stale grace: 30 minutes

Result:
- Sub-100 ms responses
- Updates visible within 90 minutes worst case

### Example 2: Social Graph Data
Large systems (like Meta’s TAO):
- Use event-driven invalidation
- Add short TTLs (seconds to minutes) as a safety net

Benefit:
- Missed invalidation events self-heal automatically

### Example 3: API Token Caching
- Sliding TTL: 5 minutes
- Jitter: ±15 seconds

Outcome:
- Active tokens stay fast
- Idle tokens expire naturally
- No mass expiry from login bursts

**Bottom line:**  
Time-based invalidation is not perfect—but when combined with smart patterns like stale-while-revalidate and jitter, it becomes one of the most powerful and reliable caching strategies in large-scale systems.

---

# Event-Driven Cache Invalidation  
## Pushing Updates to Caches for Strong Freshness

Event-driven invalidation keeps caches fresh by **actively telling them when data changes**, instead of waiting for a timer to expire. As soon as new data is written to the main database, an invalidation message is sent so caches can immediately remove or refresh outdated entries.

This approach is used when **serving stale data is not acceptable**, such as for security, money, or privacy-related information.

## 1. What Is Event-Driven Invalidation?

Instead of asking *“Has this cache entry expired yet?”*, event-driven invalidation asks:

> “Has the data changed?”

When a write happens in the system:
1. The database update is committed
2. An invalidation event is published to a message bus
3. Cache layers listening to that event remove or update the affected key

This usually happens in **milliseconds to a few seconds**, which is much faster than waiting for TTL expiry.



## 2. Why Event-Driven Invalidation Exists

### The Problem With TTL-Only Caching

With time-based expiration:
- Cached data stays until the timer runs out
- Changes may take minutes or hours to appear
- This is dangerous for correctness-critical data

### The Event-Driven Advantage

Event-driven invalidation:
- Shrinks the staleness window dramatically
- Makes changes visible almost immediately
- Is suitable for security and financial correctness

Real-world systems show this clearly:
- Pinterest propagates privacy changes in **under a second**
- Meta spreads invalidations across regions in **under 2 seconds (p99)**

## 3. High-Level Flow

Here is a typical sequence:

Write commits to database
user.balance = $100 (version 42)

Invalidation event is published
{ user_id: 123, version: 42 }

Cache receives event and invalidates key
DELETE user:123

Latency:

< 1 second within a region

< 2 seconds across regions (p99)

## 4. Key Implementation Requirements

Event-driven invalidation works only if the system is **reliable and carefully designed**.

### 4.1 At-Least-Once Delivery + Idempotency

- Messages may be delivered more than once
- Cache invalidation handlers must be **safe to repeat**
- Each event should include:
  - Entity ID (e.g., user_id)
  - Version or timestamp

If the same event arrives twice, the cache should ignore duplicates.

### 4.2 Preserve Ordering With Partitioning

Events must be processed **in the same order they were created** for a given key.

How this is done:
- Partition the event stream by entity ID
  - user_id
  - product_id
  - post_id

This prevents older updates from arriving after newer ones and corrupting cache state.

### 4.3 Commit Before Invalidate (Very Important)

The correct order is:

1. Commit write to the database
2. Publish invalidation event

If invalidation is sent **before** the commit:
- A read might fetch old data
- Cache it again
- And serve stale results

This mistake causes subtle and dangerous bugs.

### 4.4 Versioning to Handle Late Events

Every event should carry:
- A monotonically increasing version number **or**
- A timestamp

Caches use this to:
- Detect out-of-order events
- Ignore stale updates that arrive late due to retries or network delays

## 5. Why This Works at Massive Scale

Large systems like Meta’s cache infrastructure use:
- Durable database commits
- Replicated logs to publish invalidations
- Streams partitioned by entity ID
- Lease-based reads to avoid traffic spikes during invalidation

This design allows them to handle **over 1 billion cache operations per second** while maintaining consistency.

## 6. Where Event-Driven Invalidation Is Essential

This pattern is ideal when **even brief staleness is unacceptable**.

### Correctness-Critical Use Cases

- **Permissions and access control**
  - Showing private data is a security issue
- **Inventory and pricing**
  - Wrong prices or overselling loses money
- **Financial balances**
  - Must always be accurate
- **Privacy and visibility settings**
  - Delayed updates cause trust and compliance problems

In these cases, the extra complexity is worth it.

## 7. Where It Is Usually Overkill

Event-driven invalidation adds:
- Message brokers
- Delivery monitoring
- Ordering guarantees
- Operational overhead

For content like:
- Blog posts
- Public profiles
- Product images

Simple TTL-based caching is often good enough.

## 8. Failure Modes and Safety Nets

### What Can Go Wrong?

- Invalidation pipeline lags or fails
- Messages are delayed
- Caches continue serving stale data

### Common Mitigations

- Keep a **maximum TTL** as a fallback safety net
- Use **leases or single-flight** techniques to avoid thundering herds
- Monitor event delivery lag closely

If invalidation breaks, TTL ensures the system eventually heals.

## 9. Key Takeaways

- Event-driven invalidation pushes changes to caches instead of waiting for expiry
- Staleness windows shrink to milliseconds or low seconds
- Requires:
  - At-least-once delivery
  - Idempotent handlers
  - Per-key ordering via partitioning
  - Commit-before-invalidate discipline
  - Versioned events
- Best suited for correctness-critical data
- Adds operational complexity and must be carefully monitored
- Often combined with TTL as a safety backup

## 10. Real-World Examples

### Example 1: Meta (TAO)
- Database commits trigger invalidation events via replicated logs
- Events are partitioned by social graph object
- Lease-based reads prevent traffic spikes
- Handles billions of cache operations per second

### Example 2: Pinterest
- Pin visibility changes publish invalidation events
- Edge and mid-tier caches update in under a second
- General content still relies on TTL for efficiency

### Example 3: E-Commerce Inventory
- Purchase commits update inventory in the database
- Invalidation event is published:

{ product_id: 789, version: 52, quantity: 0 }

- Cache updates propagate in under 500 ms
- Prevents overselling out-of-stock items

**Bottom line:**  
Event-driven invalidation delivers strong freshness guarantees, but it comes with real complexity. Use it when correctness truly matters—and pair it with TTL as a safety net, not a replacement.

---
# Versioned and Generational Cache Keys  
## Preventing Delete Storms with Namespace Epochs

When a popular piece of data changes, it often affects **many cached entries**. If you try to delete all of them one by one, you can overload your cache and invalidation systems. This situation is called a **delete storm**.

Versioned and generational keys solve this problem by **changing the cache key itself** instead of deleting thousands of entries. The result is faster, safer, and more scalable cache invalidation.

## 1. The Delete Storm Problem

Imagine a viral post that appears in thousands of user feeds.

When the post changes, you might need to invalidate:
- `feed:alice`
- `feed:bob`
- `feed:charlie`
- ...
- `feed:zoe`

That could mean **hundreds or thousands of delete operations** for a single update.

### Why This Is Bad
- High load on cache infrastructure
- Invalidation pipelines get overwhelmed
- Cache hit rates suddenly drop
- Backend systems get flooded with traffic

This is an **O(N)** operation: the work grows with the number of affected keys.

## 2. Core Idea: Change the Key, Not the Cache

Instead of deleting every affected entry, you:
- Embed a **version number or generation counter** into the cache key
- Increment that version when data changes
- Let old entries expire naturally using TTL

Readers automatically switch to new keys, and old keys quietly disappear.

This turns invalidation into an **O(1)** operation.

## 3. Pattern 1: Per-Object Versioning

### How It Works

Each object has its own version number.

Instead of:
post:12345

You cache:
post:12345:v7


When the post updates:
- Increment the version to `v8`
- Readers now request `post:12345:v8`
- Old `v7` entries are no longer used and expire via TTL

Only **one metadata update** is required.

### Where the Version Lives

- Stored in a fast metadata store (often Redis)
- Usually cached itself with a short TTL
- Read before constructing the cache key

### Pros
- Precise invalidation
- Only the updated object is affected
- Great for hot objects like posts or counters

### Cons
- Requires a version lookup on cache misses
- Adds slight latency and complexity
- Old versions still occupy cache space until TTL expires

## 4. Pattern 2: Generational (Namespace) Epochs

### How It Works

Instead of versioning individual objects, you version **groups of related keys**.

Example feed key:
feed:g5:user:789:post:12345


Here, `g5` is the generation for user 789’s feed.

When something major changes (like privacy settings):
- Bump generation from `g5` → `g6`
- New reads use `feed:g6:*`
- All `g5` entries become unreachable instantly

This invalidates **entire namespaces at once**.

### Pros
- Atomic invalidation of many related keys
- Extremely fast (single generation bump)
- Perfect for bulk changes

### Cons
- Coarse-grained invalidation
- Temporary cache miss spike
- Increased backend load while cache rebuilds

## 5. Choosing Between Versions and Generations

| Use Case | Best Pattern |
|--|--|
| Single hot object update | Per-object versioning |
| Privacy or visibility change | Generation epoch |
| Large fan-out relationships | Generation epoch |
| Precise control needed | Per-object versioning |

In practice, large systems often use **both**.

## 6. TTL Is Still Required

Even though old keys become unreachable:
- They still occupy cache memory
- TTL ensures eventual cleanup

Typical TTLs:
- Minutes to hours
- Depends on how often versions or generations change

TTL acts as a **safety net**, not the primary invalidation mechanism.

## 7. Visual Summary

Problem:
Post 999 updates
Must invalidate:
feed:alice, feed:bob, ..., feed:zoe
→ 1000 deletes (delete storm)

Solution 1: Per-object version
post:999:v8 → v9
Readers use v9
Old v8 expires
→ 1 version bump

Solution 2: Generation epoch
feed:g5:* → feed:g6:*
All feeds invalidated instantly
→ 1 epoch bump

Result:
O(1) invalidation instead of O(N)

## 8. Key Takeaways

- Versioned and generational keys avoid delete storms by changing cache keys instead of deleting entries
- They reduce invalidation from O(N) fan-out to O(1) metadata updates
- Per-object versions give precise control but require version lookups
- Generation epochs invalidate whole namespaces and may cause temporary cache miss spikes
- TTL is still necessary to reclaim space from old, unreachable keys
- This approach is widely used at large scale to protect cache and backend systems

## 9. Real-World Examples

### Example 1: Instagram Feeds
- Feed entries include version numbers
- Viral post updates increment the version
- Millions of cache keys shift naturally without deletes

### Example 2: Social Platform Privacy Change
- Feed keys stored as `feed:epoch:user_id`
- Epoch cached with 5-second TTL
- Privacy change bumps epoch from 8 → 9
- All feed entries invalidated instantly

### Example 3: E-Commerce Recommendations
- Recommendation pages cached as `recs:gen:user:123`
- Generation counter stored in Redis with short TTL
- Model update bumps generation globally
- Millions of pages invalidated without explicit deletes

**Bottom line:**  
If deleting cache entries feels scary at scale, versioned and generational keys are the escape hatch. They trade a little cache space and complexity for massive gains in reliability and performance.

---
# Cache Write Path Patterns  
## Write-Through, Write-Behind, and Cache-Aside (Delete on Write)

How your system **writes data when a cache is involved** has a huge impact on latency, consistency, and reliability. These decisions determine:
- How fast writes return
- Whether reads immediately see new data
- What happens during crashes or race conditions

There are three commonly used write patterns. Each makes different trade-offs.

## 1. Write-Through Cache

### How It Works

With write-through:
1. A write updates the **database**
2. The same write also updates the **cache**
3. The write only succeeds after **both** operations finish

Reads always hit the cache and immediately see the latest value.

### Pros

- Strong **read-your-writes consistency**
- No stale reads
- Cache is always up to date

### Cons

- Higher write latency
- Writes are slower because they wait on both systems
- Failures in cache can block writes

### Latency Example

- Database write: 5 ms  
- Cache write: 1 ms  
- Total write latency: **~6 ms**

Unless carefully parallelized, write latency roughly adds up.

### When to Use Write-Through

- User-visible counters (likes, votes)
- Inventory systems (prevent overselling)
- Session data where stale reads break user flows

## 2. Write-Behind Cache

### How It Works

With write-behind:
1. Write goes to the **cache only**
2. Cache returns success immediately
3. Database write happens **asynchronously** later

This makes writes extremely fast.

### Pros

- Very low write latency
- Excellent for high write throughput

### Cons

- Risk of **data loss** if the cache crashes
- Cache and database can diverge temporarily
- Harder to reason about failures

### When Write-Behind Is Used

Write-behind is rare in large systems, but appears in:
- High-volume logging
- Analytics pipelines
- Scenarios where losing some data is acceptable

To be safe, it usually requires:
- Write-ahead logs
- Periodic checkpoints
- Careful recovery logic

### Example

A logging system:
- Writes hit memory cache in < 0.5 ms
- Data flushes to disk every 5 seconds
- Accepts up to 5 seconds of data loss for 10× throughput

## 3. Cache-Aside with Delete on Write (Most Common)

### How It Works

This pattern separates **writes** from **cache population**.

Write flow:
1. Write commits to the database (source of truth)
2. Cache entries are deleted or invalidated

Read flow:
- Cache miss → read from database → populate cache

### Why This Pattern Dominates

- Cache failures don’t block writes
- Database remains authoritative
- Simple mental model
- Works well at large scale

This is the default choice in systems like Meta’s Memcache and Pinterest’s caching layers.

## 4. Why Ordering Matters: Commit Before Invalidate

The correct order is critical:

Commit write to database
Invalidate cache

### What Happens If You Invalidate First?

- A read may hit the database **before the write commits**
- Old data gets cached again
- Cache now serves stale data indefinitely

Committing first guarantees that any repopulation eventually sees fresh data.

## 5. The Race Condition Problem

Even with correct ordering, there is a short window:

1. Write commits to database
2. Cache invalidation is in progress
3. A read sneaks in and:
   - Misses cache
   - Reads old data
   - Writes stale value back to cache

This can cause **temporary stale cache entries**.

## 6. How Large Systems Fix the Race

### Lease-Based Reads (Meta’s Approach)

- Cache issues a **short-lived lease token** on a miss
- Client includes the lease when setting the cache
- If an invalidation occurred after the lease was issued:
  - Cache rejects the set

This limits stale repopulation to **milliseconds**.

### Versioned Values

Another layer of protection:
- Include version numbers in cached values
- Readers compare versions
- Stale entries are ignored even if cached

## 7. Latency Comparison

| Pattern | Write Latency | Consistency |
||--|-|
| Write-through | High (cache + DB) | Strong |
| Write-behind | Very low | Weak |
| Cache-aside | Low (+0.5–2 ms) | Eventual |

Most systems accept a small invalidation cost for better fault tolerance.

## 8. Choosing the Right Pattern

| Requirement | Best Choice |
|--|-|
| Immediate consistency | Write-through |
| Extreme write throughput | Write-behind |
| General purpose systems | Cache-aside |

Most production systems:
- Default to **cache-aside**
- Add **TTL as a safety net**
- Use write-through only for high-value correctness paths

## 9. Key Takeaways

- Write-through guarantees fresh reads but increases write latency
- Write-behind is fast but risky and rarely used at scale
- Cache-aside with delete on write balances performance and reliability
- Commit-before-invalidate ordering is essential
- Race conditions exist but can be minimized with leases and versioning
- Cache-aside covers roughly 95% of real-world use cases

## 10. Real-World Examples

### Example 1: Meta’s Memcache
- Writes commit to MySQL first
- Cache keys are deleted afterward
- Lease tokens prevent stale repopulation
- Handles billions of operations per second

### Example 2: E-Commerce Inventory
- Uses write-through
- Redis counter and database updated synchronously
- Write takes 6–10 ms
- Prevents two buyers from purchasing the last item

### Example 3: Analytics Logging
- Uses write-behind
- Writes return in under 0.5 ms
- Data flushed every few seconds
- Trades durability for massive throughput

**Bottom line:**  
If you are unsure which write pattern to use, start with **cache-aside plus TTL**. It scales well, fails safely, and matches how most large systems handle caching in production.

---

# Cache Invalidation Failure Modes  
## What Breaks in Production and How to Defend Against It

Cache invalidation is one of the most failure-prone parts of a distributed system. When it breaks, the impact is often **silent but severe**: users see incorrect data, privacy rules are violated, or databases get overwhelmed.

This section explains the most common ways cache invalidation fails in real systems, why these failures happen, and how large-scale systems protect themselves.

## 1. Lost or Delayed Invalidation Events

### What Goes Wrong

Sometimes the message that tells caches *“this data changed”*:
- Never arrives
- Arrives much later than expected

When this happens, caches continue serving old data until the TTL expires.

### Symptoms

- Private content still visible after privacy changes
- Sold-out items still shown as available
- User settings appear to revert temporarily
- Bugs disappear when TTL finally expires (making them hard to debug)

### Why It Happens

- Message broker outages
- Network partitions between producers and consumers
- Event handlers crashing or swallowing errors
- Invalidation queues backing up under heavy load

### How Systems Defend Against It

- **At-least-once delivery** so lost messages are retried
- **Idempotent handlers** so retries are safe
- **Short max TTL caps** (minutes, not hours)
- **Periodic reconcilers** that compare cache vs database
- **Canary reads** that randomly sample and compare cached and origin values

TTL becomes the safety net when invalidation fails.

## 2. Out-of-Order Invalidation Events

### What Goes Wrong

Events arrive, but **in the wrong order**.

Example:
1. User uploads profile photo A
2. One second later, uploads photo B
3. Invalidation for B arrives first
4. Invalidation for A arrives later
5. Cache gets repopulated with photo A

The user sees the *old* photo despite successfully updating it.

This is common with retries and at-least-once delivery.

### Why It Happens

- Network delays
- Message retries
- Parallel event processing
- Multiple producers publishing updates

### How Systems Defend Against It

- **Versioned writes** (monotonic version numbers or timestamps)
- **Compare-and-set cache writes** that reject older versions
- **Event partitioning by entity ID**  
  (all events for `user:123` go to the same partition)

Ordered message systems like Kafka help preserve per-key ordering.

## 3. Thundering Herds on Cache Miss or Expiry

### What Goes Wrong

A hot cache key expires or is invalidated, and suddenly:
- Thousands of requests hit the database at once
- Latency spikes
- Databases overload
- Cascading failures follow

This often happens during peak traffic.

### How Systems Defend Against It

- **Single-flight / request coalescing**  
  Only one request fetches from origin, others wait
- **Stale-while-revalidate**  
  Serve slightly stale data while refreshing
- **TTL jitter**  
  Randomize expiry times to avoid synchronized misses

These techniques keep load stable even when keys expire.

## 4. Delete Storms from High Fan-Out Invalidation

### What Goes Wrong

Updating one popular object requires invalidating:
- Thousands or millions of derived cache keys
- Invalidation pipelines get overwhelmed
- Cache hit rate collapses
- Origin systems get flooded

This is common with viral content appearing in many feeds.

### How Systems Defend Against It

- **Versioned keys**
- **Generational (epoch-based) keys**

Instead of deleting thousands of keys:
- Increment one version or generation counter
- Old keys become unreachable
- TTL cleans them up later

This turns invalidation from **O(N)** to **O(1)**.

## 5. Multi-Region Partial Failures

### What Goes Wrong

Invalidation reaches:
- Region A ✔️
- Region B ❌ (due to partition or delay)

Users may:
- See updated data in one region
- Then see old data after roaming to another region

This violates **monotonic reads**.

### How Systems Defend Against It

- **Session stickiness** (read from the same region)
- **Read-your-writes tokens** carried with requests
- **Version checks** to reject older regional data

These techniques keep user experience consistent.

## 6. Negative Cache Poisoning

### What Goes Wrong

Caches store “not found” results:
user:999 → NOT_FOUND

Later, the user is created — but cache still returns NOT_FOUND.

This can hide newly created data indefinitely.

### How Systems Defend Against It

- Very short TTLs for negative entries (seconds)
- Explicit invalidation on create events
- Version or epoch bumps on object creation

Negative caching must be handled carefully.

## 7. Key Takeaways

- Lost or delayed invalidations cause silent correctness and privacy bugs
- Out-of-order events can overwrite fresh data with stale values
- Thundering herds overload databases when hot keys expire
- Delete storms collapse cache hit rates during high fan-out invalidation
- Multi-region failures break monotonic read guarantees
- Negative cache entries can hide new data if not handled carefully
- Defensive patterns include:
  - At-least-once delivery
  - Versioned writes
  - TTL safety caps
  - Request coalescing
  - Generational keys
  - Reconciliation jobs

## 8. Real-World Incidents

### Example 1: Delayed Invalidations at Meta
- Message broker outage delayed invalidations ~30 seconds
- Some users briefly saw stale feed content
- Max TTL caps (≈90 seconds) limited impact
- Reconcilers detected divergence and raised alerts within 2 minutes

### Example 2: E-Commerce Address Update Bug
- User updated shipping address twice quickly
- Retry caused old invalidation to arrive last
- Cache repopulated with old address
- Fix: versioned address updates with CAS rejecting stale versions

### Example 3: Pinterest Thundering Herd
- Popular pin cache expired during peak traffic
- 50,000 concurrent requests hit databases
- CPU spiked to 95%, p99 latency reached 5 seconds
- Fix: single-flight fetching with 10-second lease window

**Bottom line:**  
Cache invalidation doesn’t fail loudly — it fails *quietly*. Production systems survive by assuming invalidation will break and layering multiple defenses to contain the blast radius.

---
# Distributed Caching: What It Is and Why It Matters

Distributed caching is a core concept in system design that helps applications become **faster, more scalable, and more reliable**. This section explains the idea step by step, using simple language and real-world intuition.

## What Is Distributed Caching?

A **distributed cache** is a shared, in-memory data layer that sits between your application servers and slower backend systems like databases.

Instead of every request going to the database:
- Frequently accessed data is stored in memory
- Applications first check the cache
- The database is only queried when data is missing or expired

### How It’s Distributed
- The cache is spread across **many machines (nodes)**, not just one big server
- Each node stores a **portion of the total data**
- Keys are distributed using **consistent hashing**
- Virtual nodes help balance data evenly across machines

This setup allows you to:
- Add more cache servers easily
- Increase memory and throughput linearly
- Avoid single points of failure

## Why Distributed Caches Are So Fast

Memory access is dramatically faster than disk or network-based database access.

### Typical Latency Comparison
- **Cache read**:  
  - Median (p50): under **1 millisecond**  
  - Tail (p99): around **1–2 milliseconds**
- **Database read**:  
  - Usually **10–100 milliseconds**

This means a cache hit can be **10 to 100 times faster** than a database query.

## Why Hit Rate Is the Most Important Metric

The **cache hit ratio** tells you what percentage of requests are served from cache instead of the database.

### Simple Example
- At **90% hit rate** → 10% of requests hit the database
- At **99% hit rate** → only 1% hit the database

That single improvement reduces database traffic by **10×**.

### Why Small Drops Hurt at Scale
In very large systems:
- Even a **1–2% drop** in hit rate can generate **hundreds of thousands** of extra database queries per second
- This can overload databases and cause outages

## Real-World Scale Examples

### Meta (Facebook)
- Uses a massive Memcached layer in front of sharded MySQL
- Serves **millions of requests per second**
- Achieves **sub-millisecond median latency**
- Uses techniques like:
  - Client-side sharding
  - Region-local caches
  - Lease-based reads to prevent traffic spikes

### Netflix EVCache
- A Memcached-based distributed cache
- Handles **millions of requests per second**
- Data is replicated across **3 availability zones**
- Clients prefer same-zone reads to:
  - Keep latency under 1 ms
  - Avoid cross-zone network costs
- Short TTLs (seconds to minutes) keep recommendations fresh

### AWS DynamoDB Accelerator (DAX)
- A fully managed cache tightly integrated with DynamoDB
- Supports **read-through and write-through** caching
- Delivers **microsecond-level read latency**
- Provides up to **10× faster reads** for read-heavy workloads

## Scaling Horizontally with Consistent Hashing

Distributed caches scale by splitting keys across nodes.

### How It Works
- Each key is mapped to a node using consistent hashing
- Virtual nodes ensure data is evenly spread
- Adding more cache servers:
  - Increases total memory
  - Increases request capacity
  - Causes minimal data reshuffling

This makes scaling predictable and safe, even in large clusters.

## Replication for Availability

To handle failures, cache data is often **replicated**:
- Each partition has:
  - One **primary**
  - One or two **replicas**
- Writes go to the primary
- Reads can be served from any replica

### Benefits
- Higher availability
- Better read scalability
- Ability to serve reads from nearby replicas for low latency

## Consistency vs Performance Trade-Off

Distributed caches intentionally allow **bounded staleness** to achieve high performance and availability.

### How Freshness Is Managed
- **TTL (Time To Live)**: data expires automatically after some time
- **Invalidation**: cache entries are removed when data changes
- **Write strategies**:
  - Cache Aside
  - Read Through
  - Write Through
  - Write Back

### Why Eventual Consistency Wins
Strong consistency would require:
- Synchronous updates across all cache nodes
- Extra network hops
- Lower availability during failures or partitions

Because of this, most large systems prefer:
- **Eventual consistency**
- **Short TTLs**
- Small staleness windows (seconds to minutes)

## Key Takeaways

- In-memory caches are **orders of magnitude faster** than databases
- Cache hit rate directly controls backend load
- Moving from 90% to 99% hit rate reduces DB traffic by **10×**
- Distributed caches scale horizontally using consistent hashing
- Replication improves availability and read performance
- Most systems trade strict

---
# Cache Coherency Strategies  
**Cache Aside, Read Through, Write Through, and Write Back**

When systems use a cache in front of a database, a key challenge is keeping both layers in sync.  
**Cache coherency** is about ensuring that the data in the cache does not drift too far from the data stored in the database (the source of truth).

Different cache strategies solve this problem in different ways. Each approach makes tradeoffs between **consistency**, **latency**, and **operational complexity**. Let’s walk through the four most common patterns in a simple and intuitive way.

## 1. Cache Aside (Lazy Loading)

### How it works
In this pattern, the **application controls everything**.

- **Read flow**
  - App checks the cache
  - If the value exists → return it
  - If missing → read from the database, then store it in the cache

- **Write flow**
  - App writes directly to the database
  - Cache entry is either invalidated or updated

### Why it’s popular
- Cache stays simple
- Application has full control
- Works with almost any cache system

### Tradeoff
There is a **short window of inconsistency**:
- The database is updated
- Cache invalidation happens slightly later
- Some readers may briefly see stale data

To reduce risk, teams usually add **short TTLs (seconds or minutes)** so stale entries eventually expire even if invalidation fails.

### When to use
- Read-heavy systems
- Small tolerance for brief staleness
- Most real-world production systems

## 2. Read Through Cache

### How it works
Here, the **cache takes responsibility for loading data**.

- Application always reads from the cache
- If the key is missing:
  - Cache automatically fetches from the database
  - Cache stores the value
  - Cache returns it to the app

The application never directly queries the database on reads.

### Big advantage: Request coalescing
If thousands of requests ask for the same missing key:
- The cache sends **one** request to the database
- Other requests wait or reuse the result

This prevents database overload during cache misses.

### Tradeoff
- Cache becomes more complex
- Tighter coupling between cache and database

### When to use
- High read concurrency
- Hot keys
- Systems vulnerable to traffic spikes

## 3. Write Through Cache

### How it works
All writes go **through the cache first**, and the cache writes to the database **synchronously**.

- Application writes to cache
- Cache immediately writes to database
- Write is acknowledged only after DB commit

This ensures:
- Cache and database are always in sync
- No stale reads after a write

### Tradeoff
- Higher write latency
- Every write waits for database I/O

### When to use
- Systems that require **read-after-write consistency**
- Write-heavy workloads where correctness matters more than latency

## 4. Write Back (Write Behind)

### How it works
This is the most aggressive strategy.

- Writes are acknowledged as soon as they reach the cache
- Cache stores changes in memory
- Database is updated **asynchronously** in the background

### Benefit
- Extremely fast writes
- Ideal for bursty write workloads

### Risk
- If the cache crashes before flushing data → **data loss**
- Requires careful durability mechanisms (replication, write buffers)

### When to use
- Data is **idempotent** or **reconstructable**
- Occasional data loss is acceptable
- Performance is critical

## Quick Comparison

| Strategy       | Read Path                | Write Path                  | Consistency Risk | Latency Impact |
||--|--||-|
| Cache Aside   | App loads on miss        | App writes DB, invalidates  | Short staleness  | Low            |
| Read Through  | Cache loads automatically| App writes separately       | Low              | Low            |
| Write Through | Cache → DB (sync)        | Cache → DB (sync)           | None             | Higher writes  |
| Write Back    | Cache serves             | Cache → DB (async)          | Data loss risk   | Very low writes|


## Real-World Examples

### 1. Meta (Facebook) – Memcache with Leases
Meta uses **cache aside** with a lease-based refill system.

- When a hot key expires:
  - One request gets a lease token to refresh data from MySQL
  - Other requests receive stale data or wait briefly
- This prevents a **thundering herd** where thousands of requests hit the database at once

### 2. Netflix – EVCache
Netflix combines:
- Cache aside
- Very short TTLs
- **Serve stale data on failures**

If the database is down:
- Cached data is returned even if slightly stale
- Availability is preserved during outages

### 3. AWS DynamoDB Accelerator (DAX)
DAX uses:
- Read through
- Write through

Applications talk to DAX instead of DynamoDB:
- Writes are synchronously committed to DynamoDB
- Reads are served from memory in microseconds
- Strong API consistency is preserved

### 4. Session Store with Write Back
User sessions are stored in an in-memory cache:

- Writes acknowledged instantly
- Changes flushed to DB every few seconds
- If cache crashes, sessions can be rebuilt from login events

This makes write back acceptable despite its risks.

## Key Takeaways

- **Cache aside** is the most common pattern in production because it is simple and flexible.
- **Read through** helps prevent database overload by collapsing concurrent cache misses.
- **Write through** guarantees consistency but increases write latency.
- **Write back** offers the fastest writes but risks data loss and must be used carefully.
- Real systems often **combine strategies** based on workload, data criticality, and availability needs.

Understanding these patterns is essential for system design interviews and for building reliable, scalable production systems.
---
# Cache Stampede and Hot Key Overload  
**Common Cache Failure Modes at Scale**

Caching improves performance, but at large scale it introduces its own failure patterns. Two of the most dangerous ones are **cache stampede** and **hot key overload**. Both can overwhelm backend systems in milliseconds if not handled correctly.

This document explains what they are, why they happen, and how production systems defend against them.

## 1. Cache Stampede (Thundering Herd)

### What is a cache stampede?
A cache stampede happens when a **popular cache entry expires** and **many requests arrive at the same time**.

- All requests check the cache
- They all see a miss
- Each one independently queries the database
- The database gets flooded instantly

This is also called the **thundering herd problem**.

### Why it’s dangerous
Caches are fast; databases are slow.

- Cache lookup: ~1 ms
- Database query: ~20 ms

During those 20 ms:
- Requests keep coming
- Each one misses the cache
- Each one hits the database

#### Example amplification
- Popular key: **50,000 requests/sec**
- Database latency: **20 ms**

In just 20 ms:
- `50,000 × 0.02 = 1,000` concurrent database queries

That is a **1,000× spike** caused by a single expired key.

At scale, this can:
- Overload the database
- Trigger retries
- Cause cascading failures across services



### Cache Stampede Timeline

t = 0 ms
Key expires
50k requests/sec arrive
→ all miss cache

t = 0–20 ms
Each request hits database
→ 1,000 concurrent DB queries

t = 20 ms
First DB response returns
Cache refilled

Without protection, this repeats every expiration.

## 2. Cache Stampede Mitigations

### 1. Request Coalescing
Instead of every request fetching data:

- First request triggers the database fetch
- Other requests wait for the result
- Response is shared with all waiting requests

**Result:**  
Thousands of requests collapse into **one database query**.

### 2. Lease-Based Refill
A stronger version of coalescing.

- Cache gives **one request a lease token**
- Only the lease holder can refresh the data
- Other requests:
  - Wait briefly, or
  - Receive slightly stale data

This guarantees **exactly one backend fetch** per expiration.

### 3. Soft TTL with Background Refresh
Use two expiration times:

- **Soft TTL:** data is considered old but still usable
- **Hard TTL:** data must be refreshed

Flow:
- Users continue to get slightly stale data
- A background worker refreshes the cache
- Users never wait on slow database calls

This trades tiny staleness for much better reliability.

### 4. Jittered TTLs
Instead of expiring many keys at the same time:

- Randomize TTL by ±10–20%
- Keys expire gradually instead of simultaneously

This spreads backend load over time and avoids refill spikes.

## 3. Hot Key Overload

### What is a hot key?
A **hot key** is a cache key that receives **far more traffic than average**.

Examples:
- Celebrity profiles
- Viral posts
- Flash sale products
- Trending videos

### Why hot keys break systems
Most distributed caches use **consistent hashing**:
- Each key maps to a single primary cache node

If:
- Average key: 10 requests/sec
- Hot key: 100,000 requests/sec

Then:
- One cache node gets **10,000× more traffic**
- CPU, memory, or network limits are hit
- That node becomes a bottleneck or crashes

## 4. Hot Key Mitigations

### 1. Key Replication
Duplicate hot keys across multiple cache nodes.

- Same data stored on many nodes
- Clients spread read requests across replicas

**Result:**  
Load is distributed horizontally instead of overwhelming one node.

### 2. Per-Key Rate Limiting
Protect cache nodes by enforcing limits:

- Cap requests per second per key
- Reject or degrade excess traffic

This prevents one key from taking down the entire cache cluster.

### 3. Key Splitting
When possible, break one logical key into many physical keys.

Example:
- Instead of one counter, use multiple shards
- Aggregate results client-side

This only works when data semantics allow it.

## 5. Real-World Examples

### Example 1: Meta (Facebook) – Cache Stampede Protection
- A viral celebrity post receives **100,000 reads/sec**
- Cache uses **lease-based refill**
- When key expires:
  - One request refreshes from backend
  - Other 99,999 requests get stale data

This prevents a massive query spike to MySQL.

### Example 2: Netflix – Hot Key Replication
- New show release causes **500,000 requests/sec**
- Metadata key replicated across:
  - 10 nodes
  - 3 availability zones
- Client-side load balancing distributes reads

Per-node load drops to ~16,000 requests/sec.

### Example 3: E-Commerce Flash Sale
- Product page jumps from 100 → 50,000 requests/sec
- Without protection:
  - Cache miss triggers 50,000 DB queries
- With request coalescing:
  - One database fetch
  - Result shared with all waiting users

## 6. Observability and Guardrails

At large scale, prevention alone is not enough.

Systems must monitor:
- Per-key request rate
- Cache miss spikes
- Backend query amplification
- Load imbalance across cache nodes

### Why this matters
At Meta scale:
- Even a **2% drop in cache hit rate**
- Can generate **hundreds of thousands** of extra database queries per second

Alerts should focus on:
- Backend load
- Not just cache hit ratios

## Key Takeaways

- **Cache stampede** happens when many requests miss the cache at once, causing massive backend amplification.
- Amplification roughly equals:  
  `(backend latency ÷ cache latency) × request rate`.
- **Lease-based refill** and **request coalescing** are the most effective stampede defenses.
- **Hot keys** overload individual cache nodes due to uneven traffic distribution.
- Hot key fixes include **replication**, **rate limiting**, and **key splitting**.
- Strong **observability and circuit breakers** are essential at scale.
- Production systems often combine multiple strategies to stay resilient under extreme load.
---

# Consistent Hashing, Replication, and Rebalancing in Distributed Caches

Distributed caches help scale memory and throughput by splitting keys across multiple nodes. To do this efficiently and reliably, systems rely on **consistent hashing**, **replication**, and careful **rebalancing** strategies.



## 1. Consistent Hashing

### What is it?
Consistent hashing is a method to assign keys to cache nodes in a way that minimizes data movement when nodes are added or removed.

- Each cache node gets multiple **positions on a logical hash ring** (called virtual nodes, typically 100–500 per physical node)
- Each key is hashed to a point on the ring
- The key is assigned to the **first node clockwise** from that point

### Why use virtual nodes?
Virtual nodes ensure:

- Even distribution of keys across nodes
- Minimal disruption when nodes join or leave
- Avoiding hotspots on certain nodes

#### Example:
- Node A, B, C are on the ring
- Key X hashes to a point between Node A and B → assigned to Node B
- If Node B leaves, Key X moves to Node C
- Adding Node D only moves ~1/N of keys (N = total nodes)

Naive modulo sharding would remap most keys if a node is added, causing huge cache misses.



## 2. Replication for Availability and Read Scaling

Replication adds redundancy and allows faster reads:

- Each partition has:
  - **Primary node**: handles writes
  - **One or two replicas**: asynchronously receive updates
- Reads can go to any replica
- Clients often read from **same availability zone (AZ)** to reduce latency and network costs

### Example:
- Netflix EVCache replicates data across **3 AZs**
- If one zone fails:
  - Only one replica is lost
  - Reads automatically switch to remaining replicas
- Asynchronous replication keeps **write latency low** (sub-millisecond)
- Some critical systems use **synchronous replication** to reduce risk of data loss at the cost of slightly higher write latency (few milliseconds)



## 3. Rebalancing When Nodes Join or Leave

Adding or removing nodes can create **rebalance storms**:

- Keys are redistributed
- Many cache misses occur simultaneously
- Backend databases can get overloaded

### Mitigation Strategies

1. **Gradual traffic shifting**
   - Mark new nodes as **not ready**
   - Background process **pre-fills keys** from existing nodes
   - Start serving traffic slowly

2. **Sticky client maps**
   - Delay updating hash ring info for clients
   - Gives nodes time to warm up

3. **High number of virtual nodes**
   - 300+ virtual nodes per physical server
   - Spreads rebalancing load across many nodes
   - Reduces hotspots and backend query spikes

### Impact
- Poorly managed rebalancing:
  - 10% sudden key shift → hit rate drop of 10 points
  - Extra database QPS of 100,000+ at large scale
- Pre-warming and gradual rollout are essential in production



## Key Takeaways

- **Consistent hashing with virtual nodes** keeps key distribution balanced and minimizes movement during node changes.
- **Replication** increases availability and allows read fan out. Reads prefer local replicas for low latency.
- **Rebalancing storms** can cause massive cache misses and backend overload.
- **Warm up strategies** (pre-fill, gradual traffic shift, sticky maps) mitigate these spikes.
- **High virtual node counts** smooth out rebalancing across all nodes.

## Real-World Examples

1. **Meta mcrouter**
   - Uses consistent hashing with virtual nodes for memcache
   - Adding 10 new servers to a 100-server pool:
     - Each new server takes ~1% of keys from existing servers
     - Background warming prevents hit rate drops

2. **Netflix EVCache 3-AZ replication**
   - Each key is stored in one node per AZ
   - Local reads under 1 ms
   - Cross-AZ failover latency 2–3 ms
   - Ensures continuous availability even during node failures

3. **Distributed cache with 200 virtual nodes per server**
   - 10 servers → 2,000 total positions
   - Adding one server adds 200 positions → each takes ~0.5% keys from nearby nodes
   - Background warming over 10 minutes prevents traffic spikes

---
# Cache Eviction Policies, Admission Control, and Capacity Planning

Caches have limited memory, so deciding **which keys to remove** when full is crucial. Poor eviction strategies can lower hit rates and overload backend systems. Let's break down the key concepts and production practices.



## 1. Cache Eviction Policies

### Least Recently Used (LRU)
- Removes the **oldest accessed key** first
- Works well if recently used keys are likely to be reused (**temporal locality**)
- **Problem:** Vulnerable to **scan pollution**  
  - Example: A batch job reads 10 million unique keys once → evicts hot keys, dropping hit rate by 10–20%  

### TinyLFU (Admission Policy)
- Tracks **key access frequency** using a compact counting sketch
- Only admits **new keys that are more popular than eviction candidates**
- Prevents cold or one-time keys from polluting the cache
- Used in **Caffeine** (Java caching library) with segmented LRU → near-optimal hit rates

### Negative Caching
- Caches **non-existent keys** (cache the miss) for a very short TTL (seconds)
- Prevents repeated backend queries for missing data (common in attacks or bugs)
- **Caution:** TTL must be short (<10s) to avoid hiding newly created data

### Size-Aware Eviction
- Considers **object size**, access frequency, and recency
- Example: Evicting a 10 MB object vs 10,000 small 1 KB objects
- Policies like **Greedy Dual Size Frequency** balance size and popularity
- Max object size limits (1–10 MB) prevent large items from evicting many small hot keys



## 2. Cache Admission and Pollution Control

- **TinyLFU** protects cache from one-hit wonders and large scans  
  Example: A recommendation service scanning 10 million historical users only admits 5% of keys, keeping space for 50,000 hot keys serving 100,000 requests/sec  

- **Negative caching** reduces backend load during attacks  
  Example: API receives 10,000 requests/sec for non-existent users → caching “not found” for 5s cuts backend queries to 2,000/sec  

- **Size-aware eviction** maintains hit rate for hot small objects  
  Example: Video cache stores 1 KB thumbnails and 5 MB manifests. Eviction prioritizes large manifests to keep thumbnails hot



## 3. Capacity Planning

Planning cache size is essential for **stable hit rates**:

1. Estimate the **working set size**:
   - Measure 95th or 99th percentile of unique keys over time windows (1h, 4h, 24h)
   - Multiply by average object size + 20–30% overhead (metadata, fragmentation)

2. Add **memory headroom**:
   - Keep 20–30% free memory to limit eviction churn
   - Helps absorb traffic spikes without hurting hit rate

3. Observability & Alerts:
   - Track:
     - Eviction rate (evictions/sec)
     - Item churn (insertions/sec)
     - Memory fragmentation
     - Per key size distribution
   - Correlate with **hit ratio** and **backend load**
   - Alert when eviction or backend query rate spikes

### Example:
- Service: 200,000 requests/sec
- Average value: 1 KB
- Target hit rate: 99%
- Estimated cache: 400–600 GB (after replication + overhead)



## 💡 Key Takeaways

- **LRU** is simple and effective but vulnerable to scan pollution and one-hit wonders.
- **TinyLFU** prevents cold keys from evicting hot keys, boosting hit rates.
- **Negative caching** reduces repeated queries for missing data; keep TTL short.
- **Size-aware eviction** balances object size and frequency, avoiding large items dominating memory.
- **Capacity planning** ensures cache can handle production traffic with headroom to absorb spikes.
- Monitoring eviction, churn, and backend load is essential for healthy cache performance.



## 📌 Real-World Examples

1. **TinyLFU Admission**  
   - Recommendation service scanning 10 million historical users  
   - Rejects 95% of cold keys, preserving space for 50,000 hot keys serving real-time traffic at 100,000 requests/sec  

2. **Negative Caching for User Lookup**  
   - During credential stuffing attacks: API sees 10,000 requests/sec for non-existent users  
   - 5-second negative cache reduces backend queries to 2,000/sec  

3. **Size-Aware Eviction in Media Cache**  
   - Thumbnails (1 KB) and video manifests (5 MB)  
   - Eviction policy favors large manifests, keeping frequently accessed thumbnails hot and maintaining hit rate

---
# Multi-Region Caching, Invalidation, and Consistency-Latency Tradeoffs

Caching across multiple regions adds complexity in **consistency, latency, and cost**. Let’s break down how production systems handle it and the tradeoffs involved.



## 1. Independent Regional Caches

### Concept
- Each region (e.g., **US East, EU West, Asia Pacific**) has its **own cache cluster**
- The **database or origin** remains the single source of truth
- Writes go to the origin, and **cache updates propagate asynchronously** to each region
- Local reads are extremely fast (**<1 ms p50**) and avoid expensive cross-region traffic

### Tradeoff
- **Pros:**  
  - Sub-millisecond local reads  
  - Minimal network cost (cross-region transfers cost $0.01–0.02 per GB)  
- **Cons:**  
  - **Eventual consistency**: a write in US East may take **seconds to tens of seconds** to reflect in EU West or Asia Pacific caches  
  - Cross-region reads are slow (**50–150 ms p50, >200 ms p99**) and expensive



## 2. Global Hot Data Caches

- Some critical data is shared globally (e.g., popular metadata or configuration)
- A **small global cache** replicates updates across all regions
  - **Synchronous replication:** write waits until all regions confirm → stronger consistency but higher write latency
  - **Asynchronous replication:** faster writes, but small window of staleness

### Example Strategies
- Netflix:  
  - **Bulk personalization data** → regional caches, eventual consistency  
  - **Critical metadata** → globally replicated cache for stronger consistency
- Amazon CloudFront (CDN):  
  - Uses **push invalidation** to all edge caches  
  - Most edges purge in 10–30 seconds, some up to 60 seconds



## 3. Version-Based Invalidation

- Include a **monotonic version number** or logical sequence in cache entries
- Clients reject entries if a newer version exists
- Limits the impact of delayed invalidations and bounds staleness



## 4. Latency and Cost Considerations

| Read Type           | Latency          | Cost                   |
|--|-|--|
| Same-region cache  | <1 ms (p50)    | Minimal               |
| Cross-region cache | 50–150 ms (p50), >200 ms (p99) | $0.01–0.02 per GB |

- **Observation:** Cross-region reads are too slow and expensive for latency-sensitive traffic
- **Best practice:** Serve most reads from local region caches



## 💡 Key Takeaways

- **Independent regional caches** give sub-millisecond local reads but accept seconds of staleness between regions.
- **Cross-region reads** are slow and costly, making them unsuitable for user-facing latency-sensitive paths.
- **Global hot data caches** provide stronger consistency at higher write latency and complexity.
- **Push invalidation** (event streams or CDNs) propagates updates globally but takes seconds to minutes.
- **Version-based invalidation** limits the impact of delayed invalidations.
- The core tradeoff is **latency & cost vs. consistency**: local reads are fast and cheap, cross-region reads are slow and expensive, and staleness is acceptable for most cached data.



## 📌 Real-World Examples

1. **Global Social Network**
   - User updates profile in US East
   - US East cache invalidates almost immediately (<1 ms)
   - EU West and Asia Pacific caches update asynchronously in 2–5 seconds → European users may see slightly stale profiles

2. **Netflix EVCache**
   - Personalized video lists served locally in <1 ms
   - Regional independence: EU West cache updates from US East via Kafka stream in 3–8 seconds  
   - Users in EU temporarily miss the new video in the cache

3. **Amazon CloudFront**
   - E-commerce site updates a product image
   - Purge requests sent globally to edge caches
   - Most edges purge in 10–30 seconds, remote edges up to 60 seconds  
   - Some users may see old images until purge completes

---

# CDN Cache Keys and Freshness Control

Content Delivery Networks (CDNs) improve web performance by caching content close to users. Understanding **cache keys** and **freshness** is critical for maximizing cache efficiency.



## 1. How CDN Cache Keys Work

- **Cache key** determines if two requests can use the same cached response.
- **Base key** usually includes:
  - Scheme (`https`)
  - Host (`example.com`)
  - Path (`/product`)
  - Normalized query parameters (`id=123`), stripping unnecessary tracking tokens like `utm_source`
- **Variants** are created by adding selected HTTP headers using `Vary`:
  - Example: Accept-Encoding header → separate versions for gzip and brotli
- **Important:** Every extra dimension multiplies cache variants and fragments memory, **reducing hit ratio**

> Example: `https://example.com/product?id=123&utm_source=email` might produce separate entries for gzip and brotli, but `utm_source` is ignored.



## 2. Controlling Freshness

- **Cache-Control: s-maxage** sets how long shared caches (CDNs) treat content as fresh, independently from browser `max-age`.
  - Dynamic content: 60 seconds  
  - Immutable assets: up to 1 year (31536000 seconds)
- **Revalidation** checks if cached content is still valid:
  - Using **ETag** (`If-None-Match`) or **Last-Modified** (`If-Modified-Since`) headers
  - If unchanged → origin returns **HTTP 304** (headers only, usually <1 KB)
- **stale-while-revalidate**:
  - CDN serves stale content immediately
  - Fetches fresh content in the background
  - Reduces tail latency by 100–200 ms



## 3. Balancing Cache Key Cardinality vs. Hit Ratio

- **High cardinality** (many variants per URL) lowers hit ratio:
  - Including full User-Agent → thousands of variants → hit ratio drops from 90% to <40%
- **Best practices**:
  - Whitelist only essential query parameters
  - Normalize headers (device class instead of full User-Agent)
  - Strip unnecessary cookies; keep only those that change content (like locale)
- **Fingerprinting immutable assets**:
  - Add content hash to filenames (`style.a3f2b1c9.css`)  
  - Enables very long TTLs without manual purges



## 💡 Key Takeaways

- Cache keys = scheme + host + path + normalized query params + selected headers. Each extra dimension increases variants, reducing hit ratio.
- **s-maxage** sets CDN freshness: dynamic (seconds), immutable (up to 1 year)
- **Revalidation with ETag / Last-Modified** refreshes cache without sending full content (HTTP 304)
- Avoid full User-Agent strings or unbounded query parameters → too many cache variants
- **Fingerprinting** immutable assets allows long TTLs and eliminates purge dependency
- **stale-while-revalidate** improves latency by serving stale content immediately while refreshing in background



## 📌 Real-World Examples

1. **Netflix**
   - Static web assets: `main.a4f3c2.js`
   - `Cache-Control: public, max-age=31536000, s-maxage=31536000, immutable`
   - Achieves 95%+ byte hit ratio, no revalidation traffic

2. **Amazon CloudFront**
   - Strips tracking parameters, whitelists only essential query params (`id`, `variant`)
   - Reduces key cardinality from thousands to dozens per URL

3. **News Site**
   - Uses `stale-while-revalidate` with 30s s-maxage
   - Articles served within 20 ms from edge while asynchronously fetching fresh content
   - Without SWR: synchronous revalidation could take 150 ms

---
# Hierarchical Caching and Origin Shield Architecture

Modern CDNs use **hierarchical caching** to improve cache efficiency, reduce origin load, and prevent request storms. This design adds a parent layer between edge caches and the origin server.



## 1. How Hierarchical Caching Works

- **Two-tier design**:
  1. **Edge PoPs** (hundreds globally) serve end users
  2. **Regional parent caches** (Origin Shield in AWS, mid-tier in other CDNs) sit above edges  
     - Edge cache miss → request goes to assigned parent
     - Parent miss → request reaches origin server

- **Benefits**:
  - Popular objects fetched once into a parent populate many downstream edges
  - Reduces origin requests dramatically

> Example: A video segment requested by users across 200 edge PoPs  
> - Without parent tier → 200 origin fetches  
> - With 10–15 parent caches → only 10–15 origin fetches (90–95% reduction)



## 2. Request Coalescing

- When multiple edges miss the same object simultaneously:
  - The parent **collapses requests into one origin fetch**
  - All waiting edges receive the response when it arrives
- Prevents **cache stampedes** where thousands of simultaneous misses overwhelm the origin



## 3. Trade-offs of Hierarchical Caching

- **Additional latency**: 10–30 ms per parent hop on a cache miss
- **Improved hit ratio**: Effective hit ratio can rise from 70% → 85%+  
  - More requests served from the parent, fewer going to the origin
- **Parent requirements**: More storage and bandwidth since they aggregate traffic from many edges
  - Cost is offset by **reduced origin egress charges** and improved resilience

> Netflix Open Connect:  
> - Deploys cache appliances inside ISPs  
> - Single-tier model with 95%+ traffic served locally  
> - Requires physical deployment agreements, ideal for high-volume content



## 4. Hierarchical Caching Flow

User Request
↓
Edge PoP (200 global locations)
↓ on miss
Regional Shield (10–15 parent caches)
↓ on miss
Origin Server (single request per shield)




## 💡 Key Takeaways

- **Parent caches aggregate misses** from 10–20 edge PoPs, reducing origin load by 50–70% (or up to 90% for high fan-out scenarios)
- **Request coalescing** prevents stampedes by fetching once from origin and serving all waiting edges
- Adding a **parent tier** adds 10–30 ms latency but boosts effective hit ratio from 70% → 85%+
- **Netflix Open Connect** serves 95%+ traffic via ISP-embedded appliances, eliminating edge and parent tiers, but requires physical deployment
- Parents need more **storage and bandwidth**, but savings on origin egress often outweigh infrastructure costs
- Most effective for **long-tail, globally distributed content**; ultra-popular or localized content may benefit less



## 📌 Real-World Examples

1. **Amazon CloudFront Origin Shield**
   - Media site with 200 edge PoPs  
   - First-request miss storm → only 12 origin fetches (one per shield region)  
   - Reduces origin requests by 60%

2. **Gaming company large update**
   - 50 GB update, 150 edge PoPs  
   - Without parent tier → 150 origin fetches  
   - With 10 parent caches → only 10 origin fetches  
   - Origin bandwidth drops from 7.5 TB → 500 GB

3. **Request coalescing scenario**
   - 500 concurrent edge requests for a new article hit parent within 100 ms  
   - Parent fetches once from origin (200 ms RTT) and distributes to all edges  
   - Avoids 500 simultaneous origin requests

---
# Push vs Pull CDN Caching Strategies

Content Delivery Networks (CDNs) use caching to serve content quickly. There are **two main strategies** for populating CDN caches: **pull (on-demand)** and **push (pre-positioned)**. Understanding the differences helps optimize performance, cost, and operational complexity.



## 1. Pull Caching (On-Demand)

- **How it works**:  
  - The first user request in a region triggers a cache miss.  
  - The CDN fetches content from the origin, caches it, and serves the response.  
  - Subsequent requests in that region are cache hits until expiration or eviction.

- **Pros**:
  - No advance planning needed.
  - Automatically adapts to actual demand.
  - Saves storage by caching only requested content.

- **Cons**:
  - **Cold start latency**: The first request in each region can be 100–300 ms slower than an edge-served response (20–50 ms).

> Example: The first visitor to a new article in Asia experiences a 250 ms delay, but subsequent visitors get under 50 ms.



## 2. Push Caching (Pre-Positioning)

- **How it works**:  
  - Content is uploaded to edge servers **before any user requests arrive**.  
  - Guarantees low latency even for the very first viewer.

- **Pros**:
  - Eliminates cold start delays.
  - Achieves **sub-50 ms Time to First Byte (TTFB)** globally for known popular content.
  - Reduces origin traffic significantly.

- **Cons**:
  - Requires storage planning at scale (can be petabytes across global CDN).  
  - Needs content lifecycle management to remove outdated items.  
  - Depends on accurate demand forecasting.

> Example: Netflix pushes popular video segments to ISP-embedded caches ahead of release, offloading 95%+ of traffic from transit links.



## 3. Hybrid Strategies

- Most CDNs combine pull and push to balance performance and efficiency:
  - **Push**: For predictable, high-demand content (new video releases, game updates, live event pre-rolls).  
  - **Pull**: For long-tail or rarely accessed content.

- **Benefits**:
  - High-demand content is instantly available at the edge.  
  - Long-tail content does not waste storage.

> Example: Microsoft pre-positions Windows and Xbox updates to CDN edges while using peer-assisted delivery, reducing CDN egress costs by 30–50% during major launches.



## 💡 Key Takeaways

- **Pull caching**: Fetches content on first request per region. Cold start adds 100–300 ms latency but is simple and adaptive.  
- **Push caching**: Pre-loads content to edges, eliminating cold starts and delivering TTFB under 50 ms globally, but requires storage and lifecycle management.  
- **Hybrid approach**: Push for predictable spikes, pull for long-tail content, balancing performance, cost, and complexity.  
- Push caching **consumes significant storage**; under-provisioning causes cache churn, over-provisioning wastes capacity.  
- Large updates (50–100 GB) combined with push and peer delivery can reduce CDN costs by 30–50% while serving multi-Tbps traffic efficiently.



## 📌 Real-World Examples

1. **Netflix**:  
   - Pushes the next episode of a hit series 24 hours before release.  
   - First viewers experience 30 ms TTFB instead of 250 ms cold-start fetch from origin.

2. **Microsoft Windows Update**:  
   - Pre-positions 2–5 GB cumulative updates to CDN edges before Patch Tuesday.  
   - Millions of concurrent requests served at 100+ Gbps without hitting origin servers.

3. **Live sports streaming**:  
   - Pushes pre-roll ads and opening segments 2 hours before kickoff.  
   - Ensures smooth start for the initial surge, then relies on pull for dynamic highlights.

---
# CDN Cache Stampede and Thundering Herd Mitigation

A **cache stampede** (also called a **thundering herd**) happens when a popular cached object expires or is purged, and many users request it at the same time. Without controls, each request hits the origin, causing massive traffic spikes and potential outages.



## 1. What Happens During a Cache Stampede

- **Scenario**: A hot object expires simultaneously across 200 edge PoPs.
- **Impact**:
  - Each PoP triggers a request to the origin.
  - Example: A 5 MB object requested by 200 PoPs with 200 ms round-trip time creates 1 GB of origin egress in under 200 ms.
  - Origin load spikes 10x–100x above normal capacity.
  - Potential consequences: CPU overload, memory exhaustion, database strain, cascading failures.

> Imagine a news homepage expiring at 09:00 UTC. Without mitigation, all 150 edge servers send origin requests at once, overwhelming it.



## 2. Request Coalescing (Deduplication)

- **How it works**:
  - When a cache miss occurs, the CDN checks if the same object is already being fetched.
  - New requests **wait for the in-progress fetch** instead of starting their own.
  - All waiting requests receive the response once the fetch completes.

- **Benefits**:
  - Collapses N concurrent misses into **one origin request**.
  - Reduces origin load by 90–95% during stampedes.
  - Implemented at **regional shield tiers** in modern CDNs (e.g., Amazon CloudFront).



## 3. Jittered TTL

- **Concept**:
  - Slightly randomize expiration times for identical objects.
  - Example: 3600 seconds ± 60 seconds.
  
- **Benefits**:
  - Prevents all PoPs from expiring at the same instant.
  - Spreads origin requests over time.
  - Can reduce peak origin load by up to 80%.



## 4. Stale Content Serving

### Stale-While-Revalidate

- **How it works**:
  - CDN serves the expired object immediately.
  - Fetches fresh content **asynchronously in the background**.
  
- **Example**:
  - Object TTL: 60 seconds, `stale-while-revalidate: 300`.
  - CDN serves stale content for up to 5 minutes while updating in the background.
  - Users experience **instant responses**, origin traffic is smoothed.

### Stale-If-Error

- **How it works**:
  - If the origin is down or errors occur during revalidation, CDN continues serving stale content.
  
- **Benefits**:
  - Maintains availability during outages.
  - Users may see slightly outdated data, but service remains functional.



## 5. Prewarming Hot Objects

- **Definition**:
  - Fetching popular content to parent caches before expiry or anticipated traffic spikes.
  
- **Benefits**:
  - Prevents cold misses during peak events.
  - Commonly used for major releases (Netflix prefetches new season segments 1 hour before launch).



## 💡 Key Takeaways

- Cache stampedes cause massive origin spikes when hot objects expire simultaneously across PoPs.
- **Request coalescing** collapses concurrent misses into a single fetch, drastically reducing load.
- **Jittered TTLs** randomize expiration times, spreading requests and lowering peak load.
- **Stale-while-revalidate** serves expired content immediately while refreshing in background, eliminating latency spikes.
- **Stale-if-error** ensures availability even if the origin is down, at the cost of temporary staleness.
- **Prewarming** shields critical content before expiry to handle sudden user surges.



## 📌 Examples

1. **News site homepage**:  
   - TTL: 3600s, 150 edge PoPs.  
   - Without coalescing: 150 origin requests within 100 ms.  
   - With shield-tier coalescing: only 10 origin fetches, reducing load by 93%.

2. **E-commerce product API**:  
   - TTL: 60s, `stale-while-revalidate: 300`.  
   - Database slows, revalidation takes 5s.  
   - Users still get 50 ms edge responses using slightly stale content.

3. **Netflix new season launch**:  
   - Prewarms shield tier 1 hour before release via background fetch.  
   - When users flood in, shields already have content, preventing origin overload.

---
# Dynamic Content Caching with Microcaching and Edge Fragments

Dynamic or personalized content is traditionally difficult to cache because every user may see different data. However, modern CDN techniques allow **significant offload** from origin servers using **microcaching**, **fragment caching**, and **edge rendering**.



## 1. Microcaching

- **What it is**: Caching dynamic responses for very short periods, typically **1–30 seconds**.
- **How it works**:
  - Even dynamic pages like a news homepage are cached briefly at the edge.
  - Requests during the TTL window hit the cache instead of the origin.
- **Benefits**:
  - During traffic spikes, the origin load drops **80–95%**.
  - Example:  
    - News homepage regenerates every 10 seconds.  
    - 10,000 requests per second arrive.  
    - With a 10-second TTL, only **100 requests** (1 per PoP per TTL window) hit origin; the rest are served from cache.

- **Revalidation**:
  - Using **ETag** headers, unchanged content returns HTTP 304 (headers only), reducing payload from MBs to KBs while keeping frequent refreshes.



## 2. Fragment Caching (Edge-Side Includes / ESI)

- **Concept**: Split pages into **cacheable** and **personalized** parts.
  - Static parts: layout, navigation, images, reviews → cached long-term at CDN.
  - Dynamic parts: cart, username, recommendations → fetched via API from origin or fast backend.
  
- **Benefits**:
  - **90–95% of page bytes** are served from CDN.
  - Personalized content still loads quickly.
  - Example: Amazon product pages:
    - Static product details cached at edge for days.
    - “Recommended for you” or cart info fetched via API client-side.
    - Sub-100 millisecond page loads globally with high byte hit ratios.



## 3. Edge Rendering

- **Definition**: Run dynamic logic at CDN PoPs using **serverless platforms** like Cloudflare Workers or AWS Lambda@Edge.
- **How it works**:
  - Aggregates data from multiple backend APIs.
  - Generates HTML near the user, reducing latency.
- **Trade-offs**:
  - Latency reduction: **50–150 ms** faster than browser fetching sequentially.
  - Higher cost: **10x–100x more per request** than simple caching.
  - Increased complexity: distributed debugging and monitoring.

- **Best use cases**:
  - High-value or latency-sensitive apps:
    - Personalized financial dashboards.
    - Real-time recommendation engines.



## 4. Combining Techniques

- **Strategy**: Use microcaching + fragment caching + selective edge rendering.
- **Effectiveness**:
  - Can cache **70–90%** of traffic that would normally bypass the CDN.
  - Example: News site:
    - Microcache homepage for 10 seconds.
    - Long-cache static assets (images, CSS, JS) for 1 year.
    - Fetch user session via API separately.



## 💡 Key Takeaways

- **Microcaching** reduces origin load 80–95% during spikes; 5-second TTL can drop origin requests from 10,000/sec to 100/sec.
- **Fragment caching** separates static vs dynamic content; 90–95% of bytes served from CDN, personalized fragments from origin/API.
- **Amazon product pages** use long TTL caching for static content and API calls for recommendations, achieving sub-100ms loads and 85%+ byte hit ratios.
- **Edge rendering** moves dynamic logic closer to users, reducing latency but increasing cost and complexity.
- **ETag-based revalidation** ensures frequent updates with minimal payload.
- Combining approaches lets CDNs serve most traffic efficiently, even for highly dynamic content.



## 📌 Examples

1. **Breaking news homepage**:
   - TTL: 5 seconds, 200 edge PoPs globally.
   - Origin serves **200 requests per 5 seconds** instead of 12,000, a **99.7% reduction**.

2. **E-commerce product pages**:
   - Static HTML/images cached 7 days with fingerprinted URLs.
   - User-specific cart fetched via JavaScript API.
   - Page loads in 80 ms with **92% byte hit ratio**.

3. **Financial dashboard**:
   - Cloudflare Workers aggregate 3 backend APIs at edge.
   - Personalized HTML rendered in 120 ms vs 400 ms if browser fetched sequentially across continents.

---
# CDN Failure Modes: Fragmentation, Poisoning, and Negative Caching

Caching in a CDN can greatly improve performance, but if misconfigured, it can also **cause performance drops, data leaks, or amplified outages**. Understanding common failure modes helps design safer, more reliable systems.



## 1. Cache Key Fragmentation

- **What it is**: Happens when too many dimensions are included in a cache key, creating **thousands of variants** for a single URL.
- **Examples**:
  - Full **User-Agent header** → every browser version, OS, and device creates separate cache entries.
  - **Accept-Language** without normalization → en-US, en-GB, en-AU treated as separate variants.
- **Impact**:
  - Lowers cache hit ratios (90% → below 40%).
  - Increases memory churn and frequent evictions.
- **Best practices**:
  - Whitelist only essential headers.
  - Normalize values to coarse categories (e.g., all English locales → "en"; all mobile User-Agents → "mobile").
  - Strip unnecessary query parameters (like tracking tokens).



## 2. Cache Poisoning & Privacy Leaks

- **What it is**: When user-controlled inputs end up in cache keys or headers, attackers can inject content served to others.
- **Examples**:
  - Query parameters with user IDs or session tokens included in cache key.
  - Missing **Vary: Accept-Encoding** → clients that don’t support gzip get compressed content.
  - A major site once cached personalized pages without varying on cookies, exposing one user's data to others until cache expiry.
- **Mitigations**:
  - Use strict cache key whitelists.
  - Never include sensitive user identifiers in shared caches.
  - Always set correct **Vary headers**.
  - Test caches with multiple client configurations before rollout.



## 3. Negative Caching of Errors

- **What it is**: Caching HTTP errors (500, 404) can **lock in failures** or worsen outages.
- **Scenarios**:
  - Long TTL on errors → a short origin outage becomes visible to users for the cache duration.
  - No error caching → CDN repeatedly hits origin, amplifying the problem.
- **Best practices**:
  - Use short TTLs for errors (1–30 seconds).
  - Enable **stale-if-error** → serve last-known-good content when origin is unhealthy.
  - Implement **circuit breakers** → stop fetching after sustained errors (e.g., 10 consecutive 500s).
- **Benefits**:
  - Smooths traffic to origin during incidents.
  - Maintains availability even with slightly outdated content.



## 4. Range Request Pathologies

- **Problem**: Arbitrary byte-range requests can bypass caching or explode cache memory:
  - Fetch full file for each partial request.
  - Cache every unique byte range separately.
- **Mitigation**:
  - Use fixed-size slice caching (e.g., 1 MB chunks).
  - Normalize range requests to reduce cache fragmentation.



## 💡 Key Takeaways

- **Cache key fragmentation**: Too many variants (full User-Agent, unnormalized Accept-Language) drop hit ratios and increase memory churn.
- **Cache poisoning**: Including user-controlled data can expose content to other users; always whitelist keys and set correct Vary headers.
- **Negative caching**: Long TTLs on errors lock in failures; short TTL + stale-if-error + circuit breakers maintain availability.
- **Range requests**: Can cause full-file origin fetches or memory explosion; mitigate with slice caching and normalization.



## 📌 Examples

1. **User-Agent fragmentation**:
   - E-commerce site included full User-Agent in cache key.
   - Result: 3,000 variants for homepage, hit ratio dropped to 35%, origin load tripled.
   - Fix: Simplified key to device class (desktop, mobile, tablet).

2. **Long error caching**:
   - Media site cached 404 responses with 600-second TTL during a deployment glitch.
   - Users saw missing images for 10 minutes after the bug was fixed.

3. **Stale-if-error in action**:
   - Streaming service used 10-second error TTL and 3600-second stale window.
   - During a 5-minute database outage returning 500s, users continued streaming cached segments (up to 1 hour old) with zero failed requests.

---

# Cache Stampede (Dogpile Effect) Explained

Cache stampede, also known as the **dogpile effect**, is a critical problem in caching systems where many clients simultaneously miss the same cache key and all try to fetch or recompute the underlying data at once. This sudden surge can overwhelm the origin database or service, causing latency spikes, errors, and potentially cascading failures.

## 1. Why Cache Stampede Happens

- **Triggers**:
  - **TTL expiration**: Cached items expire at the same moment.
  - **Mass invalidation**: Manual or automated cache purges.
  - **Cold cache**: Cache is empty after server restarts or deployments.
- **Mechanism**:
  - Thousands of application servers detect a miss at the same time.
  - Each server sends its own origin request.
  - Origin, designed for normal load, suddenly receives an enormous number of concurrent requests.

## 2. Severity Factors

- **Popularity of the key**: The hotter the key (more requests per second), the worse the stampede.
- **TTL configuration**:
  - Short TTL → frequent expirations → more frequent stampedes.
  - Long TTL → less frequent expirations, but data may become stale.
- **Example scenario**:
  - A hot key serving **20,000 requests per second** with a 5-minute TTL expires.
  - Origin designed for 100 QPS suddenly faces **20,000 QPS**, causing overload.

| Time       | Event                        | Requests/Second | Origin QPS  | Latency   | Errors   |
|--|-|-||--|-|
| T=0       | Hot key cached                | 20,000         | 0          | 10 ms     | 0%       |
| T=300s    | TTL expires → stampede        | 20,000         | 20,000     | 5000 ms   | 40%+     |

- **Root cause**: **Synchronization** — identical TTLs across servers make cache entries expire simultaneously, triggering simultaneous misses.

## 3. Real-World Consequences

- **Database overload**: Connection pools are exhausted, queries queue up, threads saturate.
- **User impact**: Response times jump from milliseconds to seconds; timeouts occur.
- **Cascading failures**: Downstream systems can also be impacted due to overload.

**Historical example**:
- **Facebook 2010 outage**: Lasted 4 hours due to dogpiling and retry storms that amplified cascading failures across backend components.

## 4. Important Considerations

- Popular keys create catastrophic stampedes if TTL expires.
- Cold cache events (server restarts, deployments) can trigger simultaneous misses on all keys, multiplying the problem.
- Balancing TTL is tricky:
  - Short TTLs → frequent stampedes.
  - Long TTLs → stale data.
- High-traffic scenarios make each stampede event potentially devastating.

## 5. Key Takeaways

- Hot key at **20,000 RPS with 5-minute TTL** can instantly generate 20,000 origin requests, spiking load from baseline to extreme.
- **Synchronization** across servers is the primary cause: identical TTLs make all nodes expire at the same time.
- Origins designed for steady 100 QPS cannot handle sudden 20,000 QPS bursts.
- **Cold cache scenarios** are especially dangerous because multiple keys expire at once.
- TTL tuning must balance frequency of stampedes vs data staleness.

## 6. Examples

1. **Homepage trending posts**:
   - Key serves 50,000 RPS.
   - TTL expiry triggers database pool exhaustion (200 connections), causing 30+ second request timeouts.

2. **Reddit breaking news**:
   - Popular post cache expires during traffic surge from 10,000 → 100,000 concurrent users.
   - Database aggregation queries queue for 45+ seconds instead of normal 200 ms.

3. **E-commerce flash sale**:
   - Product inventory key at 15,000 RPS expires at sale start.
   - Database receives 15,000 concurrent `SELECT FOR UPDATE` queries.
   - Lock contention blocks updates, causing lost sales.

---
# Per-Key Request Collapsing with Leases and Mutexes

Per-key request collapsing (also called **lease-based** or **mutex-based cache refresh**) is a technique to prevent cache stampedes by ensuring that **only one request recomputes a cache key at a time**. Other concurrent requests either wait for the computation to finish or receive slightly stale data.



## 1. How It Works

1. **Cache miss or expiry**:
   - The first request detects that the cache is missing or expired.
   - It acquires a **lease** (a temporary exclusive lock with a unique token) for that key.

2. **Lease holder**:
   - Becomes the only request allowed to recompute and update the cache for that key.

3. **Follower requests**:
   - Requests that arrive while the lease is held have two options:
     - **Wait** for the lease holder to finish (with timeout/backoff).
     - **Serve stale content** immediately if **Stale-While-Revalidate (SWR)** is enabled.

4. **Fencing tokens**:
   - Each lease includes a **monotonically increasing token**.
   - Only the current lease holder can write to the cache.
   - Prevents **late or stale writes** from previous holders.

**Diagram Example**:

| Request | Action |
||--|
| A (First) | Acquires lease #42 → fetches origin (200ms) |
| B, C, D (Followers) | Lease held → wait 200ms **or** serve stale |
| Cache Write | A writes with token #42 → accepted<br>Old token #41 → rejected |



## 2. Key Implementation Considerations

- **Lock TTL (time-to-live)**:
  - Must exceed typical recompute time.
  - Should be short enough to recover if the lease holder crashes.
  - Example: If P99 recompute latency is 200ms, set lock TTL to 500–600ms.

- **Fencing tokens**:
  - Avoid **lost updates** by allowing writes only from the current lease holder.
  - Ensures stale or delayed writes are rejected.

- **Follower backoff**:
  - Implement **exponential backoff with jitter** (e.g., 10ms → 20ms → 40ms → 80ms) to prevent retry storms.

- **Crash recovery**:
  - If a lease holder crashes, the lock automatically expires, allowing a new request to acquire the lease.



## 3. Production Impact

- **Dramatic reduction in origin load**:
  - Hot key at 20,000 RPS:
    - Without collapsing: 20,000 origin requests.
    - With collapsing: **1 origin request**; 19,999 followers either wait ~200ms or get stale data.
- **Meta example**:
  - Millions of requests per second handled safely.
  - Prevents hot key stampedes that would otherwise destabilize the system.



## 4. Key Takeaways

- **Massive load reduction**: Collapsing millions of hot-key requests reduces origin QPS from thousands to 1.
- **Lock TTL tuning**: Set to 2–3× P99 recompute latency (e.g., 500ms TTL for 200ms recompute) for safety and efficiency.
- **Fencing tokens**: Ensure only the current lease holder can write; prevent stale updates.
- **Follower handling**: Implement exponential backoff with jitter to avoid retry storms.
- **Crash scenarios**: Short TTLs prevent stuck locks; too short may cause duplicate recomputation.



## 5. Examples

1. **Meta production**:
   - Hot user profile key at **500,000 RPS**.
   - One lease holder queries database; **499,999 followers** get stale profile from cache in 2ms instead of waiting 150ms for DB.

2. **Go microservice using Redis**:
   - Use `SET NX` + `EXPIRE` for lease.
   - First writer sets `'refresh:user:12345'` with 500ms TTL.
   - Followers check key: either wait 50ms and retry or read stale content from `'stale:user:12345'`.

3. **E-commerce product page**:
   - 30,000 RPS for a product detail page.
   - Lease holder refreshes inventory, pricing, and reviews (3 DB queries, 180ms total).
   - 5,400 follower requests either wait or get stale data.
   - Prevents **16,200 database queries** (3 queries × 5,400 requests).



Per-key request collapsing is a **critical technique** for high-traffic systems, allowing hot keys to scale safely without overwhelming origins while maintaining fast response times for users.
---
# Stale-While-Revalidate (SWR) and Soft vs Hard TTL

Stale-While-Revalidate (SWR) and Stale-If-Error (SIE) are widely used caching patterns at CDN and application scale. They **separate user-facing latency from origin fetch latency**, allowing high traffic systems to serve requests quickly even while refreshing data in the background.



## 1. Core Concept

- **Dual expiration**:
  - **Soft TTL**: When this expires, cached content is considered *stale but still serveable*.
  - **Hard TTL**: Absolute expiration; after this, content must be fetched fresh from origin.

- **Behavior after soft TTL expires**:
  - CDN immediately serves **stale content** to users (milliseconds latency).
  - Triggers **background refresh** to update the cache asynchronously.
  - Decouples user response times from potentially slow origin fetches.

- **SIE extension**:
  - If background refresh fails (origin timeout or 5xx errors), continue serving stale content until hard TTL.
  - Prevents errors from reaching users during temporary origin issues.



## 2. How It Works (Example Timeline)

| Time | State | Behavior | Latency | Origin Load |
||-||--|-|
| 0–300s | Fresh period | Cache serves up-to-date content | 5ms | 0 QPS |
| 300–600s | Stale-While-Revalidate | Serve stale immediately; refresh in background | 5ms | 1 QPS (background) |
| 600s+ | Hard TTL exceeded | Must fetch fresh; no stale allowed | Depends on origin | Full origin fetch |

**Example**:  
Hot key serving **50,000 RPS** with 5 min soft TTL and 10 min hard TTL:
- At soft TTL expiry: all 50,000 requests immediately get stale content at 5ms.
- Only **1 request** triggers a background refresh.
- Origin load drops from 50,000 QPS to 1 QPS.



## 3. Benefits

- **Dramatic latency reduction**:
  - P50 latency stays ~5ms during refresh instead of jumping to 200–500ms for origin fetch.
  - Tail latency (P99) is also greatly reduced.

- **Availability improvement**:
  - SIE serves stale content during origin outages, preventing user-facing errors.
  - Helps systems survive database or service failures without propagating 500s.

- **Origin load smoothing**:
  - Background refresh creates minimal additional load (e.g., 1 QPS per hot key).



## 4. Tuning Considerations

- **Soft TTL**: Controls how long stale data can be served.
  - Typical range: 30 seconds to 5 minutes depending on tolerance for staleness.
- **Hard TTL**: Maximum stale period; allows system to absorb temporary failures.
  - Usually 2–3× soft TTL.
- **Tradeoffs**:
  - Highly dynamic data like **account balances** or **inventory** may not use SWR due to consistency requirements.
  - Content feeds, user profiles, or recommendations can tolerate minutes of staleness for much faster response times.

- **Write amplification**:
  - Each hot key refresh triggers a background origin fetch.
  - Example: 1,000 hot keys refreshing every 5 minutes → ~3.3 QPS extra load on origin.



## 5. Key Takeaways

- SWR allows CDNs to serve **hundreds of thousands of requests per second per edge** while background refresh keeps data up-to-date.
- Hot keys see **near-zero latency (P50/P99) even during cache refresh**.
- Soft TTL sets the staleness window; hard TTL sets absolute freshness limit.
- SIE prevents temporary origin errors from reaching users.
- Proper tuning balances freshness, latency, and origin load.



## 6. Practical Examples

1. **Netflix CDN**:
   - Popular video metadata (title, thumbnail, description) uses **2 min soft TTL, 10 min hard TTL**.
   - During 5 min origin degradation, edges continue serving stale metadata to millions of users **with zero visible errors**.

2. **Social media timeline**:
   - User home feed at 20,000 RPS with **1 min soft TTL, 5 min hard TTL**.
   - New posts appear after cache refresh (T=60s), P99 latency remains 8ms instead of spiking to 300ms.

3. **HTTP Cache-Control header**:
   - Example: `Cache-Control: max-age=300, stale-while-revalidate=300, stale-if-error=600`
     - Soft TTL = 5 min
     - Serve stale during refresh = 5 min
     - Serve stale during errors = 10 min

---
# Probabilistic Early Refresh and TTL Jitter

When many cache instances share the same key, **deterministic TTLs can create synchronized spikes**, overwhelming the origin server. Probabilistic early refresh and TTL jitter are techniques to **smooth cache refreshes over time**, preventing these spikes.



## 1. The Problem: Synchronized Expiration

- Suppose **1,000 application servers** cache the same key with a **300-second TTL**.
- At T = 300 seconds, all 1,000 servers see the key as expired **simultaneously**.
- Each server sends a request to the origin at the same time, creating a huge load spike.
- Example impact:
  - 10,000 RPS key with 1,000 cache instances → 10,000 origin requests in milliseconds.
  - This can trigger latency spikes, connection exhaustion, or cascading failures.



## 2. Probabilistic Early Refresh

- Introduces **randomized pre-expiration refresh**.
- As a cached entry nears its TTL, each access has a **growing chance** of triggering a refresh **before expiration**.
- Common formula:

refresh_probability = (current_time - cache_time / TTL) ** beta


- **Beta parameter** usually between 1 and 2:
  - Beta = 1 → aggressive early refresh, keeps data fresher.
  - Beta = 2 → conservative, reduces extra origin load.
- Example:
  - At 80% of TTL elapsed → 5% chance of refresh.
  - At 95% of TTL elapsed → 40% chance of refresh.
- Result: refreshes are **spread across the final portion of TTL**, not all at once.



## 3. TTL Jitter

- Adds **random variation to TTL** itself.
- Example: TTL = 300 ± random(0–60) seconds → actual TTL varies from 240 to 360 seconds.
- Even without probabilistic refresh, TTL jitter prevents all cache instances from expiring simultaneously.
- Especially useful during **deployments or cold starts** when many cache nodes start fresh at the same time.



## 4. Combined Effect

- Using **probabilistic early refresh + TTL jitter**, origin load spikes are smoothed into a gentle ramp.
- Example:
  - 10,000 RPS key across 1,000 cache instances.
  - Without mitigation: 10,000 origin requests in milliseconds.
  - With jitter + probabilistic refresh: ~166 requests per second over 60 seconds → **60× reduction in peak load**.



## 5. Tuning Considerations

- **Balance freshness vs write amplification**:
  - Aggressive early refresh (low beta) → fresher data, higher origin load.
  - Conservative refresh (high beta, small jitter) → less load, slightly stale data.
- Recommended practical settings:
  - Beta ≈ 1.5
  - Jitter ≈ 10–20% of TTL
  - Example: TTL = 300 seconds → jittered TTL 270–330 seconds, refresh begins 30–60 seconds before expiry.



## 6. Key Takeaways

- Deterministic TTLs cause synchronized cache expirations, creating **origin stampedes**.
- **Probabilistic early refresh** spreads refresh work over final TTL period using a probability formula.
- **TTL jitter** randomizes expiration, preventing fleet-wide synchronization.
- Combined, they **transform large, instantaneous origin spikes into smooth ramps**, dramatically reducing peak load.
- Critical for **rolling deployments, cold starts, and high-RPS keys**.
- Tuning involves trade-offs:
  - Aggressive early refresh → fresher cache, higher origin load.
  - Conservative settings → reduced origin load, more staleness.



## 7. Examples

1. **Microservice user sessions**:
   - 500 instances caching sessions with 300s TTL + 15% jitter (255–345s), beta = 1.5.
   - During rolling restart, cache refreshes are staggered over 10 minutes, preventing fleet-wide stampedes.

2. **Reddit comment cache**:
   - 60,000 RPS across 2,000 instances.
   - Without jitter → 120,000 origin requests every 5 min.
   - With 20% jitter + beta = 1.2 → refreshes spread over 90 seconds → ~1,333 QPS, peak reduced 90×.

3. **Python implementation**:

```python
import random, time

# Apply TTL jitter
ttl = base_ttl * (1 + random.uniform(-0.1, 0.1))

# On cache read
age = time.time() - cached_time
refresh_prob = (age / ttl) ** 1.5

if random.random() < refresh_prob:
    trigger_refresh()
```
Spreads refreshes across the last 20–30% of TTL window, reducing synchronized origin hits.

---

# Failure Modes in Cache Stampede Mitigation: Lock Leakage, Cold Cache, and Hot Key Attacks

Even with advanced cache stampede protections, certain scenarios can still cause problems. Understanding **lock leakage, cold cache events, and hot key attacks** is crucial to designing resilient systems.



## 1. Lock Leakage

**What it is:**  
Lock leakage happens when a lease holder crashes, hangs, or loses network connectivity **after acquiring a per-key lock** but before completing the cache refresh.

**Consequences:**

- **Too long TTL:** If lock TTL is set conservatively (e.g., 5 seconds for a typical 200ms refresh), all following requests wait unnecessarily for the lock, causing latency spikes.
- **Too short TTL:** If TTL is too aggressive (e.g., 150ms for a 200ms refresh), the lock may expire before completion, allowing multiple requests to recompute the same key, wasting resources and causing write conflicts.

**Solutions:**

- **Fencing tokens:** Assign a **monotonic version number** to each lease. Only the current lease holder can write to the cache; late writes are rejected.
- **Backup writers:** Followers wait for lock TTL, then attempt a new lease if the original holder fails.
- **Jittered exponential backoff:** Followers retry with delays (e.g., 10ms, 20ms, 40ms) to avoid synchronized retry storms.



## 2. Cold Cache Scenarios

**What it is:**  
After server restarts, deployments, or cache failures, all keys are missing at once. This creates a massive, synchronized stampede as every request misses the cache.

**Impact:**

- Example: 1,000 cache instances restart → millions of simultaneous origin requests in seconds.

**Mitigation Strategies:**

1. **Cache warming:** Preload critical hot keys from origin or backup cache before serving traffic.
2. **Progressive traffic ramping:** Slowly increase traffic over 5–10 minutes instead of sending full load immediately.
3. **Request shedding with QoS:** Drop low-priority requests (e.g., background analytics) under extreme load while keeping high-priority user requests intact.
4. **Stale While Revalidate (SWR) with persistent cache:** Use Redis or disk-based cache that survives restarts to serve stale data temporarily.



## 3. Hot Key Attacks and Viral Content

**What it is:**  
A single key can suddenly receive a huge spike in requests, either due to malicious activity or viral content. Attackers may also force cache misses with varying query parameters.

**Impact:**

- Example: A viral post jumps from 100 RPS to 100,000 RPS in seconds.

**Defenses:**

- **Per-key concurrency caps:** Limit to 1 in-flight refresh per key.
- **Origin rate limiting:** Token bucket or similar mechanism to cap refresh QPS (e.g., 1,000 QPS for origin).
- **Serve stale or fallback content:** During extreme load, continue serving stale data or default values.
- **Hot key detection:** Monitor request rates per key and:
  - Extend TTLs for high-traffic keys.
  - Route refreshes to dedicated workers.
- **Replication:** Keep multiple cached copies of critical keys to increase hit parallelism without stressing origin.



## 4. Other Failure Considerations

- **Negative cache pathology:** Caching 404 responses with long TTL can prevent stampedes but persist errors longer than needed. Mitigation: use short negative TTL (5–10s) and invalidate on write.
- **Thundering retry storms:** If lock acquisition fails, followers must retry with exponential backoff and jitter to prevent synchronized retries.



## 5. Key Takeaways

- **Lock leakage:** Crash or hang can block refresh for entire TTL. Fencing tokens prevent late writes. Backup writers with jittered retries mitigate stuck locks.
- **Cold cache on restart:** Missing keys across fleet → massive origin request surge. Mitigate with warming, traffic ramp, QoS prioritization, and SWR fallback.
- **Hot key attacks or viral spikes:** Limit concurrency, rate-limit refreshes, serve stale/fallback content, detect hot keys, and optionally replicate cache.
- **Negative caching:** Use short TTLs to prevent stale error propagation.
- **Exponential backoff for retries:** Prevents thundering retry storms after lock failures.



## 6. Examples

1. **Lock leakage incident:**  
   - Lease holder crashes during 500ms database query. Lock TTL = 2s → 40,000 queued requests, causing timeouts.  
   - Solution: reduce lock TTL to 800ms, add fencing tokens to reject late writes.

2. **Reddit breaking news:**  
   - Popular post jumps from 500 RPS → 80,000 RPS in 30s.  
   - Per-key concurrency cap limits refresh to 1 in-flight. Remaining 79,999 RPS served stale.  
   - Origin load remains 1 QPS. TTL extended from 2 → 10 minutes.

3. **E-commerce rolling restart:**  
   - 500 cache instances restart over 5 minutes. Without warming → 100 million origin requests.  
   - With warming (preload top 1,000 hot keys) and 10-minute traffic ramp → origin load stays below 5,000 QPS.

---
# Production Implementation: Combining Leases, SWR, and Observability

Building a **robust cache system** in production requires layering multiple techniques and monitoring them carefully. This ensures low latency, prevents stampedes, and protects the origin during spikes.



## 1. Core Techniques

A strong production cache combines several strategies:

- **Per-key request collapsing (leases):** Only one request refreshes a key while others wait or receive stale content.
- **Stale While Revalidate (SWR) & Stale If Error (SIE):** Serve stale content immediately during refresh or origin failure, keeping latency low.
- **Probabilistic early refresh with TTL jitter:** Spreads refreshes across time to avoid synchronized spikes.
- **Backpressure & concurrency limits:** Protects the origin from being overwhelmed during traffic surges.
- **Hot key detection:** Applies specialized handling for keys with extremely high request rates.

**How they work together:**

- Leases prevent duplicate refreshes.  
- SWR maintains low user-facing latency during refresh.  
- Early refresh and TTL jitter distribute load evenly.  
- Backpressure limits origin QPS during emergencies.  

**Example:** Meta uses leases in Memcache combined with application-level SWR to manage millions of cache operations per second across thousands of hot keys.



## 2. Configuration Guidelines

Cache settings depend on **key popularity**:

| Key Type | RPS Range | Soft TTL | Hard TTL | Lock TTL | Notes |
|-|--|-|-|-|-|
| Hot      | >10,000   | 30–60s   | 5–10min  | 500–800ms | Short soft TTL keeps data fresh; long hard TTL absorbs errors. |
| Medium   | 100–1,000 | 2–5min   | 10–15min | 500–800ms | Longer soft TTL reduces refresh frequency. |
| Cold     | <10       | 10+min   | 20+min   | 500–800ms | Minimal refresh overhead. |

**Universal Settings:**

- TTL jitter: 10–20% of base TTL.  
- Probabilistic early refresh: beta = 1.5.  
- Per-key concurrency: 1 refresh in-flight.  
- Global refresh concurrency: cap based on origin capacity (e.g., if origin handles 1,000 QPS, allow only 500 concurrent refreshes).  



## 3. Observability Requirements

**Metrics to track per key:**

- **Hit rate:** % requests served from cache.  
- **Soft hit rate:** % served stale via SWR.  
- **Miss rate:** % cache misses.  
- **Refresh latency:** P50, P95, P99.  
- **Lock contention rate:** % lease acquisition failures.  
- **Refresh error rate:** % failed refreshes.  
- **Staleness duration:** Time requests are served stale before a successful refresh.

**Aggregate metrics by key tier:**

- Hot, warm, and cold keys.

**Alerts and troubleshooting:**

- Drop in hit rate → mass invalidation or TTL misconfiguration.  
- Spike in lock timeouts → crashed or slow lease holders.  
- Elevated refresh latency → origin degradation.  
- Prolonged staleness → SIE fallback may be misconfigured.

**Distributed tracing:** Correlates user requests with cache operations and origin calls for faster root cause analysis.



## 4. Key Takeaways

- Leases + SWR allow millions of ops/sec while serving **only one refresh per hot key**; followers see stale content at cache-hit latency.  
- Hot key config (10k+ RPS): 30–60s soft TTL, 5–10min hard TTL, 500–800ms lock TTL, beta = 1.5, 15% jitter, 1 per-key concurrency.  
- Global refresh concurrency cap prevents origin overload.  
- Observability is essential: track hit rates, refresh latency, lock contention, staleness, and alert on anomalies.  
- Tiered configuration: hot keys get short TTLs for freshness, cold keys get long TTLs to minimize refresh cost.  
- Tracing helps correlate failures: high lock timeouts + high latency → slow origin; high refresh errors + normal latency → origin returning 5xx errors.



## 5. Examples

1. **Social Media User Profile (Hot Key)**  
   - 50k RPS, 45s soft TTL, 8min hard TTL, 600ms lock TTL.  
   - Lease holder refreshes in 180ms P99; 49,999 followers served stale at 6ms P99.  
   - Origin load: 1 refresh per 45s = 0.022 QPS instead of 50,000 QPS.

2. **Observability Metrics**  
   - Key `user:profile:12345`:  
     - Hit rate: 99.2%  
     - Soft hit rate: 0.6% (served stale)  
     - Miss rate: 0.2%  
     - Refresh P99 latency: 180ms  
     - Lock contention: 0.05%  
     - Staleness P99: 220ms  
   - Confirms SWR working; almost zero lock contention.

3. **E-commerce Product Catalog**  
   - 5,000 products, RPS varies 10 → 30,000.  
   - Hot (top 100, >5k RPS): 60s soft TTL  
   - Warm (next 900, 100–5k RPS): 4min soft TTL  
   - Cold (remaining 4,000, <100 RPS): 15min soft TTL  
   - Total refresh load:  
     ```
     100×(1/60) + 900×(1/240) + 4000×(1/900) ≈ 9.86 QPS
     ```  
   - Well within origin capacity.
---
# Blog 

https://blog.bytebytego.com/p/how-uber-serves-over-150-million?utm_source=post-email-title&publication_id=817132&post_id=183290309&utm_campaign=email-post-title&isFreemail=true&r=2vphz&triedRedirect=true&utm_medium=email

# How Uber Serves 150+ Million Reads per Second  
### (Integrated Cache Architecture – ByteByteGo Summary)

## Overview

Uber operates at massive scale, serving **over 150 million reads per second** across its platform. To achieve this with **low latency** and **strong consistency**, Uber built a sophisticated caching system called **CacheFront**, sitting in front of its primary storage system.

This document summarizes the key architectural ideas, challenges, and solutions behind Uber’s high-performance read infrastructure.

---

## Why Caching Is Critical at Uber Scale

Uber’s applications (ride matching, trip history, driver status, pricing, etc.) are **read-heavy** and **latency-sensitive**.

### Problems with Direct Database Reads
- Databases cannot handle extreme read volumes efficiently.
- High latency impacts real-time user experience.
- Scaling databases for reads is expensive.

### Solution
Introduce a **highly optimized in-memory cache** that serves most read requests without touching the database.

---

## High-Level Architecture

Uber’s read path consists of **three major layers**:

Client
↓
Query Engine (Stateless Services)
↓
CacheFront (Redis-based cache)
↓
Docstore (MySQL clusters)


### 1. Query Engine
- Stateless application services.
- Receives read requests from clients.
- Delegates data access to CacheFront.

### 2. CacheFront
- Primary caching layer.
- Checks Redis first:
  - **Cache hit** → return data immediately.
  - **Cache miss** → fetch from MySQL, populate cache, return data.
- Achieves cache hit rates of **99.9%+**.

### 3. Storage Engine (Docstore)
- Backed by MySQL.
- Source of truth for all persistent data.

---

## Read Path Flow

1. Client sends read request.
2. Query engine forwards request to CacheFront.
3. CacheFront:
   - Returns cached value if present.
   - Otherwise fetches from MySQL and caches the result.
4. Response returned to client with very low latency.

---

## The Hard Part: Cache Invalidation

Caching reads is easy. **Keeping cached data correct is hard.**

### Why Invalidation Is Difficult
- Data updates can make cached values stale.
- Uber supports:
  - **Point writes** (single known row updates).
  - **Conditional writes** (multiple rows affected, unknown ahead of time).

---

## Original Approach: Asynchronous Invalidation

Uber initially relied on:
- **Flux** (a CDC system tailing MySQL binlogs).
- TTL-based cache expiration.

### Problems
- CDC-based invalidation is **eventually consistent**.
- Cache entries could remain stale until:
  - Flux processes the change, or
  - TTL expires.

This was insufficient for strict consistency requirements.

---

## Key Innovations for Strong Consistency

Uber introduced **two major improvements**.

---

## 1. Soft Deletes + Monotonic Timestamps

### What Changed
- Hard deletes replaced with **soft deletes**.
- Every write transaction assigned a **monotonically increasing timestamp**.

### Benefits
- Uber can precisely determine **which rows changed** during a transaction.
- Enables accurate cache key invalidation.

---

## 2. Synchronous Cache Invalidation

### New Write Path
1. Write request updates MySQL.
2. Modified keys are identified during the transaction.
3. CacheFront **synchronously invalidates Redis entries** before completing the write.

This guarantees:
- **Read-your-own-writes**
- Minimal stale reads

---

## Hybrid Invalidation Strategy

Uber combines **three mechanisms**:

1. **Synchronous invalidation** (strongest guarantee)
2. **CDC-based invalidation (Flux)** as a fallback
3. **TTL expiration** as a safety net

This layered approach balances:
- Performance
- Reliability
- Consistency

---

## Performance Results

- **150+ million reads per second** during peak traffic.
- Cache hit rates frequently exceed **99.9%**.
- Strong consistency with minimal added write latency.

---

## Key Takeaways

- Massive scale requires aggressive caching.
- Cache invalidation is the hardest problem in distributed systems.
- Hybrid strategies outperform single-solution designs.
- Strong consistency and high performance **can coexist** with careful engineering.

---

## Lessons You Can Apply

- Use caches aggressively for read-heavy workloads.
- Prefer **synchronous invalidation** when consistency matters.
- Combine TTLs, CDC, and direct invalidation for safety.
- Track write metadata to enable precise cache management.

---

## References

- Uber Engineering Blog
- ByteByteGo – *How Uber Serves Over 150 Million Reads per Second*








