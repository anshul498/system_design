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




