# Changelog

## Unreleased

- Sync the Router skill from merged InnoRouter PR #105 at `8b9e961` (tree `d404301`): stable 7.1.x support with an exact published 7.1.0 consumer fixture. Record the released 7.0.1 source as `previous_source`.
- Retire the central Router 7.0.1 consumer case. The bundled fixture now pins published 7.1.0, so the six baseline jobs cover every bundled skill.
- Describe Router as 7.1.x in the portable, Codex, Claude and Claude marketplace manifests.
- Installed-host evaluations were not rerun for the changed Router guidance; see the [refresh report](docs/router-7.1.x-refresh-2026-12-16.md).

## 1.0.0 — 2026-10-16

First stable release of the six library-owned Inno skills. The annotated
v1.0.0 tag and thirteen verified assets are published; the repository was made
public after the content review and anonymous delivery checks.

- Align portable, Codex, Claude and Claude marketplace versions at 1.0.0.
- Sync the Router skill from released 7.0.1 at `482587b`; preserve upstream 7.0.0 fixtures and add a central-owned isolated exact-7.0.1 consumer case with original/adjusted input evidence.
- Refresh Flow from its canonical exact 6.0.2 fixture and preserve 6.0.x support; pin the merged Flow CI baseline correction and Router native-scene probe correction after their exact-head CI passed.
- Align Stream plugin descriptions, chat/API guidance and current evaluation prompts with published 6.1.1; retain the original alpha.11 prompts as historical evidence.
- Document Gemini CLI 0.24.0's Agent Skills feature flag and discovery check.
- Report Copilot's verified loading separately from its failed GPT-4.1 generation evaluation.
- Include setup/qualification guidance in Gemini and Copilot installation results without changing user configuration.
- Preserve library support ranges and all six consumer JSON/diagnostic fixes; pin all six skills to their actual merged corrections and verify complete source-directory equality.
- Add deterministic plugin/reference packaging, provenance and SHA-256 checksums. Candidate mode is explicit; normal packaging rejects unmerged sources and uncommitted inputs.
- Record dated non-Grok host evaluation separately from reused alpha.12 evidence. Refresh Stream to the published 6.1.1 tag and verify its exact-release consumer and tag identity before/after validation.

Source merges, PR/main/tag CI (83 Swift tests each), 50 bundle regression tests,
release checksums and public delivery are recorded in
[the verification evidence](docs/release-verification-1.0.0.json).

## 0.1.0-alpha.14

Fixed stdout/stderr separation in all six consumer validators and added subprocess
regression coverage. Five owning-library corrections remain in source PRs.
See [the correction report](docs/consumer-output-fix-alpha.14.md).

## 0.1.0-alpha.13

Added portable project installation, Markdown/ZIP reference export and the Grok API
request helper. See [the dated validation record](docs/portable-validation-alpha.13.json).

## 0.1.0-alpha.12

Refreshed release baselines and recorded native-host/consumer evaluations.
See [the dated evaluation](docs/release-candidate-alpha.12.md).
