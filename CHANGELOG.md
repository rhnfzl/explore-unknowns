# Changelog

All notable changes to this skill are documented here. The version in this file,
in `.claude-plugin/plugin.json`, and in `SKILL.md`'s frontmatter must always match
the release tag; the release workflow fails loudly if they drift.

## 1.1.0 - 2026-07-26

- Gave every map entry a short label, fixed for the life of the task, so a
  reaction costs a few characters (`D2 b`, `L3 dismiss`, `S4 wrong: ...`) instead
  of a sentence locating which item is meant. The map owns the numbering, and
  labels are never reused or renumbered.
- Established that the map is the state and every reply, chip row, or copyable
  block is a rendering of it, so a rendering can never drift from the map.
- Required every map to name its weakest part: the judgment resting on the least
  evidence, and the one check that would settle it. On artifact-tier work the
  adversarial second-eye review now surfaces its answer there instead of keeping
  it inside the review.
- Required a side-by-side contrast between the request's plain reading and the
  territory's reality, but only when the scan materially changes what the task is.
- Extended the sweep's coverage sentence with verified history, migration, and
  prior-attempt counts when those were actually inspected, and ruled out
  estimates, effort figures, and search-hit counts reported as files read.
- Required mocks to declare what is inert, and degraded walks to say what survives
  rather than only that they degraded.
- Corrected the lifecycle so pre-build work uses the five-stage walk while direct
  mid-build and post-build work starts from the phase already in progress.
- Kept every discovery in one broad four-quadrant map, prioritized as Changes this
  task, Nearby finding, or Urgent outside scope.
- Made maps, implementation ledgers, and post-build explainers task-scoped, with
  deliberate same-task reuse and safe suffixes for different-task collisions.
- Expanded eval coverage for direct lifecycle entrances, scan-first context, adaptive
  tracing, discovery priorities, and artifact collisions.

## 1.0.0 - 2026-07-10

Initial release.

- The quadrant walk: a five-stage interview that maps a task's unknowns and hands
  over a four-quadrant map (settled ground, open decisions, taste, and landmines).
- Portable spine plus a swappable `territory.md` profile. The walk runs as a plain
  general interview with no profile, and picks up project-specific behavior when one
  is present. `territory.example.md` is the fill-in-the-blanks template.
- Plain-language mandate throughout: explain before you cite, define coined terms on
  first use, keep file paths out of the prose and tucked into a separate evidence area.
- Graceful delegation to grilling, artifact, and research skills when installed, with
  a self-contained inline fallback when they are not.
