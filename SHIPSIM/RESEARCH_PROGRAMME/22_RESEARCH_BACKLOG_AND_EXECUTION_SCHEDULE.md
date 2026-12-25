# Research Backlog and Execution Schedule

[ID: RB-22]
[STATUS: ACTIVE / MASTER RESEARCH BACKLOG]
[DATE: 2026-12-25]
[UPSTREAM: RP-01, RP-02, RP-03, RP-04, RP-12, RQ-14, EVID-13, EVID-21]
[DOWNSTREAM: Domain research dossiers, architecture decisions and prototype]
[EVIDENCE: WORK PROGRAMME; COMPLETION STATUS EXPLICIT]

## 1. Purpose

This document turns the knowledge atlas into an executable research scheme. It identifies what must be studied, why it matters, what artifact should result and what work depends on it.

The programme is intentionally broad, but it is not a demand to research every discipline to encyclopedic depth before building anything. Research should be deep where it changes system behavior, and proportionate where the domain is only a peripheral setting detail.

## 2. Status vocabulary

- COMPLETE — research artifact exists and has passed an initial evidence screen; this does not mean the field is exhausted.
- PARTIAL — useful synthesis exists, but important source review, coverage or testing remains.
- QUEUED — defined research work; not yet completed.
- ACTIVE — currently being investigated.
- BLOCKED — cannot proceed without a missing source, permission or tool capacity.

## 3. Research work packages

### WP-01 — Open ontology, formal logic and knowledge representation
**Status:** PARTIAL. See RP-19 and EVID-21.

Questions:
- Can multiple heterogeneous ontologies coexist without forced reduction to one global vocabulary?
- How should mappings, interpretations, scopes and local logics be represented?
- How can unknown, contradictory and incomplete claims remain expressible?
- How should ontology modules evolve without corrupting existing decisions?
- What is the boundary between a formal ontology, a simulation model and a narrative concept?

Methods:
- Study logical pluralism, institution theory, ontology alignment, modular ontologies, ontology evolution, open-world reasoning and knowledge representation.
- Compare OWL/RDF, DOL, property graphs, typed records, prose-backed representations and hybrid models.
- Build counterexamples with concepts that resist classification.

Deliverables:
- ontology strategy comparison;
- open-world and heterogeneity contract;
- extension/evolution protocol;
- model-adequacy and category-error tests.

### WP-02 — Causality, events, state and formal verification
**Status:** PARTIAL. See RP-19 and Everworld-6 source review GHF-16.

Questions:
- What is an event versus a state, process, condition, action attempt or observation?
- How should direct, indirect, enabling, inhibiting, preemptive and failed-action causes be distinguished?
- How should simultaneous events, overdetermination and counterfactuals be handled?
- How can state changes be atomic, replayable and auditable?
- How can invariants be falsified rather than merely asserted?

Methods:
- Study structural causal models, causal inference, temporal logic, event sourcing, state machines, formal verification, model checking and property-based testing.
- Re-run adversarial cases from Everworld-6 and design new ontology-independent cases.

Deliverables:
- causal/event semantics comparison;
- candidate ledger contract;
- state transition and transaction model;
- executable falsification suite.

### WP-03 — Agents, cognition and memory
**Status:** PARTIAL. See RP-20 and EVID-21.

Questions:
- What cognitive abilities need explicit representation for believable agents?
- How should perception, attention, working memory, long-term memory, learning, goals, beliefs and decision-making interact?
- Which findings transfer from human cognition to nonhuman or artificial agents?
- How do identity, habits, emotion, embodiment and history produce individuality?
- How should the system model cognitive limitations without reducing characters to scores?

Methods:
- Compare cognitive architectures, BDI models, embodied/enactive cognition, generative-agent systems and hybrid cognitive models.
- Examine empirical studies and known LLM simulation failures.
- Build individual-level behavioral tests.

Deliverables:
- cognition architecture survey;
- agent-state and memory model;
- belief revision and perception contracts;
- individual behavior and long-horizon tests.

### WP-04 — Social psychology, relationships and institutions
**Status:** PARTIAL. Initial sources appear in RP-20; deep work remains.

Questions:
- How do trust, status, obligation, reputation, power, identity and social context change behavior?
- How do relationships evolve at different rates and along independent dimensions?
- How do groups, organisations and institutions shape individual choice?
- How can cultures vary internally rather than becoming stereotypes?
- How do conflict, cooperation, norms and social learning emerge?

Methods:
- Study social cognition, social psychology, sociology, anthropology, organisational science, institutional theory and network science.
- Compare micro-level agents with macro-level institutions and group processes.

Deliverables:
- relationship and social interaction model;
- institution/organisation modelling guide;
- culture and variation protocol;
- group behavior benchmarks.

### WP-05 — Economics, production and logistics
**Status:** QUEUED.

Questions:
- How do resources, production, labour, trade, scarcity, finance and incentives interact?
- How are supply chains, maintenance and infrastructure sustained?
- How does technology change economic structure?
- How do communication and travel delays affect very large societies?
- How do military capacity, industrial capacity and political authority constrain one another?

Methods:
- Study micro/macro economics, political economy, operations research, queueing, supply-chain science, industrial ecology and military logistics.
- Build small computational models with sensitivity analysis.

Deliverables:
- economic systems research dossier;
- production and resource-flow model;
- logistics and communication-delay model;
- institutional/economic stress tests.

### WP-06 — Physics, chemistry, materials and interaction
**Status:** QUEUED.

Questions:
- How should the engine determine which physical theories apply to a setting?
- How are contact, motion, deformation, fracture, heat, fluids, sound and light modelled at different scales?
- How should material behavior be derived from composition and structure?
- How should alternative or fictional laws be represented without being forced into our physics?
- Which details require numerical solvers and which need only qualitative causal rules?

Methods:
- Study mechanics, thermodynamics, electromagnetism, fluid dynamics, optics, acoustics, materials science, chemistry and numerical methods.
- Use controlled physical examples and simulation packages to test scope.

Deliverables:
- material and interaction research dossier;
- domain-engine interface proposal;
- scale/fidelity decision guide;
- material interaction benchmark suite.

### WP-07 — Biology, evolution and nonhuman embodiment
**Status:** QUEUED.

Questions:
- How do biological systems develop, maintain themselves, reproduce, adapt and fail?
- How do physiology, morphology, sensory systems and ecological niches constrain behavior?
- How should unfamiliar life forms be represented without assuming human anatomy or cognition?
- How do injuries, fatigue, healing, disease and environmental stress interact?

Methods:
- Study physiology, anatomy, genetics, cell/molecular biology, evolution, developmental biology, biomechanics, comparative biology, ethology and ecology.
- Use comparative cases rather than treating humans as the universal baseline.

Deliverables:
- embodiment and organism research dossier;
- biological process models;
- nonhuman agent test cases;
- capability/physiology interaction tests.

### WP-08 — Ecology, geography, climate and planetary systems
**Status:** QUEUED.

Questions:
- How do ecosystems, climate, hydrology, resources and settlement interact?
- How do local and planetary systems change over time?
- How do environmental constraints shape migration, economy, conflict and everyday life?
- How should spatial scales and geographic uncertainty be represented?

Methods:
- Study ecology, population dynamics, geography, GIS, climatology, hydrology, oceanography, geophysics, planetary science and environmental history.
- Compare local and global models.

Deliverables:
- environmental systems dossier;
- spatial/scale model;
- resource/ecology interaction tests;
- geography and GIS tool evaluation.

### WP-09 — History, archaeology and institutional memory
**Status:** QUEUED.

Questions:
- How do societies change through technology, ecology, migration, conflict and institutions?
- How are historical claims reconstructed from incomplete, biased or conflicting sources?
- How do collective memory, myth, archives and propaganda shape present behavior?
- How do ruins and material artifacts constrain historical interpretation?

Methods:
- Study historiography, archival science, archaeology, material culture, oral history, historical demography and social/economic/military history.
- Create source provenance and contested-history exercises.

Deliverables:
- historical reconstruction protocol;
- timeline and provenance model;
- historical knowledge/rumor test cases;
- institutional memory research dossier.

### WP-10 — Engineering, technology and built environments
**Status:** QUEUED.

Questions:
- How do artifacts and infrastructures get designed, manufactured, powered, maintained and repaired?
- What does a technology require from its society and environment?
- How should systems fail, degrade and recover?
- How do design, material, function, ergonomics and culture shape artifacts?

Methods:
- Study systems, control, reliability, safety, mechanical/electrical/aerospace/civil engineering, manufacturing, architecture, robotics and human factors.
- Use CAD/Blender and domain tools for bounded design studies.

Deliverables:
- technology lifecycle dossier;
- infrastructure and maintenance model;
- artifact design/evaluation criteria;
- engineering failure benchmarks.

### WP-11 — AI, software, databases and tool orchestration
**Status:** QUEUED. Preliminary tool landscape in RP-18.

Questions:
- What belongs in deterministic code, model reasoning, retrieval, structured state and external tools?
- How should long-running workflows survive failures and context loss?
- How can tool outputs be validated and side effects contained?
- How should memory, versioning, schema evolution and provenance work?
- How should the system adapt its toolset to a new domain?

Methods:
- Study LLM tool use, agent orchestration, databases, distributed systems, compilers, retrieval, event sourcing, workflow engines, observability, security and software testing.
- Prototype small workflows using official APIs and open-source tools.

Deliverables:
- tool comparison and benchmark;
- persistence architecture decision;
- tool registry and permission model;
- error recovery and audit workflow.

### WP-12 — Linguistics, pragmatics and communication
**Status:** QUEUED.

Questions:
- How does the system infer user intent from incomplete, ambiguous or indirect language?
- How do context, implication, register, dialect and social position affect meaning?
- How do agents communicate with unequal knowledge and differing vocabularies?
- How do nonverbal signals and communication channels constrain interpretation?

Methods:
- Study semantics, pragmatics, discourse, sociolinguistics, psycholinguistics, phonetics, rhetoric and semiotics.
- Test ambiguous instructions, metaphor, analogy, correction and multi-agent dialogue.

Deliverables:
- intent interpretation protocol;
- clarification decision policy;
- dialogue and misunderstanding benchmarks;
- in-world language variation guide.

### WP-13 — Narrative, prose and interactive experience
**Status:** PARTIAL. See RP-15 and EVID-21.

Questions:
- How can narrative presentation remain subordinate to simulation truth while still creating dramatic shape?
- How do focalisation, pacing, subtext, scene objectives and dialogue influence experience?
- How can player agency and emergent events coexist with authored coherence?
- How should mundane intervals be rendered without repetitive filler?

Methods:
- Study narratology, literary craft, dramaturgy, interactive narrative, game studies, player experience and reader-response research.
- Compare scripted, emergent and hybrid narrative systems.

Deliverables:
- prose and scene craft dossier;
- renderer contract;
- agency/pacing evaluation rubric;
- multi-style rendering tests.

### WP-14 — Visual, acoustic and material aesthetics
**Status:** QUEUED. Preliminary tool candidates in RP-18.

Questions:
- How do silhouette, proportion, material, color, construction and movement create distinct identity?
- How does sound communicate material, distance, scale, danger and atmosphere?
- How can aesthetic references be decomposed into transferable design principles?
- How can visual/audio rendering stay consistent with the underlying model?

Methods:
- Study visual perception, composition, color, industrial design, costume, architecture, cinematography, animation, VFX, acoustics and psychoacoustics.
- Use controlled comparisons, Blender studies and audio analysis.

Deliverables:
- visual identity and material language dossier;
- acoustic scene model;
- art-direction and rendering rubric;
- visual/audio consistency tests.

### WP-15 — HCI, accessibility, ethics and epistemology
**Status:** QUEUED.

Questions:
- How can deep customisation remain natural-language accessible?
- How much complexity should be exposed at each moment?
- How should user control, privacy, reversibility and consent shape autonomous tool use?
- What does it mean for the engine to know something, and how should it represent uncertainty?
- What ethical obligations arise when simulating persons, groups, cultures or traumatic events?

Methods:
- Study HCI, usability, accessibility, cognitive load, adaptive interfaces, ethics, epistemology, philosophy of science, philosophy of mind and responsible AI.
- Conduct user studies and adversarial tests.

Deliverables:
- adaptive interface contract;
- ethical decision framework;
- epistemic limits guide;
- usability and user-authority test suite.

## 4. Cross-disciplinary integration studies

These are high-value synthesis projects, not separate academic subjects:
- ontology + formal logic + natural-language interpretation;
- causal inference + event sourcing + deterministic state transitions;
- cognition + embodiment + perception + spatial propagation;
- psychology + relationships + institutions + economics;
- ecology + geography + production + migration;
- materials + mechanics + acoustics + sensory prose;
- technology + manufacturing + logistics + political economy;
- history + archaeology + provenance + collective memory;
- narrative + HCI + agency + cognitive load;
- tool orchestration + persistence + uncertainty + error recovery.

Each integration study should produce at least one model, one counterexample and one executable test.

## 5. Priority and dependencies

**Immediate high leverage**
1. WP-01 and WP-02: determine what can be represented and how state changes are validated.
2. WP-03 and WP-04: establish agent and social coherence.
3. WP-11: choose the smallest reliable persistence/tool architecture.
4. WP-13: preserve compelling prose and player agency.
5. WP-06 and WP-07: support material and embodied interaction when a setting requires it.

**Parallel research**
- WP-05, WP-08, WP-09 and WP-10 can begin as case-driven research.
- WP-12 and WP-15 inform customisation and communication across all workstreams.
- WP-14 supports sensory output and aesthetic identity.

## 6. Research package standard

Every domain dossier must include:
1. problem and SHIPSIM relevance;
2. foundational concepts and definitions;
3. peer-reviewed and primary sources;
4. annotated bibliography and source-quality assessment;
5. major schools, disagreements and limitations;
6. transferable methods versus domain-specific assumptions;
7. proposed SHIPSIM implications;
8. tools and reproducible examples;
9. counterexamples and falsifiable tests;
10. unresolved questions and next work.

## 7. First practical sequence

1. Complete source recovery and architecture reconciliation.
2. Build a minimal state/event/agent prototype.
3. Use the prototype to expose the first real research gaps.
4. Deepen WP-01, WP-02, WP-03 and WP-11 where the prototype fails.
5. Test the same core runtime against a second, structurally different setting.
6. Expand the ontology and domain-engine model only when cross-setting tests justify it.
7. Add large-scale ecology, economics, history and institutions in bounded slices.
8. Improve sensory and narrative rendering against actual simulated events.
9. Run long-horizon and adversarial tests.
10. Release a playable candidate with known limitations and reproducible results.

## 8. Current completion snapshot

- Initial broad cross-disciplinary synthesis: PARTIAL (RP-12; EVID-13).
- Narrative / aesthetics / sensory / HCI: PARTIAL (RP-15; EVID-21).
- Formal ontology / causality / simulation: PARTIAL (RP-19; EVID-21).
- Agents / cognition / social simulation: PARTIAL (RP-20; EVID-21).
- Tool landscape: initial official-doc survey (RP-18); no stack selected.
- Everworld-6 technical source review: completed static pass (GHF-16); runtime tests not independently executed.
- Physical sciences, biology, economics, institutions, ecology, geography, history, engineering, linguistics and ethics: QUEUED for deeper research.

## 9. Research capacity note

A further three-thread research dispatch was blocked by the scholarly research service's included-usage limit. Those threads were not created. Continue with focused web and primary-source research where appropriate; resume the scholarly research queue only after additional usage becomes available. Never mark queued topics as completed.
