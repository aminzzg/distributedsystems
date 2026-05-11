# Practical 08: Partitioning & Event-Driven Architecture

CS3524 Distributed Systems

---

### Question 1: Hash Partitioning, Consistent Hashing, and Rebalancing

A photo-sharing service stores user profiles in a key-value store partitioned by user_id across 5 nodes (N1–N5).

a) The deployment uses partition = hash(user_id) mod 5. A sixth node is added and the formula becomes mod 6. Explain why most existing keys must move to a different node, and why this is unacceptable in production.

b) The team switches to consistent hashing on a ring, with one position per node. N6 is inserted between N3 and N4. Which node loses keys, and how does this contrast with part (a)?

---

### Question 2: Range Partitioning, Hot Spots, and Secondary Indexes

A fleet platform ingests telemetry from a million vehicles. Each event has vehicle_id, timestamp, lat, lon, speed, fuel_level.

a) The first proposal is range partitioning by timestamp. Explain why this creates a write hot spot, which partition takes the traffic, and why size-based auto-splitting does not solve it.

b) The team switches to a compound key, range-partitioned by vehicle_id and sorted by timestamp within each partition. Why does this spread writes evenly, and why does a query for the last 5 minutes across all vehicles still hit every partition?

c) A new query is needed: list all vehicles whose fuel_level is below 10%. Since the data is partitioned by vehicle_id, the team considers two secondary index designs:

1. A local secondary index, where each partition indexes only its own data by fuel_level.
2. A global secondary index on fuel_level, partitioned separately from the data.

For each, describe what happens at write time and at read time. Identify one drawback the global index has that the local index does not.

d) A dashboard needs the 10 slowest vehicles in real time, refreshed once per second by hundreds of concurrent users. Two approaches are considered: scatter-gather every query across all partitions, or pre-compute and maintain a top-10 list updated on every write. For each, describe the read cost and the write cost it produces for this dashboard, and pick which one is the better fit. Justify your choice in terms of the read/write trade-off.

---

### Question 3: Hot Keys, Scatter-Gather, and Access-Pattern Skew

A live-streaming platform partitions chat by stream_id. One broadcast reaches 2 million viewers all chatting on the same stream.

a) Why does partitioning by stream_id produce an unavoidable hot partition, and why can it not be fixed by a different hash or more nodes? Refer to what the partition key does and does not determine.

b) An engineer proposes splitting stream_id 999 into 100 sub-keys 999_00 to 999_99, with writes picking randomly. Explain how this spreads write load and what readers must do to reconstruct the feed. What new cost has been added, and on which side does it land?

c) An alternative keeps the original key but caches reads from the hot partition. Which underlying problem does this solve, which does it not, and give a concrete scenario during the broadcast where it still fails.

d) A separate video-search system uses scatter-gather: 99 of 100 partitions respond in 3 ms, one in 180 ms. Why is observed latency 180 ms? Why does running more replicas per partition and reading from the fastest help?

---

### Question 4: Request-Response vs Event-Driven Architecture

An e-commerce checkout service synchronously calls fraud-check, payment, warehouse, email, analytics, and loyalty-points in order. Each call blocks the next.

a) A 2-minute analytics outage stops all orders site-wide. Explain why a non-critical service brought down checkout. 

b) The team re-architects checkout to emit a CheckoutRequested event to a durable log, with each service consuming independently. What happens during the same 2-minute analytics outage, and what happens when analytics restarts? Why would this not work if the log were a queue that deletes messages after consumption?

c) Six months later, marketing wants a report joining CheckoutRequested with year-old signup data. The old order database has only a last_updated timestamp, no history. Explain why the old design cannot answer this without a new pipeline, why the event log can with a new consumer.

d) For each of the following, choose synchronous or event-driven and justify in one sentence:

1. Showing the order confirmation page after Place Order is clicked.
2. Sending a welcome email 30 seconds after signup.
3. Deducting loyalty points that must be visible on the account page.
4. Computing recommendations overnight.

---

### Question 5: CQRS and the Outbox Pattern

A banking app uses CQRS. The command service records account movements. Three read models consume AccountMovement events, each chosen for the kind of query it serves best:

- A relational database (e.g., PostgreSQL) holds the ledger, because queries need transactional consistency and joins across accounts.
- A search index (e.g., Elasticsearch) indexes transaction descriptions, because users want fast free-text search ("find my Amazon refund").
- An in-memory key-value store (e.g., Redis) holds per-user monthly summaries, because the account page must load these in milliseconds.

You do not need to know the specifics of these technologies, only the role each plays.

a) A user transfers £200 from A to B. The command service writes to its database and publishes an event via a separate broker. Describe the two failure modes that arise from these being two systems, what consumers observe in each, and name the general problem.

b) The team adopts the outbox pattern. Describe the sequence from request to event reaching the broker. Consider the following. What the command service writes in the database transaction, how the event reaches the broker, and why the database write and broker publish cannot be made atomic directly. What delivery guarantee does it provide, and what does this require of consumers?

c) Two seconds after the transfer, the user refreshes. The ledger has applied the event, the search index is still indexing (5s lag), the summary store has not received it (15s lag). Describe what the user sees on each surface.

d) A year later, the product team wants a new view, spending by merchant category over 90 days. The event log retains 2 years of events. Describe how this view is built without changing the command service or other read models. What would the equivalent look like with a single shared database and no event log? State the key structural advantage.

---

### Question 6: Stream Processing, Windows, and Watermarks

A security team runs a stream processor counting failed logins per account in 5-minute windows, alerting on more than 20 in a window.

a) A failed-login event has event-time 14:02 but arrives at 14:09 due to retries. The processor windows by arrival time. Which window is the event placed in under this design, and why is that wrong? State the distinction between the two notions of time, and which must be used for correctness.

b) The team is choosing between tumbling and sliding windows. An attack produces 18 failures from 14:03–14:05 and 18 more from 14:05–14:07. Why do tumbling [14:00,14:05) and [14:05,14:10) windows miss it, and how does a 5-minute sliding window advancing every minute catches it. What extra cost do sliding windows impose?

c) A watermark is the running estimate that all events with event-time <= T have been seen. With a 30s fixed-delay watermark, the [14:00,14:05) window closes at 14:05:30. A legitimate event with event-time 14:04:15 arrives at 14:06:10 (late). For each strategy, explain the effect and one cost: (1) drop the event, (2) update the window and emit a retraction, (3) route to a side process.

d) Should the watermark delay be aggressive (5s) or conservative (5min)? Justify for fraud detection, then for a financial end-of-day reconciliation pipeline.
