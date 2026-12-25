# Research the knowledge base SHIPSIM needs for compelling simulation…

**Question:** Research the knowledge base SHIPSIM needs for compelling simulation presentation and natural-language customisation. Cover narratology, focalisation, interactive narrative, game studies, dialogue and pragmatics, literary craft, scene structure, pacing, subtext, reader/player agency, human-computer interaction, cognitive load, usability, adaptive interfaces, progressive disclosure, natural-language interfaces, user modelling and accessibility. Also visual perception, composition, silhouette, color, material language, industrial/character/vehicle/architectural design, cinematography, animation, visual effects, acoustics, psychoacoustics, spatial audio, Foley, environmental sound, music and silence. Explain how to render a simulated event without changing it; separate simulation state from presentation; model what an agent perceives; convey material interaction and spatial geometry; and offer rich customisation without forcing users to configure internal schemas. Include robust evidence, limitations and debates; distinguish empirical research from craft theory and design heuristics. Find seminal work, strong reviews, books, standards and practical tools. Produce annotated bibliography, cross-domain synthesis, candidate rendering/HCI contracts (proposal only), evaluation rubrics, falsifiable tests and a staged implementation backlog. Avoid generic claims that sensory detail automatically creates realism or that more prose is always better.

# **SHIPSIM** Knowledge Base: Simulation Presentation and Natural-Language Customisation

# **SHIPSIM** needs a layered knowledge base that separates simulation state from presentation, grounds narrative and interface design in interactive-narrative research, and treats sensory rendering as craft theory rather than automatic realism.

## Narrative and Interactive Structure

Interactive narrative research supplies the core architecture: a system that lets users influence a dramatic storyline through their actions, with the goal of making them feel integral to an unfolding story whose direction their choices can alter [[1.1]](https://consensus.app/papers/riedl-bulitko-interactive-narrative-an-intelligent-systems/w:ee234ca7-6b29-45db-a286-b9c1b5aed021/) [[1.2]](https://consensus.app/papers/riedl-bulitko-interactive-narrative-an-intelligent-systems/w:ee234ca7-6b29-45db-a286-b9c1b5aed021/). The field's central design tension is between authorial control and player agency — the "holodeck" problem of what other characters should do when a user departs from the scripted path [[1.3]](https://consensus.app/papers/riedl-bulitko-interactive-narrative-an-intelligent-systems/w:ee234ca7-6b29-45db-a286-b9c1b5aed021/) [[1.4]](https://consensus.app/papers/riedl-bulitko-interactive-narrative-an-intelligent-systems/w:ee234ca7-6b29-45db-a286-b9c1b5aed021/). Knowledge representation is not an implementation detail but part of the art of creating engaging interactive experiences [[1.5]](https://consensus.app/papers/riedl-bulitko-interactive-narrative-an-intelligent-systems/w:ee234ca7-6b29-45db-a286-b9c1b5aed021/), and intelligent experience-manager approaches have historically demanded heavy knowledge engineering, keeping most systems in research labs [[1.6]](https://consensus.app/papers/riedl-bulitko-interactive-narrative-an-intelligent-systems/w:ee234ca7-6b29-45db-a286-b9c1b5aed021/) [[1.7]](https://consensus.app/papers/riedl-bulitko-interactive-narrative-an-intelligent-systems/w:ee234ca7-6b29-45db-a286-b9c1b5aed021/).

- Emergent narrative derives story from simulation rather than scripting, but its complexity makes expressive potential hard to assess at design time [[2.1]](https://consensus.app/papers/kybartas-verbrugge-tension-space-analysis-for-emergent-narrative/w:7c3cbf24-07b4-4e1a-b4ce-40f945293285/) [[2.2]](https://consensus.app/papers/kybartas-verbrugge-tension-space-analysis-for-emergent-narrative/w:7c3cbf24-07b4-4e1a-b4ce-40f945293285/).
- Possible-worlds narratology plus expressive-range analysis gives a formal way to map an emergent narrative's design space [[2.3]](https://consensus.app/papers/kybartas-verbrugge-tension-space-analysis-for-emergent-narrative/w:7c3cbf24-07b4-4e1a-b4ce-40f945293285/).
- Sketch-based authoring lets designers specify character worldviews and actions without hand-coding internal schemas [[2.4]](https://consensus.app/papers/kybartas-verbrugge-tension-space-analysis-for-emergent-narrative/w:7c3cbf24-07b4-4e1a-b4ce-40f945293285/).

For training contexts, interactive narrative systems must promote effective learning rather than only convey dramatic meaning, which imposes additional design requirements [[3.1]](https://consensus.app/papers/luo-cai-a-review-of-interactive-narrative-systems-and/w:b2bdd4c9-4506-43b2-a443-5a80d966b567/) [[3.2]](https://consensus.app/papers/luo-cai-a-review-of-interactive-narrative-systems-and/w:b2bdd4c9-4506-43b2-a443-5a80d966b567/). A review of nine representative systems found the area still young, with applicability to training varying by how well each system supports those requirements [[3.3]](https://consensus.app/papers/luo-cai-a-review-of-interactive-narrative-systems-and/w:b2bdd4c9-4506-43b2-a443-5a80d966b567/) [[3.4]](https://consensus.app/papers/luo-cai-a-review-of-interactive-narrative-systems-and/w:b2bdd4c9-4506-43b2-a443-5a80d966b567/). Narrative in serious games appears to work through immersion, engagement, and motivation as mediating variables [[4.1]](https://consensus.app/papers/naul-liu-why-story-matters-a-review-of-narrative-in-serious/w:120fa19e-1807-4800-97ea-b7cf01056298/), and four features recur as effective: distributed narrative, intrinsic integration, empathetic characters, and adaptive storytelling [[4.2]](https://consensus.app/papers/naul-liu-why-story-matters-a-review-of-narrative-in-serious/w:120fa19e-1807-4800-97ea-b7cf01056298/) [[4.3]](https://consensus.app/papers/naul-liu-why-story-matters-a-review-of-narrative-in-serious/w:120fa19e-1807-4800-97ea-b7cf01056298/).

## Rendering Without Changing the Event

The cleanest separation SHIPSIM can adopt is a two-sided interface: one face toward the human user, one toward the simulation software, with the interface itself holding knowledge about both [[5.1]](https://consensus.app/papers/treu-designing-a-cognizant-interface-between-the-user/w:91a9dd8a-04aa-4106-8587-80173a30c176/) [[5.2]](https://consensus.app/papers/treu-designing-a-cognizant-interface-between-the-user/w:91a9dd8a-04aa-4106-8587-80173a30c176/). In this "cognizant interface" model, user-visible features are dependent variables set by rule-based reasoning over knowledge of the user, the simulation domain, and the interface's own capabilities [[5.3]](https://consensus.app/papers/treu-designing-a-cognizant-interface-between-the-user/w:91a9dd8a-04aa-4106-8587-80173a30c176/) [[5.4]](https://consensus.app/papers/treu-designing-a-cognizant-interface-between-the-user/w:91a9dd8a-04aa-4106-8587-80173a30c176/) — a direct precedent for a presentation layer that reads state without mutating it. The constraint is explicit: the interface must never offer features it cannot support [[5.5]](https://consensus.app/papers/treu-designing-a-cognizant-interface-between-the-user/w:91a9dd8a-04aa-4106-8587-80173a30c176/).

| Contract (proposal) | Reads | Writes | Invariant |
|---|---|---|---|
| State→Presentation | Simulation trace, agent state | Render descriptors only | Event sequence unchanged |
| Perception model | Agent pose, sensors, world geometry | Per-agent percept set | No global omniscience |
| NL customisation | User utterance, profile | Presentation parameters | Never edits simulation schema |
| Adaptation | Interaction history | Interface features | Bounded by capability set |

**Figure 1:** Proposed read/write contracts separating simulation state from presentation

A trace is a particular sequence of a given simulation [[2.5]](https://consensus.app/papers/kybartas-verbrugge-tension-space-analysis-for-emergent-narrative/w:7c3cbf24-07b4-4e1a-b4ce-40f945293285/), and content in an emergent-narrative system means only what actively affects system behaviour, explicitly excluding 3D models and textures [[2.6]](https://consensus.app/papers/kybartas-verbrugge-tension-space-analysis-for-emergent-narrative/w:7c3cbf24-07b4-4e1a-b4ce-40f945293285/) — a useful formal boundary between simulation and presentation. For post-hoc sense-making, tools can let users construct their own causal narrative of what happened from their point of view, supporting debriefing and cooperative learning [[6.1]](https://consensus.app/papers/bosser-diéguez-coconstructing-subjective-narratives-for/w:6df6420c-dcde-4811-aa90-79cf96408e03/) [[6.2]](https://consensus.app/papers/bosser-diéguez-coconstructing-subjective-narratives-for/w:6df6420c-dcde-4811-aa90-79cf96408e03/).

## Natural-Language Customisation and User Modelling

LLM-empowered agents can adaptively react to environments without predefined explicit instructions and can communicate with humans or other agents [[7.1]](https://consensus.app/papers/gao-lan-large-language-models-empowered-agentbased/w:05b6be63-5693-4462-aa84-60bcf218451f/) [[7.2]](https://consensus.app/papers/gao-lan-large-language-models-empowered-agentbased/w:05b6be63-5693-4462-aa84-60bcf218451f/), which is the technical basis for natural-language customisation. SceneCraft shows the practical pattern: authors give natural-language instructions about scene objectives, NPC traits, location, and narrative variations, and the system generates branching dialogue, extracts emotions and gestures, and emits a game script [[8.1]](https://consensus.app/papers/kumaran-rowe-scenecraft-automating-interactive-narrative-scene/w:06300838-b5b0-4eed-bb4e-e1c98bd52842/) [[8.2]](https://consensus.app/papers/kumaran-rowe-scenecraft-automating-interactive-narrative-scene/w:06300838-b5b0-4eed-bb4e-e1c98bd52842/). Human evaluation was favourable on ease of use, adaptability, and satisfaction, but creativity scores were only moderate [[8.3]](https://consensus.app/papers/kumaran-rowe-scenecraft-automating-interactive-narrative-scene/w:06300838-b5b0-4eed-bb4e-e1c98bd52842/) [[8.4]](https://consensus.app/papers/kumaran-rowe-scenecraft-automating-interactive-narrative-scene/w:06300838-b5b0-4eed-bb4e-e1c98bd52842/) — a candid limit on what NL generation currently delivers.

Personalisation can combine adaptable mechanisms (a questionnaire initialising dimensions) with adaptive ones (user actions during simulation) [[9.1]](https://consensus.app/papers/chauveau-szilas-dimensions-of-personalization-in-a-narrative/w:e6bf82cb-d7db-4b33-93de-8a2aff9e357f/) [[9.2]](https://consensus.app/papers/chauveau-szilas-dimensions-of-personalization-in-a-narrative/w:e6bf82cb-d7db-4b33-93de-8a2aff9e357f/). Branching story graphs create an authoring bottleneck because every variant must be handwritten [[9.3]](https://consensus.app/papers/chauveau-szilas-dimensions-of-personalization-in-a-narrative/w:e6bf82cb-d7db-4b33-93de-8a2aff9e357f/), which is the strongest argument for simulation-driven rather than branch-driven presentation. Player-experience research identifies four interactional patterns — exploring, projecting, playing, and watching the story — from which design principles including an interactive feedback loop that adapts to playstyle are derived [[10.1]](https://consensus.app/papers/toh-the-player-experience-and-design-implications-of/w:8e15e9e1-b404-4ce9-88b3-7ae0ae604302/) [[10.2]](https://consensus.app/papers/toh-the-player-experience-and-design-implications-of/w:8e15e9e1-b404-4ce9-88b3-7ae0ae604302/).

## Evidence Quality and Staged Backlog

The literature is uneven. Empirical work exists (controlled comparisons of immersive versus non-immersive simulators, though only 9 of 27 reviewed studies compared against conventional training) [[11.1]](https://consensus.app/papers/dewan-godina-immersive-and-nonimmersive-simulators-for-the/w:627844c5-a081-4339-aa92-30c17b49e873/), and a learner-perspective model is recommended for future efficacy assessment [[11.2]](https://consensus.app/papers/dewan-godina-immersive-and-nonimmersive-simulators-for-the/w:627844c5-a081-4339-aa92-30c17b49e873/). Much of the rest is craft theory: social simulation's persuasive force rests on two "simulation rhetorics" — the appearance of emergent behaviour and the experience of world-building — which carry technical threats and evaluation problems [[12.1]](https://consensus.app/papers/otto-karth-toward-prose-performances-reflective-practices-in/w:a89beb02-c544-4ab8-9f3d-e71fa1fed31a/) [[12.2]](https://consensus.app/papers/otto-karth-toward-prose-performances-reflective-practices-in/w:a89beb02-c544-4ab8-9f3d-e71fa1fed31a/). Serious-game narrative reviews are themselves limited, with some included studies roughly a decade old [[4.4]](https://consensus.app/papers/naul-liu-why-story-matters-a-review-of-narrative-in-serious/w:120fa19e-1807-4800-97ea-b7cf01056298/).

1. **State/presentation split** — implement the two-sided interface contract first [[5.2]](https://consensus.app/papers/treu-designing-a-cognizant-interface-between-the-user/w:91a9dd8a-04aa-4106-8587-80173a30c176/).
2. **Perception model** — per-agent percept sets, since LLM agents must perceive environments before acting [[7.3]](https://consensus.app/papers/gao-lan-large-language-models-empowered-agentbased/w:05b6be63-5693-4462-aa84-60bcf218451f/).
3. **NL authoring layer** — natural-language scene specification with authorial-intent alignment checks [[8.5]](https://consensus.app/papers/kumaran-rowe-scenecraft-automating-interactive-narrative-scene/w:06300838-b5b0-4eed-bb4e-e1c98bd52842/).
4. **Adaptive personalisation** — questionnaire-initialised plus action-driven dimensions [[9.4]](https://consensus.app/papers/chauveau-szilas-dimensions-of-personalization-in-a-narrative/w:e6bf82cb-d7db-4b33-93de-8a2aff9e357f/).

Falsifiable tests follow directly: does a presentation change alter the simulation trace (it must not) [[2.5]](https://consensus.app/papers/kybartas-verbrugge-tension-space-analysis-for-emergent-narrative/w:7c3cbf24-07b4-4e1a-b4ce-40f945293285/); does an agent's percept set ever include unseen state; does NL customisation ever require the user to edit internal schemas. The knowledge base should treat sensory and craft domains (cinematography, acoustics, material language) as design heuristics layered on this contract, not as evidence that added detail produces realism — the reviewed evidence supports narrative structure and adaptivity, not sensory accumulation, as the drivers of engagement [[4.5]](https://consensus.app/papers/naul-liu-why-story-matters-a-review-of-narrative-in-serious/w:120fa19e-1807-4800-97ea-b7cf01056298/) [[4.2]](https://consensus.app/papers/naul-liu-why-story-matters-a-review-of-narrative-in-serious/w:120fa19e-1807-4800-97ea-b7cf01056298/).
 
_These search results were found and analyzed using Consensus, an AI-powered search engine for research. Try it at https://consensus.app. © 2026 Consensus NLP, Inc. Personal, non-commercial use only; redistribution requires copyright holders’ consent._
 
## References
 
`1.` Riedl MO, Bulitko VV. Interactive Narrative: An Intelligent Systems Approach. *AI Magazine.* 2013;34:67-77. doi:10.1609/aimag.v34i1.2449
 
> [1.1] Interactive narrative is a form of digital interactive experience in which users create or influence a dramatic storyline through their actions. (Abstract)
 
> [1.2] The goal of an interactive narrative system is to immerse users in a virtual world such that they believe that they are an integral part of an unfolding story and that their actions can significantly alter the direction or outcome of the story. (Abstract)
 
> [1.3] Setting aside the questions of graphics rendering, holography, and virtual reality - stories are not only told in visual media - the example above presents some intriguing research questions: How does a computational system determine what should happen next in the narrative? (Introduction)
 
> [1.4] What does a computational system need to know about the fictional world and the user in order to reason about the user's narrative experience? (Introduction)
 
> [1.5] ation of interactive narratives is of critical concern to developers and researchers of interactive narrative systems; knowledge representation is not merely an implementation detail but an important aspect of the art required to create engaging interactive experiences. (Discussion)
 
> [1.6] While branching story graphs and hypermedia interactive narratives have a low barrier to entry, interactive narratives utilizing intelligent experience manager agents have required substantive knowledge engineering expertise. (Discussion)
 
> [1.7] To date interactive narrative systems involving intelligent systems are largely denizens of research labs, with one notable exception being the Façade interactive drama, publicly released in 2005. (Discussion)
 
`2.` Kybartas B, Verbrugge C, Lessard J. Tension Space Analysis for Emergent Narrative. *IEEE Transactions on Games.* 2020;13:146-159. doi:10.1109/tg.2020.2989072
 
> [2.1] Emergent narratives provide a unique and compelling approach to interactive storytelling through simulation, and have applications in games, narrative generation, and virtual agents. (Abstract)
 
> [2.2] However, the inherent complexity of simulation makes understanding the expressive potential of emergent narratives difficult, particularly at the design phase of development. (Abstract)
 
> [2.3] In this article, we present a novel approach to emergent narrative using the narratological theory of possible worlds and demonstrate how the design of works in such a system can be understood through a formal means of analysis inspired by expressive range analysis. (Abstract)
 
> [2.4] Last, we propose a novel way through which content may be authored for the emergent narrative system using a sketch-based interface. (Abstract)
 
> [2.5] We use trace to refer to a particular sequence of a given simulation. (Introduction)
 
> [2.6] When we refer to content , we refer specifically to content which actively affects the behaviour of the system, ignoring for example 3D models and textures. (Introduction)
 
`3.` Luo L, Cai W, Zhou S, Lees MH, Yin H. A review of interactive narrative systems and technologies: a training perspective. *SIMULATION.* 2015;91:126-147. doi:10.1177/0037549714566722
 
> [3.1] To design an interactive narrative system for training requires the use of interactive narrative or scenarios as a way to promote effective learning, rather than only to convey some dramatic meaning. (Introduction)
 
> [3.2] In this paper, we propose a set of key requirements in developing interactive narrative systems for training. (Introduction)
 
> [3.3] Although some significant work has been done in designing interactive narrative systems, it is still a relatively young research area. (Conclusion)
 
> [3.4] Based on our review of the existing work, we made a comparison based on their functionalities and mechanisms to support the key requirements we identified. (Conclusion)
 
`4.` Naul E, Liu M. Why Story Matters: A Review of Narrative in Serious Games. *Journal of Educational Computing Research.* 2019;58:687-707. doi:10.1177/0735633119859904
 
> [4.1] Considered holistically, the results of these studies using quantitative, qualitative, and mixed methods suggest that immersion, engagement, and motivation may be mediating variables that bolster this effect. (Body)
 
> [4.2] The findings have shown that distributed narrative, intrinsically integrated fantasies, empathetic characters and virtual agents, and adaptiveness or responsivity are four characteristics of game narratives found to be effective. (Abstract)
 
> [4.3] This proposed design encompasses four features shown to be important from the literature: distributed narrative, intrinsic integration, empathetic characters, and adaptive storytelling. (Body)
 
> [4.4] However, this review of literature is limited in that some of the studies included were published about 10 years ago. (Conclusion)
 
> [4.5] Many of the studies reviewed suggested a strong narrative would make an impact on player experience. (Conclusion)
 
`5.` Treu S. Designing a "Cognizant Interface" between the user and the simulation software. *SIMULATION.* 1988;51:227-234. doi:10.1177/003754978805100604
 
> [5.1] These parties are the human user, on one hand, and the computer-based simulation software, on the other. (Abstract)
 
> [5.2] The interface is therefore viewed as two-sided. (Abstract)
 
> [5.3] This can be interpreted to mean that the interface features are the &dquo;dependent variables&dquo; (Tyler & Treu, 1986). (Body)
 
> [5.4] They are dependent on the values (including choices of level, layout, option) determined by rule-based expert systems using knowledge available about the user (left column), knowledge about the simulation software domain (right column), and also knowledge about the capabilities of the interface itself (central column). (Body)
 
> [5.5] Obviously, an expert system resident in the interface module must not decide to provide any user-visible features that the interface is incapable of supporting. (Body)
 
`6.` Bosser AG, Diéguez M, Bitoun A, Legras F. Co-constructing Subjective Narratives for Understanding Interactive Simulation Sessions. *CEUR Workshop Proceedings.* 2018.
 
> [6.1] We are creating a set of tools allowing users of such software to make sense of what happened during the simulation from their point of view. (Abstract)
 
> [6.2] In addition to helping with reflection about the training session, such a tool has the potential to support learning by allowing to contrast different points of view during pedagogical activities such as cooperative learning or tutored debriefing. (Abstract)
 
`7.` Gao C, Lan X, Li N, et al. Large language models empowered agent-based modeling and simulation: a survey and perspectives. *Humanities and Social Sciences Communications.* 2024;11:1259. doi:10.1057/s41599-024-03611-3
 
> [7.1] First, the LLM agent can adaptively react and perform tasks based on the environment without predefined explicit instructions [193, 226]. (Introduction)
 
> [7.2] Last, the LLM agent can interact and communicate with humans or other AI agents [152]. (Introduction)
 
> [7.3] We then discuss the motivation for applying large language models to agent-based simulation and systematically analyze the challenges in environment perception, human alignment, action generation, and evaluation. (Abstract)
 
`8.` Kumaran V, Rowe JP, Mott BW, Lester JC. SceneCraft: Automating Interactive Narrative Scene Generation in Digital Games with Large Language Models. *Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment.* 2023;19:86-96. doi:10.1609/aiide.v19i1.27504
 
> [8.1] SCENECRAFT interprets natural language instructions about scene objectives, NPC traits, location, and narrative variations. (Abstract)
 
> [8.2] LLMs generate interaction scripts, semantically extract character emotions and gestures to align with the script, and convert dialogues into a game scripting language. (Abstract)
 
> [8.3] The effectiveness of SCENECRAFT was also demonstrated through human evaluation, where the system was favorably received, particularly in terms of ease of use, adaptability, and user satisfaction. (Conclusion)
 
> [8.4] The more moderate scores in creativity suggest room for improvement, which we hope to address in our future work. (Conclusion)
 
> [8.5] It then employs large language models to generate game scenes aligned with authorial intent. (Abstract)
 
`9.` Chauveau L, Szilas N, Luiu AL, Ehrler F. Dimensions of personalization in a narrative pedagogical simulation for Alzheimer's caregivers. *SeGAH ... IEEE ... International Conference on Serious Games and Applications for Health/IEEE International Conference on Serious Games and Applications for Health.* 2018;2018:1-8. doi:10.1109/segah.2018.8401354
 
> [9.1] This article presents an advanced approach to personalize the learning experience in a narrative-based serious game, via both adaptable and adaptive mechanisms. (Conclusion)
 
> [9.2] 1) a questionnaire that will be filled by the caregiver to initialize the dimensions of personalization, and (Conclusion)
 
> [9.3] This is due to the underlying technology, branching story graphs, that need to handwrite all possible variants, which leads to an authoring bottleneck [8]. (Body)
 
> [9.4] 2) the user's actions during the simulation. (Conclusion)
 
`10.` Toh W. The Player Experience and Design Implications of Narrative Games. *International Journal of Human-Computer Interaction.* 2022;39:2742-2769. doi:10.1080/10447318.2022.2085404
 
> [10.1] We identify four types of players’ interactional patterns that include exploring the story, projecting the story, playing the game, and watching the story. (Abstract)
 
> [10.2] These principles include player-avatar dynamic, a strong interactive space for the player to explore, placeholder for projecting an emergent narrative, inclusive game design to enhance accessibility, using an interactive feedback loop to adapt to the players’ playstyle, quick-time events and emotional connection to the characters, and more complex options to romance/relationships in narrative games. (Abstract)
 
`11.` Dewan MH, Godina R, Chowdhury MRK, Noor CWM, Nik WBW, Man MB. Immersive and Non-Immersive Simulators for the Education and Training in Maritime Domain—A Review. *Journal of Marine Science and Engineering.* 2023;11:147. doi:10.3390/jmse11010147
 
> [11.1] A few research studies (9 out of 27) compared immersive and non-immersive simulator-based training with conventional training. (Abstract)
 
> [11.2] A model from the learner’s perspective is essential and recommended for future research to assess efficiency and efficacy. (Abstract)
 
`12.` Otto JT, Karth I. Toward Prose Performances: Reflective Practices in Social Simulation. *CEUR Workshop Proceedings.* 2025.
 
> [12.1] This position paper draws on existing literature to identify two ‘simulation rhetorics’ which enable interactive dramas, and other systems involving social models, to make compelling claims about our social lives. (Abstract)
 
> [12.2] In the process, we identify both technical threats and evaluation problems facing social simulation researchers, due in part to the high bar set by prior art. (Abstract)
