# Legacy SHIPSIM v0.1/v0.2 Reconciliation

[ID: LEG-23]
[STATUS: HISTORICAL REFERENCE / RECONCILIATION IN PROGRESS]
[DATE: 2026-12-25]
[UPSTREAM: SHIPSIM main-branch files dated 2026-11-11; user-supplied v0.4/v5.0 material]
[DOWNSTREAM: Architecture map, runtime contracts, regression corpus]
[EVIDENCE: DIRECT FILE INSPECTION]

## 1. Authority warning

The main-branch SHIPSIM directory identifies v0.2 as the active prompt candidate in its 2026-11-11 README. That status is internal to the historical workstream.

For the current programme, the user has explicitly established v0.4 and v5.0 as the latest architectural material. Therefore:
- v0.4/v5.0 remain the current architectural authority;
- v0.1/v0.2 are historical implementation candidates and research sources;
- no old prompt may silently supersede the newer architecture;
- the supplied v0.4/v5.0 excerpt remains incomplete/interleaved until original files are recovered.

## 2. What the old package contains

The historical package includes:
- README and system charter;
- simulation architecture;
- command and action protocol;
- character agency and autonomy;
- world, game, progression and power systems;
- narrative and interface rendering;
- validation and failure tests;
- executable system prompt v0.2;
- targeted v0.2 validation addendum.

All core files are marked as working specifications/reference-only or untested. The validation plan and addendum explicitly state that tests have not been executed. The v0.2 prompt is a candidate, not a released or validated runtime.

## 3. Reusable concepts to preserve for reconciliation

### A. Three realities that must not collapse
The v0.2 prompt distinguishes:
- world reality;
- knowledge reality;
- presentation reality.

This is directly relevant to v0.4/v5.0's layered architecture and the proposed epistemic separation model. Reconcile the exact boundaries rather than duplicating them under new labels.

### B. World-first research and anti-compression
The old prompt requires research beyond famous characters, headline institutions and genre labels. It includes geography, neighborhoods, transport, businesses, schools, public services, laws, organisations, factions, history, local culture, ordinary residents and material conditions.

This is a useful operational reminder for large-scale world reconstruction. It is not permission to hardcode a fixed world-detail checklist into the universal engine. The engine should infer which domains matter for the selected setting.

### C. Mystery and information control
The v0.2 material treats mystery as a property of the world and separates information access classes, knowledge ledgers, discovery, clues and revelation gates.

This can inform agent/player epistemic separation, but mystery should emerge from the world's actual information structure, not be artificially imposed on every roleplay.

### D. Staged character construction
The Character Forge is described as staged construction rather than a generic questionnaire. This aligns with the current requirement that SHIPSIM infer, research and configure intelligently while asking only consequential questions.

### E. Intent/outcome separation and action resolution
The old simulation architecture distinguishes user intent, character interpretation, action attempt, resolution, interruption and consequences. This remains a valuable operational principle.

### F. Autonomous world continuation
NPCs and relevant world processes continue beyond the player's immediate attention. This supports long-horizon simulation, provided the system has explicit time/state semantics and does not fabricate activity merely to appear busy.

### G. Conditional power-system module
The old package states that a power module is conditional on the selected setting. This aligns with the newer requirement not to inject powers into mundane settings. v0.4's PPOE and v5.0 capability compiler provide more developed reconstruction direction, so the older power rules should not be copied without reconciliation.

### H. Suggestions and opportunity discovery
The suggestion engine is intended to provide diverse, contextual opportunities without forcing the player's direction or revealing hidden knowledge. This is a useful candidate UX capability, but its quality and non-coercion require tests.

### I. OOC correction and continuity
The old prompt includes correction, retcon, development, branching and a continuity ledger. These should be compared with the newer architecture and the Everworld-6 persistence/causal research.

## 4. Potential conflicts or design debt

1. **Mandatory interface contract:** v0.2 makes interface rendering a required subsystem with standard response shells and status panels. v0.4 explicitly separates engine, cognitive and diegetic interface layers. Reconcile these: interface capability can be mandatory without forcing a HUD or panel into every response.
2. **Private game layer:** v0.2 includes RPG/game systems. These must remain optional and setting/user dependent, not part of the universal ontology.
3. **Command language:** v0.2 proposes a compact action grammar. This may be useful, but it must not make ordinary natural-language roleplay harder or require users to learn syntax.
4. **Fixed state categories:** the old prompt lists character, world, agent, social, time, game and causal state. These are useful working views but should not become a closed ontology.
5. **Character behavior assumptions:** the old prompt contains a particular character-agency model. Preserve the underlying separation of player intent and character decision, but research the psychological and ethical assumptions before universalising it.
6. **Prompt-only enforcement:** the v0.2 candidate encodes many behaviors in prose instructions. The Everworld-6 work demonstrates a separate computational substrate approach. SHIPSIM must determine which invariants require structured state, deterministic code, tools or tests rather than relying on prompt wording.
7. **UI/emoji/Unicode specificity:** presentation rules should be configurable and context-sensitive, not universal mandatory output requirements.

## 5. Document-by-document reconciliation targets

| File | Valuable material | Reconciliation question |
|---|---|---|
| 00_SYSTEM_CHARTER.md | Purpose, authority, evidence labels | Which principles remain current in v0.4/v5.0? |
| 01_SIMULATION_ARCHITECTURE.md | Runtime layers, causal loop, state, time, autonomy | How does this map to six-pass compiler and four HUD layers? |
| 02_COMMAND_AND_ACTION_PROTOCOL.md | One-shot, compound, conditional actions, OOC correction | Can natural language remain primary with compact syntax optional? |
| 03_CHARACTER_AGENCY_AND_AUTONOMY.md | Player/character agency, automatic responses, NPC autonomy | What is the validated cognition/agency model? |
| 04_WORLD_GAME_AND_POWER_SYSTEMS.md | World-first adaptation, conditional power module, progression | Which parts are optional modules and which are core operations? |
| 05_NARRATIVE_AND_INTERFACE_RENDERING.md | POV, prose, throttle, interface restraint | How does this integrate with v0.4 Layer 0–3 and v5.0 sensory architecture? |
| 06_VALIDATION_AND_FAILURE_TESTS.md | Core acceptance criteria and tests A–L | Which tests remain useful and what new tests are required? |
| 08_EXECUTABLE_SYSTEM_PROMPT_V0.2.md | Full candidate operating prompt | Which clauses are compatible, obsolete, too rigid or prompt-only? |
| 09_V0.2_VALIDATION_ADDENDUM.md | Tests M–S for world depth, mystery, UI and character creation | Which should enter the modern regression corpus? |

## 6. Immediate extraction plan

1. Preserve all old files unchanged.
2. Extract each explicit user requirement separately from assistant synthesis and proposed syntax.
3. Map each concept to v0.4/v5.0 where a clear relationship exists.
4. Mark conflicts, superseded rules and unresolved questions.
5. Retain useful test scenarios as historical regression cases.
6. Do not rewrite v0.2 as v0.4 or pretend it was validated.
7. Produce a new architecture map only after the comparison is complete.

## 7. Historical source pointers

- SHIPSIM README: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/README.md
- System charter: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/00_SYSTEM_CHARTER.md
- Simulation architecture: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/01_SIMULATION_ARCHITECTURE.md
- Action protocol: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/02_COMMAND_AND_ACTION_PROTOCOL.md
- Agency: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/03_CHARACTER_AGENCY_AND_AUTONOMY.md
- World/power systems: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/04_WORLD_GAME_AND_POWER_SYSTEMS.md
- Narrative/interface: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/05_NARRATIVE_AND_INTERFACE_RENDERING.md
- Validation: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/06_VALIDATION_AND_FAILURE_TESTS.md
- v0.2 prompt: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/08_EXECUTABLE_SYSTEM_PROMPT_V0.2.md
- v0.2 addendum: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series/blob/main/SHIPSIM/09_V0.2_VALIDATION_ADDENDUM.md

## 8. Current conclusion

The v0.2 package contains substantial useful operating ideas, especially world-first research, three-way reality/knowledge/presentation separation, agency, continuity and validation. It also contains prompt-era rigidity and game/interface assumptions that require reconciliation. It is a historical source, not the current SHIPSIM authority.
