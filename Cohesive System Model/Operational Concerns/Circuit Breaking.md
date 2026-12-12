---
realm: Operational Concerns
kind: operational-concern
created: 2026-12-11
updated: 2026-12-11
status: draft
aliases:
  - Circuit Breaker
  - Circuit Breakers
---

# Circuit Breaking

Circuit breaking suppresses attempts to a dependency when its recent outcomes show that it is failing or unavailable. Instead of sending each call and waiting for it to fail or time out, the caller fails fast for a cool-down interval and then probes to find out whether the dependency has recovered.

It is one of the [[Overload Control|overload-control]] mechanisms. Unlike [[Rate Limiting|rate limiting]] and [[Concurrency Limiting|concurrency limiting]], which respond to how much work is offered, a circuit breaker responds to how the dependency is behaving. Nygard described the pattern in *Release It!*, and Fowler's 2014 description made it widely known.

## States

A circuit breaker is a state machine around calls to one dependency:

| State | Calls | Transition |
| --- | --- | --- |
| **Closed** | Pass through; outcomes are recorded. | Opens when the trip condition holds. |
| **Open** | Rejected immediately without contacting the dependency. | Becomes half-open after the cool-down interval. |
| **Half-open** | A limited number of probe calls pass through. | Closes if the probes succeed; opens again if they fail. |

The trip condition is part of the claim. Common forms are a count of consecutive failures, a failure ratio over a window with a minimum number of calls, and a ratio of calls slower than a threshold. Which outcomes count as failures must be declared: a timeout or connection error indicates the dependency's health, while a validation error usually does not.

## What It Protects

A circuit breaker protects two parties:

- **The caller.** Calls to a failing dependency hold threads, connections, and memory until they time out. Without a breaker, a slow dependency can exhaust the caller's resources and spread the failure upstream. Failing fast keeps those resources available and lets the caller return a fallback or degraded result.
- **The dependency.** Removing load gives an overloaded or recovering dependency room to recover, instead of meeting it with the full offered load plus retries.

## As a Controller

A circuit breaker is a threshold feedback controller with hysteresis. It observes call outcomes, and its actuator is admission of calls to the dependency, enforced at the caller. In those terms it is client-side admission control driven by failure evidence rather than by capacity.

Its parameters are the trip condition, the cool-down interval, and the number of half-open probes. They are often fixed, but they can be set by an operator through [[Operational Control|operational control]] or adjusted by a [[Control Models|control model]].

Composition creates the familiar hazards of feedback control:

- **Synchronized recovery.** Many callers that trip together and reopen together send their probes and then their full load at the same moment. Jittered cool-down intervals reduce this.
- **Scope.** A breaker per dependency can open for every replica because one replica fails, while a breaker per replica may never see enough calls to trip. The scope should match the unit that fails independently. [[Load Balancing|Load balancing]] with outlier ejection is the per-destination counterpart that reroutes instead of failing.
- **Retries.** A [[Retry|retry]] policy should treat an open breaker as a reason to stop, not as another transient failure to retry.

## Semantics of a Rejected Call

A call rejected by an open breaker was never sent. The dependency did not see it, and no effect occurred. That is a stronger statement than a timeout, after which the effect is unknown.

The caller should be able to tell the two apart. A rejection by the breaker is safe to retry later without [[Idempotency|idempotency]] protection, while a timed-out call is not. A model that reports both as "failed" loses the distinction that recovery depends on.

## Distinctions

- **Rate limiting** applies a time-based budget regardless of the dependency's health.
- **Server-side [[Admission Control and Load Shedding|admission control]]** refuses work according to the server's own capacity. A circuit breaker refuses work at the caller according to observed outcomes.
- **Timeouts** bound one call. A circuit breaker uses the outcomes of many calls to decide whether to make the next one.

## Modeling Checks

- Which dependency or destination does the breaker guard, and is that the unit that fails independently?
- Which outcomes count as failures, and over what window and minimum volume?
- What does the caller do while the breaker is open: fail, serve a fallback, or degrade?
- How long is the cool-down interval, is it jittered, and how many probes are allowed?
- Can the caller distinguish a rejected call, which had no effect, from a timed-out call, whose effect is unknown?
- How do the breaker and the retry policy interact?

## Formal relations

- `refines`: [[Overload Control]] — Gives the overload mechanism that suppresses attempts to a dependency according to its observed outcomes rather than according to offered load.

## External References

- Michael T. Nygard, [Release It! Design and Deploy Production-Ready Software](https://pragprog.com/titles/mnee2/release-it-second-edition/), 2nd edition, Pragmatic Bookshelf, 2018. The "Stability Patterns" chapter covers circuit breakers. The first edition appeared in 2007.
- Martin Fowler, [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html), 2014.
