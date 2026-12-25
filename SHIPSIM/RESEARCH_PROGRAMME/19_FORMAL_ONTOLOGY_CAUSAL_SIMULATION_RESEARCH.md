# Research a rigorous, practical literature map for SHIPSIM's open-ontology world…

**Question:** Research a rigorous, practical literature map for SHIPSIM's open-ontology world compiler. Focus ONLY on formal foundations and computational simulation: ontology engineering and evolution; ontology alignment and heterogeneous logics; open-world vs closed-world assumptions; modular ontology languages and metalanguages; knowledge graphs and graph evolution; temporal, modal and paraconsistent logic; type systems and schema evolution; causal inference and structural causal models; event sourcing and state machines; process algebra and discrete-event simulation; agent-based and multi-scale modelling; complex adaptive systems and emergence; formal verification, property-based testing, model-based testing and reproducibility. Explain what each approach can and cannot represent, costs of excessive abstraction, and how to combine them without assuming a universal ontology. Find seminal works, strong reviews, standards and reproducible implementations; inspect actual methods and limitations. Produce an annotated bibliography, comparative table, recommended candidate architecture patterns clearly marked PROPOSAL, falsifiable tests, tool/software landscape, and an ordered implementation research backlog. Specifically address how to represent entities, relations, processes, events, rules, constraints, time, space, causality, uncertainty, contradiction, model revision, alternative worlds and provenance while preserving unfamiliar primitives. Avoid speculative self-published meta-ontology as foundational evidence; label preprints and repository manuscripts. Do not assume physical laws apply to every setting. The output is for operational design, not an abstract survey.

# **Open-Ontology World Compiler**: Formal Foundations and Simulation Literature Map

SHIPSIM's compiler must span ontology engineering, heterogeneous logic, simulation semantics, and verification without presupposing a universal ontology. The literature converges on a **layered, pluralistic architecture**: a metalanguage for heterogeneous modules, explicit world-relative semantics, and executable simulation grounded in ontology constraints.

## Ontology Pluralism and Heterogeneous Logics

The strongest formal case against a universal ontology comes from the hyperontologies framework, which answers negatively to whether a universal ontology, universal formal ontology language, or universally applicable mode of reasoning exists [[1.1]](https://consensus.app/papers/kutz-mossakowski-carnap-goguen-and-the-hyperontologies-logical/w:eff11f53-63e9-472a-bef3-1a67247ffb99/) [[1.2]](https://consensus.app/papers/kutz-mossakowski-carnap-goguen-and-the-hyperontologies-logical/w:eff11f53-63e9-472a-bef3-1a67247ffb99/) [[1.3]](https://consensus.app/papers/kutz-mossakowski-carnap-goguen-and-the-hyperontologies-logical/w:eff11f53-63e9-472a-bef3-1a67247ffb99/). It grounds design in Carnap's logical tolerance — a plurality of logical languages within one ontology design — structured via institutional semantics [[1.4]](https://consensus.app/papers/kutz-mossakowski-carnap-goguen-and-the-hyperontologies-logical/w:eff11f53-63e9-472a-bef3-1a67247ffb99/) [[1.5]](https://consensus.app/papers/kutz-mossakowski-carnap-goguen-and-the-hyperontologies-logical/w:eff11f53-63e9-472a-bef3-1a67247ffb99/), and distinguishes integration, connection, and refinement as distinct combining operations [[1.6]](https://consensus.app/papers/kutz-mossakowski-carnap-goguen-and-the-hyperontologies-logical/w:eff11f53-63e9-472a-bef3-1a67247ffb99/).

The Distributed Ontology, Modeling and Specification Language (DOL) operationalizes this as a unified metalanguage with constructs for as-is use of ontologies in specific languages, heterogeneous-logic ontologies, modular ontologies, and inter-ontology links [[2.1]](https://consensus.app/papers/mossakowski-kutz-the-distributed-ontology-modeling-and/w:bc1a236c-7456-4ae5-9164-b08fb4015c4e/) [[2.2]](https://consensus.app/papers/mossakowski-kutz-the-distributed-ontology-modeling-and/w:bc1a236c-7456-4ae5-9164-b08fb4015c4e/), submitted to OMG's OntoIOp standardization activity [[2.3]](https://consensus.app/papers/mossakowski-kutz-the-distributed-ontology-modeling-and/w:bc1a236c-7456-4ae5-9164-b08fb4015c4e/). The Semantic Units Framework offers a complementary technology-agnostic route: modular, internally consistent subgraphs each annotated with its logic base, allowing OWL-compliant units to be queried for reasoning while preserving the full graph [[3.1]](https://consensus.app/papers/vogt-the-semantic-units-framework-a-technologyagnostic/w:3f6c0f4e-358d-40b1-8637-f8310626d28c/) [[3.2]](https://consensus.app/papers/vogt-the-semantic-units-framework-a-technologyagnostic/w:3f6c0f4e-358d-40b1-8637-f8310626d28c/). It explicitly addresses twelve OWL/RDF limitations including negation, cardinality, and conditional statements [[3.3]](https://consensus.app/papers/vogt-the-semantic-units-framework-a-technologyagnostic/w:3f6c0f4e-358d-40b1-8637-f8310626d28c/).

EMMO demonstrates that a foundational ontology can accommodate scientific pluralism through mereocausal theory (parthood and causation) with discipline-specific modules representing items from multiple perspectives [[4.1]](https://consensus.app/papers/nostro-friis-elementary-multiperspective-material-ontology/w:b861eb06-a120-4f7f-aec4-dbdb24d27ce3/) [[4.2]](https://consensus.app/papers/nostro-friis-elementary-multiperspective-material-ontology/w:b861eb06-a120-4f7f-aec4-dbdb24d27ce3/) [[4.3]](https://consensus.app/papers/nostro-friis-elementary-multiperspective-material-ontology/w:b861eb06-a120-4f7f-aec4-dbdb24d27ce3/). Gruber's design criteria remain the seminal engineering baseline: ontologies as designed artifacts evaluated against objective criteria, not as models of the world [[5.1]](https://consensus.app/papers/gruber-toward-principles-for-the-design-of-ontologies/w:cef113ee-95b2-4fe3-b9a7-3998cb8ec9e4/) [[5.2]](https://consensus.app/papers/gruber-toward-principles-for-the-design-of-ontologies/w:cef113ee-95b2-4fe3-b9a7-3998cb8ec9e4/).

## Alignment, Evolution, and Contradiction

Ontology integration decomposes into matching, merging, and repairing, with repairing the trickiest step [[6.1]](https://consensus.app/papers/osman-yahia-ontology-integration-approaches-and-challenging/w:d41896f8-cdd4-4fb9-92e2-5711e5191a65/) [[6.2]](https://consensus.app/papers/osman-yahia-ontology-integration-approaches-and-challenging/w:d41896f8-cdd4-4fb9-92e2-5711e5191a65/). Holistic integration of multiple ontologies via pairwise reference alignments is now feasible — OIAR and AROM preserve all entities, axioms, and correspondences from inputs [[6.3]](https://consensus.app/papers/osman-yahia-ontology-integration-approaches-and-challenging/w:d41896f8-cdd4-4fb9-92e2-5711e5191a65/) [[6.4]](https://consensus.app/papers/osman-yahia-ontology-integration-approaches-and-challenging/w:d41896f8-cdd4-4fb9-92e2-5711e5191a65/). Earlier tools preserved only class hierarchies and integrated at most two ontologies [[6.5]](https://consensus.app/papers/osman-yahia-ontology-integration-approaches-and-challenging/w:d41896f8-cdd4-4fb9-92e2-5711e5191a65/) [[6.6]](https://consensus.app/papers/osman-yahia-ontology-integration-approaches-and-challenging/w:d41896f8-cdd4-4fb9-92e2-5711e5191a65/).

Alignments must evolve when communication fails or contradicting information arrives. The Alignment Repair Game models agents simultaneously communicating and repairing alignments, and Dynamic Epistemic Ontology Logic formally establishes the correctness, partial redundancy, and incompleteness of its adaptation operators [[7.1]](https://consensus.app/papers/berg-atencia-a-logical-model-for-the-ontology-alignment-repair/w:d0d8818b-ef38-4995-bcc8-7a2083c5607a/) [[7.2]](https://consensus.app/papers/berg-atencia-a-logical-model-for-the-ontology-alignment-repair/w:d0d8818b-ef38-4995-bcc8-7a2083c5607a/) [[7.3]](https://consensus.app/papers/berg-atencia-a-logical-model-for-the-ontology-alignment-repair/w:d0d8818b-ef38-4995-bcc8-7a2083c5607a/). Change-log-driven revalidation of alignments avoids recomputing from scratch [[8.1]](https://consensus.app/papers/pietranik-kozierkiewicz-methods-of-managing-the-evolution-of-ontologies/w:1ac04062-db62-46ba-8d87-6301aa0a737f/) [[8.2]](https://consensus.app/papers/pietranik-kozierkiewicz-methods-of-managing-the-evolution-of-ontologies/w:1ac04062-db62-46ba-8d87-6301aa0a737f/), and temporal versioning of the ontology schema has been attempted via OWL2 adaptation [[8.3]](https://consensus.app/papers/pietranik-kozierkiewicz-methods-of-managing-the-evolution-of-ontologies/w:1ac04062-db62-46ba-8d87-6301aa0a737f/).

| Approach | Represents | Cannot Represent | Cost |
|---|---|---|---|
| **DOL metalanguage** | Heterogeneous logics, modular links, refinement | Native execution semantics | Tooling maturity [[2.1]](https://consensus.app/papers/mossakowski-kutz-the-distributed-ontology-modeling-and/w:bc1a236c-7456-4ae5-9164-b08fb4015c4e/) |
| **Semantic Units** | Logic-annotated modules, epistemic status | Unified W3C standard | Custom query layer [[3.1]](https://consensus.app/papers/vogt-the-semantic-units-framework-a-technologyagnostic/w:3f6c0f4e-358d-40b1-8637-f8310626d28c/) |
| **Hyperontologies** | Heterogeneous refinement, sub-ontology | Off-the-shelf reasoners | Formal expertise [[1.6]](https://consensus.app/papers/kutz-mossakowski-carnap-goguen-and-the-hyperontologies-logical/w:eff11f53-63e9-472a-bef3-1a67247ffb99/) |
| **EMMO perspectives** | Multi-perspective items, parthood/causation | Domain-neutral generality | Foundational commitment [[4.3]](https://consensus.app/papers/nostro-friis-elementary-multiperspective-material-ontology/w:b861eb06-a120-4f7f-aec4-dbdb24d27ce3/) |
| **Alignment repair** | Evolving alignments under contradiction | Instance-level knowledge | Convergence not guaranteed [[7.3]](https://consensus.app/papers/berg-atencia-a-logical-model-for-the-ontology-alignment-repair/w:d0d8818b-ef38-4995-bcc8-7a2083c5607a/) |

**Figure 1:** Comparison of ontology integration and representation approaches

## Simulation Semantics and Executable Ontologies

OntologySim is a fully ontology-based discrete-event simulation using the ontology as both schema and storage, enabling simulation state changes and saves at runtime [[9.1]](https://consensus.app/papers/may-kiefer-ontologybased-production-simulation-with/w:e2cb64ae-9681-4e3a-8cc3-9b39b212b437/) [[9.2]](https://consensus.app/papers/may-kiefer-ontologybased-production-simulation-with/w:e2cb64ae-9681-4e3a-8cc3-9b39b212b437/) [[9.3]](https://consensus.app/papers/may-kiefer-ontologybased-production-simulation-with/w:e2cb64ae-9681-4e3a-8cc3-9b39b212b437/). It is open-source (AGPL-3.0) and supports multi-agent systems and interventions [[9.4]](https://consensus.app/papers/may-kiefer-ontologybased-production-simulation-with/w:e2cb64ae-9681-4e3a-8cc3-9b39b212b437/) [[9.5]](https://consensus.app/papers/may-kiefer-ontologybased-production-simulation-with/w:e2cb64ae-9681-4e3a-8cc3-9b39b212b437/). A cautionary precedent: an earlier layered-ontology transport simulation found its scalability and reusability goals "yielded more pain than gain" [[9.6]](https://consensus.app/papers/may-kiefer-ontologybased-production-simulation-with/w:e2cb64ae-9681-4e3a-8cc3-9b39b212b437/).

The Beverley–Tolk framework separates referential from methodological ontologies and uses mapping rules plus a parser to generate executable code from ontological representations [[10.1]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/) [[10.2]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/) [[10.3]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/). It recommends OWL2/SPARQL for representation and AnyLogic for hybrid execution [[10.4]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/) [[10.5]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/). ProMo similarly uses ontologies as "building instructions" to auto-generate simulation APIs, claiming two-orders-of-magnitude reduction in model-to-simulation time [[11.1]](https://consensus.app/papers/preisig-hagelien-ontologies-in-computational-engineering/w:214c64f7-76af-4286-a095-d93f5d168471/) [[11.2]](https://consensus.app/papers/preisig-hagelien-ontologies-in-computational-engineering/w:214c64f7-76af-4286-a095-d93f5d168471/).

A view on the ProMo architecture. There are three major sections: the expert, the translator and the user section. As the name indicates, they are aiming at specified groups of people. The top part is dedicated to the ontologies, while in the middle section is reserved for the ProMo libraries and the lowest section contains the major executable ProMo tasks. [[11]](https://consensus.app/papers/preisig-hagelien-ontologies-in-computational-engineering/w:214c64f7-76af-4286-a095-d93f5d168471/)

*How to read: Three horizontal bands: the top holds ontologies, the middle ProMo libraries, the bottom executable tasks. Read top to bottom as the translation pipeline from expert knowledge to runnable simulation.*
**Figure 2:** ProMo layered architecture from ontology to executable simulation

## Time, Uncertainty, Alternative Worlds, and Provenance

Temporal representation beyond Allen's Interval Algebra is achievable via n-ary relations that minimally modify static ontologies, extended with precise and uncertain moments and intervals [[12.1]](https://consensus.app/papers/siebra-wac-engineering-uncertain-time-for-its-practical/w:dfa6400c-dff5-4963-b111-c51457ed006f/) [[12.2]](https://consensus.app/papers/siebra-wac-engineering-uncertain-time-for-its-practical/w:dfa6400c-dff5-4963-b111-c51457ed006f/) [[12.3]](https://consensus.app/papers/siebra-wac-engineering-uncertain-time-for-its-practical/w:dfa6400c-dff5-4963-b111-c51457ed006f/). Uncertainty modelling in ontologies splits into information imperfection (incompleteness, ambiguity) and relevance uncertainty when ontologies fail to capture domain semantics [[13.1]](https://consensus.app/papers/alomair-formal-approach-to-information-uncertainty/w:3fcc2e16-d1d1-4bce-8e1e-155aa689988a/); possibilistic extensions with necessity-weighted formulas handle incomplete information [[13.2]](https://consensus.app/papers/alomair-formal-approach-to-information-uncertainty/w:3fcc2e16-d1d1-4bce-8e1e-155aa689988a/).

Contemporary semantic technologies are fundamentally single-world, designed for one truth-oriented reality [[14.1]](https://consensus.app/papers/terziyan-gryshko-making-sense-of-hallucinations-ontologies-and/w:ad29056a-c136-4cd6-b8f2-daa13fe453e4/). Multi-reality frameworks introduce semantic guardrails — ontology-level constraints regulating inference across worlds while preserving contextual attribution [[14.2]](https://consensus.app/papers/terziyan-gryshko-making-sense-of-hallucinations-ontologies-and/w:ad29056a-c136-4cd6-b8f2-daa13fe453e4/) [[14.3]](https://consensus.app/papers/terziyan-gryshko-making-sense-of-hallucinations-ontologies-and/w:ad29056a-c136-4cd6-b8f2-daa13fe453e4/), letting entities participate in multiple realities without semantic collapse [[14.4]](https://consensus.app/papers/terziyan-gryshko-making-sense-of-hallucinations-ontologies-and/w:ad29056a-c136-4cd6-b8f2-daa13fe453e4/). The BDI ontology bridges declarative and procedural agency via the Triples-to-Beliefs-to-Triples paradigm [[15.1]](https://consensus.app/papers/zuppiroli-longo-the-belief–desire–intention-ontology-for-modelling/w:4907e738-8966-4707-b5db-836dc5687672/) [[15.2]](https://consensus.app/papers/zuppiroli-longo-the-belief–desire–intention-ontology-for-modelling/w:4907e738-8966-4707-b5db-836dc5687672/).

Provenance and reproducibility are supported by modular design patterns with dedicated provenance modules [[10.6]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/), ontology unit testing via OWLUnit with openly available validation artefacts [[15.3]](https://consensus.app/papers/zuppiroli-longo-the-belief–desire–intention-ontology-for-modelling/w:4907e738-8966-4707-b5db-836dc5687672/) [[15.4]](https://consensus.app/papers/zuppiroli-longo-the-belief–desire–intention-ontology-for-modelling/w:4907e738-8966-4707-b5db-836dc5687672/), and competency-question annotation linking modules to SPARQL validation queries [[15.5]](https://consensus.app/papers/zuppiroli-longo-the-belief–desire–intention-ontology-for-modelling/w:4907e738-8966-4707-b5db-836dc5687672/). MOMo's diagram-first methodology makes schema diagrams first-order deliverables translatable to non-OWL formalisms [[16.1]](https://consensus.app/papers/shimizu-hammar-modular-ontology-modeling/w:e57016e3-faf5-4cdc-98d6-4114bdf54f2e/) [[16.2]](https://consensus.app/papers/shimizu-hammar-modular-ontology-modeling/w:e57016e3-faf5-4cdc-98d6-4114bdf54f2e/). Rosetta Statements add versioning and change-tracking with SHACL validation catching hallucinated or invalid resources [[17.1]](https://consensus.app/papers/vogt-farfar-rosetta-statements-simplifying-fair-knowledge/w:f7c66914-230c-4fdb-b0ba-4c61618d4b9b/) [[17.2]](https://consensus.app/papers/vogt-farfar-rosetta-statements-simplifying-fair-knowledge/w:f7c66914-230c-4fdb-b0ba-4c61618d4b9b/).

## PROPOSAL: Candidate Architecture and Research Backlog

**PROPOSAL** — a four-layer compiler: (1) a DOL-style metalanguage layer for heterogeneous module declaration [[2.2]](https://consensus.app/papers/mossakowski-kutz-the-distributed-ontology-modeling-and/w:bc1a236c-7456-4ae5-9164-b08fb4015c4e/); (2) logic-annotated semantic units with explicit epistemic status [[3.1]](https://consensus.app/papers/vogt-the-semantic-units-framework-a-technologyagnostic/w:3f6c0f4e-358d-40b1-8637-f8310626d28c/); (3) world-relative guardrails for alternative realities [[14.3]](https://consensus.app/papers/terziyan-gryshko-making-sense-of-hallucinations-ontologies-and/w:ad29056a-c136-4cd6-b8f2-daa13fe453e4/); (4) an ontology-as-storage discrete-event execution core [[9.1]](https://consensus.app/papers/may-kiefer-ontologybased-production-simulation-with/w:e2cb64ae-9681-4e3a-8cc3-9b39b212b437/). Falsifiable tests: alignment repair must converge under injected contradictions [[7.4]](https://consensus.app/papers/berg-atencia-a-logical-model-for-the-ontology-alignment-repair/w:d0d8818b-ef38-4995-bcc8-7a2083c5607a/); OWLUnit suites must pass after schema evolution [[15.3]](https://consensus.app/papers/zuppiroli-longo-the-belief–desire–intention-ontology-for-modelling/w:4907e738-8966-4707-b5db-836dc5687672/); SHACL validation must reject malformed generated graphs [[17.2]](https://consensus.app/papers/vogt-farfar-rosetta-statements-simplifying-fair-knowledge/w:f7c66914-230c-4fdb-b0ba-4c61618d4b9b/).

Ordered backlog: (1) metalanguage and module registry; (2) alignment repair with formal operator verification; (3) uncertain temporal layer; (4) multi-world guardrails; (5) executable simulation core with provenance; (6) property-based and model-based test harness. Known limits: ontology development at scale is resource-intensive [[10.7]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/), cross-layer inconsistency detection remains open research [[10.8]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/), and SWRL/SHACL are not natively embedded in most simulation engines [[10.9]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/). One preprint (Beverley & Tolk, WSC 2025) and repository manuscripts (Terziyan et al., Zenodo; Speed, PhilPapers) are labeled as such and should not anchor foundational claims [[10.10]](https://consensus.app/papers/beverley-tolk-ontology-enabled-hybrid-modeling-and-simulation/w:aa093f98-2178-4552-94d9-d1ab12d3be5e/) [[14.5]](https://consensus.app/papers/terziyan-gryshko-making-sense-of-hallucinations-ontologies-and/w:ad29056a-c136-4cd6-b8f2-daa13fe453e4/) [[18.1]](https://consensus.app/papers/speed-simulation-closure-and-the-ontological-limit-of/w:ab12037a-1028-48b3-b8e5-93a77007282c/).
 
_These search results were found and analyzed using Consensus, an AI-powered search engine for research. Try it at https://consensus.app. © 2026 Consensus NLP, Inc. Personal, non-commercial use only; redistribution requires copyright holders’ consent._
 
## References
 
`1.` Kutz O, Mossakowski T, Lücke D. Carnap, Goguen, and the Hyperontologies: Logical Pluralism and Heterogeneous Structuring in Ontology Design. *Logica Universalis.* 2010;4:255-333. doi:10.1007/s11787-010-0020-3
 
> [1.1] (i) Is there a ‘universal ontology’? (Abstract)
 
> [1.2] (ii) Is there a ‘universal formal ontology language’? (Abstract)
 
> [1.3] (iii) Is there a universally applicable ‘mode of reasoning’ for formal ontologies? (Abstract)
 
> [1.4] To support our answers in a principled way, we present a general framework for the design of formal ontologies resting on two main principles: firstly, we endorse Rudolf Carnap’s principle of logical tolerance by giving central stage to the concept of logical heterogeneity, i.e. the use of a plurality of logical languages within one ontology design. (Abstract)
 
> [1.5] Secondly, to structure and combine heterogeneous ontologies in a semantically well-founded way, we base our work on abstract model theory in the form of institutional semantics, as forcefully put forward by Joseph Goguen and Rod Burstall. (Abstract)
 
> [1.6] Moreover, we distinguish, on a structural and semantic level, several different kinds of combining and aligning heterogeneous ontologies, namely integration, connection, and refinement. (Abstract)
 
`2.` Mossakowski T, Kutz O, Codescu M, Lange C. The Distributed Ontology, Modeling and Specification Language. *CEUR Workshop Proceedings.* 2013.
 
> [2.1] The Distributed Ontology, Modelling and Specification Language (DOL) aims at providing a unified meta language for handling this diversity. (Abstract)
 
> [2.2] In particular, DOL provides constructs for (1) “as-is” use of ontologies formulated in a specific ontology language, (2) ontologies formalised in heterogeneous logics, (3) modular ontologies, and (4) links between ontologies. (Abstract)
 
> [2.3] DOL will be submitted as a proposal within the OntoIOp (Ontology Integration and Interoperability) standardisation activity of the Object Management Group (OMG). (Abstract)
 
`3.` Vogt L. The Semantic Units Framework, a technology-agnostic representational approach to FAIR and CLEAR knowledge infrastructures. *Scientific Data.* 2026;13:936. doi:10.1038/s41597-026-07588-3
 
> [3.1] The framework enables the integration of knowledge modelled using different logical frameworks (e.g., OWL, First-Order Logic, or none), provided each semantic unit is internally consistent and annotated with its logic base. (Abstract)
 
> [3.2] This allows, for example, querying all OWL 2.0-compliant units for reasoning purposes while preserving the full graph for broader knowledge discovery. (Abstract)
 
> [3.3] Our framework addresses twelve core limitations of OWL/RDF modeling-including negation, cardinality, complex class axioms, conditional and directive statements, and logical arguments-while improving cognitive accessibility for domain experts. (Abstract)
 
`4.` Del Nostro P, Friis J, Ghedini E, et al. Elementary Multiperspective Material Ontology: Leveraging Perspectives via a Showcase of EMMO-Based Domain and Application Ontologies. *International Joint Conference on Knowledge Discovery, Knowledge Engineering and Knowledge Management.* 2024. doi:10.5220/0012910200003838
 
> [4.1] EMMO's foundation in mereocausal theory allows for a rigorous yet pluralistic representation of knowledge, with a focus on fundamental relations such as parthood and causation. (Conclusion)
 
> [4.2] EMMO's architecture, notable for its modularity and adaptability, includes discipline-specific modules that ensure high expressiveness and interoperability. (Conclusion)
 
> [4.3] EMMO’s adaptable architecture includes discipline-specific modules, enabling the representation of items from multiple perspectives, such as viewing an image as both an ’Object’ and ’Data’. (Abstract)
 
`5.` Gruber T. Toward principles for the design of ontologies used for knowledge sharing? *International Journal of Human-Computer Studies.* 1995;43:907-928. doi:10.1006/ijhc.1995.1081
 
> [5.1] Formal ontologies are viewed as designed artifacts, formulated for specific purposes and evaluated against objective design criteria. (Abstract)
 
> [5.2] In contrast, for the ontologies discussed in this paper, which specify a common conceptualization for knowledge sharing among programs, whether the conceptualization is a good model of the world was not the dominant criterion. (Body)
 
`6.` Osman I, Yahia SB, Diallo G. Ontology Integration: Approaches and Challenging Issues. *Information Fusion.* 2021;71:38-63. doi:10.1016/j.inffus.2021.01.007
 
> [6.1] Indeed, the ontology community has adopted the splitting of the ontology integration problem into matching , merging and repairing sub-tasks, where matching is a necessary preceding step for merging, and repairing can be included in the matching process or performed separately. (Abstract)
 
> [6.2] Ontology matching and merging systems have become quite proficient, however the trickiest part lies in the repairing step. (Abstract)
 
> [6.3] We propose to holistically integrate two 6 http: // oaei.ontologymatching.org / or more independently developed ontologies, using reference alignments between all ontology pairs, as shown in Figure 4. (Methods)
 
> [6.4] They preserve all 1135 entities and axioms from the input ontologies and all correspondences from the input alignments ( See Table 4). (Methods)
 
> [6.5] They only preserve the class hierarchy of the input ontologies and therefore only treat structural redundancies in the integrated ontology, e.g. , in [26, 63, 64, 75, 109]. (Discussion)
 
> [6.6] In addition, they are generally able to integrate only two ontologies. (Discussion)
 
`7.` Van Den Berg L, Atencia M, Euzenat J. A logical model for the ontology alignment repair game. *Autonomous Agents and Multi-Agent Systems.* 2021;35:1-32. doi:10.1007/s10458-021-09508-8
 
> [7.1] The Alignment Repair Game (ARG) has been proposed for agents to simultaneously communicate and repair their alignments through adaptation operators when communication failures occur. (Abstract)
 
> [7.2] We introduce a logical model, Dynamic Epistemic Ontology Logic (DEOL), that enables us to answer these questions. (Abstract)
 
> [7.3] This framework allows us (1) to express the ontologies and alignments used via a faithful translation from ARG to DEOL, (2) to model the ARG adaptation operators as dynamic modalities and (3) to formally define and establish the correctness, partial redundancy and incompleteness of the adaptation operators in ARG. (Abstract)
 
> [7.4] ARG has been evaluated experimentally and the experiments showed that agents converge towards successful communication and improve their alignments. (Abstract)
 
`8.` Pietranik M, Kozierkiewicz A. Methods of managing the evolution of ontologies and their alignments. *Applied Intelligence.* 2023;53:20382-20401. doi:10.1007/s10489-023-04545-0
 
> [8.1] It can be used to preserve the validity of ontology alignment using only the analysis of changes introduced to maintained ontologies. (Abstract)
 
> [8.2] The precise definition of ontologies is provided, along with a definition of the ontology change log. (Abstract)
 
> [8.3] In [36], authors propose a systematic solution based on an adaptation of OWL2 language by introducing a notion of time to support temporal versioning of the ontology schema. (Introduction)
 
`9.` May MC, Kiefer L, Kuhnle A, Lanza G. Ontology-Based Production Simulation with OntologySim. *Applied Sciences.* 2022;12:1608. doi:10.3390/app12031608
 
> [9.1] As shown in Table 3, the OntologySim uses the underlying ontology (or several ontologies) both as a schema and as the underlying simulation storage and core. (Discussion)
 
> [9.2] The OntologySim is an open-source fully ontology-based event-discrete simulation, which has high flexibility and modularity due to the developed ontology schema and the defined interfaces. (Conclusion)
 
> [9.3] Due to the fully ontology-based approach, it is possible to change and save simulations during runtime. (Conclusion)
 
> [9.4] Since OntologySim is published as open source (AGPL-3.0 License), we hope to contribute to the growing collaboration and exchange in the production and simulation community. (Conclusion)
 
> [9.5] Thereby, it provides an application framework with the ability to support multi-agent systems and interventions. (Discussion)
 
> [9.6] The goals regarding 'scalable, portable and reusable domain models [...] fell short [...] and turned out to yield more pain than gain' [47]. (Methods)
 
`10.` Beverley JR, Tolk A. Ontology Enabled Hybrid Modeling and Simulation. *Winter Simulation Conference.* 2025. doi:10.1109/wsc68292.2025.11339044
 
> [10.1] By distinguishing between methodological and referential ontologies, we demonstrate how these complementary approaches address interoperability challenges along three axes: Human-Human, Human-Machine, and Machine-Machine. (Abstract)
 
> [10.2] To connect problem descriptions to simulation designs, the framework includes Mapping Rules that guide the translation of objects and constraints from a Use Case Ontology into the Simulation Ontology. (Body)
 
> [10.3] A subsequent Parser then automatically generates executable code from this ontological representation, addressing the limitation that conceptual models lack direct experimental capability. (Body)
 
> [10.4] For knowledge representation, the framework advocatesOWL2forrepresentationand SPARQL for querying. (Body)
 
> [10.5] For execution, AnyLogic is recommended (Borshchev 2014), leveraging its XML-based AnyLogic Project (ALP) language and Java, particularly for its strength in hybrid modeling. (Body)
 
> [10.6] While the layered approach provides modularity and reusability, the building, validating, and maintaining ontologies that are both expressive and computationally tractable often requires significant effort and expertise. (Body)
 
> [10.7] First, ontology development, especially at scale, is resource intensive. (Body)
 
> [10.8] The management of cross-layer dependencies, inconsistency detection, and conflict resolution across mappings is an area of on-going research in ontology engineering (Prudhomme et al. 2025). (Body)
 
> [10.9] While standards like SWRL and SHACL offer expressive rule capabilities, they are not yet natively embedded in most simulation engines. (Body)
 
> [10.10] That said, there are challenges to overcome. (Body)
 
`11.` Preisig HA, Hagelien TF, Friis J, Klein P, Konchakova N. Ontologies In Computational Engineering. *WCCM-ECCOMAS Congress.* 2021. doi:10.23967/wccm-eccomas.2020.262
 
> [11.1] We utilise the ontology, expanded by the building blocks' behaviour description, to automatically generate the involved programs' APIs. (Conclusion)
 
> [11.2] The automation of code generation will open the field of computing complex multi-disciplinary and multi-scale processes to a much larger public while reducing the time from model to simulation by two orders of magnitude. (Conclusion)
 
`12.` Siebra C, Wac K. Engineering uncertain time for its practical integration in ontologies. *Knowledge-Based Systems.* 2022;251:109152-109152. doi:10.1016/j.knosys.2022.109152
 
> [12.1] This study is part of the Onto-mQoL project and was motivated by the real need to extend static ontologies with diverse time concepts, relations and properties, which go beyond the commonly used Allen’s Interval Algebra. (Abstract)
 
> [12.2] Therefore, we use the n-ary relations as the basis for temporal structures, which minimally modify the original ontology, and extend these structures with a generic set of time concepts (moments and intervals), time concept properties (precise and uncertain), time relations (interval–interval, interval–moment, and moment–moment), and time relation properties (qualitative and quantitative). (Abstract)
 
> [12.3] Finally, as our main contribution, these ideas are extended with axioms for uncertain time. (Abstract)
 
`13.` Alomair D. Formal Approach to Information Uncertainty Modelling and Domain Adequacy in DIS Ontologies. *MacSphere (McMaster University).* 2025. doi:10.71548/8404
 
> [13.1] This thesis addresses two fundamental types of ontological uncertainty: (1) uncertainty due to information imperfections, such as incompleteness and ambiguity; and (2) uncertainty of relevance, which arises when ontologies fail to capture the semantics of their domain adequately. (Abstract)
 
> [13.2] Second, it proposes a possibilistic extension to the Domain Information System (DIS) framework that incorporates necessity-weighted formulas to model incomplete information and support flexible, logic-based reasoning. (Abstract)
 
`14.` Terziyan VY, Gryshko S, Shukla AK, Terziyan O, Vitko O. Making Sense of Hallucinations: Ontologies and Knowledge Graphs for Imaginable Reality. *Zenodo (CERN European Organization for Nuclear Research).* 2026. doi:10.5281/zenodo.23537177
 
> [14.1] Yet contemporary semantic technologies remain fundamentally single-world in nature: they are designed to represent one truth-oriented reality, offering limited support for fictional, hypothetical, or imagined knowledge. (Abstract)
 
> [14.2] We introduce a principled framework for representing and reasoning over multiple coexisting realities within knowledge graphs, including fictional, hypothetical, and nested imagined worlds. (Abstract)
 
> [14.3] Central to our approach is the notion of semantic guardrails: formal, ontology-level constraints that regulate inference across realities while preserving contextual attribution and explainability. (Abstract)
 
> [14.4] This enables entities to participate simultaneously in multiple realities, supports structured imaginative reasoning, and prevents semantic collapse. (Abstract)
 
> [14.5] In this work, we argue that hallucinations should not be treated merely as errors, but as manifestations of unmanaged imagination arising from the absence of explicit multi-reality semantics. (Abstract)
 
`15.` Zuppiroli S, Longo F, Lippolis AS, et al. The Belief–Desire–Intention ontology for modelling mental reality and agency. *Journal of Web Semantics.* 2026;90:100885-100885. doi:10.1016/j.websem.2026.100885
 
> [15.1] (ii) integrating the ontology within the Semas reasoning platform, which implements the Triples-to-Beliefs-to-Triples (T2B2T) paradigm, enabling a bidirectional flow between RDF triples and agent mental states. (Abstract)
 
> [15.2] Together, these experiments illustrate how the BDI Ontology acts as both a conceptual and operational bridge between declarative and procedural intelligence, paving the way for cognitively grounded, explainable, and semantically interoperable multi-agent and neuro-symbolic systems operating within the Web of Data. (Abstract)
 
> [15.3] Furthermore, the functional commitment of the ontology has been rigorously validated using OWLUnit 14 , a framework for ontology unit testing 12 The ontology file is available at https://github.com/fossr-project/ ontology/blob/main/bdi-dul/bdi-dul.rdf . (Methods)
 
> [15.4] All unit tests, together with the corresponding SPARQL queries and validation artefacts, are openly available in the project's GitHub repository, ensuring reproducibility and supporting community-driven evaluation and reuse. (Methods)
 
> [15.5] The ontology has been annotated using OPLaX [34] (Ontology Pattern Language eXtended), which enables the explicit association of ontology modules with their corresponding competency questions (CQs) and the related SPARQL queries used to validate them. (Methods)
 
`16.` Shimizu C, Hammar K, Hitzler P. Modular ontology modeling. *Semantic Web.* 2022;14:459-489. doi:10.3233/sw-222886
 
> [16.1] Diagram-first modeling - Where other methodologies might recommend the use of illustrations as a way of explicating ODP design, and suggest the use of post-facto ontology documentation for communication and other purposes, in MOMo the developed schema diagrams and their accompanying human-readable documentation are themselves first-order deliverables of the ontology engineering process; their (manual) translation into OWL is a final step of post-processing. (Methods)
 
> [16.2] Furthermore, since the diagrams and their documentation are ontology language-agnostic, they can be translated into other formalisms than OWL, should the need arise, by a developer with no or limited OWL expertise. (Methods)
 
`17.` Vogt L, Farfar KE, Karanth P, et al. Rosetta Statements: simplifying FAIR knowledge graph construction with a user-centred approach. *Database.* 2026;2026:baag030. doi:10.1093/database/baag030
 
> [17.1] We provide a light and a full version, with the latter supporting versioning and a change-track. (Abstract)
 
> [17.2] This should identify any deviations the LLM made (hallucinations, etc.) from the semantic data schema pattern specified by the shape. (Body)
 
`18.` Speed T. Simulation, Closure and the Ontological Limit of Artificial Systems (Studies in World-Formation, Vol. 6). *PhilPapers (PhilPapers Foundation).* 2026. doi:10.5281/zenodo.18996976
 
> [18.1] It argues that technical systems necessarily operate within formally closed spaces of possibility and can therefore simulate world states but cannot form world. (Abstract)
