# Agent guide

Mission: help artists learn real-time rhyme navigation without taking authorship away.

Read README.md, ROADMAP.md and the relevant docs before changing code. Inspect current state and linked issues. Keep changes scoped; record actual evidence and limitations. Preserve the offline core and artist control. Do not treat a proposed architecture as implemented.

GitHub Actions minutes are limited: no automatic workflows, scheduled tests, matrix jobs, reruns or CI additions without explicit maintainer authorization. Prefer local syntax checks and one manual smoke pass when useful. Never trigger unnecessary builds.

Do not change repository visibility, select a license, deploy publicly, add paid services or handle recordings without separate authorization. No secrets or private user data in commits. Preserve public discussion boundaries.

When completing an issue, summarize changes, local checks actually performed, and remaining limitations. Update docs when behavior changes.

## Research-first implementation

Before coding a module, read docs/architecture.md, docs/decisions.md and the relevant spec. Review docs/research/audio-reuse.md for source paths and dependencies; inspect the pinned source when accessible. Append new research with source commit/blob, actual entry points, provenance/license, dependency closure, chosen adaptation, target module and verification limits. Keep documentation current as you research, not just at delivery.

Respect module boundaries. Use a canonical clock and separate artist-turn and prompt policies. Cadence anchors remain stable while optional density changes; artist can ignore or override. No blind copy from private RhythmCut to public Rhyme Relay; use #23 transfer gate and retain third-party attribution. Do not modify the source apps. No automatic CI, no unnecessary tests. Record actual local checks only.
