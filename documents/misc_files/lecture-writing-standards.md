# Lecture-writing standards

These rules apply from the first draft of new lecture notes and throughout
revisions of existing notes.

## Organization

Use this structure, omitting optional material when it is unnecessary:

1. **Opening.** After the lecture identity, give brief orientation and any
   necessary reading guidance, following the opening standard below.
2. **Main exposition.** Develop the guiding question through its mathematical
   setup, central results, arguments, and implications for AI. Use substantive
   headings that follow this development. State the point before a derivation
   and explain its consequence afterward.
3. **Optional reading**, when needed. Place a separate optional-reading section
   after the main exposition and before the take-home messages.
4. **Take-home messages.** Collect the main conclusions compactly.
5. **Endnotes.** Print the numbered endnotes immediately after the take-home
   messages with `\printendnotes`.
6. **Bibliographical notes.** Use
   `\section*{Bibliographical notes}` for narrative attribution, source
   comparisons, and further reading.
7. **Glossary.** Use `\section*{Glossary}`. Recap important technical terms,
   persistent notation, and diagram conventions; define them first in the
   exposition. Omit incidental names and ordinary mathematical vocabulary.
   Before delivery, compare the glossary with the section titles, named
   methods, and new terminology in the lecture, and with the preceding
   lecture's glossary. Add missing central terms. Omit an exact repetition
   from the preceding glossary unless the current lecture changes or extends
   the definition.
8. **Exercises.** Collect the lecture's exercises in one section, in the order
   of the ideas they develop.
9. **Appendices**, when needed. Collect substantial deferred proofs and
   background, ordered by their first substantive use in the main text.
   Restate each deferred result immediately before its `proof` environment.
10. **References.** Put the ordinary reference list at the very end, after any
    appendices.

Keep the main argument complete for a first reading. Mark supplementary
material clearly, refer to it where it becomes useful, and keep the reading
guide consistent with its actual placement.

## Opening

The opening is the text between the lecture identification block and the first
section. State the motivating question, why it matters, and the principal
lesson at a level understandable from the prerequisites. Add only the reading
guidance needed to distinguish essential, optional, and supplementary material.

- Normally use one short orientation paragraph and, when useful, one short
  reading-guide paragraph, totaling roughly **100--200 words**, excluding the
  title block and credits. An opening exceeding about **250 words** should
  trigger an editorial review. These are guidelines: judge each passage by its
  function and contribution.
- Begin the main exposition when the text starts developing a definition,
  notation, example, argument, or substantive conceptual distinction. Place
  that material in the section where it is first needed. A brief preview of a
  result may remain in the opening, with its essential scope clear; give the
  precise statement and explanation in the body.
- Keep classroom-coverage information brief and useful for deciding what to
  read. Place detailed coverage notices beside the relevant sections. Omit
  routine inventories of endnotes, bibliographical notes, glossaries,
  exercises, and references.
- When revising, merge relocated material with existing explanations and
  remove duplication. Preserve necessary motivation, assumptions,
  qualifications, and attribution. Read the opening together with the
  beginning of Section 1 to check placement, dependencies, and repetition.

## Expository standard

Lecture notes must explain a mathematical development, not merely record
correct definitions, displays, and proofs. Apply the following requirements to
every new lecture and every substantial revision.

- **Prepare by comparison.** Read the neighboring delivered lectures and at
  least one earlier lecture that handles a similar expository task well.
  Identify the new lecture's central question, principal named results,
  prerequisites, scope boundary, and connection to the preceding lecture
  before drafting. A placeholder plan does not override delivered material or
  recorded course decisions.
- **Give the lecture one substantive spine.** State the motivating question
  and the main conclusion near the beginning. Organize the sections and named
  results so that each one advances that question. Secondary examples,
  applications, and methods must have an explicit role in this development.
  Remove or defer material whose contribution is too small. The goal is a
  coherent lecture, not exhaustive coverage.
- **State each section's purpose at its start.** Begin every section with a
  short prose paragraph that says what the section will establish and how it
  advances the lecture's main question. Give this orientation before
  definitions, calculations, or examples. Begin each subsection and
  substantial prose block with a sentence that states its subject, purpose,
  question, or conclusion unless the heading or immediate mathematical
  statement already supplies the same information clearly.
- **Motivate before deriving.** Before a substantial definition, algorithm,
  calculation, or result, explain the problem it addresses and why the chosen
  object is relevant. The explanation should supply information that the
  formulas alone do not supply; do not paraphrase the displayed algebra.
- **Keep short displays on one line.** Typeset a displayed equation on one
  line whenever it fits legibly within the text width. Use several lines only
  when the width requires a break or when alignment exposes a genuine chain,
  comparison, or system of relations. Source-code wrapping is not a reason to
  introduce a displayed line break.
- **Reserve code blocks for literal artifacts.** Use a code or verbatim block
  when the displayed object is pseudocode, executable source, a shell command,
  or a literal input/output format whose syntax, spacing, or line breaks are
  part of the object. Use an equation for a mathematical definition, including
  a function that constructs strings. Use a quotation block for
  natural-language requests, assertions, and templates presented for their
  meaning, and use the LaTeX command \texttt{} for a short literal string or
  token. Do not use a code frame merely to emphasize text. Introduce every
  literal block by stating what the block represents and which formatting
  features matter.
- **Interpret after establishing.** After a central theorem, proof,
  counterexample, or calculation, state the conclusion, the role of the main
  assumptions, and the consequence for the lecture's question. State material
  limitations where they affect the conclusion. A sequence of mathematical
  blocks without these connections is not a finished exposition.
- **Identify the status of each substantive claim.** Keep proved theorems,
  exact examples, explanatory mechanisms, heuristics, empirical findings,
  prescriptions, and open limitations distinct. Do not present a useful
  mechanism as a general theorem or empirical success as a consequence of a
  theorem proved under different assumptions.
- **Explain practical procedures operationally.** For an algorithmic method,
  state the information supplied to the method, the quantity it is meant to
  adapt or estimate, the finite operations and oracle calls it performs, the
  guarantee obtained, and the resulting computational or statistical price.
  When comparing an adaptive method with a tuned method, identify the withheld
  parameter, the available oracle, and the tuned benchmark. An analytical
  analogy does not replace this operational account.
- **Write for a standalone reader.** Assume the reader knows the stated
  prerequisites and has not seen private planning discussions, objections, or
  draft history. Present the question, setup, distinctions, and conclusion in
  a self-contained order. Do not write the notes as replies to earlier
  comments.
- **Use direct, literal technical prose.** Prefer standard terminology and
  positive statements with explicit subjects. Avoid decorative metaphor,
  conspicuous substitutes for ordinary technical words, vague labels, and
  stock contrastive constructions when a direct statement is available. Make
  every pronoun and demonstrative have one unmistakable antecedent. Keep both
  sides of an identification at the same mathematical type and level of
  description.
- **State positive claims directly.** Do not use the construction ``$X$ does
  not do $Y$; it does $Z$.'' State what $X$ does. Add a limitation separately
  only when the surrounding argument gives the reader a reason to need that
  limitation.
- **Do not make the reader guess.** State explicitly what each sentence,
  display, and formal result claims. Supply the objects, relations, and
  qualifications needed to understand the claim without reconstructing it
  from nearby text or from the author's unstated intention. State the
  connection between adjacent arguments, examples, and results whenever that
  connection can be said directly; do not leave the reader to infer why the
  next block follows.
- **State mathematical results with mathematics.** Every mathematical
  relationship claimed in the notes must appear as an equation, inequality,
  or precise quantified statement. Use prose to introduce and interpret the
  mathematical statement; do not use a verbal description as the only
  statement of the result. An opening may give a short prose preview of a
  result stated precisely in the body; the preview need not repeat its formal
  statement.
- **Use prose selectively.** Do not add paragraphs solely to increase length.
  Every paragraph should contribute motivation, setup, interpretation,
  qualification, connection, or consequence. Retain qualifications that
  change a claim; shorten or defer details that do not affect the main
  argument.
- **Apply the deletion test at every scale.** If the reader would lose
  nothing by deleting a word, phrase, sentence, paragraph, or larger unit,
  delete that unit. Judge its contribution in context: keep what contributes
  meaning, reasoning, orientation, or readability.

## Exposition and notation

Follow the course-wide
[probability notation conventions](probability-notation-conventions.tex) for
probability measures, laws, mass functions, predictive kernels, conditioning,
expectation, and accepted shorthand.

Follow the [learning notation conventions](learning-notation-conventions.tex)
for losses, population and empirical risks, parameterization, task indices,
normalization, and local exceptions. Use `\ell`, `L`, and `L_n` by default.
Retain the standard terms population risk, empirical risk, and empirical risk
minimization: the quantities are expected or empirical average losses, and
the terminology does not require the letter `R`.

- Preserve the substance of the instructor's corrections. Improve wording
  only while retaining the clarification, qualification, or distinction it
  introduced. Compare revisions against the current source, not an older draft.
- At a definition in the exposition, mark the newly introduced technical term
  with \emph{}. Give its notation and meaning there. A heading alone does not
  identify which terms in the following paragraph are being defined.
- Introduce every nonstandard term and symbol before its first use in the
  rendered reading order. State what kind of object it denotes and give its
  type or scope when that information is not standard. Source declarations,
  later explanations, and glossary entries do not substitute for an
  introduction in the exposition.
- Before formalizing an unfamiliar representation, explain what its objects
  represent, how they are formed or used, and how they relate to the
  mathematical objects already under discussion. Distinguish a representation
  from its interpretation or value. The subsequent definition should make
  these relations precise rather than require the reader to infer them from
  notation or typography.
- Calibrate explanations to the stated prerequisites. Do not interrupt an
  argument to define ordinary calculus or linear-algebra vocabulary. Use that
  vocabulary in a formula or conclusion that makes its role clear, and spend
  explanatory space on the nonstandard point: for example, that an infimum may
  be unattained, that approximate stationarity does not imply global
  optimality, or that two convergence notions differ.
- Introduce unfamiliar course terminology in a sentence or formula that moves
  the argument forward. For example, define an objective gap while stating the
  convergence target, or define an epsilon-stationary point when stating a
  stationarity guarantee. Recap such terms in the glossary; do not use the
  glossary to repeat routine prerequisite vocabulary.
- If a section title names a regime, condition, method, or object, define that
  term explicitly at the start of the section. Do not rely on the title, a
  later glossary entry, or an earlier special case to supply the definition.
- Explain the purpose of an operation or architectural choice beside its
  mathematics. Interleave motivation, definition, and immediate interpretation;
  keep compact formula summaries when useful.
- Do not replace a concrete parameter iteration by an abstract state-space
  update unless a result or example uses the larger state. Develop the result
  for the parameter first; afterward, note that an algorithm with memory can
  enlarge the variable, for example to a parameter--velocity pair.
- Apply the same expository standard to optional material as to the main text.
  State a proved result as a named theorem, proposition, or lemma before its
  proof. Put interpretations and optional reformulations after the proof when
  they are not needed for the result.
- Justify assumptions used in an explanation. For a heuristic, state the
  simplifying model, explain why it is relevant, and distinguish its conclusion
  from a guarantee about trained models.
- Identify a domain-specific example where it appears: for example, say
  "in a coding task" before discussing variable declarations, identifiers,
  scope, or type information. Preserve that context when moving the example.
- Keep paper citations and source comparisons in the bibliographical notes.
  Preserve attribution and qualifications when relocating them.
- Attribute substantive results in the bibliographical notes. Identify genuinely
  new results as such, distinguishing established novelty from a derivation
  developed for the notes whose priority is unknown. Routine observations do
  not need separate provenance statements.
- Start from the shared notation and theorem declarations in
  `scribe_template.tex`. Use `\E`, `\P`, `\I`, `\R`, `\KL`, `\TV`, and the
  `\cA`--`\cZ` family instead of adding local variants for the same objects.
  Use \(n\) for the number of independent training examples.
- Before introducing a symbol, check the earlier lecture notes and reuse the
  established symbol when the object has the same role. Consult the
  [notation reference index](notation-reference.md), the relevant definitions
  it points to, and neighboring lectures; do not rely on recollection or copy
  notation from a paper without translating it. For an imported result, map
  each object to its course counterpart before restating the result. Introduce
  a different symbol only when the object or its scope differs, and state that
  distinction. Keep delimiters, argument order, tags, marginals, risks, sequence
  indices, and random-versus-fixed capitalization consistent across lectures.
- Use sentence case in optional theorem-environment titles. Put a worked
  example in the `example` environment when later text refers to it or when
  its beginning and end would otherwise be hard to identify.
- Reserve `\boxed{}` for objects that are literally represented as boxes in a
  diagram. State important mathematical conclusions in numbered theorem or
  equation environments so they can be referenced consistently.
- Add a short mathematical-background paragraph or appendix when an elementary
  term is needed but may be unfamiliar. State how related terms differ; for
  example, explain when a discrepancy is a norm, metric, or pseudometric.

## Exercises and solutions

- Give each exercise a short descriptive title, a clear mathematical task,
  and only the setup needed to attempt it. State its learning purpose briefly
  when that purpose would otherwise be unclear. Supply any additional tools
  before their use and refer to established lecture results by stable labels.
- Give each exercise a profile immediately after its title and label. Rate
  difficulty, technical load, and expected time using the shared scales; list
  the applicable task types and state one specific learning gain. Treat the
  ratings as estimates for a prepared student, not as prerequisites or grading
  weights. Apply the
  [exercise-profile guidelines](../exercises/exercise-profile-guidelines.md)
  rather than rating from the brevity of a polished solution.
- Keep each exercise focused. Split a long set when it develops several
  distinct ideas; retain parts together when they build one argument. Use
  `(a), (b), ...` for parts, identify dependencies, and mark optional extensions.
- Ask for a specific calculation, proof, construction, or comparison. Invoke
  the shared `\exerciseinstructions` once for the section: every answer,
  including a yes/no answer, requires justification.
- Refer to exercises in active language that states their task, such as
  “Exercise 4 asks you to derive the formula,” rather than saying that a result
  “is derived in Exercise 4.”
- Put hints after the questions, using the shared `hints` environment. A hint
  should suggest a useful step while leaving the intended work to the student.
- Keep canonical exercise files in `documents/exercises/` and include them
  from the lecture. Preserve stable IDs and labels; keep the inclusion order
  and `catalog.json` order synchronized when adding, moving, or splitting
  exercises. Use `exercisechunk` for printed numbering.
- Write or update the matching private solution with each exercise. Match all
  part labels and optional extensions, including after a split. Keep model
  answers in `instructor-materials/exercises/solutions/<id>-solution.tex`;
  lecture appendices contain deferred exposition proofs, not exercise solutions.
  Retain explicit `\missingsolution{...}` markers until unfinished work is resolved.
- Follow the [solution-writing standards](../exercises/solution-writing-standards.tex):
  use explicit calculations and short justifications, connect to named lecture
  results, and check assumptions and boundary cases. Mathematical correctness
  must be checked separately from compilation.

The [exercise guide](../exercises/README.md) describes source files, shared
formatting, cross-lecture references, and the book and homework builds.

## Endnotes

An endnote is a short remark that refines the material and may be skipped on a
first reading. It is too short to require an appendix. Examples include an
alternative convention, an exact refinement of a bound, or a small
implementation observation.

- Keep definitions, assumptions, and qualifications needed for the main
  argument in the main text. Its explanation must remain correct and readable
  when every endnote is skipped. Substantial proofs and extended discussions
  belong in appendices.
- From the first draft, place short optional refinements directly in endnotes.
  During revision, review existing ancillary remarks for possible relocation
  there. Preserve their content and references; a remark's being short does
  not by itself make it optional.
- Place `\endnote{...}` beside the statement it refines. Make the note
  understandable from that statement, and use a short descriptive opening
  when helpful. Put a cross-reference label after the command:
  `\endnote{...}\label{en:example}`.
- Retain the template's `enotez` setup and `\printendnotes`. Print the endnotes
  immediately after the take-home messages, before the bibliographical notes,
  with links in both directions. Put the ordinary reference list after any
  appendices. Use unnumbered displays
  inside notes so their numbering does not depend on the section in which the
  endnotes are printed.

## Pre-delivery gate

Do not deliver a new lecture draft or describe a revision as complete until
every applicable check below has been performed. Successful compilation does
not by itself pass this gate.

1. **Question and result map.** Verify that the opening states the motivating
   question, the principal results are named, and the section order develops
   the stated question. Check that the stated prerequisites and scope boundary
   are accurate and that the reading guide matches the final notes. Apply the
   opening standard: read the opening together with the beginning of Section 1,
   checking placement, dependencies, and repetition. Review an opening longer
   than about 250 words; keep substantive exposition where it is first needed.
2. **Section-opening and topic-sentence audit.** Inspect every section,
   subsection, and substantial prose block. Confirm that its opening normally
   states the subject, purpose, question, or conclusion. When an opening omits
   a topic sentence, verify that the heading or immediate mathematical
   statement communicates the point more clearly without one. Prefer a topic
   sentence when both versions are reasonable.
3. **Motivation and interpretation.** Inspect every substantial section and
   central result. Confirm that the text explains its purpose before the
   mathematics and its consequence afterward. Add a connection only when it
   contributes information beyond the formulas.
4. **Claim-status audit.** Mark the role of theorems, examples, mechanisms,
   heuristics, empirical evidence, prescriptions, and open limitations. Check
   that every qualification needed to interpret a central claim remains in the
   main text. State proved mathematical results in named theorem, proposition,
   or lemma environments, including in optional material; label a schematic or
   assumption-suppressing statement as informal.
5. **Operational audit.** For every practical method, check that the notes
   identify its inputs or oracle, finite operations, adapted quantity,
   guarantee, cost, and relevant limitation. For adaptation claims, identify
   the withheld parameter and tuned benchmark explicitly.
6. **Standalone-reading audit.** Read the main text with private drafting
   history and optional material omitted. Remove unexplained replies to prior
   discussion, references to objections the notes never introduced, and
   transitions that depend on omitted material.
7. **Prose audit.** Inspect the actual source for direct positive wording,
   unmistakable antecedents, type-correct identifications, vague labels,
   decorative phrasing, unnecessary contrastive constructions, and claims
   whose subject, content, or scope must be reconstructed from context. Search
   for recurring warning patterns such as sentence-initial `It`, `This`,
   `That`, and `Which`, as well as `not only`, `rather than`, and
   `not ... but ...`; review each occurrence in context instead of applying a
   mechanical ban. Replace prose-only statements of mathematical relations by
   equations, inequalities, or quantified statements, and retain prose for
   motivation and interpretation.
8. **Sentence-to-sentence coherence audit.** For every sentence, identify its
   local function, such as motivation, setup, claim, proof step,
   interpretation, qualification, or transition. Verify that the sentence
   follows from the preceding context and contributes to the surrounding
   paragraph. In particular, do not present a limitation as a motivation or
   benefit. For a new lecture or substantial revision, perform this as a
   separate review pass. When agent delegation is available, assign the pass
   to a separate reviewer and reconcile every finding before delivery.
9. **Scope and marginal-value audit.** Confirm that each section and paragraph
   supports the lecture's central development. Apply the deletion test from
   individual words through whole sections. Remove redundant prose and move
   genuinely optional refinements to endnotes, optional reading, or an
   appendix. Do not use brevity as a reason to omit necessary motivation or
   interpretation.
10. **Comparative prose check.** For a new lecture or substantial revision,
   compare the opening, one central theorem transition, and one interpretation
   passage with the earlier lectures selected during preparation. Revise text
   that is materially more compressed, less motivated, or less explicit
   without a pedagogical reason.
11. **Notation and mathematical audit.** Check assumptions, types, central
   reductions, boundary cases, notation inherited from earlier lectures, and
   probability notation separately from the prose review. Compilation is not
   evidence that a mathematical claim is correct. Repeat the comparison with
   the [notation reference index](notation-reference.md) and its source
   definitions on every addition or revision, including ancillary material and
   exercise/solution pairs. Record the sources consulted and any deliberate
   local departures in the validation notes. A previous audit does not certify
   subsequent additions. Read the source in rendered
   order and inspect the first occurrence of every nonstandard term and
   symbol. Verify that the reader already knows its meaning, role, and type.
   Check that each unfamiliar formal representation is explained before its
   notation carries part of the argument. Compare every imported central
   theorem, rate, and separation with its primary source; verify the
   assumptions, quantifiers, loss, conclusion, and claimed interpretation.
12. **Source-location and attribution audit.** Read the exposition separately
    from the bibliographical notes. Confirm that the main text develops the
    mathematical and conceptual argument instead of narrating papers, authors,
    or publication history. Keep paper citations, author attributions, source
    comparisons, provenance, and further-reading guidance in the
    bibliographical notes. Retain in the main text only established names that
    function as mathematical terminology and materially help the exposition.
    Check that every substantive result is attributed in the bibliographical
    notes and that source-specific qualifications have been preserved.
13. **Definitions, glossary, and deferred-material audit.** Check that every
    new technical term is defined at first use, every technical term named in a
    section title is defined at the start of the section, and the glossary
    records the lecture's central terminology without duplicating ordinary
    prerequisites. Compare the glossary with the preceding lecture. Review
    short ancillary remarks for placement in endnotes, and verify that the main
    argument remains correct when endnotes and optional material are omitted.
    Restate every deferred result before its appendix proof.
14. **Structure and exercise audit.** Check the prescribed section order, the
    main argument with optional material omitted, exercise profiles, inclusion
    and catalog order, hints, and every exercise/solution part and assumption.
    Preserve definitions, rationale, and conceptual distinctions when
    reorganizing.
15. **Build and visual audit.** Rebuild the affected notes and exercise
    bundles. Check numbering, references, citations, endnote return links, and
    warnings. Render the complete PDF and inspect every page, including section
    transitions, displays, tables, figures, exercise profiles, headers,
    footers, and page breaks.
16. **Delivery report.** State which source and output files changed, which
    substantive expository checks were performed, whether the build and visual
    audits passed, and whether anything was published. Do not report a local
    build as published material.

## Website publication

- Keep edits and rebuilds local unless the user explicitly requests
  publication. Do not publish intermediate revisions automatically.
- Publish completed student-facing notes as both PDF and LaTeX source. Put
  **Lecture notes: PDF · LaTeX** directly beneath the corresponding lecture's
  description on the course schedule, with the PDF's **Last revised** date. Use
  this label consistently; the coursework column is for coursework milestones.
- Use `_includes/lecture-notes.html` for schedule links, for example
  `{% include lecture-notes.html lecture="lecture01" %}`. Add links when the
  files are published. Publish the source's shared exercise dependencies too.
- Retain the template's `\lecturerevised` command in new notes. Build with
  `python3 scripts/build_lecture_notes.py`; it records changes to each lecture
  and its actual source dependencies in `_data/lecture_revisions.json`.
  The PDF and website show the same last revision date. Unchanged rebuilds,
  copies, and checkouts must preserve it. Use `--sync-only` to verify existing
  files; changed sources require a rebuild. Publish each PDF, its matching
  source and dependencies, and its revision record together.
- Build and inspect the schedule before deployment. After deployment finishes,
  verify the live schedule, both links for every updated lecture, and that
  the served files and displayed timestamps match the intended release.
  Report publication only after these checks; distinguish local builds and
  commits from material available on the website.
