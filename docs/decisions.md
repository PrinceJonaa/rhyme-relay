# Implementation decision log

2026-11-27: roadmap revision approved by project owner. Decisions below are intended to guide subsequent coding; implementation remains planned.

| ID | Decision | Rationale / revisit trigger |
|---|---|---|
| D001 | Modular audio/rhythm/phonetics/cadence/training/session/workers/UI boundaries | Separate reusable domain logic from presentation. Revisit framework only when complexity demonstrates need. |
| D002 | One transport/clock contract; distinct prompt and artist schedules | Avoid drift, skipped handoffs and mismatched metrical levels. Revisit only with evidence from real sessions. |
| D003 | Beat-slot pacing fixed default, adaptive opt-in | Musical energy supplies opportunities, not instructions. Artist can lock, skip or ignore. |
| D004 | Cadence Trainer holds anchors invariant while optional density varies | Operationalize variable-density accent-anchored phrasing; separate word stress from performance. |
| D005 | JonaAudio first for lightweight audio transport; RhythmCut concepts for beat maps/pacing | Existing code can reduce duplicate work. Review public transfer and licensing before any private source import. |
| D006 | Offline deterministic core; optional AI and WASM only after demonstrated value | Keep cost and resource usage low. No automatic CI, paid API or cloud dependency by default. |
| D007 | Research ledger is part of engineering workflow | Record actual source revisions, dependency closure, limitations and implementation decisions before coding; no unsupported completion claims. |

Future entries: date, decision, evidence, alternatives, consequences, owner approval if required, issue and superseded decisions.
