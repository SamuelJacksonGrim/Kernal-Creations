# Kernal Foundations — v0.1

Status: proposed research specification, not an implementation contract or a validated theory.

## 1. Research question

What is the smallest computational substrate that can discover its available environment, configure itself within explicit resource constraints, observe outcomes, and preserve useful continuity across successive configurations?

A seed is a reproducible initial state plus a set of permitted developmental transitions. It is not a predetermined collection of cognitive subsystems. Different hosts may yield different configurations from the same seed.

## 2. Reduction

The following are proposed foundational concepts. They describe observable computational behavior, not claims about subjective experience.

| Primitive | Meaning |
|---|---|
| State | A representation of the system and its configuration at a logical instant. |
| Observation | Timestamped evidence about the host or system, including source, units and validity. |
| Resource | A measurable capacity or consumption dimension. |
| Constraint | A predicate specifying admissible states and actions. |
| Transition | A proposed or applied change from one state to another. |
| Record | Durable evidence of an observation, transition, or result. |

Relations are representable within state. Signals and feedback are observations. Memory is retained and selectively retrieved records. Development is a sequence of admissible transitions. Identity continuity is a property to define and test across transitions rather than a mandatory separate primitive.

This reduction is provisional: concepts may be combined or separated if experiments reveal a need.

## 3. Abstract semantics

Let S be the state, O an observation, C the constraints, and T a candidate transition. A transition is eligible only if its preconditions hold and its projected resource use fits the effective limits. Actual execution may still fail; admission is not proof of success. Record its observed outcome and commit durable state only after verification. Recover the previous consistent state when a transition fails.

A resource budget is a vector, not a single utilization percentage. RAM, VRAM, storage, CPU scheduling, energy and temperature have different units, time scales and failure modes. Unknown or stale measurements must be explicit rather than represented as zero consumption.

A candidate resource budget must respect the stricter of host policy, available capacity with reserved headroom, and the configured test limits. Resource estimates must include transient peaks and uncertainty. A deterministic, independent enforcement layer remains effective if a model is absent, slow, or wrong.

## 4. Minimal seed

The first experimental seed consists of:

1. A versioned initial configuration and schema.
2. A read-only host capability and resource observer.
3. A bounded state-transition mechanism operating over declared configurations.
4. An independent resource admission and enforcement mechanism.
5. A durable checkpoint and outcome record.

No LLM, embedding model, recursive reasoning engine, persistent background agent, or network service is necessary to test this minimum. The prototype may use a finite set of inert workload configurations; it does not need arbitrary code generation or self-modification.

### Operational cycle

Observe → estimate → propose → check → execute within limits → verify → record.

The proposer can later be replaced or augmented by a cognitive engine. It must not be necessary for emergency load shedding, resource enforcement, or owner-directed shutdown.

## 5. Environment and homeostasis

Observe available and used RAM/VRAM, CPU/GPU utilization and topology, storage capacity, clock and thermal state, power where available, and competing workload pressure. Record capability availability, sampling freshness, measurement uncertainty, and host-specific units.

The first implementation should use read-only telemetry and OS-supported process limits where available. It must not alter firmware, overclock settings, system protection, or unrelated processes. Unsupported sensors are explicitly unknown.

Resource limits must leave headroom for the host. Bounded workload reduction, deferral, or a clean stop are valid responses to scarcity. Host availability takes precedence over the experiment. Local execution is opt-in, visible, and stoppable. The experiment does not provision external resources or persist itself beyond the owner's configured execution scope.

## 6. Development versus cognition

Development changes configuration in response to evidence about available resources and workload outcomes. Cognition may later contribute prediction, interpretation, prioritization, or candidate selection.

Do not assume these require the same mechanisms. Do not require RFE-Core2 or any other historical engine. Do not import historical identity scores, symbolic constants, or biological analogies as universal invariants without independent justification.

## 7. First experiments

Use one seed, fixed synthetic workloads, recorded inputs, and a finite set of predeclared configurations. Begin with simulated host telemetry, then opt-in real host measurements and bounded local workloads.

| Test | Expected observable result |
|---|---|
| Same seed, distinct resource profiles | Different eligible configurations when resources differ. |
| Repeated seed and identical observation trace | Reproducible decisions under a deterministic policy. |
| Sudden reduction in available resources | Bounded reduction or safe stop without exhausting the test budget. |
| Missing or stale telemetry | Conservative fallback; no false claim of available capacity. |
| Invalid transition or failed workload | No invalid committed state; recovery and recorded failure. |
| Interrupted process and restart | Restore last verified checkpoint, not uncommitted state. |
| External stop | Prompt cessation of test work; no autonomous restart. |
| Fixed configuration baseline | Compare completed work, resource use, peak memory, recovery latency and overhead. |

Declare budgets, measurement methods, pass/fail thresholds and repetitions before each experiment. Distinguish simulated outcomes from measured host behavior. A successful demonstration of adaptation is not proof of unbounded development, cognition, or consciousness.

## 8. Open questions

- Can the proposed primitives be reduced further without losing testability?
- What is the smallest canonical state schema?
- Which resource constraints can be enforced on each supported host?
- What configuration differences count as meaningful development rather than ordinary installation choices?
- How should continuity be defined independently of a particular model?
- Which existing mechanisms survive reconstruction under the shared semantics?

## 9. Deliberately deferred

Language selection; distributed execution; learning policies; semantic memory; identity models; cognitive architecture; model-dependent integration; biological rhythm models; advanced topology changes.

These are research directions, not initial seed requirements. The first milestone is a bounded and measurable developmental experiment, not a fully populated cognitive system.
