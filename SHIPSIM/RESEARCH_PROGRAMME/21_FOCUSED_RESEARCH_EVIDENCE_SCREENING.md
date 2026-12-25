# Focused Research Evidence Screening — Narrative, Formal Systems and Agent Simulation

[ID: EVID-21]
[STATUS: ACTIVE / FIRST-PASS SOURCE APPRAISAL]
[DATE: 2026-12-25]
[UPSTREAM: RP-12, RND-15, RP-19, RP-20]
[DOWNSTREAM: Architecture reconciliation and research backlog]
[EVIDENCE: CONSENSUS RECORDS FETCHED; NOT FULL-TEXT SYSTEMATIC REVIEW]

## 1. Purpose and limit

This audit screens the citation metadata and abstracts returned by three focused research runs. It is not a systematic review and does not establish that every claim in those papers is correct. Several records were fetched directly to verify authorship, venue, abstract and bibliographic metadata.

The documents remain useful discovery syntheses, but claims must be traced to the original papers before being promoted into SHIPSIM design.

## 2. Formal ontology and heterogeneous modelling

### High-value foundational source: logical pluralism and hyperontologies
Kutz, Mossakowski and Lücke (2010), “Carnap, Goguen, and the Hyperontologies: Logical Pluralism and Heterogeneous Structuring in Ontology Design,” *Logica Universalis* 4, 255–333. DOI: https://doi.org/10.1007/s11787-010-0020-3

Fetched abstract explicitly argues against assuming a universal ontology, universal formal ontology language or universally applicable reasoning mode. It proposes logical heterogeneity and institution-based semantics for structuring heterogeneous ontologies. This is strongly relevant to SHIPSIM's open-ontology direction.
**Status:** HIGH-PRIORITY FOUNDATIONAL READING. Study the formalism and practical limitations before choosing an architecture.

### Foundational ontology design
Gruber (1995), “Toward Principles for the Design of Ontologies Used for Knowledge Sharing?”, *International Journal of Human-Computer Studies* 43, 907–928. DOI: https://doi.org/10.1006/ijhc.1995.1081

Fetched abstract frames formal ontologies as purpose-designed artifacts evaluated against objective criteria. Useful for treating ontology modules as engineered artifacts with explicit purpose and evaluation.
**Status:** HIGH-PRIORITY FOUNDATIONAL READING.

### Ontology integration review
Osman, Ben Yahia and Diallo (2021), “Ontology Integration: Approaches and Challenging Issues,” *Information Fusion* 71, 38–63. DOI: https://doi.org/10.1016/j.inffus.2021.01.007
**Status:** HIGH-PRIORITY REVIEW LEAD. Consensus did not return an abstract; inspect the publisher version.

### Ontology evolution
Pietranik and Kozierkiewicz (2023), “Methods of managing the evolution of ontologies and their alignments,” *Applied Intelligence*. DOI: https://doi.org/10.1007/s10489-023-04545-0
**Status:** REVIEW LEAD for versioning, alignment drift and safe ontology changes.

### Modular ontology modelling
Shimizu, Hammar and Hitzler (2022), “Modular ontology modeling,” *Semantic Web*. DOI: https://doi.org/10.3233/SW-222886
**Status:** HIGH-PRIORITY READING for modularity and scope boundaries.

### OntologySim
May et al. (2022), “Ontology-Based Production Simulation with OntologySim,” *Applied Sciences* 12:1608. DOI: https://doi.org/10.3390/app12031608
**Status:** APPLIED CASE STUDY. Relevant to persistent ontology-driven simulation, but manufacturing-specific.

### Dynamic knowledge graph / digital twin
Akroyd et al. (2021), “Universal Digital Twin - A Dynamic Knowledge Graph,” *Data-Centric Engineering* 2:e14. DOI: https://doi.org/10.1017/dce.2021.10
**Status:** APPLIED ARCHITECTURE LEAD. Its “universal digital twin” is not evidence that a universal ontology exists.

### Source-quality caution
The first broad synthesis included “Layered Ontology: World as Specification,” whose fetched authorship metadata listed AI model names as co-authors and whose platform metadata did not establish peer-reviewed validation. Treat it as speculative material, not a foundational authority.

## 3. Narrative and player experience

### Interactive narrative overview
Riedl and Bulitko (2013), “Interactive Narrative: An Intelligent Systems Approach,” *AI Magazine* 34, 67–77. DOI: https://doi.org/10.1609/aimag.v34i1.2449
Fetched record reports 498 citations and a broad review of computational narrative research and open problems.
**Status:** HIGH-PRIORITY REVIEW.

### Emergent narrative analysis
Kybartas, Verbrugge and Lessard (2020), “Tension Space Analysis for Emergent Narrative,” *IEEE Transactions on Games* 13, 146–159. DOI: https://doi.org/10.1109/TG.2020.2989072
**Status:** HIGH-PRIORITY FORMAL NARRATIVE RESEARCH.

### Interactive narrative systems review
Luo et al. (2015), “A review of interactive narrative systems and technologies: a training perspective,” *SIMULATION* 91, 126–147. DOI: https://doi.org/10.1177/0037549714566722
**Status:** HIGH-PRIORITY SYSTEMS REVIEW. Its training focus is narrower than entertainment roleplay but its architecture comparison is relevant.

### SceneCraft
Kumaran et al. (2023), “SceneCraft: Automating Interactive Narrative Scene Generation in Digital Games with Large Language Models,” *AIIDE* 19, 86–96. DOI: https://doi.org/10.1609/aiide.v19i1.27504
**Status:** APPLIED SYSTEM PAPER. Study scene objectives, NPC interaction, authorial constraints and generated branching; do not assume this solves persistent world simulation.

### Player experience research
Toh (2022), “The Player Experience and Design Implications of Narrative Games,” *International Journal of Human-Computer Interaction* 39, 2742–2769. DOI: https://doi.org/10.1080/10447318.2022.2085404
**Status:** USER-EXPERIENCE STUDY. Useful for player-avatar dynamics, exploration, projection and interaction patterns; findings should be interpreted within its sample and method.

## 4. Agent cognition and social simulation

### Cognitive architectures survey
Kotseruba and Tsotsos (2018), “40 years of cognitive architectures: core cognitive abilities and practical applications,” *Artificial Intelligence Review* 53, 17–94. DOI: https://doi.org/10.1007/s10462-018-9646-y
Fetched abstract reports an overview of 84 architectures and examines perception, attention, action selection, memory, learning, reasoning and metareasoning.
**Status:** HIGH-PRIORITY REVIEW.

### BDI social simulation survey
Adam and Gaudou (2016), “BDI agents in social simulations: a survey,” *The Knowledge Engineering Review* 31, 207–238. DOI: https://doi.org/10.1017/S0269888916000096
**Status:** HIGH-PRIORITY REVIEW. Useful for understanding strengths and limits of belief-desire-intention modelling in social simulation.

### Generative Agents
Park et al. (2023), “Generative Agents: Interactive Simulacra of Human Behavior,” UIST. DOI: https://doi.org/10.1145/3586183.3606763
**Status:** HIGH-PRIORITY APPLIED PAPER. Treat the architecture as a research result with scope and limitations, not proof of general human-level social simulation.

### GenSim
Tang et al. (2025), “GenSim: A General Social Simulation Platform with Large Language Model based Agents,” NAACL-HLT. DOI: https://doi.org/10.18653/v1/2025.naacl-demo.15
Fetched abstract describes reusable functions, large-scale agents and error correction.
**Status:** HIGH-PRIORITY SYSTEM PAPER. Verify its scale claims and evaluation protocol from the full paper.

### EvolvingWorld
Zong et al. (2026), “EvolvingWorld: An Open-Schema Framework for Co-Evolving Role-Play Agents and World Model in Interactive Literary World,” Findings of EMNLP. DOI: https://doi.org/10.18653/2026.findings-emnlp.1366
Fetched abstract describes an open-schema roleplay framework with persistent character and world state evolution.
**Status:** VERY HIGH-RELEVANCE RECENT PAPER. Inspect benchmark, schema openness, long-horizon results and limitations. It is a recent research lead, not an established universal solution.

### Recent surveys and preprints
- Gao et al. (2024), “Large language models empowered agent-based modeling and simulation: a survey and perspectives,” *Humanities and Social Sciences Communications*. DOI: https://doi.org/10.1057/s41599-024-03611-3.
- Mou et al. (2026), “From Individual to Society: A Survey on Social Simulation Driven by Large Language Model-based Agents,” *ACM Computing Surveys*. DOI: https://doi.org/10.1145/3800683.
- Li and Tao (2026), “AI Agents Alone Are Not (Yet) Sufficient for Social Simulation,” arXiv:2603.00113.
- Wu et al. (2026), “AIvilization v0,” arXiv:2602.10429.

The 2026 ACM survey and arXiv preprints require date/version checks and careful interpretation. Preprints are not equivalent to peer-reviewed evidence. Recent benchmark claims may not yet be independently replicated.

### Embodied cognition
Gallagher (2023), *Embodied and Enactive Approaches to Cognition*, Cambridge University Press. DOI: https://doi.org/10.1017/9781009209793
**Status:** HIGH-PRIORITY THEORETICAL MONOGRAPH. Useful for challenging disembodied, text-only character models; do not treat one philosophical approach as settled consensus.

## 5. What this means for SHIPSIM

The most important early research direction is not “find one perfect ontology.” The literature itself contains strong reasons to investigate logical pluralism, heterogeneous ontology design, modularity and ontology evolution.

Candidate architecture implications, still proposals:
1. A meta-level should coordinate multiple domain ontologies rather than erase their differences.
2. Mapping between domains should be explicit, scoped and reversible; similarity is not identity.
3. A model should declare its purpose, scope, assumptions and evaluation criteria.
4. Agent cognition should not be represented by a single LLM persona prompt alone; memory, perception, action, beliefs, goals and environment interactions need explicit study.
5. Narrative systems can constrain or guide presentation, but their success must be evaluated against agency and simulation coherence.
6. Open-schema claims require actual tests: can a novel concept be represented without editing a global fixed schema?

## 6. Unresolved evidence tasks

- Read full texts for Kutz et al., Gruber, Osman et al., Shimizu et al., Kotseruba & Tsotsos, Adam & Gaudou, Park et al., Riedl & Bulitko, Kybartas et al., SceneCraft, GenSim and EvolvingWorld.
- Inspect sample sizes, benchmark construction, evaluation measures, baselines and replication status.
- Compare BDI, cognitive architectures, generative agents and hybrid models.
- Research memory and belief revision beyond retrieval summaries.
- Research empirical limits of LLM-based social simulation, including demographic, cultural and behavioral validity.
- Evaluate whether narrative techniques improve player agency or merely increase perceived coherence.
- Keep speculative and preprint sources separately labelled.

## 7. Promotion rule

No paper, survey, benchmark or tool listed here automatically dictates SHIPSIM architecture. Findings become candidate design requirements only after full-text review, scope assessment, cross-source comparison, operational translation and falsifiable testing.
