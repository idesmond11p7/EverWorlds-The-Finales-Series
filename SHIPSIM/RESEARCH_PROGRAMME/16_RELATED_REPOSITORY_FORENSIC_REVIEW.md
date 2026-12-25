# Related Repository Forensic Review — Everworld 6, Lorekeeper and Ledger

[ID: GHF-16]
[STATUS: ACTIVE / SOURCE REVIEW]
[DATE: 2026-12-25]
[UPSTREAM: Public GitHub main branches inspected on 2026-12-25]
[DOWNSTREAM: RP-05, RP-06, OP-07, EP-09, CAP-10, RP-04]
[EVIDENCE: REPOSITORY SOURCE AND CODE INSPECTION]

## 1. Why this review matters

The SHIPSIM repository is not the only relevant source. Related repositories contain prior work on runtime architecture, causal state, process simulation, epistemic boundaries, prompt assembly, and a distinctive fictional ontology.

These sources must be used carefully:
- Everworld-6 is a technical and setting-specific digital-twin implementation/research project. It contains useful runtime and formalisation work, but it is not SHIPSIM's latest architecture.
- The-Lorekeeper contains ForeverWorlds / Ur-Worlds setting ontology. It is an excellent stress-test fixture for open-ontology reconstruction, but its lore is not universal SHIPSIM ontology.
- The-Ledger is an archive/provenance project, not a canon arbiter.

## 2. Everworld-6 repository

Repository: https://github.com/idesmond11p7/Everworld-6
Default branch: main
Observed tree: 88 entries; recursive tree reported not truncated.

Its README identifies the project as a source-level reverse-engineering analysis of SillyTavern prompt assembly, extension execution, state persistence, provider adapters, and an Everworld 6 digital-twin substrate.

### 2.1 Documentation groups

**SillyTavern forensic analysis**
- docs/01_prompt_pipeline_architecture.md
- docs/02_extension_system_and_injection.md
- docs/03_model_behavior_and_constraints.md
- docs/04_runtime_lifecycle_and_state_matrix.md
- docs/05_call_graph_and_prompt_assembly.md
- docs/06_extension_execution_order_and_determinism.md
- docs/07_generation_paths_and_divergence.md
- docs/08_prompt_mutability_matrix_and_state_authority.md
- docs/09_streaming_mechanics_and_failure_modes.md

**Everworld 6 formal substrate**
- docs/10_definitive_behavioral_contract.md
- docs/11_minimum_computational_substrate.md
- docs/12_formal_conceptual_structure.md
- docs/13_verification_and_adversarial_audit.md
- docs/15_state_transition_semantics.md
- docs/16_hostile_audit_state_transitions.md
- docs/17_causal_and_event_semantics.md
- docs/18_hostile_audit_causal_semantics.md
- docs/19_re_audit_causal_semantics.md
- docs/21_formal_causal_ledger_and_attribution_specification.md
- docs/22_continuous_process_integration_specification.md
- docs/23_counterfactual_branching_and_sandbox_specification.md
- docs/24_constitutive_domain_engine_contracts.md
- docs/25_epistemic_horizon_and_subjective_projection.md
- docs/26_master_upstream_ai_synchronization_briefing.md
- docs/27_foundational_intelligence_prompt_evaluation.md
- docs/28_foundational_continuity_and_context_integrity.md

The README's own map contains a numbering gap (14 and 20 are not in the recursive tree). Do not assume missing documents exist.

### 2.2 High-value technical ideas to investigate

**Minimum computational substrate (Doc 11)**

The eight proposed primitives are:
1. stable identity/lineage;
2. authoritative state store;
3. spatial and medium topology;
4. world-time coordinate;
5. continuous process model;
6. causal arbitration;
7. epistemic filter/projection;
8. ingress/egress schema gateway.

This is a useful derivation method: each primitive is justified by asking which requirement becomes impossible if it is removed. It can inform SHIPSIM's first playable substrate, but the primitives and meanings need generalisation against v0.4/v5.0 and unfamiliar ontologies.

**Formal conceptual structure (Doc 12)**

The document distinguishes entity identity, bodily vessel, psychology, epistemic model, space/apertures, world state, causal event ledger, continuous process, action pipeline, subjective projection and temporal continuum. Useful ideas include the separation of truth from belief, spatial boundaries as sensory filters, and continuous processes as state evolution across time skips.

Caution: the seven domains (physical, biological, psychological, epistemic, relational, process and institutional) are a project-specific classification. They may be useful views or modules, but must not become SHIPSIM's universal closed list.

**State transition semantics (Doc 15)**

Contains a staged action/event pipeline, precondition checks, deterministic arbitration, state-delta construction, atomic commit, signal emission and epistemic integration. It also addresses process interruption, competing events, temporal advancement, dormancy and deterministic execution.

**Causal and event semantics (Doc 17; Docs 18–19 hostile audits)**

The causal model distinguishes action attempts, resolved events, state changes, failed actions, causal dependencies and process trajectories. Hostile audits expose overdetermination, preemption, cyclic dependencies, process provenance collapse, failed-action dependency conflation, field-mask pathologies and weak test specifications.

The lesson is not that the existing formal solution is automatically correct. It is that the architecture has been attacked with counterexamples and revised. SHIPSIM should preserve this adversarial audit culture.

**Formal causal ledger (Doc 21)**

Specifies typed state references, support structures, determination/commit packets, a causal ledger graph, structural validators, attribution and omission inference. This is a detailed candidate for provenance and causality research.

**Continuous process integration (Doc 22)**

Treats ongoing processes as time intervals with explicit integration, sampling, regime transitions, termination and branching. It highlights why endpoint-only sampling can miss intermediate threshold crossings. This is relevant to long time skips and continuous world activity.

**Counterfactual branching (Doc 23)**

Specifies isolated hypothetical timelines, snapshot ancestry, interventions, overlay causal ledgers and promotion records. Its anti-contamination rule is useful: a hypothetical branch must never mutate the authoritative actual timeline.

**Constitutive domain engines (Doc 24)**

Especially relevant to SHIPSIM's open-ontology goal. It separates structural admissibility from substantive truth and defines capability-based domain-engine registration, provenance, cross-domain causal relay and composite multi-engine commits. The useful direction is modular, domain-specific engines under a shared transaction/provenance boundary—not one universal physical-law engine.

**Epistemic horizon (Doc 25)**

Defines perceptual stimulus carriers, subjective belief graphs and typed epistemic states. The explicit UNKNOWN state must not collapse into FALSE; an agent lacking evidence cannot be assumed to know that a fact is absent. This is directly relevant to separating simulation truth, agent belief and player/presentation knowledge.

### 2.3 Code actually present

The src tree contains:
- core/state/StateStore.ts
- core/ledger/CausalLedgerDag.ts
- core/processes/ContinuousEngine.ts
- core/coupling/CouplingEngine.ts
- core/invariants.ts
- core/authority/AuthorityRegistry.ts
- types/causal.ts
- attribution/engine.ts
- tests/causal_adversarial_suite.ts
- scenarios/sanctum_scenario.ts
- React components for a comic-style scene, action dispatch, simulation controls, causal-ledger inspection and epistemic/state-path inspection.

This is more than a document-only project: state storage, ledger operations, a process engine, coupling/arbitration code, invariant validation and an adversarial test function exist.

### 2.4 Critical implementation caveats

1. ContinuousEngine.ts contains setting-specific references such as sanctum_environment, magma pressure/heat behavior, and fixed entities entity_ignis_vorax and entity_kaelen. This is not a universal process engine as currently implemented.
2. CouplingEngine.ts contains a hardcoded action-ID switch and setting-specific paths such as items.void_glass. It demonstrates an action-coupling prototype, not an extensible universal capability/domain engine.
3. scenarios/sanctum_scenario.ts seeds a fixed Dragon/Sanctum scenario. It is a test fixture, not a general world compiler.
4. package.json has dev, build, preview, clean and lint scripts, but no test script. tests/causal_adversarial_suite.ts exports runAdversarialRegressionSuite(), but the inspected repository metadata does not establish that it is automatically run.
5. The recursive repository tree contains no .github/workflows/ entries. No CI execution evidence was established by this inspection.
6. The README and synchronization briefing describe several invariants as verified or locked. Those are project claims. This review inspected source presence, not runtime execution or independent reproduction of every invariant.
7. Formal specifications contain exact thresholds and detailed mathematical contracts. Each must be checked for derivation, implementation correspondence and test validity; precision in notation is not proof of correctness.

**Conclusion:** Everworld-6 is a valuable engineering research source and prototype. Its architecture can inform SHIPSIM's runtime substrate, but its fixed domain assumptions and hardcoded scenario coupling must not be imported into the universal engine.

## 3. The-Lorekeeper repository

Repository: https://github.com/idesmond11p7/The-Lorekeeper

Its docs/lore directory contains setting-specific source material, including:
- 01_cosmology_and_ontology.md
- 02_magic_mwi_and_energy_economy.md
- 03_ki_somatic_mechanics.md
- 04_cacodictyology_144_hierarchies.md
- 05_underworld_realms_and_beast_manifolds.md
- 06_creative_philosophy_and_identity.md
- 07_cognition_hierarchy_and_astral_ecology.md
- 08_canon_sync_ch8_ch9_and_nomenclature.md

These documents demonstrate why SHIPSIM cannot assume one generic “magic” or “energy” model. The lore distinguishes physical matter states, metaphysical forms, multiple supernatural energy structures, Many-Worlds alignment, a distinct somatic Ki system, ontological hierarchies, and cognitive/astral ecologies.

This repository is an unusually useful **stress-test world** for the compiler because it contains overlapping, interacting and non-equivalent ontologies. It is not universal SHIPSIM architecture and must not be treated as the only kind of world the engine can model.

## 4. The-Ledger repository

Repository: https://github.com/idesmond11p7/The-Ledger

The inspected root contains project-record material, including ongoing workstream and diary records. Its role remains archival/provenance support. It is not the final authority for SHIPSIM architecture or ForeverWorlds canon merely by being an archive.

## 5. Transfer matrix: what to learn, not copy

| Source idea | SHIPSIM research use | Transfer boundary |
|---|---|---|
| Eight irreducible substrate primitives | Derive minimum runtime responsibilities | Re-derive against open ontology and v0.4/v5.0 |
| State store + causal ledger | Persistence and event provenance | Avoid assuming one fixed schema fits all domains |
| Continuous processes | Time skips and background evolution | Domain-specific solvers must supply actual laws |
| Spatial apertures and sensory propagation | Perception and information boundaries | Channel types and propagation rules are setting-dependent |
| Tripartite epistemics | Separate reality, agent belief and projection | Reconcile with v0.4/v5.0's exact layer semantics |
| Constitutive domain engines | Pluggable domain-specific rule systems | Do not impose Everworld's physical/biological/cognitive engines universally |
| Counterfactual timelines | Safe scenario exploration | Require snapshot completeness and isolation tests |
| Hostile audit cycle | Architecture validation culture | Every claimed invariant must have executable non-tautological tests |
| Lorekeeper's multiple ontologies | Stress-test unfamiliar ontology reconstruction | Keep all Lorekeeper concepts setting-scoped |

## 6. Immediate SHIPSIM implications

1. Compare Everworld-6's eight substrate primitives with the v0.4 four-layer architecture and v5.0 six-pass compiler. Do not merge them until their different responsibilities are understood.
2. Investigate a modular domain-engine pattern as a candidate implementation route for open ontology.
3. Reconstruct the causal ledger and continuous process ideas as reusable operations, not as a fixed physical schema.
4. Use Lorekeeper's separate magic, Ki, matter, cognition and metaphysical systems as an ontology stress test.
5. Audit the existing Everworld-6 test harness and establish how it can be executed reproducibly before relying on its PASS claims.
6. Compare all Everworld-6 hostile-audit findings with SHIPSIM's known failure modes and preserve counterexamples as regression tests.
7. Keep the Everworld-6 codebase unchanged. This review does not authorise a cross-repository port or modification.

## 7. Source pointers

- Everworld-6 README: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/README.md
- Minimum substrate: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/11_minimum_computational_substrate.md
- Formal conceptual structure: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/12_formal_conceptual_structure.md
- State transitions: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/15_state_transition_semantics.md
- Causal/event semantics: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/17_causal_and_event_semantics.md
- Hostile causal audit: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/18_hostile_audit_causal_semantics.md
- Causal ledger specification: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/21_formal_causal_ledger_and_attribution_specification.md
- Continuous process integration: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/22_continuous_process_integration_specification.md
- Counterfactual branching: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/23_counterfactual_branching_and_sandbox_specification.md
- Constitutive domain engines: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/24_constitutive_domain_engine_contracts.md
- Epistemic horizon: https://github.com/idesmond11p7/Everworld-6/blob/main/docs/25_epistemic_horizon_and_subjective_projection.md
- Lorekeeper ontology: https://github.com/idesmond11p7/The-Lorekeeper/tree/main/docs/lore

## 8. Review status

- Repository trees inspected.
- Major formal documents read at section and content level.
- Core code files inspected statically.
- Test harness presence confirmed.
- Automated test execution NOT established.
- Cross-repository port NOT performed.
- Architecture transfer decisions remain PROPOSED pending reconciliation with SHIPSIM v0.4/v5.0.
