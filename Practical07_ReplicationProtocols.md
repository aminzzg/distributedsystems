# Practical 07: Replication Protocols

CS3524 Distributed Systems

---

### Question 1: 

An online ticketing platform runs a primary-backup database with one primary (P) and three followers (F1, F2, F3). The application makes two types of writes. BUY_TICKET operations must never be lost once acknowledged. LOG_PAGE_VIEW operations record analytics events and can tolerate occasional loss. Read traffic is heavy and currently served only from P.

a) The system uses fully asynchronous replication. A client sends a BUY_TICKET write. The primary applies the write locally and responds OK. 200 ms later the primary crashes before any follower has received the entry. A new primary is elected from F1, F2, F3. Trace what the client sees when they query for their ticket. Explain why the client cannot distinguish this from a completely lost network response.

b) The team switches to fully synchronous replication, requiring all three followers to acknowledge before P responds. F2 is in a different data centre with a noisy link and has a tail latency of around 800 ms. F1 and F3 typically respond in under 5 ms. Describe the impact on write latency. Then describe what happens when F2 is taken offline for maintenance and the operator forgets to remove it from the synchronous set.

c) Explain how semi-synchronous replication addresses both the durability concern from part (a) and the latency concern from part (b). How many copies of an acknowledged write are guaranteed to exist on disk? What does the system do if the synchronous follower itself fails?

d) Propose a design where BUY_TICKET writes use semi-synchronous replication and LOG_PAGE_VIEW writes use fully asynchronous replication. What is the motivation for treating these two write classes differently? What would happen if both were treated the same way, in either direction?

---

### Question 2: 

A team runs a 3-node primary-backup cluster (P, F_a, F_b) using asynchronous replication. They do not use Raft. An external operator script monitors the primary using a 2-second health check. When three consecutive health checks fail, the script promotes a follower.

a) The network link between the operator script and P drops for 7 seconds, but P itself is fine and continues serving clients on its normal client-facing network. The operator script promotes F_a. Describe what goes wrong. Which clients are connecting where? What does each "primary" believe about its own role? What happens when a write to one primary is followed by a read from the other? Name this failure mode.

b) Now suppose P really did crash. Before crashing, P accepted writes W1, W2, W3 from clients. Asynchronous replication delivered W1 and W2 to both F_a and F_b, but W3 had not yet been sent to either follower when P crashed. The operator script promotes F_a. What happens to W3? The client who issued W3 received an OK from P before the crash. Is their write preserved, lost, or in some intermediate state? When will they discover what happened?

c) A third failure mode: F_a is several seconds behind F_b due to a temporary load spike. The operator script promotes F_a anyway because it polls followers in a fixed order. Explain why this is a distinct problem from part (b). What data could be lost?

---

### Question 3: 

A social application uses primary-backup with one primary and four read-replicas. Writes go to the primary. Reads are routed by a load balancer to whichever replica is least loaded. Replication is asynchronous. Typical lag is 100 ms, but during peak hours one or two replicas can lag by 5 to 10 seconds.

a) A user, P, updates their profile bio from "PhD student" to "Postdoc at ETH". The update succeeds. They immediately refresh their profile page. The application queries a read-replica that has not yet received the update. Trace exactly what P sees and explain why, from their perspective, this is indistinguishable from the system having silently dropped their write. Name this anomaly.

b) A second user, M, is browsing P's profile. Their first read goes to Replica R1, which has received the update. They see "Postdoc at ETH". A few seconds later they refreshes. The load balancer routes their request to Replica R2, which is still lagging. They see "PhD student" again. Name this anomaly. Explain in plain language what M perceives about the order of events in the system.

c) The team proposes two fixes. For each, explain which of the two anomalies it addresses, the basic mechanism, and one practical limitation.

1. Sticky sessions: pin each user's connection to a single replica for the lifetime of their session via a cookie.
2. Read-your-writes: after a write, the client receives an opaque token representing the log position of the write. The client includes that token on subsequent reads. Reads are only served by replicas that have caught up to at least that position.

d) Suppose the team implements only sticky sessions. Does this still leave M vulnerable to the anomaly in part (b) under normal operation? Does it still leave P vulnerable to the anomaly in part (a)? Justify each answer.

---

### Question 4: 

A collaborative document editing service operates leaders in three datacentres (London, Tokyo, Sydney). Each datacentre accepts local writes for low latency. Leaders replicate to one another asynchronously. A document has three fields:

- title (a single string)
- tags (a set of strings, additions and removals allowed)
- view_count (an integer that should only ever increase)

a) At time t0, the document has title = "Notes", tags = {draft}, view_count = 12. Concurrently, Alice in London sets title = "Lecture Notes" and Bob in Tokyo sets title = "Lecture 13 Notes". In primary-backup replication, explain why this conflict cannot occur. In multi-leader replication, explain why both writes succeed and are acknowledged before either leader is aware of the other's write. What fundamental property does primary-backup provide that multi-leader gives up?

b) The team must pick a conflict resolution strategy for the title field. They consider three options:

1. Last-write-wins by Lamport timestamp with a deterministic tie-breaker.
2. Detect concurrent writes with vector clocks and return both versions (siblings) to the next client that reads the document.
3. Application-level merge using a custom string-merging routine.

For each option, state what happens to Alice's and Bob's writes from part (a) and identify one user-facing problem.

c) For the tags field, the team considers using an OR-Set CRDT. Without tracing tag bookkeeping in detail, explain why a simple set with set-union as merge would be wrong if Alice removes draft while Bob concurrently adds published. Explain at a high level how the OR-Set correctly preserves both intentions.

d) For view_count, the team uses a single shared integer at each leader with the merge rule "take the maximum". Show with a small concrete example that this loses increments when two leaders independently increment the counter during a partition. State what data structure solves this correctly and explain briefly why it works where the maximum-merge approach fails.

---

### Question 5: 

a) Three replicas (R1, R2, R3) maintain a PN-Counter representing the net number of items in a shared inventory. The counter is structured as two G-Counters: P (for additions) and N (for removals), each indexed by replica id. Initially all entries are zero. The following local operations occur with no synchronisation:

- R1: 4 additions, 1 removal.
- R2: 2 additions, 3 removals.
- R3: 6 additions, 0 removals.

R1 and R3 exchange state and merge. Show the merged P and N vectors and compute the value (sum of P minus sum of N) at R1 and R3 after this merge. Confirm that R2's local view is now stale and explain what would need to happen for it to converge.

b) Two replicas (R_a, R_b) maintain a LWW-Register for a user's display name. Each write attaches a Lamport timestamp. Trace the following sequence and state the final value at each replica after all messages have been delivered:

- t=1: R_a writes "alex" (timestamp 1). This write is replicated to R_b.
- t=2: R_b receives the replication, then writes "alexandra" (compute R_b's Lamport timestamp).
- t=3: R_a writes "al" (compute R_a's Lamport timestamp). R_a has not yet received anything from R_b. This write is concurrent with R_b's write.
- t=4: All replicas exchange state and merge.

Compute the Lamport timestamp for each write. What value do both replicas converge to? At t=3, the user at R_a deliberately shortened their name. From a user intent perspective, was their write preserved or silently discarded? Explain why this is the cost the LWW-Register accepts by design.

c) A student proposes the following "version counter" as a CRDT for tracking the latest revision of a document:

- State at each replica: a single integer version.
- Merge: merge(A, B) = max(A.version, B.version) + 1.

The idea is that after syncing, the merged state always reflects "one version ahead" of whichever replica was more recent. For a valid CRDT, the merge function must be commutative, associative, and idempotent. Show that this merge is not idempotent.

d) Consider a banking application that wants to enforce the invariant that the account balance must never be negative. Explain why no PN-Counter implementation can enforce this invariant in a multi-leader deployment without coordination. Your answer should refer to what the merge function can and cannot see at the moment a local withdrawal is being decided. What kind of protocol must be added to enforce the invariant, and at what cost?

---

### Question 6: Choosing a Replication Strategy

A startup is building a multi-region online learning platform. The system has the following components:

1. User authentication state: login sessions, password hashes. Strong consistency required. A deleted account must not still be able to log in. Read-heavy.
2. Course progress tracking: per-user counts of lessons completed and minutes watched. Read and write heavy. Slight staleness acceptable. Users access from multiple devices and regions.
3. Live discussion forum: students post messages within a course. Each post should be visible to other students within about 1 second. Messages must not be lost, but exact ordering across regions is not critical.
4. Course content (videos, slides): very large objects, almost never changed once published, read constantly from every region.
5. Payment records: each subscription charge must be recorded exactly once, never lost, never duplicated.

a) For each of the five components, recommend one replication strategy. Justify each choice in one or two sentences referring to the workload's consistency, latency, and durability needs.

b) The team initially proposes using a single Raft cluster for everything "for simplicity". Explain two distinct reasons this is a poor design, naming a specific component that suffers under each reason.

c) Course progress tracking is the most contested design choice. One engineer argues for primary-backup with asynchronous followers. Another argues for a multi-leader CRDT approach using appropriate monotonic CRDTs for the progress fields. Compare these on three axes: write latency for a user in a remote region, behaviour when two devices for the same user concurrently update progress while disconnected, and ease of operating the system. Which approach do you prefer and why?

d) Course progress tracking sits near the boundary between the CRDT-friendly world and the consensus-required world. Explain what specific business rule, if added, would push it out of CRDT territory and require consensus.