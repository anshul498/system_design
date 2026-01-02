CAP Theorem:

Imagine you are running a small chain of neighborhood libraries. You have two locations: one on the East Side and one on the West Side.
To keep things simple, let’s say you only have one rule: if a book’s title is updated at one library, it should be updated at the other so everyone has the same information.
The CAP Theorem is basically a set of rules for what happens when the "phone line" between your two libraries breaks.

  The Three Choices
1. Consistency (The "Same Page" Rule)
Consistency means that every person who asks a library for information gets the exact same, most recent answer.
Example: If I change a book title at the East Side library, the West Side library must know about it immediately before anyone else is allowed to ask.

2. Availability (The "Always Open" Rule)
Availability means that if a customer walks into either library, they will get an answer, even if the library isn't sure it has the most up-to-date info.
Example: The West Side library will tell you the book title they have on file, even if they haven't talked to the East Side library in hours.

The Big Dilemma: The "Broken Phone" Scenario
Imagine the phone line between your East and West libraries is cut. This is a Partition (P). Now, a customer walks into the East Side library and wants to change a book title from "Cats" to "Dogs."

You now have a difficult choice to make:

Option A: Choose Consistency (CP)
You tell the customer: "I'm sorry, I can't update that title right now because I can't tell the West Side library about the change. To keep our records perfectly synced, I have to refuse your request."

Result: You are Consistent (no one has wrong info), but you are not Available (you turned the customer away).

Option B: Choose Availability (AP)
You tell the customer: "Sure! I've updated the title to 'Dogs' here." Meanwhile, if someone walks into the West Side library, they are told the title is still "Cats."

Result: You are Available (you answered both customers), but you are not Consistent (the two libraries have different information).

Why does this matter?
If you are building a banking app, you choose CP because showing an incorrect balance is worse than the app being temporarily down. If you are building a social media feed, you choose AP because it’s better for a user to see an old post than to see a "System Error" page.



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

---

## CP Systems During a Network Partition

### Partition Scenario

