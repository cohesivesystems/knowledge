---
realm: Operational Concerns
kind: operational-concern
created: 2026-06-24
updated: 2026-12-11
---

# Retry

Retry is the controlled repetition of an operation after a transient failure, timeout, conflict, or unavailable dependency.

Retry changes the operational shape of a system because the same input may be observed more than once by the same or different [[Observer|observers]].

Retry is one recovery strategy: it re-drives incomplete or transiently failed work when the original input remains valid and duplicate effects are controlled.

Retry is also a feedback path. If timeouts cause enough additional attempts to keep effective demand above service capacity, retry can turn a transient overload into [[Metastability|a metastable regime]] that persists after the initiating fault has cleared.

## Time Replication

Retry can be read suggestively as **time replication**: the same operational intent is preserved and re-presented across successive moments. It does not replicate the resulting [[State|state]]; it replicates the opportunity for a [[Command|command]] or operation to take effect when failure may be transient.

In this sense, retry is a replication of time rather than state. State-machine replication uses [[Consensus|consensus]] or another ordering mechanism to replicate an agreed sequence of operations across space, so multiple replicas apply the same [[Transition|transition]] rules and produce equivalent state. Retry repeats an attempt across time, so a boundary may eventually observe, reject, or commit the intent. State-machine replication asks which replica or log position counts; retry asks which attempt counts.

When failure is deterministic, the input is invalid, or the required dependency cannot become available under the system assumptions, time replication does not add resilience. It only repeats work.

A retry policy should define:

- Which failures are retryable.
- Retry limits, backoff, and jitter.
- Which layer retries, and which budget bounds the total attempts per request.
- Which signals stop retrying, such as an overload rejection, an open [[Circuit Breaking|circuit breaker]], or an expired deadline.
- Whether retries preserve ordering.
- Which idempotency key, command id, event id, or version check prevents duplicate effects.
- How exhausted retries are surfaced for recovery.

Retries are safe only when paired with explicit [[Idempotency|idempotency]], appropriate [[Delivery Semantics|delivery semantics]], and clear recovery behavior.

## Retry as Load

Every retry is additional offered load, and it arrives when the dependency is already failing. Retry is therefore also governed by [[Overload Control|overload control]]: without limits, the mechanism that recovers from transient failure is the one most likely to keep a failure from being transient.

- **Amplification across layers.** When several layers each retry, the attempts multiply. Three layers that each make three attempts can turn one failing request into 27 attempts at the bottom. Retrying at one layer, usually the one closest to the user or the one that holds the idempotency key, bounds this.
- **Backoff.** Increasing the delay between attempts, commonly exponentially up to a cap, lowers the retry rate while the failure lasts.
- **Jitter.** Randomizing each delay prevents clients that failed together from retrying together. Without jitter, exponential backoff still produces synchronized waves.
- **Retry budgets.** Limiting retries to a fraction of recent requests, per client or per process, bounds the extra load that retries can add regardless of how many requests fail.
- **Deadlines.** Propagating the caller's deadline lets a lower layer stop retrying once the result can no longer be used.
- **Honoring refusal.** An overload rejection, a `Retry-After` hint, or an open circuit breaker is a request to send less. Treating it as one more transient failure defeats the mechanism that issued it.

These limits are settings, and like other overload-control settings they can be fixed, changed by an operator, or adjusted by a [[Control Models|control model]].

Hedging is a related technique: a second attempt is sent before the first has failed, and the first result to arrive is used. It trades extra load for lower tail latency, so it needs the same budgets and the same idempotency guarantees as retry.

## External References

- Marc Brooker, [Timeouts, Retries, and Backoff with Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/), Amazon Builders' Library.
- Marc Brooker, [Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/), AWS Architecture Blog, 2015.
- Google, [Handling Overload](https://sre.google/sre-book/handling-overload/) and [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/), *Site Reliability Engineering*, 2016.
