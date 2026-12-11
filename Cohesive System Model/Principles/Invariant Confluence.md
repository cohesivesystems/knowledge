---
realm: Principles
kind: principle
created: 2026-12-11
updated: 2026-12-11
status: draft
aliases:
  - I-confluence
  - Invariant-Confluent
---

# Invariant Confluence

Invariant confluence (I-confluence) is a property of a set of transactions with respect to an [[Invariant|invariant]]: merging any two valid states that the transactions can reach from a common ancestor yields a valid state. Bailis, Fekete, Franklin, Ghodsi, Hellerstein, and Stoica introduced it and proved that it is the necessary and sufficient condition for preserving the invariant under coordination-free, available, convergent execution.

Invariant confluence is the transactional counterpart of the [[CALM Theorem|CALM theorem]]. CALM classifies programs by the monotonicity of their outputs. Invariant confluence classifies transactions by whether replicas that each preserve an invariant locally can always merge their states without violating it. It makes [[Coordination|coordination avoidance]] a question about the application's invariants rather than about a storage consistency model.

## Model

The definitions below follow the extended version of the paper.

- **States.** A database state is a set of versions of data items. The initial state $D_0$ is assumed to be valid.
- **Replicas.** A transaction executes against a replica: the versions held at the servers it contacts. Replicas are a formal device and need not correspond to physical servers.
- **Transactions.** A transaction is a transformation of replica state. It either commits or aborts. On commit, its replica state is merged into the server's state.
- **Merge.** A merge operator $\sqcup$ combines two states. The base model defines it as set union of versions, so merging never discards a write. Deletions are recorded as tombstones. The paper also analyzes abstract data types with their own merge, such as counters.
- **Invariant.** An invariant is a predicate $I$ over replica state. A state $D$ is *$I$-valid* when $I(D)$ holds.
- **Reachable states.** A state is *$I$-$T$-reachable* when some partially ordered sequence of transactions from $T$ and merges produces it from $D_0$, with every intermediate state $I$-valid. Those intermediate states are its ancestors.

**Definition (invariant confluence).** A set of transactions $T$ is invariant-confluent with respect to $I$ if, for all $I$-$T$-reachable states $D_i$ and $D_j$ with a common ancestor state, $D_i \sqcup D_j$ is $I$-valid.

The restriction to reachable states with a common ancestor matters. It excludes merges of states that no execution of $T$ could produce. A merge can be invalid on arbitrary valid states and still be safe on every state the transactions can actually reach.

## The Theorem

The theorem relates invariant confluence to four properties of a system:

- **Global validity.** Every replica always contains an $I$-valid state.
- **Transactional availability.** A transaction that can reach servers holding versions of the items it accesses eventually commits or aborts. It aborts only by choice, or because committing would violate the invariant on its own replica.
- **Convergence.** In the absence of new writes, any two servers eventually contain the same versions of the items they both store.
- **Coordination-free execution.** The progress of each transaction depends only on the versions of the items it reads.

**Theorem (Bailis et al.).** A globally $I$-valid system can execute a set of transactions $T$ with coordination-freedom, transactional availability, and convergence if and only if $T$ is invariant-confluent with respect to $I$.

The "if" direction is constructive. Each replica checks the invariant locally before commit and merges asynchronously. Invariant confluence guarantees that the merges remain valid. The "only if" direction is a partition argument: if two reachable states merge to an invalid state, a partition can drive two replicas to those states, and the system must then give up validity, convergence, or coordination-freedom.

## Classifying Invariants

Invariant confluence is a property of an invariant *together with* the operations that can change it. The same invariant can be invariant-confluent under one operation and not under another. The paper classifies common SQL and application invariants:

| Invariant | Operation | Invariant-confluent |
| --- | --- | --- |
| Attribute equality or inequality, such as `NOT NULL` | Any | Yes |
| Uniqueness | Choose a specific value | No |
| Uniqueness | Choose some value, such as a replica-partitioned or random identifier | Yes |
| Sequential identifiers, such as `AUTO_INCREMENT` | Insert | No |
| Foreign key | Insert | Yes |
| Foreign key | Delete | No |
| Foreign key | Cascading delete | Yes |
| Secondary index, materialized view | Update | Yes |
| Counter greater than a threshold | Increment | Yes |
| Counter greater than a threshold | Decrement | No |
| Counter less than a threshold | Increment | No |
| Counter less than a threshold | Decrement | Yes |
| Collection contains, or does not contain, an element | Any | Yes |
| Collection has a given size | Mutation | No |

The failing rows share a pattern. Two replicas each take a step that is valid on its own state, and the merged state violates the invariant. Two replicas that insert the same key both see no conflict. Two withdrawals that each leave a balance non-negative can together drive it negative.

The classification is relative to the transactions that are allowed to run. A uniqueness invariant is invariant-confluent if identifiers are generated rather than chosen. A non-negative balance is invariant-confluent if only deposits run coordination-free and withdrawals go through a coordinated path, or through escrow that preallocates withdrawal rights to replicas.

## Coordination Avoidance in Practice

Invariant confluence turns coordination into a per-operation decision. Operations whose transactions are invariant-confluent with respect to the application's invariants run coordination-free. The remaining operations coordinate, ideally on the smallest possible scope.

The paper applies this to TPC-C. Ten of its twelve consistency conditions are invariant-confluent under the benchmark's transactions. The two that are not require sequential order identifiers. The authors assign a temporary unique identifier during execution and confine coordination to an atomic increment of one district's counter at commit. Their prototype scaled TPC-C New-Order linearly to over 12.7 million transactions per second on 200 servers, which they report as a 25-fold improvement over prior results.

## Checking Invariant Confluence

Invariant confluence is undecidable for arbitrary transactions and invariants. Bailis et al. classify operations with a sound but incomplete static analysis: an operation the analysis does not recognize is treated as possibly not invariant-confluent.

Whittaker and Hellerstein studied the decision problem directly:

- **Invariant closure** requires the merge of *any* two valid states to be valid, ignoring reachability. It is sufficient for invariant confluence but not necessary, because it may reject merges of states the transactions can never reach. They give conditions under which the two coincide.
- **Merge reducibility** is a further sufficient condition: every state reachable through merges is also reachable through transactions alone.
- **Interactive checking.** Their prototype, Lucy, decides invariant confluence by checking invariant closure. When closure fails, it presents counterexample states, and the developer strengthens the invariant to exclude the states that are unreachable.
- **Segmented invariant confluence** divides the valid states into segments, each with a set of transactions that is invariant-confluent within it. Replicas run coordination-free inside a segment and coordinate only to move between segments.

## Relation to CALM and Complete CALM

The [[CALM Theorem|CALM theorem]] and invariant confluence answer the same question for different objects:

| | CALM | Invariant confluence |
| --- | --- | --- |
| Object | A program or query over accumulating inputs | A set of transactions with an invariant and a merge |
| Correctness | All runs produce the same output (confluence of runs) | Every replica state satisfies the invariant |
| Criterion | Monotonicity of the output | Valid reachable states merge to valid states |
| Coordination-freedom | No waiting for information that cannot be obtained locally | Transaction progress depends only on versions it reads |

Neither criterion directly implies the other, because they fix correctness for different objects. Invariant confluence says nothing about whether a reader's observations are final: a valid replica state can still be superseded by later merges. CALM says nothing about integrity constraints over replica state unless they are expressed as outputs of the program.

[[Complete CALM]] relates the two. For a set of transactions, it constructs an I/O specification and shows that the transactions are invariant-confluent if and only if that specification satisfies Lifted Monotonicity. In that construction a uniqueness constraint fails because one fiber of the specification is not directed. The paper thus places invariant confluence within the same criterion that characterizes CALM and [[CAP Theorem|CAP]].

## Boundary of the Claim

- **Validity, not recency.** Invariant confluence guarantees that every replica state satisfies the invariant. It does not make reads current. Recency guarantees such as linearizability still require coordination.
- **Relative to $T$, $I$, and $\sqcup$.** The property depends on the full set of transactions, on the invariant as stated, and on the merge operator. Adding a transaction or changing the merge can invalidate it. If the stated invariants are incomplete, an invariant-confluent execution can still violate an unstated requirement.
- **A safety condition.** The theorem pairs invariant confluence with availability and convergence, but invariant confluence itself constrains only which states can arise. It does not by itself bound convergence time or guarantee progress.
- **Not term-rewriting confluence.** The name is borrowed, but the property is different from [[Reduction, Evaluation, and Confluence|confluence of a reduction relation]]. Rewriting confluence asks that divergent paths can be joined by further steps. Invariant confluence fixes the join as merge and asks that the joined state be valid. Convergence of replicas is a separate property.

## In the Model

In Cohesive terms, invariant confluence decides which [[Invariant Scopes|invariant scopes]] need a coordination boundary. For each invariant, the model can check whether the transitions that affect it are invariant-confluent under the declared merge. Those that are can run on any replica without synchronous agreement. Those that are not need a [[Coordination|coordination]] mechanism, a narrower operation set, or a domain protocol such as reservation or escrow. [[Weak Isolation Patterns|Weak isolation patterns]] are the architectural form of that choice.

## Formal relations

- `refines`: [[Coordination]] — Gives a necessary and sufficient condition, for a known set of transactions, an invariant, and a merge, under which invariant-preserving execution needs no coordination in the narrow sense.
- `corresponds_to`: [[Complete CALM]] — Complete CALM shows that a set of transactions is invariant-confluent exactly when a constructed I/O specification satisfies Lifted Monotonicity.
- `distinguished_from`: [[Reduction, Evaluation, and Confluence]] — Invariant confluence requires merged reachable states to satisfy an invariant; confluence of a reduction relation requires divergent paths to be joinable by further steps. The shared name hides different objects and different guarantees.

## External References

- Peter Bailis, Alan Fekete, Michael J. Franklin, Ali Ghodsi, Joseph M. Hellerstein, and Ion Stoica, [Coordination Avoidance in Database Systems](https://www.vldb.org/pvldb/vol8/p185-bailis.pdf), PVLDB, 8(3):185-196, 2014. DOI: [10.14778/2735508.2735509](https://doi.org/10.14778/2735508.2735509). Extended version: [arXiv:1402.2237](https://arxiv.org/abs/1402.2237).
- Michael Whittaker and Joseph M. Hellerstein, [Interactive Checks for Coordination Avoidance](https://www.vldb.org/pvldb/vol12/p14-whittaker.pdf), PVLDB, 12(1), 2018. Extended version in The VLDB Journal, 2020, DOI: [10.1007/s00778-020-00628-3](https://doi.org/10.1007/s00778-020-00628-3).
- Joseph M. Hellerstein and Peter Alvaro, [Keeping CALM: When Distributed Consistency Is Easy](https://arxiv.org/abs/1901.01930), Communications of the ACM, 63(9):72-81, 2020. [DOI](https://doi.org/10.1145/3369736)
- Joseph M. Hellerstein, [Complete CALM](https://arxiv.org/abs/2602.09435), 2026.
