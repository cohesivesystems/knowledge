---
realm: Principles
kind: principle
created: 2026-12-07
updated: 2026-12-07
status: draft
aliases:
  - Complete CALM Theorem
  - Lifted Monotonicity
  - Complete CAP
---

# Complete CALM

Complete CALM is Joseph Hellerstein's 2026 generalization of the [[CALM Theorem|CALM theorem]] from deterministic queries to nondeterministic specifications. Its central result is:

> The runs of an I/O specification are consistent if and only if the specification satisfies **Lifted Monotonicity**.

The result has three parts. It restates classical CALM at the level of a specification rather than a logic program or transducer network. It extends the criterion to specifications that permit more than one output for an input. It identifies [[Coordination|coordination]] with *commitment*: a decision that removes possibilities the specification itself does not require removing. The same framework yields Complete CAP, a criterion for when a specification can remain available and consistent through partitions, with the Gilbert-Lynch [[CAP Theorem|CAP theorem]] as a special case.

## Relation to Classical CALM

| | Classical CALM theorem | Complete CALM |
| --- | --- | --- |
| Object | A query $Q$ over relational instances | An I/O specification: a possibility relation $P \subseteq I \times O$ |
| Determinism | One output per input | Zero or more alternatives per input (at least one) |
| Orders | Set inclusion on input and output instances | Arbitrary partial orders: accumulation on inputs, subsumption on outputs |
| Consistency | The network computes $Q$ on every distribution and fair run | Runs are confluent as input grows |
| Coordination | A network is coordination-free when, for every input, some distribution of that input lets it produce the full output without reading any messages | Commitments: output events that remove possibilities no remaining possibility subsumes |
| Criterion | Monotonicity | Lifted Monotonicity |
| Level | Operational: [[Relational Transducer Networks|relational transducer networks]] | Specification: canonical runs of $P$ |

For functional specifications, Complete CALM reduces to Functional CALM, which restates the Ameloot-Neven-Van den Bussche theorem at the specification level. The paper states that this restatement does not replace the operational details of the transducer result.

## I/O Specifications

An I/O specification consists of:

- An input set $I$ ordered by **accumulation**: $i \preceq_I j$ means $j$ contains everything $i$ contains, so more information has arrived.
- An output set $O$ ordered by **subsumption**: $o \preceq_O u$ means $u$ makes every claim $o$ makes.
- A **possibility relation** $P \subseteq I \times O$ that is total on $I$: every input has at least one permitted output.

The **fiber** $P(i) = \{o \mid (i, o) \in P\}$ is the set of outputs permitted at input $i$. A specification is *functional* when every fiber has exactly one element, so $P$ is the graph of a function $f : I \to O$. It is *nondeterministic* when some fiber has more than one element. Nondeterminism describes which results are permitted, not how a system chooses among them, and does not by itself imply a commitment.

The orders are part of the specification. Whether a requirement is monotone depends on what the model counts as "more input" and as a "stronger output". Choosing those orders is a semantic modeling decision, not a property read off an implementation.

## Runs, States, and Consistency

A run of a specification tracks a **specification state** $(i, R)$: the cumulative input $i$ received so far and a **remainder table** $R \subseteq P$ of rows still compatible with everything the run has received and emitted. A run starts from the canonical state $\sigma_P(i) = (i, P[\mathrm{in} \succeq i])$.

- An **input event** advances the current input to a larger input $j$ and keeps only rows whose input extends $j$.
- An **output event** emits an output $o$ permitted at the current input and keeps only rows whose output extends $o$.

After a run with current input $i$ that has emitted $o_1, \ldots, o_m$, the remainder table is exactly $P[\mathrm{in} \succeq i,\ \mathrm{out} \succeq o_1, \ldots, \mathrm{out} \succeq o_m]$.

Consistency is defined as [[Reduction, Evaluation, and Confluence|confluence]]. A finite family of runs is **confluent at** $j$, an input that extends each run's current input, when every run can be continued to one common state whose current input is $j$. The runs of a specification are **consistent** when every finite family of runs is confluent at every such common extension, not only at some larger input that might arrive later.

The **Survivor test** makes confluence checkable: runs whose remainder tables are $R_1, \ldots, R_n$ are confluent at $j$ if and only if some row $(j, u)$ survives in every $R_r$. Each run can then take input $j$ and emit $u$.

This is consistency of outcomes. It is not one of the history predicates catalogued under [[Consistency Models|consistency models]], although particular consistency models can be encoded as specifications and tested against the criterion.

## Commitments

An output event may remove rows from the remainder table. Removing a row is **incidental** when some remaining row at the same input has an output extending the removed one, so nothing the specification permits is lost. Removing a row is a **commitment** when no remaining row at that input extends it. The removed possibility cannot be recovered. Closing the polls before all votes are counted and electing a leader are commitments.

An output is **legal** at a state when emitting it applies no commitment. The key lemma states that the runs of a specification are consistent if and only if no output event of any run applies a commitment.

The paper summarizes the operational reading as "coordination is for commitment". Locks, timestamps, quorums, and [[Consensus|consensus]] are mechanisms that enforce commitments so that independent participants do not make incompatible ones. The criterion identifies which commitments a specification requires. It does not prescribe how a system enforces them.

## Functional CALM

**Theorem (Functional CALM).** The runs of a functional I/O specification are consistent if and only if the specification is monotone: $i \preceq_I j$ implies $f(i) \preceq_O f(j)$.

With inputs and outputs ordered by set inclusion, this is the classical condition $J \subseteq J' \Rightarrow Q(J) \subseteq Q(J')$.

The weaker forms of monotonicity from the CALM literature become choices of input order. Domain-distinct monotonicity (policy-aware placement) orders inputs so that $I \cup J$ extends $I$ only when $J$ is domain-distinct from $I$. Domain-disjoint monotonicity (domain-guided placement) is the analogous order for domain-disjoint additions. Under those orders, Functional CALM's monotonicity coincides with the weaker conditions.

## Lifted Monotonicity

For nondeterministic specifications, ordinary monotonicity has no single output to compare. Complete CALM lifts the order to fibers. For sets $A, B \subseteq O$, the **joint refinement** $A \trianglelefteq B$ holds when every nonempty finite subset of $A$ has a common upper bound in $B$.

**Lifted Monotonicity:** $i \preceq_I j$ implies $P(i) \trianglelefteq P(j)$.

**Theorem (Complete CALM).** The runs of an I/O specification are consistent if and only if the specification satisfies Lifted Monotonicity.

Lifted Monotonicity is the conjunction of two conditions:

- **Relational Monotonicity.** If $i \preceq_I j$ and $o \in P(i)$, then some $u \in P(j)$ satisfies $o \preceq_O u$. Every output still permitted at a smaller input can be extended at a larger one. This is monotonicity of $P$ under the Hoare preorder on sets of outputs.
- **Directed fibers.** Every fiber $P(i)$ is directed: every nonempty finite subset of $P(i)$ has a common upper bound inside $P(i)$. Independent runs at the same input may emit different permitted outputs, and a directed fiber guarantees that some permitted output extends all of them. A join-semilattice would require a *least* such bound; directedness requires only *some* bound.

An equivalent static form is **row-consistency**: every finite set of rows of $P$ has a common output extension at every common extension of their inputs. Pairs of rows suffice.

The two conditions fail for different reasons:

- *Reporting the exact vote count*, with outputs compared by equality, is functional and not monotone. A count reported early can be contradicted later. Enforcing it requires a commitment, such as closing the polls. Reporting "at least $k$ votes", with outputs ordered by $\le$, is monotone and needs no commitment.
- *Electing a leader* from a fixed candidate set, with distinct announcements incomparable, is trivially relationally monotone, but the fiber $\{a, b\}$ is not directed. Two independent runs may announce $a$ and $b$, and no permitted output extends both. Avoiding that divergence requires a commitment, which is why leader election needs consensus.
- *Emitting any subset of the facts received so far*, ordered by inclusion, is nondeterministic but satisfies both conditions. The received set itself bounds every alternative. Nondeterminism alone does not require coordination.

## Complete CAP

Complete CAP restates the CAP question for an **explicit relation** $E \subseteq P$: the rows whose outputs participants may actually emit. In a model where participants exchange messages carrying cumulative inputs, and where a partitioned history splits participants into sides that receive nothing from one another:

- **Availability for $E$** requires that in every partitioned history, each participant can still emit every output of $E$ that remains permitted at its current input, using only its own side.
- **Partition consistency** requires that the final cut of every partitioned history be confluent at every common input extension.
- **Lifted Monotonicity for $E$** requires every finite set of rows of $E$ with a common input extension $j$ to have a common output extension in $P(j)$.

**Theorem (Complete CAP).** A specification escapes CAP for $E$, meaning its canonical system for $E$ is both available and partition-consistent, if and only if it satisfies Lifted Monotonicity for $E$.

The Gilbert-Lynch theorem is the case of a replicated read/write register. Suppose one participant acknowledges a write of $v$ while a participant on the other side of a partition answers a later read with the initial value. Linearizability requires that read to return $v$. The two local rows have no common output extension, so Lifted Monotonicity for $E$ fails. The paper notes that its availability and partition-consistency conditions are in general stronger than the Gilbert-Lynch definitions but coincide with them on the register.

## Reach of the Criterion

The paper maps several existing results into the framework:

- **Observation of [[CRDTs]].** For a client query $q$ over CRDT state $s$, the composite $q \circ s$ is a specification. Its runs are consistent exactly when adding received updates never moves $q(s(\cdot))$ down in the output order. The paper's two-phase-set example shows that reading the current membership, *added minus removed*, exposes items that are later removed. It concludes that semilattice join laws are neither sufficient nor necessary for consistent observation. Laddad et al. had earlier proposed monotonicity as the test for safe CRDT queries.
- **[[Invariant Confluence|Invariant confluence]].** A set of transactions is invariant-confluent in the sense of Bailis et al. if and only if a constructed specification satisfies Lifted Monotonicity. A uniqueness constraint fails because one fiber is not directed.
- **Highly available transactions.** The paper claims that read uncommitted and read committed satisfy Lifted Monotonicity under a timestamp condition, and that isolation levels proscribing lost updates do not. It also identifies a timestamp-assignment issue in the extended HAT analysis. These are the paper's claims.
- **Composition.** Composing monotone specifications preserves monotonicity. Intersection does not in general preserve Lifted Monotonicity; the paper shows that a monotone bound restores it. A non-monotone component can be made safe by an upstream commitment, as when a consensus log feeds a replicated key-value store. *Guard Tightening* derives an output order that limits coordination to what the composite needs.

Baccaert and Ketsman's *node monotonicity* answers a different question: whether a behavior can be computed without knowledge of all participants. It is strictly weaker than Lifted Monotonicity for nondeterministic behaviors. A behavior can be coordination-free in that sense and still require a commitment in this one.

## Boundary of the Claim

- **Specification, not implementation.** The criterion concerns the canonical runs of a specification. A system may apply commitments that its specification does not require, for example by closing a registration window early. A consistent specification can therefore be realized by a non-confluent system. The criterion states what coordination a specification needs, not what a given implementation does.
- **Relative to declared orders.** Monotonicity and directedness are properties of $P$ under the chosen input and output orders. Changing what counts as a stronger output, such as a Boolean order versus equality, can change whether a commitment is required.
- **Safety, not progress.** Confluence says that runs *can* be continued to a common state. Actually reaching it requires delivery, [[Fairness|fairness]], and continued execution, which are [[Safety and Liveness|liveness]] assumptions.
- **Refutable by testing, not provable by testing.** A test run can exhibit a failure of Lifted Monotonicity but cannot establish it for all inputs.

## In the Model

Complete CALM gives a specification-level test for where coordination belongs at a Cohesive [[Boundaries|boundary]]:

- Declare the input accumulation order and the output subsumption order for the requirement, along with the possibility relation, which may permit several outputs per input.
- Where Lifted Monotonicity holds, the requirement can be realized by asynchronous, commitment-free participants, and every coordination mechanism is optional.
- Where it fails, the failure locates the required commitments. Relational Monotonicity fails where an output would later need to be retracted. Directedness fails where independent choices among alternatives can be incompatible. Each required commitment needs an enforcing mechanism, a narrower owner, a weaker output order such as pending or provisional states, or a changed requirement.

## Formal relations

- `refines`: [[CALM Theorem]] — Extends the classical functional criterion to nondeterministic I/O specifications and characterizes consistency of runs exactly by Lifted Monotonicity.
- `constrains`: [[Coordination]] — Identifies coordination with commitments and determines, from the specification and its orders, which commitments any consistent realization must enforce.
- `constrains`: [[CRDTs]] — Observation of CRDT state is consistent exactly when the composite of query and state is monotone, independently of the semilattice laws of the data type.

## External References

- Joseph M. Hellerstein, [Complete CALM: A Unified Criterion for Coordination](https://arxiv.org/abs/2602.09435), arXiv:2602.09435, 2026 (v6, December 2026).
- Tom J. Ameloot, Frank Neven, and Jan Van den Bussche, [Relational Transducers for Declarative Networking](https://doi.org/10.1145/2450142.2450151), Journal of the ACM, 60(2):15, 2013. Conference version in PODS 2011.
- Tom J. Ameloot, Bas Ketsman, Frank Neven, and Daniel Zinn, [Weaker Forms of Monotonicity for Declarative Networking: A More Fine-Grained Answer to the CALM-Conjecture](https://doi.org/10.1145/2809784), ACM Transactions on Database Systems, 40(4), 2016. Conference version in PODS 2014.
- Tim Baccaert and Bas Ketsman, [Distributed Consistency Beyond Queries](https://doi.org/10.1145/3584372.3588657), PODS 2023.
- Shadaj Laddad, Conor Power, Mae Milano, Alvin Cheung, Natacha Crooks, and Joseph M. Hellerstein, [Keep CALM and CRDT On](https://arxiv.org/abs/2210.12605), PVLDB, 16(4):856-863, 2022.
- Peter Bailis, Alan Fekete, Michael J. Franklin, Ali Ghodsi, Joseph M. Hellerstein, and Ion Stoica, [Coordination Avoidance in Database Systems](https://www.vldb.org/pvldb/vol8/p185-bailis.pdf), PVLDB, 8(3):185-196, 2014.
