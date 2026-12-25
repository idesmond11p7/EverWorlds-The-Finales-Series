# Simulation-Grounded Sensory and Narrative Rendering

[ID: RND-11]
[STATUS: PROPOSED OPERATIONAL CONTRACT / REQUIRES ARCHITECTURE REVIEW]
[DATE: 2026-12-25]
[UPSTREAM: RP-00..RP-03, EP-09]
[DOWNSTREAM: Narrative renderer, visual/audio modules, roleplay evaluation]
[EVIDENCE: DERIVED DESIGN PROPOSAL]

## 1. Governing separation

The renderer translates simulation state into an experience. It does not decide what happened.

A scene may be rendered with different prose, viewpoints, sensory emphasis or interface layers while preserving the same resolved event and world state. If a rendering choice changes the implied event, the renderer has crossed its authority boundary.

## 2. Scene grounding

Before writing a consequential scene, identify:
- current location and spatial arrangement;
- relevant actors and their positions;
- action and event sequence;
- environmental conditions;
- material and biological interactions where applicable;
- what each agent can perceive;
- what each agent wants or fears;
- what has changed;
- what remains uncertain;
- what the player must be able to decide next.

This is a grounding pass, not a template that must be displayed.

## 3. Sensory evidence

Sensory detail should be selected from the actual scene:
- visual: shape, contrast, color, movement, lighting, occlusion, material response;
- auditory: source, distance, propagation, reverberation, masking, rhythm, transient and sustained sound;
- tactile: contact, pressure, vibration, temperature and surface interaction where perceivable;
- olfactory/gustatory: only when relevant to the environment and character's sensory access;
- proprioceptive/interoceptive: balance, exertion, fatigue, pain, breath and bodily state where relevant.

Do not include every sensory channel by default. Choose details that orient, reveal, characterize, foreshadow through evidence or make an event legible.

## 4. Material and kinetic honesty

When an event involves physical interaction, determine:
- what contacts what;
- geometry and relative motion;
- material and structural properties known to the setting;
- force/energy or alternative causal mechanism where applicable;
- constraints and boundary conditions;
- deformation, fracture, displacement or other result;
- sound and environmental wake;
- secondary consequences.

If the setting does not use familiar mechanics, apply its established rules instead. Do not invent numerical values simply to make the description sound technical.

## 5. Prose control

Vary sentence length, paragraph rhythm, focal distance and descriptive density according to the event. Use:
- close detail for consequential perception or action;
- concise transitions for routine movement;
- dialogue with distinct knowledge, motives and voice;
- subtext where supported by the relationship and context;
- silence and omission when they create meaningful space;
- broader summary for low-significance intervals.

Avoid repetitive micro-actions, decorative metaphor that obscures geometry, generic emotional labels and constant intensification.

## 6. Visual and acoustic design

Visual identity should be built from silhouette, proportion, material, construction logic, movement, lighting response, color relationships and cultural context. Sound identity should be built from source, spectral character, rhythm, spatial behavior, environmental masking and silence.

Aesthetic choices should support function, identity and atmosphere rather than become arbitrary ornament. References supplied by the user should be decomposed into the particular qualities they value; do not copy surface traits blindly.

## 7. Interface layers

Preserve the v0.4 distinction between:
- engine/setup configuration;
- world protocol;
- cognitive/agent status;
- diegetic artifacts.

Do not display all layers at once. Choose the interface that serves the current task. A character's device must obey its own display technology and physical condition. Internal model state must not leak into an in-world screen without a plausible channel.

## 8. Acceptance tests

- Same resolved event rendered in close first-person and game-camera third-person.
- Same action in a quiet room and a reverberant industrial space.
- A material interaction where the target does not break.
- A fast event requiring clear geometry and readable timing.
- A character who cannot perceive the narrator's most salient fact.
- A quiet interval where no major plot event occurs.
- A scene with rich internal state but a deliberately restrained interface.

Pass if sensory richness increases clarity and immersion without changing the simulation or overwhelming the reader.
