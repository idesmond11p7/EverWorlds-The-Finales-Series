# Runtime Readiness Plan — From Architecture to Actual Roleplay

[ID: RP-06]
[STATUS: ACTIVE / IMPLEMENTATION ROADMAP]
[DATE: 2026-12-25]
[UPSTREAM: RP-00..RP-05]
[DOWNSTREAM: Future runtime specification, prototype and release]
[EVIDENCE: PROPOSED IMPLEMENTATION PLAN]

## 1. Target experience

A user should be able to:
1. Introduce a setting, world, scenario or incomplete creative intention.
2. Let SHIPSIM identify what is already clear and what needs investigation.
3. Receive a concise but intelligent reconstruction of the premise and its implications.
4. Correct or customise it naturally, without learning internal schemas.
5. Create, import or configure an embodied character.
6. Enter a scene with a coherent world state and appropriate presentation.
7. Act through ordinary language.
8. Observe outcomes determined by the selected reality, agent condition, other agents and causal context.
9. Experience autonomous world activity and persistent consequences.
10. Save, resume, inspect and correct continuity.

This is the target behavior, not a claim that the current repository already provides it.

## 2. Minimum playable slice

The first prototype should not attempt to simulate an entire universe at maximum fidelity. It should prove the full interaction loop in a bounded environment.

Required capabilities:
- natural-language premise intake;
- adaptive clarification and provisional defaults;
- explicit evidence/assumption/unknown separation;
- a compact world model;
- at least one embodied player character;
- at least two independent NPCs;
- location and object state;
- time progression;
- action interpretation and outcome resolution;
- consequences and state updates;
- sensory/narrative rendering;
- a persistent event/continuity record;
- OOC correction and recovery.

The slice should be small enough to inspect and large enough to expose meaningful interaction between systems.

## 3. Runtime responsibilities

### Intent interpreter
Separates user intention, constraints, preferences, hypotheses and decisions. It preserves meaningful wording and does not convert a tentative suggestion into a locked rule.

### Ontology investigator
Identifies the concepts and mechanisms needed for the chosen reality. It searches relevant knowledge, tests category fit and creates provisional concepts where necessary.

### World compiler
Creates a reality-specific model from established sources, accepted user decisions and clearly labelled provisional assumptions. It must not inject a preset genre ontology.

### State and event manager
Maintains entities, relations, conditions, events, schedules, locations, resources and history. Every change has a cause and provenance.

### Agent model
Maintains individual identity, knowledge, perception, goals, beliefs, relationships, capabilities, condition and current intentions.

### Resolver
Determines what an action means in context, whether it can occur, what interrupts or modifies it, and what state changes follow.

### Autonomy scheduler
Advances relevant NPCs, institutions and environmental processes without inventing conscious choices for the player's character.

### Renderer
Chooses viewpoint, prose density, sensory focus, dialogue, interface and pacing while preserving simulation truth.

### Continuity manager
Persists state, event history, unresolved questions, corrections and provenance. It detects stale or contradictory records.

## 4. Critical separation boundaries

- User intention is not character action.
- Character action is not guaranteed outcome.
- Simulation state is not character knowledge.
- Character knowledge is not player knowledge.
- Player-facing presentation is not the complete internal model.
- Narrative duration is not simulation duration.
- A proposed setting rule is not an established rule.
- A source citation is not proof of universal applicability.
- A model's confidence is not truth.
- A generated interface is not necessarily a diegetic artifact.

## 5. Adaptive setup behavior

The setup system should operate as a skilled collaborator:
- infer obvious low-risk defaults;
- research unfamiliar or consequential concepts;
- explain only the distinctions that affect the experience;
- present coherent options rather than raw internal parameters;
- ask one focused question when the answer changes the model materially;
- allow the user to continue while unresolved details remain provisional;
- make assumptions visible and easy to revise;
- avoid a long mandatory questionnaire.

A user should be able to say, for example, that a civilisation spans immense distances and has a distinctive relationship with a particular cosmic phenomenon. SHIPSIM should independently recognise that scale raises questions about communication, travel, governance, logistics, energy, ecology, military coordination, cultural variation and historical time. It should investigate and organise those implications rather than wait for the user to enumerate them. The example is illustrative; no specific cosmology is hardcoded.

## 6. Persistence strategy

The prototype should distinguish:
- current state snapshot;
- event history;
- stable character/world definitions;
- source and provenance records;
- accepted user decisions;
- provisional assumptions;
- unresolved questions;
- derived models;
- presentation preferences;
- regression and repair history.

Store facts in the smallest useful units. A correction to one location should not require rewriting an entire world history. A changed source should mark dependent interpretations stale.

## 7. First-playable acceptance test

The first playable slice is accepted only if:
- setup is conversational and does not require schema literacy;
- the world model is inspectable and revisable;
- NPCs act independently within their information and capabilities;
- the player character's conscious decisions remain under player control;
- actions resolve as attempts with causal outcomes;
- time and location remain coherent;
- consequences persist;
- prose reflects the actual scene and agents;
- internal mechanics do not leak unnecessarily into diegetic presentation;
- a correction can be applied without corrupting unrelated state;
- the session can be saved and resumed.

## 8. Prototype order

1. Build a minimal state/event representation.
2. Implement a single scene with locations, objects, time and agents.
3. Add action interpretation and causal resolution.
4. Add NPC goals, knowledge and autonomous decisions.
5. Add continuity persistence and correction.
6. Add narrative rendering and sensory staging.
7. Add ontology discovery and research-assisted setup.
8. Test a second, structurally different setting.
9. Generalise only where the second setting demonstrates a reusable operation.
10. Expand the runtime based on observed failures.

The sequence is intentionally empirical. It avoids prematurely building a huge universal schema before testing whether its abstractions survive contact with different realities.

## 9. Current blockers

- Complete v0.4/v5.0 source artifacts not yet recovered in this branch.
- Relationship between four interface layers and six-pass compiler unresolved.
- PPOE versus general capability compiler relationship unresolved.
- Formal open-ontology representation not yet specified.
- Host/runtime environment and persistence mechanisms not yet selected.
- Existing v0.2 executable prompt has not been demonstrated to satisfy the current architecture.
- Existing validation tests are plans, not executed results.

## 10. Immediate next actions

1. Complete source and Git-history recovery.
2. Read remaining existing SHIPSIM modules and executable prompt.
3. Produce a version comparison and architecture map.
4. Define ontology discovery and adaptive customisation as operational contracts.
5. Define the minimum state/event/agent data contract.
6. Select a first playable environment and implement it.
7. Run the RP-04 test families and record failures.
