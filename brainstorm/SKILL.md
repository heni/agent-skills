---
name: brainstorm
description: "Structured multi-agent brainstorm for design and architecture decisions: independent solution generators, four-lens evaluation, anti-anchor design-space exploration, quality scenarios, omission hunt, and owner-questions artifacts, in light/standard/deep budget modes. Use before committing to a design, re-architecture, or feature shape whose missed aspect would be expensive. Not for trivial choices."
---

# Brainstorm (design exploration)

## Core principle

Briefs name what they ask; agents deliver what is named; everything
unnamed is lottery. This skill makes the unnamed explicit:

- generation is separated from evaluation, so the first plausible
  design does not anchor the search (M2, M3);
- several whole solutions are developed independently, not one
  solution plus a list of "options" — independent agents are not
  independent solutions (M3);
- evaluation is against testable scenarios, not eloquence (M7);
- omissions are hunted by fresh, methodologically diverse passes
  before the design is declared done (M6);
- a polished document is not a validated design (M9).

Independent generation protects diversity; collaborative synthesis
creates emergent solutions. Both are necessary.

## Budget modes — pick first, record in the session certificate

| Mode | When | Shape |
|---|---|---|
| Light | local, reversible decisions | 1–2 generators, Structure + the 1–2 most relevant lenses, 1 hunt round, quality notes inline (no full scenario table) |
| Standard | default for architecture work | 2–3 generators, all four lenses over the shortlist, ≤3 hunt rounds, quality-scenario table, uncertainty register |
| Deep | expensive or hard-to-reverse decisions | standard + model-family diversity for hunt/synthesis where feasible, all three hunt methods, design-validation experiments planned and scheduled |

Do not silently upgrade or downgrade mid-run; a mode change is a
decision recorded in the certificate.

## Core mechanisms

### M1. Problem framing first — check the goal, not just the path

Before any generation, spend one short pass on the problem itself
(Double Diamond: problem space and solution space are separate
explorations):

- Ask "is G the right goal?" — not only "how do we achieve G?".
  One reframing found here is worth more than any later lens pass.
  Example: "add a caching layer" is a solution posing as a goal;
  reframed as "p95 read latency < 300 ms at 10k RPS", the space
  opens to read replicas, denormalization, client-side caching —
  some cheaper than the cache that was asked for.
- Open the assumption register: every load-bearing assumption gets
  (confidence, cost of being wrong, how/when it will be checked).
  Research may proceed on explicitly recorded assumptions; only
  blocking questions wait for the owner.
- External dependency prompt (when applicable). Consider which
  essential capabilities or decisions depend on third parties, what
  information is missing, and what the likely consequences of delay
  or an unfavorable answer would be. If a responsible contact or
  expected response time is known, record it; do not invent vendors,
  owners, or SLAs. Preserve material dependencies in the project
  documentation.
- Owner questions are collected from this phase onward, not only as a
  final artifact — a wrong frame discovered after synthesis costs the
  whole session.
- Map stakeholders to concerns to lenses (ISO/IEC/IEEE 42010: an
  architecture description must trace to stakeholder concerns). The
  four lenses (M4) are the base set, not an exhaustive one: if framing
  surfaces a material concern no lens covers — security threat model,
  integrator contracts, infrastructure cost — add a dedicated
  specialized pass rather than stretching a lens past its question.

  | Stakeholder | Concern | Responsible lens |
  |---|---|---|
  | User | Predictable behavior, learnable contract | User |
  | Developer | Interface extensibility | Structure |
  | Operator | Failure diagnosis, cost over time | Operations |
  | Security engineer | Threat model | Structure + Operations |
  | Product owner | Cost and schedule | Cross-lens |

  This mapping borrows the traceability idea of ISO/IEC/IEEE 42010;
  the four lenses are not full architecture viewpoints, and an M8
  specification is not automatically 42010-conformant.

### M2. Anti-anchor rule + structured design-space exploration

Briefs that start from the current design produce critiques of the
current design, not alternatives. Any INITIAL generative brief (the
M2 design-space exploration and the M3 generators) must contain the
explicit anti-anchor instruction: "do not start from, map, or
improve the existing design; enumerate the design space independent
of it". Generative passes run before or in parallel with any
evaluative pass.

Scope: anti-anchor and blind independence govern the opening
independent work (GENERATE; the parallel lens passes of EVALUATE).
They do NOT forbid informed creation later: SELECT is the
collaborative phase where the synthesizer — and the generative
function of the Alternatives lens — explicitly build on the
accumulated context (M3). Within EVALUATE each lens still works
blind to the other lenses' outputs.

"Enumerate the design space" is operationalized, not left as a wish:

1. Morphological analysis: decompose the problem into independent
   design dimensions; list options per dimension; rule out
   incompatible combinations; shortlist the promising families.
   Do NOT enumerate the full cartesian product — dimensions first,
   combinations second. Example dimensions for an agent-orchestration
   system: control (centralized / distributed), execution (sync /
   async), state (shared / local / event-sourced), communication
   (RPC / queue / event bus).
2. Assumption inversion: "which constraints feel natural only because
   we are used to a particular architecture?" Invert each and check
   what survives.

Output: a dimension table + a shortlist of meaningfully distinct
design families.

### M3. Independent end-to-end solution generators

Agent independence ≠ solution independence. A single Alternatives
pass listing three options does not develop any of them. In standard
and deep modes, run 2–3 generators in parallel, blind to each other:

- identical goal G and constraints;
- deliberately different search strategies (e.g. morphological
  combination, cross-domain analogy, extremal-case design);
- each returns a WHOLE architecture, end to end — not an option list.

SCREEN the generated solutions against the hard constraints and pick
2–3 meaningfully distinct candidate families for evaluation. SCREEN
shortlists; it does NOT select — naming a de-facto winner before
evaluation reintroduces the premature convergence M2 exists to
prevent. The lens passes (M4) and the quality-scenario table (M7)
are applied to ALL shortlisted candidates; the winner is named only
in SELECT, against the scenario table.

SELECT is generative, not only selective. It may (a) choose one of
the evaluated candidates, (b) compose a hybrid of several, or
(c) formulate a genuinely new architecture from the combined context
— independent solutions, lens evaluations, discovered contradictions.
The synthesizer is explicitly encouraged to develop such ideas. A
materially new candidate must pass the applicable quality scenarios
before commitment; if it differs substantially from the evaluated
candidates, first re-check the affected properties specifically, and
return deeper (EVALUATE) only if new material risks or changed
selection criteria appear. A new idea emerging in synthesis is a
legitimate result of the process, not evidence that earlier
generation failed. For the same reason a synthesis insight may
justify a new generation round (G0→A0→S0→G1→…): cycles are a natural
consequence of grown understanding, bounded by the same budget modes
and stopping rules as the first round.

If SELECT ends blocked, the run may legitimately close there. Record
the shortlisted alternatives with their evaluations, the blocking
owner question, and a resumption point — what evidence or decision
unblocks SELECT. Do not force a specification of an unchosen
architecture; HUNT and VALIDATE then cover the research state, not
a committed design.

The session thus gets both kinds of independence:

  independent solutions  +  independent evaluations.

### M4. Four lenses — every lens gets its own pass

| Lens | Question | Typical agent brief |
|---|---|---|
| Structure | What are the concepts, entities, ownership, mechanisms — including cross-cutting ones (prompt layer, tool composition, configuration)? | map + propose |
| User | What does the user see, expect, learn? (expectation contract) | derive the contract, gap-check |
| Alternatives | Dual function — generative: what new architectural possibilities open up once the other lenses' results are known? Critical: what significant regions of the design space remain unexplored? | coverage check runs blind with the other lens passes; the generative function is an informed follow-up at SELECT |
| Operations | What accumulates? Caps? Eviction/rotation? Observability? Overflow behavior? Cost over time? Which quality attributes are in tension (e.g. retention vs startup), and where is the tradeoff point? | enumerate every accumulating surface |

A brainstorm without all four lenses is incomplete (in standard/deep
modes). Operations is the most-skipped lens — check for it explicitly.

### M5. Three levels of independence between passes

Level 1 — context independence. Passes run blind to each other's
outputs; counters position/sequential anchoring (first output
dominates later ones; Zheng et al. 2023). Always on.

Level 2 — method independence. Passes and hunters use different
search methods (morphological analysis, assumption inversion,
cross-domain analogy, extremal-case analysis, pre-mortem). Required
for the omission hunt: structural independence alone is not enough —
same model + similar prompts + same sources reproduce the same gaps.
LLM assistance can raise per-idea quality while shrinking the
diversity of the whole idea set (empirical studies 2024–2025), so
identical briefs to fresh agents buy less than they appear to.
Example: three agents given the same "look for omissions" brief
mostly find the same gap three times; a coverage walker, a pre-mortem
storyteller and an assumption falsifier find different gaps — even
on the same model.

Level 3 — model independence. Where feasible, use a different model
family for critical review or final synthesis; counters
self-preference bias (Wataoka et al. 2024). Useful, not mandatory;
different models alone do not prove error independence either.
Where unavailable, keep the human as final judge.

Conflicts found at any point split into blocking (no architecture can
be responsibly chosen until the owner decides — pause SELECT, deliver
the question immediately) and non-blocking (record in the
owner-questions list, proceed on an explicitly recorded assumption).
Never silently resolve either kind.

### M6. Omission hunt — methodologically independent hunters

Before declaring done, hunt omissions with the explicit question
"what did all passes miss?" — run by agents that ran no lens or
generator pass, each with a DIFFERENT method (M5 level 2):

1. Coverage walk: for each lens — "the union of all findings says X;
   what is NOT in it? What would a specialist of this lens ask that
   nobody asked?" Plus: which whole classes of requirements did no
   pass claim?
2. Pre-mortem (Klein): "the design shipped and failed a year later —
   what happened?" Each failure story is generated independently and
   silently (blind), then merged — per Klein's protocol, to avoid
   groupthink anchoring. Each concrete failure implies a missed aspect.
3. Assumption falsification: attack the load-bearing entries of the
   assumption register (M1); try to construct the world where each is
   wrong and the design breaks.

Owner-questions consolidation: every pass and hunt must return the
RESULT of its search for open questions. An empty list is acceptable
only with an explicit justification ("searched X, Y, Z; nothing
material remains open because ...") and never proves completeness —
the deepest domain facts sit with the owner. The format must not
pressure agents into inventing questions.

Stopping rule (diminishing returns): at most 3 rounds total (fewer in
light mode). Run another round only if the previous one found
material omissions, changed the selection, or revealed new classes of
uncertainty. If a round adds nothing significant and the mandatory
checks are done, stop. This is an economically justified stopping
rule, not a guarantee that no unknown problems remain.

Return paths — a hunt finding does not trigger "fix the spec", it
triggers a return to the right phase (cf. ATAM's iterate-and-refine
view of architecture design):

| Finding | Return to |
|---|---|
| Missing information about a candidate | EVALUATE |
| A comparison criterion changed | EVALUATE → SELECT |
| The chosen candidate is unacceptable | SELECT (or SCREEN) |
| All candidates are unacceptable | GENERATE |
| The problem framing itself is wrong | FRAME |

Example: the hunt finds that the chosen event-sourced design cannot
meet the storage cap, while a rejected append-log candidate can.
The right move is a return to SELECT with the new evidence — not
patching the chosen design's spec to hide the mismatch.

Cross-cutting findings and conditional gates. In addition to
individual omissions, hunters may surface common-cause risks and
concentrations of dependencies (e.g. two critical checks depending
on one third-party integrator). Do not require a non-empty
cross-cutting section. If a design remains viable subject to an
external test, preserve the unresolved condition, its potential
impact, and any known decision gate or return path. Do not invent a
gate, owner, or date where none has been established; nor force a
return to GENERATE/EVALUATE solely because an unperformed test might
fail. Return when new evidence requires it.

The session certificate records each hunt round (what it asked, what
it found, what closed, which return was taken) and is acknowledged by
the owner (sign-off, not just non-emptiness of questions).

### M7. Quality scenarios — testable, not adjectives

"Low startup latency" is not a requirement; "cold start ≤ 500 ms with
100 tools and 20 skills loaded" is. For every quality attribute that
motivated the brainstorm, the standard/deep modes produce a scenario
table (ATAM-inspired):

| Scenario | Stimulus + context | Expected response | Acceptance threshold | Priority | Risks / sensitivity points / tradeoffs | Uncertainty |
|---|---|---|---|---|---|---|

Rules:

- Scenarios must test the very tradeoffs the brainstorm was called
  for, not generic qualities.
- Every acceptance threshold carries an origin and a status — a
  number invented by an agent and presented as settled is fabricated
  precision. Example:

  | Threshold | Origin | Status |
  |---|---|---|
  | cold start ≤ 500 ms | owner requirement | accepted |
  | memory ≤ 2 GB | hardware constraint | accepted |
  | recovery ≤ 5 s | agent proposal | provisional |

- Candidate architectures are compared against this table; synthesis
  without it degrades into a writing contest won by the most
  eloquently described design.
- Scenarios the brainstorm cannot evaluate go to the uncertainty
  register (M9) with a named check.

### M8. Output = spec + appendix; structure adapts to the domain

The design doc is written as a specification: the body describes the
target system; rationale, history, rejected alternatives, accepted
constraints live in the appendix. No meta-narration about the reader's
context ("you don't need to know the current implementation") — that
is a context leak, not an explanation.

The body structure is adaptive. What is mandatory is the ASPECT
CHECKLIST, not a fixed section order:

- universal aspects: contract, concepts, entities/ownership,
  interfaces and seams, operations (accumulating surfaces), phases,
  boundaries, deferred concerns;
- domain aspects as applicable (e.g. tools and prompts for agent
  systems; wire format for protocols; timing model for control
  systems).

Every aspect appears somewhere (body or appendix) or is explicitly
marked N/A with a reason. A section order copied from an unrelated
project is itself an anchoring failure.

Any deferred concern ("security later") is valid only with a named
owning layer and a concrete trigger condition — enforced by the DoD,
not just listed as an anti-pattern.

Material unresolved issues summary. The final report must prominently
summarize material unresolved issues: what remains unknown, why it
remains unresolved within the brainstorm (external counterpart, test,
owner decision, forecast, deliberate deferral), the potential
architectural or project impact, and the assumptions currently relied
upon. Link each summarized issue to its detailed record in the project
documentation; group issues that share a common underlying dependency
where useful. Where known, record conditions, evidence, or events that
may resolve an issue. Do not require the brainstorm to assign
downstream owners, prescribe closure schedules, or guarantee
resolution at the next project stage. The purpose is to preserve and
communicate material uncertainties so they are not lost as the
project progresses, not to manage their complete resolution. A
documented uncertainty is not an omission merely because it cannot
be resolved within the session; but mentioning a risk does not prove
the design works.

Separate session closure from design commitment. Owner
acknowledgement confirms receipt of the brainstorm results,
including the summary of material unresolved issues; it does not
itself approve or validate the architecture. If a design-commitment
decision is made, record its status separately (accepted,
conditionally accepted, or not approved), together with any explicit
conditions actually agreed upon. Do not invent approval conditions,
downstream owners, or closure schedules on behalf of the project.
Light mode needs no extra sign-off ritual — an explicit status in
the decision record is enough.

Mandatory artifacts depend on the budget mode:

- Core (all modes, light included): the design decision/specification;
  alternatives considered with reasons for the choice; open questions
  and uncertainties; a short completeness-check record.
- Extended (standard/deep only): the research appendix (lens results,
  full design-space map), the quality-scenario table, the formal
  assumption register, the detailed omission-hunt protocol, and the
  session certificate acknowledged by the owner. Light mode closes
  with a short decision record instead of a full certificate.

### M9. Two validations — document and design

VALIDATE is two different checks, not one review loop:

1. Document validation — the spec is complete, consistent, and passes
   the fresh-reader test. Review-fix loop over spec + appendix.
2. Design validation — the architectural assumptions survive contact
   with scenarios, calculations, prototypes, or experiments.

The uncertainty register drives design validation:

| Assumption | Risk (cost of error) | Check |
|---|---|---|
| e.g. lazy loading cuts cold start | high | prototype + benchmark |
| e.g. central dispatcher holds the load | high | load test |

The brainstorm ends with validated hypotheses or a documented
validation path — which evidence or tests would resolve each
material uncertainty. Concrete plans, owners, and dates are recorded
only where actually established; the brainstorm defines what must be
checked, it does not manage the follow-up project. Not well-formatted
prose.
Record the outcome explicitly as one of three states:

| Status | Meaning |
|---|---|
| validated | All blocking checks were executed AND passed |
| validation pending | The required checks are formulated/scheduled but not complete |
| validation failed | At least one blocking check was executed and failed |

"Executed" is not "passed": a prototype showing 900 ms against a
500 ms threshold is a failed validation, not a validated design. For
partially checked designs, record the confirmation scope — which
scenarios passed, which remain open, and to which conditions the
conclusions apply. A failed check routes back per the M6 return
table (EVALUATE, SELECT, or GENERATE).

## Session shape

0. FRAME — M1: check the goal, map stakeholder concerns to lenses,
   open the assumption register, first owner questions; pick the
   budget mode. Write goal G and constraints as owner-independent
   statements; assign generators (M3) and lenses (M4). Default in
   standard mode: 2–3 generators + one agent per lens. Fold lenses
   only if budget forbids dedicated agents.
1. GENERATE — M2 design-space map; generators run in parallel,
   blind.
2. SCREEN — filter generated solutions by hard constraints; pick 2–3
   meaningfully distinct candidate families. SCREEN shortlists, it
   does not select: no preferred winner exists before EVALUATE.
3. EVALUATE — M4 lens passes, parallel and blind, over ALL
   shortlisted candidates; M7 quality-scenario table completed with
   threshold origins and statuses. All passes return findings as
   spec-statements + open questions for the owner; the Operations
   pass additionally returns the accumulating-surfaces table.
4. SELECT — generative synthesis (M3): choose, hybridize, or create
   a new architecture from the accumulated context; any materially
   new candidate is checked against the applicable quality scenarios
   (targeted re-check of affected properties; deeper return to
   EVALUATE only if new material risks or changed criteria appear).
   Merge into the spec draft. Ends in exactly one recorded state:
   selected / conditionally selected (non-blocking owner questions
   open, recorded) / blocked (a blocking question delivered to the
   owner). Owner questions are delivered as they arise, not only at
   the end.
5. HUNT — M6 omission hunt, by methodologically independent hunters;
   findings route back per the M6 return table.
6. VALIDATE — M9: document validation, then design validation;
   outcome recorded as validated / validation pending / validation
   failed (a failure routes back per the M6 return table); owner
   acknowledges the session certificate (standard/deep).

The process is iterative, not strictly linear: HUNT and VALIDATE can
return control to any earlier phase per the M6 return table, and a
synthesis insight may open a new generation round (M3) — cycles are
expected in creative research and are bounded by the budget mode and
the M6 stopping rule.

Reliable session capture. The orchestrator is responsible for
persistently capturing every agent's full output, including results
from read-only agents. Prefer append-only or per-phase logs over
fragile in-place table edits. Apply large finding sets in small,
destination-specific groups (specification, registers, plan);
preserve originals and the revision trail. Agents may write files
themselves when permitted, but file persistence must not depend on
that permission.

## Definition of done

All modes (light included):

- No winner was named before evaluation: candidates were screened
  neutrally, and selection happened in SELECT against explicit
  criteria. SELECT ended in a recorded state (selected /
  conditionally selected / blocked); no conflict was silently
  resolved. A blocked run closes with the evaluated alternatives, the
  blocking question, and a resumption point recorded — without a
  forced specification of an unchosen architecture.
- Any materially new candidate created in SELECT (hybrid or new
  architecture) was checked against the applicable quality scenarios
  before commitment, with the check scope recorded.
- Alternatives were considered and the reasons for the choice are
  recorded (in light mode: at minimum the plausible option classes
  with rejection reasons).
- Owner questions were delivered to the owner as they arose; residual
  unexplored questions are recorded. An empty list is allowed only
  with an explicit justification and never proves completeness.
- Uncertainties are recorded: every identified load-bearing
  assumption has (confidence, cost of error, validation method);
  remaining unknowns are explicitly acknowledged. Completeness of
  identification cannot be proven — that is what M6 is for.
- Every deferred concern (security included) has a named owning layer
  and a trigger condition.
- The decision record / spec body passes the fresh-reader test (no
  dependence on knowing the pre-design system; no meta about the
  reader); every aspect of the M8 checklist is present or
  N/A-with-reason.
- The validation outcome is recorded as validated / validation
  pending / validation failed, with the confirmation scope for
  partially checked designs.
- The final summary prominently highlights material unresolved issues
  and points to their detailed documentation; reasons for remaining
  open and potential consequences are clear. Specific resolution
  gates, owners, or deadlines are recorded when known and relevant,
  never invented or universally required.
- Owner acknowledgement of the session results is recorded separately
  from any design-commitment decision (accepted / conditionally
  accepted / not approved); approval conditions are recorded only
  where actually agreed, never invented.
- The artifact set matches the budget mode: core artifacts in every
  mode, extended artifacts in standard/deep.

Standard/deep additionally:

- Quality-scenario table exists and the chosen design is justified
  against it; every tradeoff that motivated the brainstorm is covered
  by at least one scenario; every acceptance threshold has a named
  origin and a status (accepted / provisional).
- Design space mapped (dimensions + families); every significant
  class of alternatives is either developed or explicitly excluded
  with a reason. Three or more rejected alternatives is a heuristic
  floor, not a completion criterion — coverage of the discovered
  space is the criterion.
- All four lenses have explicit sections in the research appendix
  (not necessarily in the spec body — the body describes the system,
  not the process).
- Stakeholder concerns from FRAME are mapped to lenses; every
  material concern outside the four base lenses got a dedicated
  specialized pass.
- Operations: accumulating surfaces were systematically searched for;
  every surface found has (cap, eviction/rotation, observability,
  overflow behavior); at least one named quality tradeoff with its
  tradeoff point. The duty is systematic search, not proof of an
  exhaustive list.
- Omission hunt run (≤3 rounds, stopped early on diminishing returns)
  with methodologically distinct hunters; hunt record in the session
  certificate; certificate acknowledged by the owner.

## Anti-patterns (recurring failure modes)

- Critique-briefs as brainstorms ("review the current X") → M2.
- Alternatives theater: one lens listing options, nobody developing
  them end to end → M3.
- Counting alternatives instead of covering the space ("we have our
  three rejections") → DoD.
- Adjective requirements ("should be fast", "must scale") → M7.
- Single-lens depth (architecture only) → M4; cross-cutting domain
  aspects (e.g. prompt mechanics in agent systems, wire format in
  protocols) are caught by the M8 aspect checklist, not by any lens
  question — cover the aspects even when no lens flagged them.
- Convergence theater: synthesizing after one pass → M5, M6.
- Synthesis as mere selection: forbidding the synthesizer to create
  hybrids or new architectures from the accumulated context →
  generative SELECT (M3). Equally wrong in the other direction:
  committing a synthesis-born design without checking it against the
  quality scenarios → M7, DoD.
- Self-hunting: omission hunt by the same agents with the same
  briefs and the same method → M5 level 2, M6.
- Owner as the missing lens: shipping a design with no questions
  for the person with the deepest context → M6, DoD.
- Owner questions asked only at the end, after the frame is locked →
  M1.
- Rationale in the spec body (post-mortem format) → M8.
- Copying a fixed spec skeleton from a previous project regardless of
  domain → M8.
- "Security later" without a named layer and trigger → M8 + DoD;
  use the P0–Pn priority ladder: name what ships now, what next, on
  what condition.
- Treating VALIDATE as proofreading: a polished document is not a
  validated design → M9.
- Winner before evaluation: a shortlist with a de-facto chosen line
  → the SCREEN/SELECT split.
- Fabricated precision: numeric thresholds with no source presented
  as settled → M7.
- Question theater: inventing owner questions to avoid an empty list
  → M6 (an empty list with justification is a valid result).
- Linear-process fallacy: treating HUNT findings as spec edits
  instead of returning to the right phase → M6 return table.
- Single-agent "independent" pre-mortem stories generated in one
  response: a diversity heuristic, not context independence → M5
  level 1, M6.
- Treating a hypothetical failure of an unperformed test as
  established evidence against the design → M6 (return when new
  evidence requires it).
- Claiming `validated` without executed checks, or demanding that
  external hardware/commercial questions be closed inside the session
  → M9.
- Scattering material unresolved issues across registers so they are
  invisible in the final summary → M8 summary.

## Origin examples (why the mechanisms exist)

From the post-mortem this skill grew out of: four analysis agents
produced a solid design doc, and the owner then found three aspects
in a row that none of the briefs had asked about. They are typical —
worth checking against any new brainstorm:

1. A cross-cutting mechanism nobody named (in that case: how the
   prompt layer works — lazy loading, tool-list composition). Briefs
   asked "how is it structured?", never "how does this specific layer
   work?". This class of gap is why M8 has an aspect checklist
   independent of the lens questions.
2. Alternatives that were never generated. Briefs were phrased as
   critique/borrow ("review the current X"), so agents anchored on
   the existing design. This is why M2 mandates an explicit
   anti-anchor instruction and M3 develops whole solutions
   independently.
3. The operational envelope (context growth, disk caps, rotation,
   watchers). Briefs asked about structure, never "what accumulates
   and where are the bounds?". This is why Operations is a dedicated
   lens with a mandatory accumulating-surfaces table.
4. Experiment BSC-01 (first calibration run, telemetry R1 design):
   the process caught 3 of 4 hidden problem conditions and ended in
   an honest `conditionally selected` + `validation pending`; the
   confirmed defect was presentation — material open questions were
   scattered across a flat question list, a risk register, a plan,
   and a certificate, so their criticality was invisible in the final
   summary. This is why M8 requires a prominent summary of material
   unresolved issues and why session acknowledgement is recorded
   separately from design commitment.

## Methodological foundations and analogies

- Problem framing ≈ Double Diamond (Design Council): problem space
  and solution space are explored separately to prevent premature
  fixation on a goal.
- Lens passes ≈ de Bono's Six Thinking Hats (deliberate perspective
  discipline; experts skip perspectives without structure). Hats are
  sequential same-topic; lenses are parallel different-topic — the
  borrowed essence, not the ritual.
- Design-space exploration ≈ Morphological Analysis (Zwicky; also in
  the SciAgent-Skills catalog) + Reverse Assumptions used divergently.
  Within one initial pass, generation and judgment do not mix — that
  is a discipline for the opening divergent phase, not a ban on
  generative synthesis later: independent generation protects
  diversity, collaborative synthesis creates emergent solutions, and
  both are necessary.
- Independent generators ≈ diverse-path sampling for coverage (cf.
  self-consistency's diverse paths over one question — the gain here
  is coverage, not majority-vote accuracy).
- Quality scenarios ≈ ATAM-inspired: stimulus, response, measurable
  acceptance, risks, sensitivity points, tradeoffs — borrowed
  elements, not the full ATAM process with formal stakeholder
  participation and scenario prioritization; plus the often-skipped
  element — competing quality attributes in tension and their
  tradeoff points.
- Omission hunt ≈ pre-mortem (Klein; blind independent generation) +
  coverage checklist + red-teaming of assumptions.
- Two validations ≈ separation of specification review from
  verification of engineering hypotheses (prototype/benchmark/
  experiment per assumption).
- Decision records ≈ the appendix (rationale out of the spec body).

## Sources

de Bono, Lateral Thinking / Six Thinking Hats; Klein, pre-mortem
protocol; ATAM (Architecture Tradeoff Analysis Method, SEI); Double
Diamond (Design Council); Zwicky, Morphological Analysis; SCAMPER
(Eberle); TRIZ contradiction handling; Zheng et al. 2023 (position
bias in LLM judges); Wataoka et al. 2024 (self-preference bias);
Wang et al. 2022 (self-consistency); empirical studies 2024–2025 on
LLM support reducing idea-set diversity in brainstorming; reference
skill: SciAgent-Skills scientific-brainstorming (CC-BY-4.0,
github.com/jaechang-hits/sciagent-skills) — method catalog and
divergent/connecting/convergent taxonomy; ISO/IEC/IEEE
42010:2022 (architecture description; stakeholder–concern–view
traceability); origin: post-mortem of a multi-agent re-architecture
session and subsequent methodological reviews (2026-11); calibration:
experiment BSC-01, telemetry R1 design (2026-12) — first measured
run, basis of the M8 unresolved-issues summary and the session /
design-commitment split.
