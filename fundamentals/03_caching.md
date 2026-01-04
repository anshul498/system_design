# Cache Patterns

## Cache-Aside Pattern (Lazy Loading)

Cache-aside is the **most common caching pattern** you’ll see in real production systems.  
The idea is straightforward:

> **The application decides when to read from cache, when to read from the database, and when to invalidate cached data.**

The cache is helpful, but it is **never the source of truth**.

---

## 1. Big Picture: Who Is in Control?

In cache-aside:
- The **database** owns correctness
- The **application** manages the cache
- The **cache** is only an accelerator

The cache does *not* automatically stay in sync with the database.  
Instead, the application explicitly controls when data enters or leaves the cache.

This design keeps things predictable and debuggable.

---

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

---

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

---

## 4. How Writes Work (The Most Important Rule)

When data changes, follow this order **every time**:

1. **Write to the database**
2. **Delete the cache entry**

Do **not** update the cache directly.

Why?

Because deleting forces the **next reader** to fetch fresh data from the database.

---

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

---

## 6. Why Cache-Aside Scales So Well

Cache-aside allows:
- Independent scaling of cache and database
- Simple failure handling (cache can go down, DB still works)
- Clear ownership of correctness

That’s why companies like **Meta and Netflix** use this pattern at massive scale.

---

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

---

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

---

## 9. Mental Model to Remember

Think of cache-aside like a notebook beside a textbook:

- The **textbook (DB)** is always correct
- The **notebook (cache)** helps you read faster
- If notes are wrong, you throw them away and reread the textbook

You never rewrite the textbook based on the notebook.

---

## 10. Read & Write Flow Summary

### Read Flow
1. Check cache
2. If miss → read database
3. Store in cache with TTL
4. Return result

### Write Flow
1. Write database
2. Delete cache entry

---

## Key Takeaways

- Cache-aside puts the application in full control
- Reads are fast on cache hits, slower on misses
- Writes always go to the database first
- Cache entries are deleted, not updated, on writes
- TTL balances freshness vs database load
- Ideal for read-heavy systems with eventual consistency

---

## One-Line Interview Answer

> **Cache-aside keeps the database as the source of truth, uses cache only to speed up reads, and relies on delete-on-write plus TTLs to manage staleness safely.**

## Read-Through Cache — Let the Cache Do the Work

Read-through caching flips one key responsibility:

> **Instead of the application knowing how to fetch data, the cache knows how to fetch data.**

The application talks only to the cache.  
The cache talks to the database when needed.

This makes the cache a **smart middle layer**, not just a key–value store.

---

## 1. The Core Idea

With read-through caching:
- The app always asks the cache for data
- If the cache already has it → return immediately
- If the cache does *not* have it → the cache itself loads it from the database, stores it, and returns it

From the application’s point of view:
- There is **no “cache miss” logic**
- There is **no database fallback code**

The cache hides all of that complexity.

---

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

---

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

---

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

---

## 5. Why This Matters in Real Life

Imagine a homepage banner read by:
- Mobile apps
- Web apps
- Backend services

When cache expires:
- Cache-aside → every service floods DB
- Read-through → cache fetches once, everyone waits briefly

That short wait (50–200 ms) is far cheaper than a database meltdown.

---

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

---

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

---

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

---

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

---

## 10. Mental Model That Helps

Think of read-through like a **smart receptionist**:

- You always ask the receptionist
- If they know the answer, they reply instantly
- If not, they go find it and remember it for next time
- You never need to know where the answer came from

---

## Key Takeaways

- Applications only talk to cache, never directly to DB
- Cache handles loading data on misses
- Request coalescing prevents database overload
- Refresh-ahead keeps hot data always available
- Cache becomes more complex and more critical
- Best suited for shared platforms and CDN-style systems

---

## One-Line Interview Answer

> **Read-through caching moves miss handling into the cache itself, centralizing logic, preventing thundering herds, and keeping latency predictable at scale.**

## Write-Back Cache (Write-Behind) — Speed First, Safety Second

Write-back caching is all about **making writes feel instant** by delaying durability.

The key idea is simple:

> **The application writes to the cache and gets an immediate “OK”.  
> The cache writes to the database later, in the background.**

This delivers extremely fast write performance — but it comes with real risk.

---

## 1. What Changes Compared to Other Patterns

In write-back:
- The cache is the **first stop** for writes
- The database is updated **asynchronously**
- The application does *not* wait for disk, replication, or commits

So from the user’s perspective:
- The write “succeeds” almost instantly
- Actual durability happens a bit later

This is why write-back is also called **write-behind**.

---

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

---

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

---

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

---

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

---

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

---

## 7. Monitoring Is Mandatory

If you use write-back, you must watch:

- How long writes stay in the buffer
- Flush success rate
- Queue depth growth
- Recovery replay time after restarts

If these metrics drift, **data loss is coming**.

---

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

---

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

---

## Key Takeaways

- Write-back gives the fastest possible write latency
- Cache acknowledges writes before DB durability
- Batching massively reduces database load
- There is a real risk of data loss on cache failure
- Production systems add WALs, replication, and backpressure
- Suitable only for data that can tolerate loss

---

## One-Line Interview Answer

> **Write-back caching prioritizes write speed by acknowledging writes in memory and persisting later, making it ideal for high-volume, loss-tolerant data but dangerous for transactional workloads.**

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



