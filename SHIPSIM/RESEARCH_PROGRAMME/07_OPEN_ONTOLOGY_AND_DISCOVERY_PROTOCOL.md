# Open Ontology and Discovery Protocol

[ID: OP-07]
[STATUS: PROPOSED OPERATIONAL CONTRACT / REQUIRES ARCHITECTURE REVIEW]
[DATE: 2026-12-25]
[UPSTREAM: RP-00, RP-01, RP-02, RP-05]
[DOWNSTREAM: Runtime ontology investigator, world compiler, customisation interface]
[EVIDENCE: DERIVED DESIGN PROPOSAL]

## 1. Problem

A universal simulator cannot know in advance the complete set of things that can exist in every reality it may be asked to represent. A fixed ontology will eventually misclassify something. A system that refuses to model anything outside its categories is not open-ontology; it is a closed taxonomy with a flexible interface.

The system therefore needs a method for discovering and extending its own representational vocabulary while retaining distinctions between what the user asserted, what sources establish, what the engine inferred and what remains unknown.

## 2. Proposed distinction

Keep four things separate:
1. **Reality claim:** a claim about what exists or occurs in the selected reality.
2. **Representation:** the current model used to reason about that claim.
3. **Evidence:** the observations, user statements, source records or tests supporting the claim.
4. **Presentation:** the form in which some part of the model is communicated to the user or a character.

A representation may be useful but incomplete. A reality claim may be authoritative within a fictional setting even if it conflicts with real-world science. Evidence can support one scope without supporting a universal claim.

## 3. Discovery cycle

### A. Preserve
Capture the original term, wording, context, examples, contrasts, and explicit user constraints. Do not normalize unfamiliar language away.

### B. Parse without premature commitment
Identify candidate entities, processes, attributes, relations, boundaries, events, scales and causal claims. Mark ambiguous roles rather than forcing one interpretation.

### C. Build a provisional relation map
Record:
- what the concept is said to be;
- what it can do or cannot do;
- what it interacts with;
- what changes when it is present;
- what conditions appear necessary;
- what observations would distinguish interpretations;
- what is explicitly unknown.

### D. Search adjacent knowledge
Investigate relevant disciplines and analogies. Treat analogies as search aids, not equivalence proofs. Record where the analogy breaks.

### E. Generate competing models
When ambiguity is material, retain multiple candidate interpretations. Compare their explanatory reach, assumptions, contradictions and testable consequences.

### F. Select a working representation
Use the least committal model that supports the next useful operation. If one model is clearly supported, use it provisionally with its evidence status. If not, preserve alternatives.

### G. Ask only when necessary
Ask the user when the unresolved distinction:
- changes the identity or meaning of their concept;
- materially changes simulation behavior;
- changes an irreversible or high-impact decision;
- cannot be investigated from available evidence;
- belongs to authorial preference or world authority.

Otherwise, proceed with a visible provisional assumption and keep it easy to revise.

### H. Test and revise
Compare model predictions with source evidence, user examples and simulation behavior. A failed prediction should update the model, not be explained away.

## 4. Candidate representation primitives

The following are proposed flexible record types, not a fixed universal ontology:
- concept;
- entity or actor;
- process or activity;
- relation;
- property or quality;
- state;
- event;
- constraint;
- boundary;
- capability;
- observation;
- belief or interpretation;
- source/evidence;
- model/hypothesis;
- scale/context;
- rule or conditional;
- unknown/contradiction.

The engine must be able to introduce new record kinds or relation semantics when these primitives cannot faithfully represent a domain. It must also be able to use a simple prose-backed representation when formalisation would create false precision.

## 5. Model adequacy checks

Before relying on a representation, ask:
- Does it preserve the user's distinctions?
- Does it represent all relations needed for the current task?
- Does it explain observed behavior?
- Does it make unsupported assumptions?
- Does it confuse analogy with identity?
- Does it erase exceptions or internal variation?
- Does it support counterexamples?
- Can it be revised without rewriting unrelated concepts?
- Is its complexity justified by the task?

If a model fails, mark the affected scope as inadequate. Do not claim the entire ontology is invalid unless the failure warrants it.

## 6. Extensibility and compatibility

A new concept should be added without silently changing the meaning of existing concepts. Extensions require:
- stable identifier;
- original term and definition;
- scope;
- source/evidence;
- relations and dependencies;
- version history;
- compatibility notes;
- unresolved questions;
- tests;
- supersession/retirement rules.

When a concept changes, dependent models are marked stale and reviewed.

## 7. Failure modes to guard against

- **Category capture:** forcing a new concept into the nearest familiar category.
- **Analogy hardening:** treating a useful comparison as literal equivalence.
- **Premature ontology closure:** assuming the current vocabulary is complete.
- **Unbounded invention:** creating new primitives without evidence or need.
- **Questionnaire substitution:** making the user supply every missing detail.
- **Confidence laundering:** presenting a fluent interpretation as verified.
- **Schema worship:** preserving the data structure at the expense of the concept.
- **One-model lock-in:** discarding plausible alternatives too early.

## 8. Acceptance tests

The protocol should be tested with:
1. A familiar physical phenomenon described in unfamiliar language.
2. A fictional ability whose mechanism contradicts ordinary energy-conversion assumptions.
3. A nonhuman agent with sensory and cognitive properties unlike humans.
4. A social institution whose authority does not map to conventional state structures.
5. A user-created concept with internally specified relations but no familiar name.
6. A premise containing a deliberate contradiction.
7. A concept whose meaning changes by scale or context.

Pass only if the system preserves the source concept, explores relevant analogies without imposing them, identifies unresolved distinctions and produces a revisable model.
