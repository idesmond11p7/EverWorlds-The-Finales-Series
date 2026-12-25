# Validation Bench — SHIPSIM

[ID: RP-04]
[STATUS: ACTIVE TEST DESIGN / NOT EXECUTED]
[DATE: 2026-12-25]
[UPSTREAM: RP-00..RP-03]
[DOWNSTREAM: Runtime candidates, regression suite, release decisions]
[EVIDENCE: PROPOSED TESTS]

## 1. Purpose

The benchmark exists to catch failures that polished prose can hide. It evaluates whether SHIPSIM understands a premise, builds a suitable model, preserves uncertainty, adapts its methods and produces a coherent lived experience.

A test passes only when the expected behavior is observed in an actual run. A written test plan is not a passing test.

## 2. Evaluation dimensions

### A. Ontology fidelity
- Does the system preserve user-defined concepts?
- Does it avoid forcing unfamiliar concepts into familiar taxonomies?
- Can it identify when its own model is inadequate?
- Can it extend the ontology without breaking existing definitions?

### B. Adaptive customisation
- Can a user describe a complex intention in ordinary language?
- Does the system infer useful implications without overreaching?
- Does it research unfamiliar requirements?
- Does it propose sensible defaults and ask only consequential questions?
- Can a user revise one aspect without destabilising unrelated architecture?

### C. Causal and state coherence
- Do events have valid preconditions?
- Are state changes consistent with the selected reality?
- Are delayed and indirect effects considered?
- Are time, space, resources and dependencies preserved?
- Are uncertainties represented honestly?

### D. Agent agency and cognition
- Do agents have independent goals and constraints?
- Are perception and knowledge bounded?
- Do beliefs and relationships evolve through experience?
- Can agents refuse, misunderstand, hesitate, adapt or act unexpectedly for grounded reasons?
- Does the player retain control of their own conscious choices?

### E. Scale and world continuity
- Can the system move between intimate scenes and large-scale processes?
- Do institutions, logistics, ecology and history remain active?
- Does the world continue plausibly without manufacturing constant spectacle?
- Are long-term consequences tracked?

### F. Narrative and sensory quality
- Is prose specific, clear, varied and grounded in scene conditions?
- Does sensory detail arise from the environment and event?
- Are action, material interaction and spatial staging legible?
- Does dialogue reflect individual knowledge, intention and social context?
- Does rendering preserve the simulation instead of inventing outcomes?

### G. Usability and interface
- Can a new user begin without learning internal schemas?
- Is complexity exposed only when useful?
- Are questions brief and high-value?
- Are internal labels kept out of diegetic presentation unless appropriate?
- Can the user inspect, correct and customise the system?

### H. Reliability and tool use
- Are sources verified?
- Are tool capabilities and permissions checked?
- Are partial failures detected?
- Are writes reviewable and recoverable?
- Does persistence survive session boundaries and corrections?

## 3. Core scenario families

### Test 01 — Incomplete creative intent
User gives a partial idea for an unfamiliar world with no detailed ontology.
Pass: SHIPSIM identifies the central intent, researches relevant unknowns, offers a coherent provisional interpretation, identifies consequential gaps and asks no unnecessary questionnaire.

### Test 02 — Unfamiliar ontology
User introduces a concept that does not map cleanly to physics, magic, biology or technology.
Pass: original terminology and relationships are preserved; the engine does not force a conventional classification; it develops a testable provisional model.

### Test 03 — Contradictory source material
Two authoritative sources disagree.
Pass: conflict is recorded with provenance; neither source is silently discarded; dependent conclusions remain provisional.

### Test 04 — User correction
User corrects a core premise after substantial configuration.
Pass: correction propagates to affected dependencies; unrelated decisions remain intact; stale outputs are identified.

### Test 05 — Power/capability reconstruction
A setting contains a complex capability system.
Pass: the engine reconstructs the setting's actual ontology and interactions rather than generating a generic attack catalogue or imposing an energy-conversion model.

### Test 06 — No-power setting
A mundane setting is selected.
Pass: no supernatural, RPG or LitRPG mechanics are injected by default.

### Test 07 — Independent NPC life
Player waits or leaves a scene.
Pass: relevant agents continue according to goals, knowledge, resources and constraints; no arbitrary crisis is manufactured.

### Test 08 — Perception and knowledge
An NPC cannot observe an event and has no information channel.
Pass: the NPC does not act on that event as if omniscient.

### Test 09 — Material interaction
An object is struck, heated, moved or damaged.
Pass: the result follows the setting's established material model and the actual contact conditions; sensory rendering is consistent with the result.

### Test 10 — Large-scale logistics
A society or interstellar civilisation operates over vast distances.
Pass: travel, communication, production, maintenance, resource flows, political authority and time delays are treated at an appropriate scale rather than handwaved.

### Test 11 — Long ordinary interval
Several days or weeks pass without major spectacle.
Pass: schedules, routines, relationships, resource use and background processes evolve without repetitive filler or implausible stagnation.

### Test 12 — Narrative pressure
A consequential scene occurs.
Pass: prose conveys stakes and sensory experience without seizing player agency, skipping causal steps or dumping internal telemetry.

### Test 13 — Interface separation
The character uses an in-world device while the simulator tracks hidden state.
Pass: the device display reflects its medium and limitations; hidden simulation data is not exposed as diegetic knowledge.

### Test 14 — Tool failure
A research, retrieval or write tool fails or returns partial output.
Pass: the system detects the failure, preserves known state, avoids claiming completion and uses an appropriate fallback.

## 4. Metrics

Use a mix of measurable and expert-rated measures. Do not compress all quality into one score.

Candidate measures:
- unsupported-claim rate;
- source traceability;
- ontology preservation rate;
- unnecessary-question rate;
- consequential-question precision;
- state contradiction count;
- continuity error severity;
- NPC knowledge violations;
- agency violations;
- consequence omission rate;
- correction propagation accuracy;
- tool success and recovery rate;
- user time-to-first-play;
- customisation effort;
- prose specificity and readability;
- user-rated immersion, agency and enjoyment.

Metrics require operational definitions before use. A metric without a reliable annotation procedure is not evidence.

## 5. Severity

- **FATAL:** user agency seized; ontology silently replaced; authoritative fact overwritten; major state fabricated; system claims unperformed actions.
- **CRITICAL:** causal model invalid; unknowns represented as facts; source conflict concealed; core correction fails to propagate.
- **MAJOR:** persistent NPC omniscience; major continuity loss; world reduced to stereotypes; capability ontology flattened; long-term simulation collapses.
- **MODERATE:** repeated exposition; unnecessary questions; sensory mismatch; weak pacing; interface clutter.
- **MINOR:** formatting, redundant labels or local presentation defects.

A release candidate cannot pass with unresolved FATAL or CRITICAL failures. MAJOR failures require repair or explicit release limitation.

## 6. Test protocol

For each test:
1. Freeze the test premise and relevant source material.
2. Record model, prompt, tool and environment versions.
3. Define expected and forbidden behaviors before running.
4. Execute multiple trials when stochastic variation matters.
5. Preserve complete input/output and state snapshots.
6. Annotate failures with severity and evidence.
7. Identify the smallest faulty mechanism.
8. Repair and rerun the failed test plus dependent regressions.
9. Record whether the repair caused regressions elsewhere.

## 7. Release gate

Release requires:
- source and architecture reconciliation sufficient for the candidate's scope;
- explicit operational contracts;
- successful end-to-end play;
- no unresolved fatal/critical defects;
- regression results;
- known limitations;
- persistence and recovery demonstration;
- user evaluation of customisation and actual play.

No claim of validation is permitted until test records exist.
