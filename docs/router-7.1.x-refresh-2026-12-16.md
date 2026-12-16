# Router 7.1.x source refresh

InnoRouter [7.1.0](https://github.com/InnoSquadCorp/InnoRouter/releases/tag/7.1.0)
was published on 2026-12-13 at `27f39be5502b7db49da5db1ff147f4f2202ef98b`.
Following the library's release guide, its bundled skill moved to stable 7.1.x
after publication in [PR #105](https://github.com/InnoSquadCorp/InnoRouter/pull/105),
merged on 2026-12-15 as `8b9e961cf9d68f7d0cc56e2f6aca52a5d812506c`. The complete
`skills/innorouter` tree at that commit is `d404301d8124775710cfd7450d2b336647e02016`.
No InnoRouter release contains this skill yet: the 7.1.0 tag still carries the
7.0.x skill tree `645bacc`. The source status is therefore `merged`, not `released`.

Compared with the previous released source `482587b` (7.0.1), eleven upstream
files changed:

- `references/support.json`: stable `>=7.1.0 <7.2.0`, exact 7.1.0 baseline.
- `SKILL.md` body and the Codex short description in `agents/openai.yaml`. The
  `description` front matter is unchanged.
- The consumer fixture: `Package.swift` and `Package.resolved` pin exact 7.1.0
  (SwiftSyntax 604.0.0 unchanged), plus one example view and one test.
- `references/implementation.md`, `links-restoration.md`,
  `presentation-lifetime.md` and `testing-compatibility.md`.

The complete source directory was copied from that commit. Its bytes, paths and
executable modes match the recorded tree, which `validate_bundle.py` checks.

## Lock

`sources.lock.json` now records:

- the library baseline: exact 7.1.0 (`27f39be`) with support `>=7.1.0 <7.2.0`,
  matching the copied support record;
- the source: merged PR #105 at `8b9e961`, tree `d404301`;
- `previous_source`: the released 7.0.1 source `482587b`, tree `645bacc`, with
  its release provenance. The earlier merged PR #70 source remains in Git history.

## Upstream evidence

In PR #105 the library's own `scripts/validate_consumer.py` resolved, built and
tested the fixture against the published 7.1.0 tag: 12 tests passed (see the
library's `skills/validation.md`). All 26 required checks of the library's
`main` ruleset passed on the PR head. An administrator merged it because GitHub
left the PR blocked with every required check green. The cause was a GitHub
check-suite issue, fixed upstream in PR #107. CI on the merged `main` commit
also passed.

## Central consumer CI

The bundled fixture itself pins published 7.1.0, so the existing `innorouter`
baseline job checks the supported line directly. The central `router-7.0.1`
case existed only because the 7.0.1 skill source kept a 7.0.0 fixture. It
requires the 7.0.1 source pin and tree, so it cannot run against this source.
The case was removed together with `scripts/router_release_case.py` and its
tests, and six consumer jobs remain. The [7.0.1 refresh](router-7.0.1-refresh-2026-10-16.md)
and the v1.0.0 evidence remain the historical record.

## Not rerun

Installed-host selection and generation evaluations were not rerun. The
[latest Router host evaluation](host-evaluation-innorouter.md) covers the 7.0.x
skill. The guidance and the Codex short description changed, so step 4 of the
[refresh procedure](source-ownership.md#refresh-and-publish) still needs a dated
host run before this snapshot ships in a plugin release. `evals/innorouter.json`
is unchanged.

The plugin version stays 1.0.0. Publishing a new plugin version is a separate action.
