# Practical 05: Gossip Protocols & Epidemic Algorithms

CS3524 - Distributed Systems

---

### Question 1: Push, Pull, and Push-Pull

A cluster has 8 nodes. At round 0, only Node A has a new piece of information.

a) Under push gossip, each informed node picks one random peer per round. Explain why push is effective at the start (when few nodes are informed) but becomes wasteful as most nodes are already informed. What specific problem arises in the final stages of convergence?

b) Under pull gossip, each uninformed node picks one random peer to pull from. Explain why pull has the opposite profile: ineffective at the start but effective at the end. Why does pull struggle when only a small fraction of nodes hold the update?

c) Explain why push-pull gossip converges faster than either push or pull alone. Your answer should reference the specific weakness of each pure strategy and how the combined approach compensates.

d) Gossip scales to very large clusters because each node sends a fixed number of messages per round regardless of cluster size. Explain why this gives O(N) total messages per round across the cluster, and contrast this with all-to-all heartbeats. 

---

### Question 2: Rumour Mongering vs Anti-Entropy

a) Define rumour mongering and anti-entropy in the context of gossip protocols. For each, state what is exchanged between two nodes and when the process terminates.

b) A node running rumour mongering spreads a new update. It contacts 5 peers in succession, and all 5 already have the update. The removal threshold is k=3. What does the node do? Explain the reasoning behind this threshold mechanism.

c) Construct a scenario where rumour mongering alone fails to propagate an update to all nodes. Your scenario should involve at least 6 nodes and should show exactly which exchanges occur and why the update dies out prematurely.

d) If rumour mongering handles fast propagation of new updates and anti-entropy runs periodically in the background, explain what would happen to system consistency if you disabled each one independently:
- System with rumour mongering only (anti-entropy disabled)
- System with anti-entropy only (rumour mongering disabled)

---

### Question 3: Merkle Trees

Two replicas (A and B) each hold 8 key-value pairs, organised into Merkle trees with the following structure. Each leaf node covers two keys. All hashes are pre-computed for you.

Replica A's tree:

```
              [root: aa11]
             /            \
       [L: cc33]       [R: dd44]
       /      \        /      \
   [LL: e1]  [LR: e2]  [RL: e3]  [RR: e4]
   keys 1-2  keys 3-4  keys 5-6  keys 7-8
```

Replica B's tree (key 6 has been updated):

```
              [root: bb22]
             /            \
       [L: cc33]       [R: ff55]
       /      \        /      \
   [LL: e1]  [LR: e2]  [RL: e3']  [RR: e4]
   keys 1-2  keys 3-4  keys 5-6   keys 7-8
```

a) Replica A initiates anti-entropy by sending its root hash to B. Trace the comparison process level by level: at each round, state which hashes are compared, which match, and which subtree is explored next. Which keys are never examined at all, and why?

b) Explain why Merkle tree comparison is more efficient than sending all key-value pairs from one replica to the other. Why does this efficiency advantage grow as the number of keys increases?

c) When a single key is updated, which nodes in the Merkle tree need to be recomputed? Explain why only a path from leaf to root is affected, not the entire tree.

---

### Question 4: SWIM Failure Detection

A cluster of 6 nodes {A, B, C, D, E, F} uses the SWIM protocol. In each gossip interval, every node selects one random peer to ping. The indirect probe count is k=2.

a) Node A pings Node D. Node D responds with an ack. What does A conclude? Draw the message exchange.

b) Next interval: Node B pings Node D. No response arrives within the timeout. Describe exactly what B does next, step by step. B selects nodes C and E for indirect probing. Draw all message exchanges.

c) Suppose C's indirect ping reaches D and gets an ack, but E's does not. What does B conclude about D? Explain why indirect probing is necessary rather than immediately declaring D as failed after the initial timeout.

d) In a subsequent round, B pings D and the direct ping fails again. B selects C and F for indirect probing. Neither receives a response from D. B now marks D as suspected/failed. How does the rest of the cluster learn about D's failure? Does SWIM send extra messages for this, or does it use an existing mechanism?

e) Explain why SWIM's message cost per node per interval is constant regardless of cluster size, and why all-to-all heartbeats grow quadratically. At what scale does this difference matter in practice?

---

### Question 5: Gossip and Consensus

a) Gossip and consensus are sometimes presented as competing approaches to distributed coordination. Explain why this framing is misleading. What specific problem does each solve, and why is neither sufficient on its own for a large-scale distributed system?

b) Consider a cluster of 2,000 nodes that stores data with tunable quorum reads and writes. The cluster needs two distinct subsystems: one to track which nodes are alive and which key ranges they own, and one to handle the actual data reads and writes. For each subsystem, state whether gossip or consensus (or neither) is the appropriate tool and justify your answer.

c) A system architect proposes: "Let's just use gossip for everything, it scales better." For each of the following operations, explain whether gossip alone is sufficient or whether consensus is required:
   - Propagating a database schema change to all nodes
   - Deciding which node is the leader for a particular data partition
   - Detecting that a node has failed
   - Acquiring a distributed lock
