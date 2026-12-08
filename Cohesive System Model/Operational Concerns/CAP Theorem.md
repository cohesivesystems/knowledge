---
realm: Operational Concerns
kind: operational-concern
created: 2026-06-28
updated: 2026-12-07
---

# CAP Theorem

The CAP theorem is an impossibility result for replicated shared data under network partition. Brewer stated it as a conjecture in 2000. Gilbert and Lynch proved it in 2002: in an asynchronous network model, no implementation of a read/write data object can guarantee both atomic consistency and availability in every fair execution, including executions in which messages are lost.

In the Gilbert-Lynch formulation:

- **Consistency** means atomic, or [[Consistency Models|linearizable]], behavior for a read/write register: every operation appears to take effect at one point between its invocation and its response.
- **Availability** means every request received by a non-failing node eventually receives a response.
- **Partition tolerance** means the guarantees are required to hold even in executions where the network loses arbitrarily many messages between nodes. It is an assumption about the environment, not a feature of the system.

Gilbert and Lynch also prove the result for a partially synchronous model in which nodes have local clocks. The impossibility remains, although weaker time-bounded consistency guarantees become achievable.

Partition is a failure condition. When a partition occurs, the system must decide whether to preserve the safety property of linearizable consistency by refusing or delaying some operations, or preserve the liveness property of availability by responding without enough information to guarantee one linearized history.

CAP therefore relates [[Safety and Liveness|safety and liveness]], [[Consistency Models|consistency models]], [[Coordination|coordination]], [[Consensus|consensus]], and [[Network|network]] behavior. It says that failure is part of the model: a consistency claim made only when the network is healthy is different from a consistency claim made through partitions.

CAP also uses narrower meanings than many architecture discussions:

- CAP consistency is not ACID consistency in the database acronym; it is [[Consistency Models|linearizability]] of a single register.
- CAP availability is not uptime, SLO compliance, or "the service usually works"; it is a progress property for requests to non-failing nodes, with no bound on response time.
- Partition tolerance is not a feature to opt into for any networked system; it is the failure scenario in which the tradeoff becomes observable.
- The theorem says nothing about latency in the absence of partitions. PACELC extends the framing: even when the network is healthy, replicated systems trade latency against consistency.

Many practical systems choose finer-grained behavior than a global CAP label: preserve consistency for one key range while refusing writes, allow stale reads from followers, accept local writes and reconcile later, require quorum for some commands, or expose pending states until coordination or recovery completes. The boundary of the claim matters.

## CAP and CALM

The [[CALM Theorem|CALM theorem]] uses a different notion of consistency. CAP consistency is linearizability of a register: a predicate over operation histories. CALM consistency is outcome consistency: every execution of a program yields the same result regardless of message order and delay. A monotone program can remain available through a partition and still be consistent in the CALM sense because its outputs never need to be retracted when the partition heals. This does not contradict CAP: such a program does not provide linearizable reads and writes.

[[Complete CALM]] makes the relationship exact. Complete CAP states that a specification can be both available and partition-consistent for the outputs participants actually emit if and only if it satisfies Lifted Monotonicity for those outputs. The Gilbert-Lynch register is the case in which this fails: a write acknowledged on one side of a partition and an initial-value read answered on the other side have no common extension that linearizability permits. Complete CAP's availability and partition-consistency conditions are in general stronger than the Gilbert-Lynch definitions, but they coincide on the register.

The useful design question is therefore not which two of three letters to choose. It is which outputs of a requirement are monotone, and so available through partitions, and which require commitments that must wait for coordination.

## Formal relations

- `constrains`: [[Consistency Models]] — Bounds which consistency and availability claims can be maintained simultaneously during partitions under the theorem's failure and request assumptions.

## External References

- Eric Brewer, [Towards Robust Distributed Systems](https://people.eecs.berkeley.edu/~brewer/cs262b-2004/PODC-keynote.pdf), keynote, PODC 2000.
- Seth Gilbert and Nancy Lynch, [Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://www.cs.princeton.edu/courses/archive/spr22/cos418/papers/cap.pdf), ACM SIGACT News, 33(2):51-59, June 2002.
- Eric Brewer, [CAP Twelve Years Later: How the "Rules" Have Changed](https://sites.cs.ucsb.edu/~rich/class/cs293b-cloud/papers/brewer-cap.pdf), Computer, 45(2):23-29, February 2012.
- Daniel J. Abadi, [Consistency Tradeoffs in Modern Distributed Database System Design: CAP Is Only Part of the Story](https://doi.org/10.1109/MC.2012.33), Computer, 45(2):37-42, February 2012.
- Martin Kleppmann, [A Critique of the CAP Theorem](https://arxiv.org/abs/1509.05393), arXiv, 2015.
- Joseph M. Hellerstein, [Complete CALM: A Unified Criterion for Coordination](https://arxiv.org/abs/2602.09435), arXiv:2602.09435, 2026.
