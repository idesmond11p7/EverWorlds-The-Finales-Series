# Research Evidence Audit — Initial Consensus Synthesis

[ID: EVID-13]
[STATUS: ACTIVE / SCREENING REQUIRED]
[DATE: 2026-12-25]
[UPSTREAM: RP-02, RP-03, RP-04, RP-05, RP-12]
[DOWNSTREAM: Research backlog and architecture decisions]
[EVIDENCE: DIRECT METADATA FETCH + CRITICAL APPRAISAL]

## 1. Why this audit exists

The initial cross-disciplinary research thread completed and its full 43,828-character document was committed as RP-12. It retrieved 82,237 records, identified 87 eligible items and included 20 in the analysis, but the synthesis itself concentrated heavily on ontology engineering, dynamic knowledge graphs, industrial simulation and digital twins. It did not provide a balanced review of all 17 requested domains.

The search result is a discovery and synthesis artifact, not an approved evidence base. Individual records were fetched for a subset of papers. This revealed a material source-quality problem that must be addressed before architectural adoption.

## 2. Stronger foundational leads — retain for deeper review

### DOL — Distributed Ontology, Modeling and Specification Language
Mossakowski, Codescu, Neuhaus and Kutz (2015), *Studies in Universal Logic*, DOI 10.1007/978-3-319-15368-1_21.
Fetched metadata and abstract confirm a metalanguage intended to handle heterogeneous ontology/model/specification languages, heterogeneous logics, modular specifications, mappings and networks of specifications. This is a strong lead for studying how SHIPSIM could preserve different domain ontologies without forcing them into one logic.
**Status:** RESEARCH LEAD; inspect full paper and standardisation context before design adoption.

### Ontology-Based Production Simulation with OntologySim
May, Kiefer, Kuhnle and Lanza (2022), *Applied Sciences* 12:1608, DOI 10.3390/app12031608.
Fetched abstract describes a discrete-event simulation using multi-agency and ontology, with the ontology serving as schema and simulation storage. This is relevant to persistent state and ontology/runtime integration. Its industrial production domain is narrower than SHIPSIM's open-world roleplay goal.
**Status:** RESEARCH LEAD; inspect implementation, limitations and reported evaluation.

### Universal Digital Twin — A Dynamic Knowledge Graph
Akroyd, Mosbach, Bhave and Kraft (2021), *Data-Centric Engineering* 2:e14, DOI 10.1017/dce.2021.10.
Fetched abstract describes a dynamic knowledge graph with concepts, instances and computational agents, including a base world and alternative parallel worlds. This is relevant to state updates, provenance, scenario branching and cross-domain integration. Its real-world digital-twin framing is not equivalent to a fictional-world simulator.
**Status:** RESEARCH LEAD; inspect architecture and case studies.

## 3. Source requiring heightened skepticism

### “Layered Ontology: World as Specification”
The fetched metadata lists authors as “Kenji NAKAMURA, Laurel Claude Sonnet 4.5, Juri GPT-5.2” and identifies PhilPapers as the journal/platform, with four citations. The abstract explicitly lists AI model names as co-authors and proposes a distinctive framework. This is not evidence of peer-reviewed scholarly validation. The paper may still contain ideas worth examining, but it must not be used as a foundational scientific authority or as evidence that layered ontology is empirically established.

**Status:** UNVERIFIED / HIGH-RISK SOURCE. Treat as a speculative proposal only unless independent publication and authorship records establish otherwise.

## 4. Other low-confidence / non-peer-reviewed records in the synthesis

The initial results include Zenodo deposits, preprints, repository-hosted manuscripts and other sources whose presence in a scholarly search engine does not establish peer review, quality or correctness. Examples include FSIM, AWGS-Core, WorldPT, Computational Ontology & Creation, Quadrity, and related self-described meta-ontological frameworks.

These may be useful as:
- speculative design proposals;
- sources of terminology or test ideas;
- leads to related references;
- examples for adversarial review.

They must not be treated as established theory merely because they use formal notation or are hosted by a reputable repository. Check author identity, version history, publication venue, independent citations, methods, reproducibility and whether the claims are testable.

## 5. Specific caution about numerical performance claims

The synthesis mentions reported improvements such as reduced integration time, lower error rates, query speedups and F1 scores from digital-twin studies. These numbers are scoped to their study settings and baselines. They do not demonstrate that the same architecture or performance improvements will transfer to SHIPSIM. Before reuse, inspect experimental design, sample, baseline, metric definitions, implementation and replication status.

## 6. Initial evidence hierarchy for SHIPSIM research

Prefer, in context:
1. Primary empirical studies and reproducible implementations.
2. Systematic reviews and high-quality review articles.
3. Established standards and official technical specifications.
4. Well-regarded textbooks and monographs for foundational synthesis.
5. Peer-reviewed theoretical work with explicit definitions and argumentation.
6. Preprints, theses and repository manuscripts as provisional leads.
7. Blogs, vendor materials and informal commentary for discovery or practical context only.

This is not a rigid prestige ranking. A primary source can be weak; a technical standard can be narrow; a preprint can contain a valuable idea. Appraise the actual evidence.

## 7. Coverage gap

RP-12 is not a comprehensive review of the knowledge atlas. Its strongest coverage is ontology engineering, dynamic knowledge graphs, simulation architecture and digital twins. Major research is still required for:
- formal methods, causal inference and complex systems;
- physics, materials and embodied interaction;
- biology and nonhuman cognition;
- cognitive science and social psychology;
- sociology, anthropology and institutions;
- economics, political science, logistics and history;
- ecology and geography;
- software architecture, memory, AI orchestration and HCI;
- linguistics and natural-language intent interpretation;
- narratology, literary craft and interactive agency;
- visual design, acoustics and sound;
- ethics, epistemology and philosophy of science.

No domain should be marked complete on the basis of the initial synthesis.

## 8. Required next research operations

1. Retrieve and inspect full texts for DOL, OntologySim and Universal Digital Twin.
2. Search for established work on ontology learning/evolution, open-world reasoning, ontology alignment, modular ontologies and non-classical reasoning.
3. Compare knowledge graphs, event sourcing, digital twins, agent-based simulation, process modelling and typed state/event architectures.
4. Research causal inference, formal verification and model-based testing for simulation.
5. Conduct separate, properly scoped literature reviews for cognition/agency, social systems, embodiment/materiality, narrative/HCI and sensory design.
6. Build a source register with venue, peer-review status, methods, limitations and operational relevance.
7. Revisit every candidate architecture principle against evidence and adversarial tests before promotion.

## 9. Promotion rule

No result from RP-12 is an author-approved SHIPSIM decision. It can generate research questions and candidate proposals. Promotion requires source inspection, critical appraisal, compatibility with v0.4/v5.0 authority, explicit operational value and a test.
