---
realm: Principles
kind: principle
created: 2026-12-10
updated: 2026-12-10
status: draft
aliases:
  - Relational Transducer Network
  - Transducer Networks
---

# Relational Transducer Networks

A relational transducer network is a formal model of distributed query evaluation in which every node runs the same relational program, keeps local relational state, and communicates by sending facts to its neighbors. Ameloot, Neven, and Van den Bussche introduced it to make the [[CALM Theorem|CALM conjecture]] precise, and proved the CALM theorem in it.

The model abstracts declarative networking languages such as Dedalus and Bloom, in which distributed programs are written as rules over relations. It descends from the relational transducers of Abiteboul, Vianu, Fordham, and Yesha, which modeled electronic-commerce applications as relational state machines.

## Transducers

A **transducer schema** declares disjoint sets of relations:

- **Input relations** hold the node's fragment of the input. The transducer never modifies them.
- **System relations** are two unary relations: `Id`, holding the node's own identifier, and `All`, holding the identifiers of every node in the network.
- **Message relations** describe the facts nodes send to one another.
- **Memory relations** hold the node's mutable local state.

A schema also fixes the arity of the output relation.

A **transducer** is a set of queries over all of these relations:

- An **output query** produces output facts.
- **Insertion and deletion queries** for each memory relation update local state. A fact that is both inserted and deleted in one step keeps its current status.
- **Send queries** for each message relation produce the facts to send.

A local step evaluates every query against the node's current state together with the messages it has just received. Steps are deterministic. Output facts are never retracted. The output of a run is the union of the output facts produced at every step, so output only grows.

The queries are drawn from a chosen local query language, which makes the model a family of models: FO-transducers use first-order logic, and Datalog-transducers, while-transducers, and others are defined the same way. A transducer is *inflationary* when it never deletes from memory, and *monotone* when all its local queries are monotone.

## Networks, Distributions, and Runs

A **network** is a finite, connected, undirected graph of nodes. A **transducer network** places the same transducer on every node. When a node sends facts, they are added to the message buffer of every neighbor: messages are broadcast to neighbors, not addressed.

The input instance is spread over the network by a **horizontal distribution**: an assignment of a subset of the input to each node such that the subsets together cover the whole input. Subsets may overlap, so facts may be replicated, including the distribution that places the entire input at every node.

A **configuration** gives each node's local state and a multiset of buffered messages. The network evolves by global transitions in which one node takes a local step:

- In a **heartbeat** transition, the node steps without reading any message.
- In a **delivery** transition, the node reads one fact from its buffer.

Messages may be delivered in any order and arbitrarily late, but they are not lost. A run is **fair** when every node takes heartbeat transitions infinitely often and every buffered message is eventually delivered. Every run reaches a quiescence point after which it produces no new output, because local queries cannot invent new data values.

## Consistency and Computing a Query

A transducer network is **consistent** when, for every input instance, all fair runs on all horizontal distributions of that input produce the same output. A consistent network **computes** a query $Q$ when that common output is $Q(I)$ for every input $I$ on which $Q$ is defined. A transducer *distributedly computes* $Q$ when it computes $Q$ on every network.

This is the notion of consistency used by the [[CALM Theorem|CALM theorem]]: the result is independent of how the input is placed, of message delay and order, and of network topology. It is a form of [[Reduction, Evaluation, and Confluence|confluence]] of runs, not a storage [[Consistency Models|consistency model]].

## Coordination-Freedom and Obliviousness

A transducer is **coordination-free** on a network when, for every input instance, there is some horizontal distribution and some run on it that reaches quiescence, producing its full output, using only heartbeat transitions. It is coordination-free when this holds on every network.

The definition is existential. On a suitable distribution, such as one that places the whole input at every node, no node needs to read a message to produce the answer. Communication may still be needed to move data on other distributions. What is ruled out is communication that is needed whatever the placement: messages whose role is to establish that a node has heard enough, which is the narrow sense of [[Coordination|coordination]]. Coordination-freedom is undecidable for FO-transducers.

A transducer is **oblivious** when it does not use `Id` or `All`. An oblivious program cannot tell which node it runs on or how many other nodes exist. In particular, it cannot conclude that it has heard from every participant.

`All` is what makes coordination expressible. With `Id` and `All`, an inflationary FO-transducer can multicast its input fragment, track which nodes have sent theirs, and raise a readiness flag once it holds the entire input. After that it can evaluate any query, including non-monotone ones, on complete information. Waiting for that flag is coordination.

## Results

The model supports a precise statement of CALM and related expressiveness results:

- **CALM.** A query can be distributedly computed by a coordination-free transducer if and only if it is monotone, and if and only if it can be distributedly computed by an oblivious transducer. The characterization is relative to the local query language: for FO-transducers, the monotone queries in question are those expressible in the while language.
- **Expressiveness with coordination.** A query can be distributedly computed by an FO-transducer if and only if it is expressible in while.
- **Datalog.** A query is expressible in Datalog if and only if it can be distributedly computed by an oblivious, inflationary transducer whose local queries are nonrecursive Datalog.

The authors also show that the converse direction of the original conjecture, that coordination-free programs are exactly those expressible in monotone Datalog, is false when taken literally. Some monotone queries are not expressible in Datalog. The correct statement is the semantic one: coordination-free networks compute exactly the monotone queries.

## Variants

Later work varies what nodes know about the distribution:

- Zinn, Green, and Ludäscher study networks in which nodes know the distribution policy that decides where input facts are placed. Under such knowledge, some non-monotone queries, including the well-founded semantics of the win-move game, become coordination-free. The variants form a strict hierarchy of coordination-free query classes.
- Ameloot, Ketsman, Neven, and Zinn characterize those classes by weaker forms of monotonicity. Domain-distinct monotonicity corresponds to policy-aware networks, and domain-disjoint monotonicity to domain-guided placement, where facts are assigned according to their data values.

## Relation to Complete CALM

[[Complete CALM]] restates the theorem without the operational machinery. It replaces queries with partially ordered I/O specifications, replaces coordination-freedom with the absence of commitments, and allows nondeterministic specifications. Its distributed model, like an oblivious transducer, gives participants no list of all participants. Functional CALM corresponds to the transducer-network theorem at the specification level, and Complete CALM's author notes that it does not replace the operational detail of the transducer result.

## In the Model

Relational transducer networks are a reference model for distributed computation over [[Relational and Logic Programming|relational state]]. They make explicit several choices that a system model must declare:

- **Local state and step semantics:** what a participant stores, what it may retract, and whether its output is final or provisional.
- **Placement:** how input is distributed, and what participants know about that placement.
- **[[Network]] assumptions:** connectivity, delivery order, loss, and fairness.
- **Membership knowledge:** whether a participant can know the set of all participants. A rule that waits until every participant has reported depends on that knowledge, and therefore on coordination.

## Formal relations

- `refines`: [[Relational and Logic Programming]] — Gives an operational model of distributed relational query evaluation in which placement, message delivery, membership knowledge, and coordination-freedom are defined precisely.
- `refines`: [[CALM Theorem]] — Supplies the operational model in which the CALM theorem is stated and proved, fixing consistency as agreement of all fair runs on all input distributions, coordination-freedom as heartbeat-only quiescence on some distribution, and monotonicity relative to the local query language.
- `refines`: [[Coordination]] — Defines coordination-freedom precisely and locates the source of coordination in membership knowledge: a participant that can consult the set of all nodes can wait until every node has reported, and that waiting is coordination.

## External References

- Tom J. Ameloot, Frank Neven, and Jan Van den Bussche, [Relational Transducers for Declarative Networking](https://doi.org/10.1145/2450142.2450151), Journal of the ACM, 60(2):15, 2013. Conference version in PODS 2011, [DOI](https://doi.org/10.1145/1989284.1989321). [arXiv](https://arxiv.org/abs/1012.2858)
- Serge Abiteboul, Victor Vianu, Bradley S. Fordham, and Yelena Yesha, [Relational Transducers for Electronic Commerce](https://doi.org/10.1006/jcss.2000.1708), Journal of Computer and System Sciences, 61(2):236-269, 2000. Conference version in PODS 1998.
- Daniel Zinn, Todd J. Green, and Bertram Ludäscher, [Win-Move is Coordination-Free (Sometimes)](https://doi.org/10.1145/2274576.2274588), ICDT 2012.
- Tom J. Ameloot, Bas Ketsman, Frank Neven, and Daniel Zinn, [Weaker Forms of Monotonicity for Declarative Networking: A More Fine-Grained Answer to the CALM-Conjecture](https://doi.org/10.1145/2809784), ACM Transactions on Database Systems, 40(4), 2016. Conference version in PODS 2014.
- Peter Alvaro, William R. Marczak, Neil Conway, Joseph M. Hellerstein, David Maier, and Russell Sears, [Dedalus: Datalog in Time and Space](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2009/EECS-2009-173.html), Datalog Reloaded, 2011. Technical report UCB/EECS-2009-173.
- Joseph M. Hellerstein, [Complete CALM: A Unified Criterion for Coordination](https://arxiv.org/abs/2602.09435), arXiv:2602.09435, 2026.
