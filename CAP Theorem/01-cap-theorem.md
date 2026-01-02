# CAP Theorem:

Imagine you are running a small chain of neighborhood libraries. You have two locations: one on the East Side and one on the West Side.
To keep things simple, let’s say you only have one rule: if a book’s title is updated at one library, it should be updated at the other so everyone has the same information.
The CAP Theorem is basically a set of rules for what happens when the "phone line" between your two libraries breaks.

## The Three Choices
1. Consistency (The "Same Page" Rule)
Consistency means that every person who asks a library for information gets the exact same, most recent answer.
Example: If I change a book title at the East Side library, the West Side library must know about it immediately before anyone else is allowed to ask.

2. Availability (The "Always Open" Rule)
Availability means that if a customer walks into either library, they will get an answer, even if the library isn't sure it has the most up-to-date info.
Example: The West Side library will tell you the book title they have on file, even if they haven't talked to the East Side library in hours.

The Big Dilemma: The "Broken Phone" Scenario
Imagine the phone line between your East and West libraries is cut. This is a Partition (P). Now, a customer walks into the East Side library and wants to change a book title from "Cats" to "Dogs."

You now have a difficult choice to make:

### Option A: Choose Consistency (CP)
You tell the customer: "I'm sorry, I can't update that title right now because I can't tell the West Side library about the change. To keep our records perfectly synced, I have to refuse your request."

Result: You are Consistent (no one has wrong info), but you are not Available (you turned the customer away).

### Option B: Choose Availability (AP)
You tell the customer: "Sure! I've updated the title to 'Dogs' here." Meanwhile, if someone walks into the West Side library, they are told the title is still "Cats."

Result: You are Available (you answered both customers), but you are not Consistent (the two libraries have different information).

## Why does this matter?
If you are building a banking app, you choose CP because showing an incorrect balance is worse than the app being temporarily down. If you are building a social media feed, you choose AP because it’s better for a user to see an old post than to see a "System Error" page.

---


## CP Systems — Choosing Consistency

### What CP Means

CP systems prioritize **consistency over availability** during partitions.  
If the system cannot guarantee correct data, it prefers to **reject requests** rather than return stale or conflicting results.

---

## How CP Systems Work Internally

Most CP systems rely on:

- **Leader-based replication**
- **Quorum-based consensus protocols** such as **Raft** or **Paxos**

### Write Path

1. A single node is elected as the **leader**
2. All writes go through the leader
3. The leader replicates the write to followers
4. The write is committed only after a **majority (quorum)** acknowledges it

### Example: 5-Node Cluster

- Total nodes: 5
- Majority (quorum): 3
- Leader requires acknowledgments from **at least 2 followers**
- Only then does it return success to the client

This guarantees that committed data cannot be lost during leader changes.

Group A: 3 nodes (majority)
Group B: 2 nodes (minority)


### Behavior

- **Group A**
  - Can elect a leader
  - Continues accepting reads and writes
- **Group B**
  - Cannot form a quorum
  - Rejects writes (often reads as well)
  - Returns errors like "not primary" or "no quorum"

### Why Reject Writes?

If both sides accepted writes, the system would create **diverging histories**, violating consistency.

👉 CP systems intentionally **sacrifice availability** on the minority side to prevent data corruption.

---

## Latency Cost of CP Systems

Consensus requires multiple network round trips.

### Typical Latencies

- **Within a region (1–2ms RTT):**
  - Quorum replication + disk flush
  - ~5–10ms p99 write latency
- **Across regions (50ms RTT):**
  - Multiple acknowledgments
  - ~50–150ms per write

Strong consistency is achieved by paying this latency cost.

---

## CP System Example

### MongoDB Replica Set (CP)

- 3-node cluster → quorum = 2
- 1 node down → cluster continues
- 2 nodes down → writes fail
- Data remains strongly consistent at all times

---

## AP Systems — Choosing Availability

### What AP Means

AP systems prioritize **availability and low latency**, even if replicas temporarily disagree.

They ensure the system continues to respond during failures.

---

## How AP Systems Work Internally

AP systems use **leaderless replication**, inspired by **Amazon Dynamo**.

### Key Concepts

- Data is replicated to **N nodes** (commonly N = 3)
- Clients can talk to **any replica**
- Consistency is controlled via:
  - **W (Write Consistency)**
  - **R (Read Consistency)**

### Common Configuration
N = 3
W = 1
R = 1


- Write succeeds after **one node** acknowledges
- Read returns from **first responding replica**

---

## AP Systems During a Network Partition

### Partition Scenario

Zone 1: reachable
Zone 2: reachable
Zone 3: isolated


### Behavior

- All zones continue accepting reads and writes locally
- Clients experience no errors
- Latency remains low (1–10ms)

⚠️ **Trade-off:**  
Replicas may temporarily hold different versions of the same data.

---

## How AP Systems Resolve Inconsistency

Once the partition heals, replicas reconcile using:

- **Anti-entropy repair**
- **Hinted handoff**
- **Version vectors**
- **Timestamps / Last-Write-Wins**
- **Application-level merge logic**

### Example: Shopping Cart

- User adds item `A` in Zone 1
- Adds item `B` in Zone 3 during partition
- After reconciliation → cart becomes `{A, B}`

Availability is preserved; consistency is eventual.

---

## Latency Benefits of AP Systems

Because no quorum is required on the critical path:

- Writes: **1–2ms**
- Reads: **sub-10ms**
- Scales extremely well for high traffic workloads

---

## AP System Example

### Cassandra (W = 1, R = 1)

- Writes succeed even if most replicas are unreachable
- Reads may be stale
- Conflicts resolved asynchronously
- Ideal for carts, feeds, logs, metrics

---

## Common CAP Misconception

🚨 **CAP trade-offs apply only during network partitions.**

When the network is healthy:
- Systems can be both highly available and strongly consistent
- The choice matters only during failures

### Example: Google Spanner

- Uses synchronized clocks + Paxos
- Strong consistency
- ~99.999% availability
- Adds ~5–10ms latency for consensus

---

## Visual Summary

### CP System (5 Nodes)

Partition:
Group A: 3 nodes ✓
Group B: 2 nodes ✗

Behavior:
Group A: accepts writes
Group B: rejects writes

Result:
✔ Strong consistency
✖ Reduced availability


---

### AP System (3 Replicas)



Partition:
Zone 1 ✓
Zone 2 ✓
Zone 3 ✓

Behavior:
All zones accept writes locally

Result:
✔ High availability
✖ Temporary inconsistency


---

## Key Takeaways

- CP systems:
  - Use quorum-based consensus
  - Reject writes on minority partitions
  - Strong consistency with higher latency
- AP systems:
  - Use leaderless replication
  - Continue serving traffic during failures
  - Resolve conflicts asynchronously
- CAP trade-offs are about **failure behavior**, not normal operation

---

## When to Use What

| Use Case | Prefer |
|--------|--------|
| Financial transactions | CP |
| Metadata, schemas | CP |
| Shopping carts | AP |
| Metrics, logs | AP |
| User feeds | AP |

---


