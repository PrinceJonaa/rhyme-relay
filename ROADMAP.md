# Roadmap

Status: v0.1 standalone prototype exists. Revised architecture and all listed upgrades are planned, not implemented. This roadmap is ordered by dependencies and artist utility, not a promised calendar.

| Stage | Goal | Issues | Exit condition |
|---|---|---|---|
| v0.1a | Modular foundation + local transport | #17 #23 #18 #1 #2 | Existing modes preserved; one clock and source owner; local instrumental/tap/metronome usable |
| v0.1b | Beat-aware cypher | #19 #20 #3 | 4/8/16-bar loops, confirmed beat grid, manual fallback and reliable artist turns in a real session |
| v0.2 | Offline phonetic engine | #4 #5 #6 | Useful ranked exact/slant matches with provenance and alternate pronunciations |
| v0.3 | Relational rhyme graph + beat-slot pacing | #7 #8 #21 | Traverse sound/phrase anchors and schedule optional prompts by musical position, not arbitrary timer |
| v0.4 | Cadence Trainer + progressive learning | #22 #9 #10 | Stable accent anchors across density variants; exercises fade assistance; local history |
| v0.5 | Opt-in live listening | #11 #12 | Evidence of useful low-latency suggestions, manual fallback |
| v0.6 | Artist vocabulary/PWA | #13 | Offline installable core and artist-controlled vocabulary |
| v1.0 | Public beta | #14 | Remote cyphers, privacy, moderation and cost plan validated |

## Execution sequence

1. #17 modular contracts and #23 source provenance gate. Keep the standalone prototype runnable during migration.
2. #18 transport/tap/click, #2 canonical clock, #1 mobile UI. #19 looping and #20 beat-map adapters. Do a real two-person cypher (#3). #4–#5 can proceed independently once contracts exist.
3. #4–#6 pronunciation indexing and ranking; #7–#8 graph and accent-anchored phrase engine.
4. #21 fixed and adaptive beat-slot planner, then #22 Cadence Trainer. Fixed slot scheduling can be built earlier on the manual grid; adaptive section pacing waits for #20. Do not delay phonetic work for audio sophistication.
5. #9–#10 progression and local learning; then #11–#14 opt-in live listening, personalization and multiplayer.

## Engineering references

- [Architecture and contracts](docs/architecture.md)
- [Audio reuse research ledger](docs/research/audio-reuse.md)
- [Beat-slot pacing](docs/beat-slot-pacing.md)
- [Cadence Trainer](docs/cadence-trainer.md)
- [Implementation decisions](docs/decisions.md)
- [Phonetics](docs/phonetics.md), [training](docs/training.md)

Discussion starters: #15 cypher experience, #16 phonetics/cadence. Native Discussions is enabled; use issue threads until native posting is available.

Keep evidence and source revisions current; do not mark implementation complete based on research alone. No automatic CI or paid dependencies without approval. Local/manual checks only by default.
