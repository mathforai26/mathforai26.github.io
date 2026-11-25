# Standards for mathematical lecture slides

Slides are part of the mathematical instruction. Students learn notation,
proof structure, and mathematical writing from the material shown on screen.

## Start from the mathematical development

- Record what the students already know, the question they must understand,
  the central result, and the proof mechanism.
- Order slides by mathematical dependency. A central result normally needs a
  setup, a precise statement, a proof sequence, and an example or consequence.
- Give each slide one mathematical task. Split a frame when it defines several
  objects or makes several substantial inferences.
- Keep secondary variants, long calculations, and optional results in backup
  slides. Do not move a proof needed for the main claim into backup material.

## Introduce notation gradually

- Define every symbol visibly before using it. State the object's mathematical
  type and meaning.
- Introduce notation when the audience can see why it is needed, and use the
  notation immediately.
- Do not rely on speaker notes to define symbols required to read a slide.
- Keep notation stable after introduction. Do not rename an object or introduce
  compressed shorthand for one later display.
- When several symbols must remain active, provide a small stable legend. A
  legend does not replace a proper first definition.
- State the random experiment before displaying a probability or expectation.

## Model correct mathematical writing

- Little text means removing unnecessary prose, not omitting definitions,
  assumptions, quantifiers, or logical relations.
- Write definitions and claims in a form that students could copy into their
  own work.
- Keep mathematical types distinct: an event is not its probability, a rule is
  not its failure probability, and a parameter transformation is not the
  induced transformation of a predictor.
- Use aligned equations when the alignment exposes the inference. Do not show a
  dense formula before introducing its intermediate objects.

## Put the proof on the slides

- A central proof belongs in the visible slide sequence. Speaker notes explain
  the proof; they do not replace it.
- Separate a proof into recognizable moves: define the key object or event,
  establish the structural relation, derive the pointwise identity or
  inequality, and then take probabilities or expectations.
- Use one frame or overlay per substantial inference when the audience needs
  time to understand the step.
- Reuse the same notation and visual objects throughout the proof.
- Make a reusable method visible through the proof's structure. Put the name of
  the method and the lesson to emphasize in the speaker notes when those words
  are not needed on the slide.

## Require visuals to encode mathematics

Every visual must represent an object, operation, comparison, or proof step.

- Diagram nodes denote defined mathematical objects. Arrows denote actual
  maps, transformations, implications, or information flow.
- A plot displays the stated function or data. Label a qualitative curve as
  schematic.
- A grid or geometric picture encodes the relevant counting, probability,
  symmetry, or disagreement set exactly.
- A formula in a colored box is not by itself a visual explanation.
- Remove decorative pipelines, orbit diagrams, arrows, and networks when their
  geometry has no mathematical meaning.
- Check whether a student could explain every position, color, boundary, and
  arrow. Revise or remove any visual element without a precise meaning.

## Keep visual semantics stable

- Assign stable meanings to colors, shapes, line styles, and positions, and
  retain those meanings throughout the deck.
- Show the same mathematical object in the same visual form when it reappears.
- When a transformation acts on an object, preserve enough of the original
  layout for the audience to identify what changed.
- Introduce a visual convention before relying on it in a proof.

## Write operational speaker notes

For each slide, speaker notes state:

1. the point of the slide;
2. the order in which to read its objects and equations;
3. the proof idea or teaching lesson to emphasize; and
4. the conclusion and transition.

Speaker notes may supply motivation, interpretation, examples, and the name of
a reusable method. Speaker notes cannot repair undefined notation, an
inaccurate visual, or a missing proof step.

## Complete a rendered pre-delivery audit

- Read every slide as a student who has not attended the lecture. Identify
  every symbol whose definition is not visible earlier in the deck.
- Check every visual against the mathematics it represents.
- Check that the main proof can be reconstructed from the displayed slides
  without private drafting context.
- Compare theorem statements and displays with the source result and the course
  notation conventions.
- Build the slide deck and presenter-notes deck separately.
- Render and inspect every page, including overlays and backup slides. Check
  font size, clipping, crowding, reading order, and formula alignment.
- Rehearse the proof sequence from the rendered slides. The lecturer should be
  able to state the reusable lesson, and a student should be able to write the
  definitions and proof correctly.
- Compilation is only a build check. Mathematical, pedagogical, notation,
  speaker-note, and visual checks are separate requirements.
