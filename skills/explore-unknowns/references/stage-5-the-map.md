# Stage 5 - The map (hand over)

This reference owns the map contract for every entrance. A full pre-build walk
reaches it as stage 5 and finishes the four-quadrant map into one thing the user
keeps. Express and direct entrances use the partial-map contract here without
claiming they walked this stage. On an artifact-tier full walk the map file was
opened in stage 1 and filled as each stage closed, so this stage finishes and
polishes it rather than building it from scratch.

## Tier decides the form

The tier was declared back in stage 1.

- **Artifact-tier:** use for build-queue work; when merge readiness or
  stakeholder buy-in is requested; when the task or change crosses an
  architecture, data, security, cost, or user-visible boundary; or when a
  durable reviewer handoff is needed. Finish or create the committed page by
  invoking the **human-html** skill, not by hand-writing the markup yourself, so
  its scaffold, validation, and index stay enforced by the skill that owns them;
  hand-write the page only when that skill is absent. Draw the four-quadrant map
  diagram with the profile's diagram tool.
  Follow the profile for where it lands and how it is indexed,
  and use the task-scoped name defined in `after-the-walk.md`. Before hand-over,
  run an adversarial second-eye self-review of the map asking what it missed and
  which claim lacks evidence. This reviews the map artifact, not the code or
  change. Carry its answer into the weakest-part line below, by label, rather than
  leaving it inside the review. Follow any extra profile instructions; if the
  reviewer is unavailable, note that on the map, pick the weakest part yourself,
  and proceed.
- **Inline-tier:** use only for low-risk internal work when none of the
  artifact-tier predicates applies. Keep the decisions table in the reply, with
  no committed file. The "every artifact assembles the reply" move still applies,
  it is just the reply itself.

## Full and partial maps

- A **full map** is produced only by the full five-stage pre-build walk.
- An **express or direct entrance** first reuses the current task's map when one
  exists and appends a visibly `PARTIAL` phase update. When none exists, create a
  partial map or inline fragment with the same stamp. The stamp names the entry
  phase, the sources used, and the stages not walked by this entrance. Include
  only what the entrance actually established. Never imply that the five-stage
  walk occurred.

Artifact names, same-task updates, and collision handling are defined once in
[after-the-walk.md](after-the-walk.md).

## The map is the label registry

Every entry in every quadrant carries a short label, assigned when the entry
first appears and fixed for the life of the task: `S1`, `S2` for settled facts and
the assumptions you are treating as settled, `D1`, `D2` for decisions, `T1`, `T2`
for taste findings, `L1`, `L2` for landmines. The map owns the numbering. A new
entry takes the next free number in its quadrant; a closed or withdrawn entry
keeps its label and is marked, never reused and never renumbered, because the
user may have quoted it three replies ago.

The labels exist so a reaction costs the user a few characters instead of a
sentence. Close every reply that shows map entries with the grammar line from
[SKILL.md](../SKILL.md#four-moves-at-every-stage), and honour several reactions
sent on one line. Keep the label a bare handle beside a plain sentence: the user
should never have to be told what the letter stands for to use it.

## The map contents

One place holding all four quadrants:

- **Settled ground** (known knowns): the settled facts in plain words with the
  ground-state block. File and line citations sit in a collapsed "Evidence" area
  beside or below each fact, not inside the readable sentence.
- **Open decisions** (known unknowns): the decision ledger. Every named question
  with its answer and how it closed (answered by user, answered by territory,
  OPEN, user-owned, or DEFAULTED). OPEN items state what unblocks them; DEFAULTED
  items state the default taken and why it is safe, so the user can veto.
- **Taste** (unknown knowns): what got extracted. Taste, consumers, environment,
  tacit conventions, what each reshaped, and any advisory persona input flagged
  as advisory.
- **Landmines** (unknown unknowns): the landmine cards with evidence, each marked
  decided, OPEN, or sharp-edge.

Anything still open lives on the map, not in scrollback. Each quadrant section
opens with one plain sentence before its entries. In a committed map, define each
quadrant term once with `<dfn>` so a colleague who opens it is not reading jargon.
When the walk surfaced a vocabulary collision (one word the user and the code use
for different things), the glossary entry gains an "avoid: X, Y" tail naming the
dangerous synonyms, so the next prompt does not reintroduce the confusion.
In an inline map, close with a short "terms used" list, three to five lines
defining the coined words in plain language, so the definitions do not die in
scrollback.

## Name the weakest part

Every map, in both tiers, carries one visible line naming the judgment on it that
rests on the least evidence, and what would settle it. Give the label, say in
plain words why it is the soft spot, and name the one check that would harden it:
"Weakest part: `S3`. That export volumes are low comes from one dashboard glance,
not a query, and the whole batching decision `D2` leans on it. A count over last
month's exports would settle it."

This exists because the walk already looks for the answer and then throws it away.
On artifact-tier work the adversarial second-eye self-review asks what the map
missed and which claim lacks evidence; nothing previously required that answer to
reach the user, so the most useful sentence in the review died inside it. Pick the
weakest part yourself when no reviewer ran. If the map genuinely has no soft spot,
say which claim is load-bearing and how it was verified instead; do not omit the
line, and do not pad it with a claim you do not believe is weak.

## Discovery priority

Before tracing, establish the current task boundary from the request and relevant diff.
Classify every discovery against that boundary with exactly one label while keeping
it in its natural quadrant:

- **Changes this task:** the current task cannot be completed correctly without
  changing its prompt, scope, a decision, verification, or a risk inherited by
  the touched path.
- **Nearby finding:** encountered context does not need to be addressed for the
  current task to complete correctly, even when it shares a file or is
  interesting.
- **Urgent outside scope:** overrides `Nearby finding` for a serious security or
  data-loss risk. Surface it prominently, but do not silently add it to task scope.

A serious risk actually inherited by the touched path remains `Changes this
task`; otherwise a serious outside-scope security or data-loss risk is `Urgent
outside scope`.

Present `Changes this task` entries first. Keep `Nearby finding` and `Urgent
outside scope` entries visible in the same four-quadrant map, not in a separate
parking lot.

## What rides along

- **A build plan may accompany the map, never replace it.** Sort it as a
  tweakable plan: by likelihood-of-tweaking, not execution order. Judgment calls
  first with their alternatives toggleable, mechanical work collapsed at the
  bottom ("I trust you on that part").
- **The handoff the map feeds.** Always emit a portable handoff block tailored
  to the current phase. A pre-build handoff carries scope, locked and open
  decisions, evidence, known risks, assumptions still unverified, the first
  check the built work must pass, files to read before editing, and the taste
  criteria stage 3 extracted verbatim. A mid-build handoff points to the map and
  implementation ledger, then names the next missing decision or verification.
  A post-build handoff points to the explainer and understanding gate, or to the
  remaining uncertainty for inline work. When the optional local `territory.md`
  profile is present, include its extra handoff shape; use
  [territory.example.md](../territory.example.md) as the public template.
- **For pre-build work, the copyable implementation prompt carries the rules the
  build must obey,**
  because implementation is a separate task that may never load this skill, so
  the prompt is the only instruction bundle guaranteed to cross the boundary
  (the map and handoff cross too, but the prompt is what the builder acts from).
  Give it a standard tail: the remaining unverified assumptions, the stop-and-ask
  conditions (stop and ask if the change touches architecture, data migration,
  security, cost, or user-visible behavior; otherwise take the conservative option
  and log it and keep going), a short notes skeleton for the build to keep
  (Deviations as planned / actual / why / risk, New unknowns, Verification), and
  one line granting the implementer judgment inside those rails. This is what
  makes the deviation policy and the notes survive the session boundary instead of
  dying in a reference file the next session never opens.
- **Persistence.** The decisions table always lands here. An OPEN that survives
  the walk gets proposed to memory when it passes the profile's memory-promotion
  gates, so it does not die with the session.
- **For pre-build, an optional understanding-check, offered not forced.** A map
  is only useful if the user actually holds it, and a long walk can leave them
  nodding along without the model really landing. So offer a short check: three
  or four plain questions on the decisions that carry the most weight, the kind
  where a wrong answer would send the build the wrong way. If they want it and
  miss one, point back at the part of the map that answers it rather than just
  giving the answer. Skip it on a quick inline pre-build walk. Post-build work
  follows the conditional quiz and readiness contract in `after-the-walk.md`.

**Done when** a full pre-build entrance has handed over its full map, or an
express or direct entrance has handed over its stamped partial map fragment and
phase-appropriate handoff. Point at [after-the-walk.md](after-the-walk.md) for
how the map lives on during and after the build. The
[scope boundary](../SKILL.md#rules) still applies.
