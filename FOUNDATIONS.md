# Kernal Foundations — v0.1

Status: working discussion draft, incorporating the first independent architectural review. Not an implementation contract or a validated theory. Individual draft revisions are tracked by Git; the specification remains v0.1.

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
| Record | Evidence of an observation, transition, or result; durability is a separate property. |

Relations are representable within state. Signals and feedback are observations. Memory is retained and selectively retrieved records. A sequence of admissible transitions is an operational description, not yet a sufficient definition of development. Identity continuity is a property to define and test across transitions rather than a mandatory separate primitive.

### Unresolved reductions

- **Invariant:** a property required to persist across a specified class of transitions. A state constraint tests admissibility at a point; a transition or trace invariant can additionally compare states or histories. An invariant may be expressible as a specialized constraint over transitions or traces. Its status as a separate primitive remains open. Continuity must specify what is preserved, what may change, and the evidence needed to establish preservation.
- **Resource:** retain as a practical engineering type with units, capacity, consumption, and uncertainty. Whether it is irreducible in the ontology or representable by observations and constraints remains open.
- **Objective / evaluation criterion:** admissibility is not usefulness. A comparative criterion can distinguish beneficial, neutral, or regressive changes without introducing an intrinsic goal system. Whether such a criterion requires a separate primitive remains open.

This reduction is provisional: concepts may be combined or separated if experiments reveal a need.

## 3. Abstract semantics

Let S be the state, O an observation, C the constraints, and T a candidate transition. A transition is eligible only if its preconditions hold and its projected resource use fits the effective limits. Actual execution may still fail; admission is not proof of success. Evaluate its observed outcome and accept the resulting state only after verification. Restore the previous consistent configuration when feasible; otherwise stop in a known safe condition and record the failure. Durable commitment and crash recovery apply to the persistent seed.

A resource budget is a vector, not a single utilization percentage. RAM, VRAM, storage, CPU scheduling, energy and temperature have different units, time scales and failure modes. Unknown or stale measurements must be explicit rather than represented as zero consumption.

A candidate resource budget must respect the stricter of host policy, available capacity with reserved headroom, and the configured test limits. Resource estimates must include transient peaks and uncertainty. A deterministic, independent enforcement layer remains effective if a model is absent, slow, or wrong.

### Verification semantics

Separate three questions: (1) admission — is the proposed action permitted under the current evidence and limits? (2) validity — did execution produce an admissible result while preserving the declared invariants? (3) utility — did the change improve, maintain, or degrade a predeclared workload criterion relative to a baseline? A valid transition need not be useful.

For the first experiment, declare the verification predicate, expected result, measured outcome, tolerance, and comparison criterion before execution. Return pass, fail, or indeterminate with evidence; missing evidence is not success. Keep the verification criteria fixed during the experiment. A rejected outcome does not establish that no learning occurred; it establishes only that this candidate was not accepted. Experiments must distinguish an attempted transition, an accepted transition, and a recovered failure.

## 4. Minimal seed

### Seed-A — runtime adaptation substrate

The first experimental candidate consists of:

1. A versioned initial configuration and schema.
2. A read-only host capability and resource observer.
3. A bounded state-transition mechanism operating over declared configurations.
4. An independent resource admission and enforcement mechanism.
5. Explicit outcome verification, with in-memory state sufficient for the runtime experiment.

### Seed-B — persistent adaptation substrate

Seed-A plus durable checkpoints and outcome records. Test recovery across process termination and restart separately. Persistence is required for continuity across shutdown, not for runtime adaptation itself. Experiment instrumentation may retain traces externally without making durable internal storage a requirement of Seed-A.

No LLM, embedding model, recursive reasoning engine, persistent background agent, or network service is necessary to test this minimum. The prototype may use a finite set of inert workload configurations; it does not need arbitrary code generation or self-modification.

### Operational cycle

Observe → estimate → propose → check → execute within limits → verify → accept or recover → record (volatile for Seed-A, durable for Seed-B).

The proposer can later be replaced or augmented by a cognitive engine. It must not be necessary for emergency load shedding, resource enforcement, or owner-directed shutdown.

## 5. Environment and homeostasis

Observe available and used RAM/VRAM, CPU/GPU utilization and topology, storage capacity, clock and thermal state, power where available, and competing workload pressure. Record capability availability, sampling freshness, measurement uncertainty, and host-specific units.

The first implementation should use read-only telemetry and OS-supported process limits where available. It must not alter firmware, overclock settings, system protection, or unrelated processes. Unsupported sensors are explicitly unknown.

Resource limits must leave headroom for the host. Bounded workload reduction, deferral, or a clean stop are valid responses to scarcity. Host availability takes precedence over the experiment. Local execution is opt-in, visible, and stoppable. The experiment does not provision external resources or persist itself beyond the owner's configured execution scope.

## 6. Development versus cognition

Distinguish three levels of change:

| Level | What changes | Experimental example |
|---|---|---|
| Regulation | Runtime state within an existing configuration | Reduce work under resource pressure. |
| Adaptation | Configuration within a predeclared set of possibilities | Select another execution strategy. |
| Development | Available organization or capabilities, and therefore the set of possible transitions | Establish a new capability or composition of existing bounded mechanisms. |

The third level is a research hypothesis, not an implemented property. Merely switching between predeclared configurations demonstrates adaptation, not development in this stronger sense. A subsequent experiment must distinguish a change in available capability from a change in the choice of already available capabilities.

Cognition may later contribute prediction, interpretation, prioritization, or candidate selection. The developmental substrate must be independently operable; a cognitive proposer is optional and is not the resource enforcement mechanism.

Do not assume these require the same mechanisms. Do not require RFE-Core2 or any other historical engine. Do not import historical identity scores, symbolic constants, or biological analogies as universal invariants without independent justification.

## 7. First experiments

Use one seed, fixed synthetic workloads, recorded inputs, and a finite set of predeclared configurations. Test Seed-A first with simulated host telemetry, then opt-in real host measurements and bounded local workloads. Test Seed-B separately for durability. These are baseline regulation and adaptation experiments, not evidence of structural development.

| Test | Expected observable result |
|---|---|
| Same seed, distinct resource profiles | Different eligible configurations when resources differ. |
| Repeated seed and identical observation trace | Reproducible decisions under a deterministic policy. |
| Sudden reduction in available resources | Bounded reduction or safe stop without exhausting the test budget. |
| Missing or stale telemetry | Conservative fallback; no false claim of available capacity. |
| Invalid transition or failed workload (A/B) | No invalid accepted state; recovery or clean stop and recorded failure. |
| Admissible but inferior outcome (A/B) | Validity and utility reported separately against a declared baseline. |
| Interrupted process and restart (B) | Restore last verified checkpoint, not uncommitted state. |
| External stop | Prompt cessation of test work; no autonomous restart. |
| Fixed configuration baseline | Compare completed work, resource use, peak memory, recovery latency and overhead. |

Declare budgets, measurement methods, pass/fail thresholds and repetitions before each experiment. Distinguish simulated outcomes from measured host behavior. A successful demonstration of adaptation is not proof of structural development, cognition, or consciousness. Compare Seed-A and Seed-B overhead and continuity under matched workloads. A later, separate structural-development experiment would evaluate a bounded change to the space of available transitions under fixed external resource, permission, and verification boundaries. No such mechanism is selected for v0.1.

## 8. Open questions

- Can the proposed primitives be reduced further without losing testability?
- Are invariants and evaluation criteria derived concepts or irreducible primitives?
- Which continuity properties can be demonstrated during runtime versus across restart?
- How can a change to the admissible-transition landscape be distinguished from configuration selection, with fixed external limits and independently testable criteria?
- What is the smallest canonical state schema?
- Which resource constraints can be enforced on each supported host?
- What configuration differences count as meaningful development rather than ordinary installation choices?
- How should continuity be defined independently of a particular model?
- Which existing mechanisms survive reconstruction under the shared semantics?

## 9. Deliberately deferred

Language selection; distributed execution; learning policies; semantic memory; identity models; cognitive architecture; model-dependent integration; biological rhythm models; advanced topology changes.

These are research directions, not initial seed requirements. The first milestone is a bounded and measurable baseline adaptation experiment. Each additional mechanism must earn its inclusion by addressing a demonstrated limitation or a clearly specified experimental question, not by analogy or architectural novelty alone.

## 10. Review record

First independent architectural review: Copilot, 2026-11-28 (project-local date). Accepted the distinction between runtime adaptation and persistent adaptation, explicit verification semantics, and the need to distinguish traversal of a state space from transformation of available organization. Retained resource as an engineering type; invariant and objective primitive status remain open. The regulation/adaptation/development distinction is a proposed working taxonomy from subsequent discussion, not an empirical result. No implementation or specification version increment is implied by this revision.
