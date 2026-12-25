# Build a research synthesis for SHIPSIM on agent and social simulation. Focus on…

**Question:** Build a research synthesis for SHIPSIM on agent and social simulation. Focus on cognitive science, psychology, neuroscience, perception, attention, memory, learning, reasoning, decision-making, motivation, emotion, personality, development, embodiment, human factors, social cognition, language and communication; also comparative cognition and limits of applying human findings to nonhuman or artificial agents. Cover sociology, anthropology, cultural variation, kinship, institutions, norms, status, class, organisations, political behaviour, economics, incentives, cooperation, conflict, reputation, trust, relationships and collective action. Include agent-based modelling and social simulation research. The target is independent, psychologically coherent NPCs and long-horizon social worlds: bounded knowledge, individual histories, conflicting goals, habits, emotional regulation, changing beliefs, social obligations, institutional constraints, routines, memory and autonomous action. Distinguish empirical findings from theoretical models and useful fiction abstractions. Identify common simplifications and failure modes (trait caricatures, omniscient agents, instant relationship jumps, culture-as-single-personality, false psychological certainty). Find foundational papers, high-quality reviews, books and practical models; provide source-quality screening, annotated bibliography, design implications, candidate agent architecture (proposal only), tests and implementation backlog. Keep player conscious agency distinct from character automatic response and NPC autonomy. Avoid clinical diagnosis as a substitute for characterization.

# **SHIPSIM** Agent and Social Simulation: A Research Synthesis

# **Psychologically Coherent NPCs** Require Explicit Cognitive Architecture, Not Role-Play Plausibility

Building independent, long-horizon NPCs means separating three things the literature often conflates: **empirical findings** (what humans actually do), **theoretical models** (BDI, active inference, PAD), and **useful fiction abstractions** (what makes a character legible to a player). The strongest recent reviews converge on one warning: expressive, human-like agents do not automatically yield valid social dynamics [[1.1]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/) [[1.2]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/).

## Cognitive Architecture and the Memory Problem

The dominant practical pattern is a modular agent built from **profile, memory, planning, and action** [[2.1]](https://consensus.app/papers/piao-yan-agentsociety-largescale-simulation-of-llmdriven/w:43cff9e8-8834-4d85-a274-f8c3b8d04d09/) [[3.1]](https://consensus.app/papers/mou-ding-from-individual-to-society-a-survey-on-social/w:20b296d6-df4b-4765-a82f-102799fc308e/). The foundational generative-agent design stores a complete natural-language record of experience, synthesizes it into higher-level reflections, and retrieves it dynamically to plan behavior [[4.1]](https://consensus.app/papers/park-obrien-generative-agents-interactive-simulacra-of-human/w:f7a33a93-6bda-451c-b83d-735f63075bed/) [[4.2]](https://consensus.app/papers/park-obrien-generative-agents-interactive-simulacra-of-human/w:f7a33a93-6bda-451c-b83d-735f63075bed/); ablations show observation, planning, and reflection each contribute critically to believability [[4.3]](https://consensus.app/papers/park-obrien-generative-agents-interactive-simulacra-of-human/w:f7a33a93-6bda-451c-b83d-735f63075bed/). Newer systems push toward **dual-process memory** that separates fast execution traces from slow identity-level consolidation, keeping a persistent yet evolving profile [[5.1]](https://consensus.app/papers/wu-zhang-aivilization-v0-toward-largescale-artificial/w:b76bb999-4c67-4516-8ae4-236dd318206e/) [[5.2]](https://consensus.app/papers/wu-zhang-aivilization-v0-toward-largescale-artificial/w:b76bb999-4c67-4516-8ae4-236dd318206e/).



Two design implications follow. First, **bounded knowledge is a feature, not a bug**: agents should only act on what their memory stream and perception actually delivered, not on world-state omniscience. Second, memory needs a consolidation schedule — the 40-year survey of 84 cognitive architectures finds memory is the most-implemented core ability, with symbolic, hybrid, and emergent designs differing sharply in whether they distinguish short- from long-term stores [[6.1]](https://consensus.app/papers/kotseruba-tsotsos-40-years-of-cognitive-architectures-core-cognitive/w:21e79aa7-55e5-4e6c-9f43-fa94fe23a6ec/) [[6.2]](https://consensus.app/papers/kotseruba-tsotsos-40-years-of-cognitive-architectures-core-cognitive/w:21e79aa7-55e5-4e6c-9f43-fa94fe23a6ec/) [[6]](https://consensus.app/papers/kotseruba-tsotsos-40-years-of-cognitive-architectures-core-cognitive/w:21e79aa7-55e5-4e6c-9f43-fa94fe23a6ec/). A unified world-model taxonomy flags **motivation and metacognition** as drastically under-researched relative to memory and perception [[7.1]](https://consensus.app/papers/rupprecht-zhao-human-cognition-in-machines-a-unified-perspective/w:aad025a6-a2e1-4814-801d-3aa79f84842c/).

## Social Cognition, Emotion, and Theory of Mind

Theory of Mind — attributing beliefs, desires, intentions, and emotions — is the cornerstone of social knowledge that lets an agent read and engage others [[8.1]](https://consensus.app/papers/bamicha-drigas-strengthening-ai-via-tom-and-mc-dimensions/w:ccaee1b7-c212-4f7f-a66b-9b526cb9ff84/) [[8.2]](https://consensus.app/papers/bamicha-drigas-strengthening-ai-via-tom-and-mc-dimensions/w:ccaee1b7-c212-4f7f-a66b-9b526cb9ff84/). Computational treatments distinguish **zero-order perceptual inference** from first- and second-order recursive belief attribution, and second-order reasoning measurably improves false-belief-sensitive tasks [[9.1]](https://consensus.app/papers/hassen-integrating-theory-of-mind-into-embodied-agents/w:692f07e5-752f-4bf2-abaf-f9917b414454/) [[9.2]](https://consensus.app/papers/hassen-integrating-theory-of-mind-into-embodied-agents/w:692f07e5-752f-4bf2-abaf-f9917b414454/). Humans themselves arbitrate between social and non-social learning by weighing the utility of observing another agent against direct exploration [[10.1]](https://consensus.app/papers/ying-truong-using-theory-of-mind-to-arbitrate-between-social/w:9dbbc5e3-6302-4d84-bd39-55e8a04ed3f6/) [[10.2]](https://consensus.app/papers/ying-truong-using-theory-of-mind-to-arbitrate-between-social/w:9dbbc5e3-6302-4d84-bd39-55e8a04ed3f6/) — a useful model for NPCs deciding when to ask, watch, or act.

Emotion is best treated as an integrated state, not a decorative label. A unified reinforcement-learning framework combining a **PAD (Pleasure-Arousal-Dominance) emotional space**, Bayesian mental-state inference, and social strategy selection reports large gains over baselines, with ToM contributing most to performance [[11.1]](https://consensus.app/papers/torres-social-and-emotional-learning-in-artificial-agents/w:cf3626b3-81d1-4168-bc77-e8f5a3b5584e/) [[11.2]](https://consensus.app/papers/torres-social-and-emotional-learning-in-artificial-agents/w:cf3626b3-81d1-4168-bc77-e8f5a3b5584e/). Critically, that work assumes **perfect observability of emotional states** — an idealization that inflates results and does not hold for real NPCs inferring from noisy cues [[11.3]](https://consensus.app/papers/torres-social-and-emotional-learning-in-artificial-agents/w:cf3626b3-81d1-4168-bc77-e8f5a3b5584e/) [[11.4]](https://consensus.app/papers/torres-social-and-emotional-learning-in-artificial-agents/w:cf3626b3-81d1-4168-bc77-e8f5a3b5584e/).

| Component | Evidence status | SHIPSIM implication |
|---|---|---|
| Memory stream + reflection | Empirical (ablation-validated) [[4.3]](https://consensus.app/papers/park-obrien-generative-agents-interactive-simulacra-of-human/w:f7a33a93-6bda-451c-b83d-735f63075bed/) | Core; make retrieval the gate on knowledge |
| Dual-process consolidation | Theoretical + deployment [[5.2]](https://consensus.app/papers/wu-zhang-aivilization-v0-toward-largescale-artificial/w:b76bb999-4c67-4516-8ae4-236dd318206e/) | Separate fast traces from slow identity |
| PAD emotion + ToM | Simulated metrics only [[11.5]](https://consensus.app/papers/torres-social-and-emotional-learning-in-artificial-agents/w:cf3626b3-81d1-4168-bc77-e8f5a3b5584e/) | Use as design scaffold, not validated model |
| BDI folk-psychology | Methodological guidance [[12.1]](https://consensus.app/papers/adam-gaudou-bdi-agents-in-social-simulations-a-survey/w:aaf77886-336b-464b-a230-1f7ccd1f8a1a/) | Legible goals/beliefs for authoring |
| Metacognition/motivation | Under-researched gap [[7.1]](https://consensus.app/papers/rupprecht-zhao-human-cognition-in-machines-a-unified-perspective/w:aad025a6-a2e1-4814-801d-3aa79f84842c/) | High-risk; prototype carefully |

## Failure Modes and the Limits of Human-to-Agent Transfer

The most important caution is **epistemic**: LLM-agent pipelines are optimized for role consistency and conversational plausibility, while simulation-as-science requires faithful decision processes and specified generative mechanisms [[1.2]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/) [[1.3]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/). Collective outcomes are frequently driven by **agent-environment co-dynamics** — exposure, institutional constraints, scheduling, information asymmetries — that are treated as implementation details yet dominate trajectories [[1.4]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/) [[1.5]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/). This directly names SHIPSIM's likely failure modes: omniscient agents (no exposure mechanism), instant relationship jumps (no scheduling of trust accrual), and trait caricatures (role-play without mechanism).

Several specific simplifications recur. **Culture-as-single-personality** and embodiment are explicitly unaddressed in current emotional-agent frameworks [[11.4]](https://consensus.app/papers/torres-social-and-emotional-learning-in-artificial-agents/w:cf3626b3-81d1-4168-bc77-e8f5a3b5584e/). **False psychological certainty** is a real risk: LLMs now pass ToM tests at human or superhuman levels, but the mechanisms differ, and there is a documented risk that over-reliance de-skills human social cognition [[13.1]](https://consensus.app/papers/pisauro-fouragnan-will-ai-deskill-our-social-cognition-the-risks-in/w:7512c33a-e500-4936-bd5f-c3adb153ee6f/) [[13.2]](https://consensus.app/papers/pisauro-fouragnan-will-ai-deskill-our-social-cognition-the-risks-in/w:7512c33a-e500-4936-bd5f-c3adb153ee6f/). Comparative caution is warranted — social interaction is described as the "dark matter" of AI precisely because most systems adopt a solipsistic view of intelligence [[14.1]](https://consensus.app/papers/bolotta-dumas-social-neuro-ai-social-interaction-as-the-“dark/w:cdef2900-567f-42b1-88e1-a89a6ab02a40/) [[14.2]](https://consensus.app/papers/bolotta-dumas-social-neuro-ai-social-interaction-as-the-“dark/w:cdef2900-567f-42b1-88e1-a89a6ab02a40/).

## Candidate Architecture, Tests, and Backlog

A defensible SHIPSIM architecture (proposal only) layers: **(1) perception/exposure filter** (what the NPC can actually observe), **(2) dual-process memory** with consolidation [[5.2]](https://consensus.app/papers/wu-zhang-aivilization-v0-toward-largescale-artificial/w:b76bb999-4c67-4516-8ae4-236dd318206e/), **(3) hierarchical planner** decomposing long-horizon goals into branches with feasibility validation [[5.3]](https://consensus.app/papers/wu-zhang-aivilization-v0-toward-largescale-artificial/w:b76bb999-4c67-4516-8ae4-236dd318206e/), **(4) social-cognitive layer** with ToM and PAD emotion [[11.1]](https://consensus.app/papers/torres-social-and-emotional-learning-in-artificial-agents/w:cf3626b3-81d1-4168-bc77-e8f5a3b5584e/), and **(5) an explicit environment** treated as a first-class object with scheduling and institutional constraints [[1.6]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/). BDI-style folk-psychology concepts keep goals and beliefs legible to designers and players [[12.2]](https://consensus.app/papers/adam-gaudou-bdi-agents-in-social-simulations-a-survey/w:aaf77886-336b-464b-a230-1f7ccd1f8a1a/), while embodied/enactive framing grounds perception in the agent's situation [[14.3]](https://consensus.app/papers/bolotta-dumas-social-neuro-ai-social-interaction-as-the-“dark/w:cdef2900-567f-42b1-88e1-a89a6ab02a40/) [[15.1]](https://consensus.app/papers/gallagher-embodied-and-enactive-approaches-to-cognition/w:a5b076b1-e11a-4875-a5fa-5833d31d5b58/).

Internal organization of the agent cognitive core and its interaction with the environment. The cognitive system is decomposed into four functional components: (A) a dual-process memory system supporting consolidation, and working context; (B) a hierarchical planner that transforms abstract goals into primitive actions through horizon, branch, and action layers; (C) an action simulator that filters and validates proposed actions; and (D) a simulation environment that executes actions and generates experience. Information flows form a closed feedback loop linking memory, planning, execution, and learning. [[5]](https://consensus.app/papers/wu-zhang-aivilization-v0-toward-largescale-artificial/w:b76bb999-4c67-4516-8ae4-236dd318206e/)

*How to read: Read the four labeled blocks A through D as a loop: memory feeds the hierarchical planner, the planner proposes actions to a simulator that validates them, and the environment executes them and returns experience to memory.*
**Figure 2:** Unified agent cognitive core coupling memory, planning, simulation, and environment

For **testing**, the field's own evaluation frameworks assess agents along mind, social-behavior, and coupling dimensions [[2.2]](https://consensus.app/papers/piao-yan-agentsociety-largescale-simulation-of-llmdriven/w:43cff9e8-8834-4d85-a274-f8c3b8d04d09/) [[2.3]](https://consensus.app/papers/piao-yan-agentsociety-largescale-simulation-of-llmdriven/w:43cff9e8-8834-4d85-a274-f8c3b8d04d09/), and trajectory-level protocols now score persistent character and world-state evolution across many dimensions [[16.1]](https://consensus.app/papers/zong-guo-evolvingworld-an-openschema-framework-for/w:b9d35bb0-659e-4632-bfd5-488417647f39/) [[16.2]](https://consensus.app/papers/zong-guo-evolvingworld-an-openschema-framework-for/w:b9d35bb0-659e-4632-bfd5-488417647f39/). Large-scale platforms add **error-correction mechanisms** to keep long simulations reliable [[17.1]](https://consensus.app/papers/tang-gao-gensim-a-general-social-simulation-platform-with/w:3f1b4482-9840-412a-b50e-421eee1f8c16/), and environment-involved formulations make exposure and scheduling auditable [[1.7]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/).

Implementation backlog, prioritized:

1. **Exposure/scheduling layer** before any social logic — the dominant confound [[1.5]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/).
2. **Dual-process memory** with consolidation cadence [[5.2]](https://consensus.app/papers/wu-zhang-aivilization-v0-toward-largescale-artificial/w:b76bb999-4c67-4516-8ae4-236dd318206e/).
3. **Partial-observability emotion inference** replacing perfect-observability assumptions [[11.6]](https://consensus.app/papers/torres-social-and-emotional-learning-in-artificial-agents/w:cf3626b3-81d1-4168-bc77-e8f5a3b5584e/).
4. **Trajectory-level evaluation** of character/world co-evolution [[16.1]](https://consensus.app/papers/zong-guo-evolvingworld-an-openschema-framework-for/w:b9d35bb0-659e-4632-bfd5-488417647f39/).
5. **Mechanism-level audits** as default, not aggregate correlation [[1.8]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/).

Keep **player conscious agency** distinct from character automatic response: generative agents are explicitly framed as creating *believability*, not genuine agency [[4.4]](https://consensus.app/papers/park-obrien-generative-agents-interactive-simulacra-of-human/w:f7a33a93-6bda-451c-b83d-735f63075bed/), and human steering should propagate through memory rather than brittle prompt overrides [[5.4]](https://consensus.app/papers/wu-zhang-aivilization-v0-toward-largescale-artificial/w:b76bb999-4c67-4516-8ae4-236dd318206e/). Finally, avoid clinical diagnosis as characterization — the ToM/metacognition literature stresses ethical constraints and introspection for social benefit, not pathology labels [[8.3]](https://consensus.app/papers/bamicha-drigas-strengthening-ai-via-tom-and-mc-dimensions/w:ccaee1b7-c212-4f7f-a66b-9b526cb9ff84/).

In short, SHIPSIM's target — bounded knowledge, individual histories, conflicting goals, habits, and autonomous action — is achievable, but only if the environment, exposure, and memory mechanisms are made explicit and testable rather than left as role-play plausibility [[1.9]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/) [[1.10]](https://consensus.app/papers/li-tao-ai-agents-alone-are-not-yet-sufficient-for-social/w:09a3a1c3-7e50-41ca-abe5-c4d1b1efda05/).
 
_These search results were found and analyzed using Consensus, an AI-powered search engine for research. Try it at https://consensus.app. © 2026 Consensus NLP, Inc. Personal, non-commercial use only; redistribution requires copyright holders’ consent._
 
## References
 
`1.` Li Y, Tao D. AI Agents Alone Are Not (Yet) Sufficient for Social Simulation. *arXiv.* 2026. doi:10.48550/arxiv.2603.00113
 
> [1.1] Large language models have expanded agent-based social simulation, but expressiveness alone does not confer epistemic validity. (Conclusion)
 
> [1.2] The core issue is epistemic: LLM-agent pipelines are typically optimized and validated for role consistency and conversational plausibility, whereas simulation-as-science requires faithful decision processes and well-specified generative mechanisms. (Introduction)
 
> [1.3] We attribute this over-optimism to a systematic mismatch between what current agent pipelines are typically optimized and validated to produce and what simulation-as-science requires. (Abstract)
 
> [1.4] In practice, we find that collective outcomes are frequently shaped by agent-environment co-dynamics, such as exposure mechanisms, institutional constraints, scheduling effects, and information asymmetries. (Introduction)
 
> [1.5] These factors are often under-specified or treated as implementation details, yet they can dominate downstream trajectories and drive apparent effects [49, 33, 80]. (Introduction)
 
> [1.6] Treating environments as first-class objects, separating proxy objectives from epistemic goals, and foregrounding uncertainty are necessary to move from demonstration to explanation, and from plausibility to inference. (Conclusion)
 
> [1.7] To make these underlying mechanisms explicit and auditable, we propose a unified formulation of AI agent-based social simulation as an environment-involved Markov game with explicit exposure and scheduling mechanisms, from which we derive concrete actions for design, evaluation, and interpretation. (Abstract)
 
> [1.8] We call on the community to treat aggregate human-correlation as insufficient evidence, and mechanismlevel audits as the default. (Conclusion)
 
> [1.9] We argued that AI agents alone are not (yet) sufficient for social simulation: the central challenge is not solely how human-like agents appear, but whether the assumptions governing interaction, information exposure, and institutional coupling are made explicit, testable, and auditable. (Conclusion)
 
> [1.10] Without such structure, simulations risk becoming persuasive narratives rather than scientific instruments. (Conclusion)
 
`2.` Piao J, Yan Y, Zhang J, et al. AgentSociety: Large-scale simulation of LLM-driven generative agents advances understanding of human behaviors and society. *iFuture.* 2026;abs/2502.08691. doi:10.26599/if.2026.9710004
 
> [2.1] [80], incorporate agentic module design such as profile, memory, reflection, and action, into their LLM-driven agents [40,67]. (Body)
 
> [2.2] Therefore, we develop an evaluation framework to examine the capabilities of various LLM-driven social simulators along these three key dimensions (Figure 1). (Body)
 
> [2.3] As discussed above, the design of these agents can be divided into three levels: minds, social behaviors, and their coupling methods (M-B coupling). (Body)
 
`3.` Mou X, Ding X, He Q, et al. From Individual to Society: A Survey on Social Simulation Driven by Large Language Model-based Agents. *ACM Computing Surveys.* 2026;58:1-41. doi:10.1145/3800683
 
> [3.1] After a brief introduction to the background in § 2, we begin in § 3 by detailing how to conduct individual simulation through discussions of (1) the architecture of a single agent, (2) construction method of individual simulation, (3) the classification of objectives, and (4) the evaluation of individual simulation. (Introduction)
 
`4.` Park JS, O'Brien JC, Cai CJ, Morris MR, Liang P, Bernstein MS. Generative Agents: Interactive Simulacra of Human Behavior. *ACM Symposium on User Interface Software and Technology (UIST).* 2023. doi:10.1145/3586183.3606763
 
> [4.1] To enable generative agents, we describe an architecture that extends a large language model to store a complete record of the agent's experiences using natural language, synthesize those memories over time into higher-level reflections, and retrieve them dynamically to plan behavior. (Abstract)
 
> [4.2] To enable generative agents, we describe an architecture that extends a large language model to store a complete record of the agent’s experiences using natural language, synthesize those memories over time into higher-level reflections, and retrieve them dynamically to plan behavior. (Abstract)
 
> [4.3] We demonstrate through ablation that the components of our agent architecture-observation, planning, and reflection-each contribute critically to the believability of agent behavior. (Abstract)
 
> [4.4] The behaviors of our agents, akin to animated Disney characters, aim to create a sense of believability, but they do not imply genuine agency. (Introduction)
 
`5.` Wu F, Zhang S, Wang X, et al. AIvilization v0: Toward Large-Scale Artificial Social Simulation with a Unified Agent Architecture and Adaptive Agent Profiles. *arXiv.* 2026;abs/2602.10429. doi:10.48550/arxiv.2602.10429
 
> [5.1] Rather than treating planning, memory, and social behavior as loosely coupled components, our design integrates three mutually reinforcing mechanisms: hierarchical branch-thinking for parallel, temporally abstract goal decomposition and planning; social-cognitive evolution for updating agent identity through interaction-driven feedback; and dual-process memory consolidation for separating fast execution traces from slow, identity-level integration. (Body)
 
> [5.2] (ii) an adaptive agent profile with dual-process memory that separates short-term execution traces from long-term semantic consolidation, enabling persistent yet evolving identity; and (Abstract)
 
> [5.3] (i) a hierarchical branch-thinking planner that decomposes life goals into parallel objective branches and uses simulation-guided validation plus tiered re-planning to ensure feasibility; (Abstract)
 
> [5.4] (iii) a human-in-the-loop steering interface that injects long-horizon objectives and short commands at appropriate abstraction levels, with effects propagated through memory instead of brittle prompt overrides. (Abstract)
 
`6.` Kotseruba I, Tsotsos JK. 40 years of cognitive architectures: core cognitive abilities and practical applications. *Artificial Intelligence Review.* 2018;53:17-94. doi:10.1007/s10462-018-9646-y
 
> [6.1] Our final set of 84 architectures includes 49 that are still actively developed, and borrow from a diverse set of disciplines, spanning areas from psychoanalysis to neuroscience. (Abstract)
 
> [6.2] To keep the length of this paper within reasonable limits we discuss only the core cognitive abilities, such as perception, attention mechanisms, action selection, memory, learning, reasoning and metareasoning. (Abstract)
 
`7.` Rupprecht T, Zhao P, Taherin A, et al. Human Cognition in Machines: A Unified Perspective of World Models. *arXiv.* 2026;abs/2604.16592. doi:10.48550/arxiv.2604.16592
 
> [7.1] In particular, we find that motivation (especially intrinsic motivation) and metacognition remain drastically under-researched, and we propose concrete directions to address these gaps informed by active inference and global workspace theory. (Abstract)
 
`8.` Bamicha V, Drigas AS. Strengthening AI via ToM and MC dimensions. *Scientific Electronic Archives.* 2024;17. doi:10.36560/17320241939
 
> [8.1] Theory of Mind (ToM) highlights the social-cognitive ability of the individual to communicate and interact effectively with the members of each social group. (Abstract)
 
> [8.2] Essentially, it is the cornerstone of social knowledge that allows the recognition and understanding of the thoughts, intentions, and feelings of all involved, promoting social interaction and engagement. (Abstract)
 
> [8.3] The conclusions suggest the importance of being able to read beliefs, emotions, and other factors, but also introspection by an intelligent system for social benefit, including the necessary ethical constraints. (Abstract)
 
`9.` Hassen MZ. Integrating Theory of Mind into Embodied Agents for Human-Aware Interaction. *Science Futures.* 2026;2:347-359. doi:10.11648/j.scif.20260205.21
 
> [9.1] We first formalize a computational notion of ToM suitable for embodied settings, distinguishing zero-order perceptual inference from first- and second-order recursive belief attribution, and we relate these levels to the demands of everyday human-agent collaboration. (Abstract)
 
> [9.2] Compared with baseline agents lacking explicit mental-state modeling, the ToM-equipped agent achieves higher task success, faster adaptation to human error, and improved subjective ratings of perceived understanding and comfort, while ablation studies confirm the contribution of second-order reasoning to false-belief tasks. (Abstract)
 
`10.` Ying L, Truong R, Tenenbaum JB, Gershman SJ. Using Theory of Mind to Arbitrate between Social and Non-social Learning. *arXiv.* 2026;abs/2607.28601. doi:10.48550/arxiv.2607.28601
 
> [10.1] We propose a Rational Mentalizing model of the decision to engage in social learning. (Abstract)
 
> [10.2] Using a novel game where players choose between observing other agents or exploring the environment, we show that the Rational Mentalizing model can quantitatively capture human trade-offs between these strategies. (Abstract)
 
`11.` Torres N. Social and emotional learning in artificial agents. *Scientific Reports.* 2026;16:18149. doi:10.1038/s41598-026-48309-5
 
> [11.1] The framework combines a three-dimensional emotional state space (Pleasure-Arousal-Dominance model), Bayesian belief networks for mental state inference, and game-theoretic social strategy selection. (Abstract)
 
> [11.2] Ablation studies revealed that theory of mind capabilities contributed most significantly to performance (31.2% degradation when removed), followed by emotional processing (28.7%) and social strategies (22.4%). (Abstract)
 
> [11.3] The assumption of perfect emotional state observability represents a significant idealization that likely inflates performance metrics relative to realistic partial observability settings. (Discussion)
 
> [11.4] Additionally, our framework does not address embodiment, cultural variation, or the full complexity of human emotional contagion mechanisms. (Discussion)
 
> [11.5] Our evaluation relies on simulated metrics rather than direct validation against human behavioral data, limiting claims about human-like social intelligence. (Discussion)
 
> [11.6] Future work should focus on four key directions: (1) extending the framework to partial observability settings where agents must infer emotional states from noisy behavioral signals; (2) validating agent behaviors against empirical human social network data and controlled behavioral experiments; (3) investigating scalability to larger populations and longer timescales with optimized algorithms for theory of mind reasoning; and (4) incorporating embodied interaction, cultural context, and individual differences in emotional processing styles. (Discussion)
 
`12.` Adam C, Gaudou B. BDI agents in social simulations: a survey. *The Knowledge Engineering Review.* 2016;31:207-238. doi:10.1017/s0269888916000096
 
> [12.1] One solution is to model humans as BDI agents, an expressive paradigm using concepts from folk psychology, making it easier for modellers and users to understand the simulation. (Abstract)
 
> [12.2] We focus in particular on BDI agents, since they use folk psychology concepts that straightforwardly match human reasoning as people understand it, making the models easier to design and to understand. (Introduction)
 
`13.` Pisauro MA, Fouragnan EF. Will AI De-Skill Our Social Cognition? The Risks in the Delicate Interplay Between Artificial and Natural Theory of Mind. *Behavioral Sciences.* 2026;16:2047. doi:10.3390/bs16112047
 
> [13.1] The development of Large Language Models capable of successfully performing ToM tests at levels similar or superior to those reached by humans has sparked a fierce debate and great interest in understanding how they do so. (Abstract)
 
> [13.2] We argue that, without strong regulations and societal education across the world, there is a real risk that AI will effectively de-skill human social cognition. (Abstract)
 
`14.` Bolotta S, Dumas G. Social Neuro AI: Social Interaction as the “Dark Matter” of AI. *Frontiers in Computer Science.* 2022;4:846440. doi:10.3389/fcomp.2022.846440
 
> [14.1] We thus argue that social interactions not only are largely unexplored in this field but also are an essential element of advanced cognitive ability, and therefore constitute metaphorically the “dark matter” of AI. (Abstract)
 
> [14.2] However, the field of AI has mostly embraced a solipsistic perspective on intelligence. (Abstract)
 
> [14.3] The embodied agent is therefore the best model of the aspects of the world relevant to its surviving and thriving, through performing situationally appropriate actions Ramstead et al. (Body)
 
`15.` Gallagher S. Embodied and Enactive Approaches to Cognition. *Cambridge University Press eBooks.* 2023. doi:10.1017/9781009209793
 
> [15.1] This Element discusses contemporary theories of embodied cognition, including what has been termed the '4Es' (embodied, embedded, extended and enactive cognition). (Abstract)
 
`16.` Zong Q, Guo Y, Yang M, Guo Y, Song Y. EvolvingWorld: An Open-Schema Framework for Co-Evolving Role-Play Agents and World Model in Interactive Literary World. *Findings of the Association for Computational Linguistics: EMNLP (Findings of EMNLP).* 2026;abs/2607.17250:28999-29049. doi:10.18653/2026.findings-emnlp.1366
 
> [16.1] Furthermore, we introduce a trajectory-level LLM-as-Judge evaluation protocol spanning 10 dimensions and 20 metrics. (Abstract)
 
> [16.2] EvolvingWorld introduces a trajectory-level framework to further quantify persistent character and world development in open-ended environments. (Body)
 
`17.` Tang J, Gao H, Pan X, et al. GenSim: A General Social Simulation Platform with Large Language Model based Agents. *Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT).* 2025. doi:10.18653/v1/2025.naacl-demo.15
 
> [17.1] To overcome these limitations, we propose a novel LLM-agent-based simulation platform called GenSim , which: (1) Abstracts a set of general functions to simplify the simulation of customized social scenarios; (2) Supports one hundred thousand agents to better simulate large-scale populations in real-world contexts; (3) Incorporates error-correction mechanisms to ensure more reliable and long-term simulations. (Abstract)
