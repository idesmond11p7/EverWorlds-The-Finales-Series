# Master Work Scheme — SHIPSIM Research and Development

[ID: RP-01]
[STATUS: ACTIVE / MASTER PLAN]
[DATE: 2026-12-25]
[UPSTREAM: RP-00]
[DOWNSTREAM: RP-02..RP-06; all work packages]
[EVIDENCE: WORKING_PLAN]
[OPERATIONAL-STATE: NOT YET EXECUTED]

## 1. Execution philosophy

The programme is dependency-driven, not a rigid calendar. Work can proceed in parallel where evidence and dependencies permit. A stage is not considered complete because its documents exist; it completes when its exit conditions are met.

The operating loop is:

**Specify → Recover → Research → Model → Implement → Validate → Observe → Diagnose → Repair → Verify → Record → Improve.**

The programme should continuously alternate between abstract architecture and concrete roleplay trials. It must not spend months perfecting an architecture that has never been used in play.

## 2. Workstreams

### WS-A — Authority, recovery and architecture integrity
Recover all existing SHIPSIM-related files, branches, commits, prompts, tests, decisions and handoffs. Identify duplicates, supersession, missing source material and conflicting definitions. Reconstruct v0.4/v5.0 from actual available evidence without presenting a synthesis as original wording.

**Outputs:** source inventory; version chronology; authority matrix; architecture reconstruction; conflict register; preserved archive.

### WS-B — Ontology discovery and adaptive customisation
Specify how SHIPSIM interprets incomplete intent, discovers unfamiliar entities and causal primitives, detects gaps, researches relevant domains, proposes provisional models, asks consequential questions and configures new structures without requiring users to manipulate internal schemas.

**Outputs:** intent-to-model workflow; open-ontology protocol; uncertainty and confidence model; customisation contract; question-selection policy; extension lifecycle.

### WS-C — Reality and causal simulation
Study the general requirements for representing entities, processes, relations, boundaries, state, events, time, causality, constraints, environments, scale, uncertainty and emergent behavior. Do not assume every reality is physicalist or reducible to conventional mechanics.

**Outputs:** reality-model contract; event/state semantics; causal resolution rules; temporal and spatial model options; emergence and scale tests.

### WS-D — Agent, cognition and social life
Develop models for individual identity, perception, memory, attention, belief, goals, emotion, embodiment, decision-making, agency, social relationships, institutions and collective behavior. Distinguish real-world empirical findings from useful fictional abstractions.

**Outputs:** agent model; epistemic boundaries; autonomy scheduler; relationship model; social/institutional simulation methods; psychological continuity tests.

### WS-E — Substrate, capability and power ontology
Create a general reconstruction procedure for capabilities, technologies, powers, biological traits, tools and unfamiliar phenomena. The procedure must discover the relevant source, substrate, operation, interfaces, constraints, costs, failure modes and observable consequences. Energy-conversion models are optional hypotheses, not universal premises.

**Outputs:** capability reconstruction protocol; ontology-specific module design; interaction and countermeasure tests; evidence ledger.

### WS-F — Narrative, sensory and aesthetic rendering
Research how simulation state becomes readable and emotionally compelling presentation. Include prose craft, focalisation, information control, dialogue, pacing, visual design, silhouette, material appearance, sound, spatial staging and interface presentation. Rendering must not rewrite the underlying simulation.

**Outputs:** rendering contract; sensory scene protocol; prose evaluation rubric; visual/audio design research; diegetic-interface rules.

### WS-G — Computation, memory and tool orchestration
Determine which tasks belong in model reasoning, persistent files, structured state, deterministic code, retrieval, external tools or human judgment. Design tool use around actual task requirements, not tool availability.

**Outputs:** tool capability register; persistence architecture; retrieval and provenance workflow; state serialization plan; failure containment and recovery protocol.

### WS-H — Evaluation, adversarial testing and release
Build tests for ontology discovery, user experience, causal coherence, character agency, continuity, prose quality, adaptability, tool reliability and long-horizon stability. Run the same scenarios after significant changes.

**Outputs:** benchmark suite; test logs; regression corpus; release criteria; known-limitations register.

## 3. Phases and exit gates

### Phase 0 — Repository and source recovery
Tasks:
- Inventory the repository, SHIPSIM directory, all relevant branches and commits.
- Read every existing SHIPSIM module, including executable prompts and addenda.
- Locate all v0.4/v5.0 artifacts if they exist in Git history, branches, issues or related repositories.
- Record the provenance and exact status of every artifact.
- Preserve conflicting or obsolete material; do not erase it.

Exit gate: the team can explain what each version actually contains, what is missing, what supersedes what, and which sources remain unresolved.

### Phase 1 — Architecture reconciliation
Tasks:
- Extract v0.4/v5.0 principles and interfaces.
- Compare them against earlier repository architecture.
- Identify compatible foundations, real contradictions, abandoned ideas and untested proposals.
- Separate universal operations from setting-specific examples.
- Build a traceable architecture map.

Exit gate: one coherent architecture map with explicit authority and unresolved questions. No silent merge.

### Phase 2 — Knowledge acquisition
Tasks:
- Use RP-02 to build discipline-specific research questions.
- Identify foundational textbooks, peer-reviewed research, standards, technical documentation and specialist references.
- Establish a claim-to-source register.
- Research only what supports a real architectural or testing question.
- Record limitations, disagreements, scope and transferability.

Exit gate: every major workstream has a defensible knowledge base and a list of remaining uncertainties. No false claim of comprehensive knowledge.

### Phase 3 — Operational contracts
Tasks:
- Specify inputs, outputs, state, invariants, failure modes and handoffs for each runtime responsibility.
- Define how open ontology is preserved.
- Define how user intent is translated into candidate models.
- Define when the engine investigates, proposes, asks or abstains.
- Define persistence, epistemic separation, causal updates and rendering boundaries.

Exit gate: components can be tested independently and their interactions can be tested end-to-end.

### Phase 4 — Prototype and toolchain
Tasks:
- Select a target execution environment.
- Build the smallest playable end-to-end path.
- Use deterministic code or structured state where it materially improves reliability.
- Use language-model reasoning where interpretation, synthesis or open-ended generation is needed.
- Integrate retrieval and external research with provenance.
- Record all host-specific constraints.

Exit gate: a user can enter a reality, configure it through natural language, create or select a character, begin a scene, act, receive causally grounded results and preserve continuity.

### Phase 5 — Roleplay trials
Run several deliberately different settings:
- ordinary low-powered social setting;
- high-powered or supernatural setting;
- unfamiliar or nonstandard ontology;
- large-scale institutional or geopolitical setting;
- long-duration everyday-life simulation;
- high-stakes action with spatial and temporal constraints.

Exit gate: the system demonstrates adaptability rather than simply performing well on one genre.

### Phase 6 — Adversarial and long-horizon validation
Test contradictory inputs, missing information, ambiguous commands, unexpected phenomena, NPC independence, state drift, memory overload, tool failures, user corrections and extended time progression.

Exit gate: no unresolved fatal defects; major failures have mitigations; regression tests pass; known limitations are explicit.

### Phase 7 — Release and continuous improvement
Package a runtime prompt/configuration, tool instructions, user-facing setup, save/continuity procedure, evaluation results and release notes. Maintain a regression suite and versioned change history.

Exit gate: the product can be used without the author manually repairing its internal logic every few turns.

## 4. Dependency logic

- Architecture reconciliation depends on source recovery.
- Ontology discovery depends on architecture principles, but research can begin in parallel.
- Causal simulation depends on an explicit account of what counts as state, event, relation and change.
- Agent simulation depends on causal, temporal and epistemic contracts.
- Capability reconstruction depends on open ontology and evidence classification.
- Narrative rendering depends on simulation/presentation separation.
- Tool orchestration depends on task decomposition and actual host capabilities.
- Release depends on end-to-end tests, not merely completion of individual documents.

## 5. Work package completion template

Each work package must state:
1. Purpose and problem.
2. Source material and authority.
3. Questions being answered.
4. Research method and sources.
5. Proposed model or design.
6. Competing explanations and uncertainty.
7. Operational implications.
8. Tests and expected observations.
9. Dependencies and affected documents.
10. Decision status and next action.

## 6. Priority order

Immediate:
1. Recover and reconcile all SHIPSIM sources.
2. Build the v0.4/v5.0 architecture reconstruction.
3. Create the open-ontology/customisation protocol.
4. Build the knowledge and tool atlas.
5. Specify the minimum playable loop.
6. Establish the first cross-setting test bench.

Do not delay a playable prototype until every discipline is researched. Research should be question-led and iterative: build a narrow playable slice, discover its failure modes, then deepen the relevant knowledge.

## 7. Progress reporting

Every handoff should report:
- completed and verified;
- drafted but unverified;
- blocked and why;
- decisions required from the user;
- risks discovered;
- exact next operations.

Never report a phase as complete on the basis of file creation alone.
