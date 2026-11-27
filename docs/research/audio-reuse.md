# Audio reuse research ledger

Reviewed 2026-11-27. Purpose: preserve implementation-ready findings so future coding sessions can start from evidence rather than rediscovering existing apps. Source inspection, not benchmark or integration. No source code copied in this document.

## Source provenance

- JonaAudio: public personal-site repository, directory JonaAudio/; inspected main, reference revision 9b1a155b44e41256aab6eed22e8b432767dc9d26. [Directory at revision](https://github.com/PrinceJonaa/PrinceJonaa.github.io/tree/9b1a155b44e41256aab6eed22e8b432767dc9d26/JonaAudio).
- RhythmCut: owner's private repository, inspected main at 1ce1bd3c751f23d8a1fec80f715d15ba5be4e258. The public Rhyme Relay repo may document general architecture and module locators; do not copy private implementation, assets or unpublished details without explicit transfer clearance. No draft-branch behavior assumed. Maintainer with access should verify the pinned source paths locally.
- Rhyme Relay baseline before this revision: 37fc6a75257e54f63be3735faf9fa6d6738b1fde, standalone index.html.

## JonaAudio module map

Paths relative to JonaAudio/. Re-read pinned source before copying and record the actual imported blob, dependencies and license. Priority describes expected value, not proof of portability.

| Module / inspected entry points | Proposed destination | Adaptation and dependency notes |
|---|---|---|
| musical-controls.js: parseBpm, tempoMultiple, createTapTempo, createMetronome | audio/metronome.js, rhythm/tap-tempo.js | P0. Self-contained; Web Audio injected context. Preserve user-gesture resume and cleanup. Metronome clock and session clock must share an origin or explicit sync; click optional. |
| audio-service.js: createAudioService | audio/transport.js | P0. Single source owner, playback position/rate and loop backend. Adapt track shape and events, remove unrelated tuning state. Revision guards prevent stale metadata. |
| loop-player.js: createLoopPlayer | audio/loop-player.js | P0. AudioBufferSourceNode looping and scheduled swaps; requires prepared channel arrays, sample rate, frames. Extend clock with loop epoch; stop nodes and release context. |
| engine.js: extractForAnalysis, fft, onsetCurve, detectTempo | audio/analysis-core.js | P1. Pure local signal analysis; extract tempo path first. Not a speech recognizer. Preserve alternative candidates and analysis scope. |
| tempo-hypotheses.js: buildTempoHypotheses | rhythm/tempo-evidence.js | P1. Metrical alternatives, not automatic confirmed tempo. Keep half/double choices and manual phase. |
| tempo-decision.js: decideTempo | rhythm/tempo-evidence.js | P1. Can abstain; retain experimental status and reason codes. Depends on BeatRoot/flux evidence shape; do not assume calibrated probability. |
| tempo-crosscheck.js: spectralFluxCandidates | audio/analysis-core.js | P1. Imports FFT from engine.js; second onset representation, not a fully independent trained model. |
| pulse-refinement.js | audio/analysis-core.js | P2. Imports onsetCurve; fractional-lag resolution does not resolve metrical ambiguity. |
| analysis-worker-core.js, worker.js | workers/audio-analysis.js | P1. Broad dependency graph (resampling, sample DSP, key/bass/BeatRoot evidence etc.). Adapt just needed tempo capability, revision/job envelope, transferables and cancellation. Do not import all capabilities. |
| session-persistence.js: sessionSnapshot, parseSession, createSessionWriter | session/persistence.js | P2. Versioned decision recovery, IndexedDB. New namespace/schema; no File, AudioBuffer or PCM by default. |
| analysis-readiness.js | rhythm/evidence-status.js | P2. General pattern: evidence is not certainty, manual confirmation remains distinct. Not necessary to port key/tuning UI. |

## RhythmCut module map (locators, not copied source)

| Path | Reusable behavior | Port constraints |
|---|---|---|
| services/audioAnalysis.ts | Local beat map, mono downsampling, cached analysis, fallback | P1. Depends on onsets, spectrum, structure, monitoring and worker; isolate needed analysis, avoid telemetry. |
| services/audioService.ts | Decode local audio, shared context and explicit resume | P0. Exclude shuffle/video/vibe dependencies. Respect iOS user activation; no resume on file picker change. |
| services/onsets.ts | Candidate transient timestamps and evidence | P1. Onsets are not guaranteed beats or vocal accents. |
| services/musicGrid.ts | Subdivide observed intervals rather than assuming uniform BPM | P1. Contains SoundCraft MIT adaptation; preserve notice if copying, verify license file. |
| services/musicIntelligence.ts | Bar phase/section energy estimates with fallback | P1. Treat phase as evidence; low-confidence grouping is not verified downbeat. |
| services/beatSlotPacing.ts | Allocate events in musical beat slots, respect locked selections | P1. Reimplement prompt scheduling against generic clock, not ShuffleSegment/video types. Preserve artist choice and turn independence. |
| workers/audioAnalysis.worker.ts, native/audio/src/lib.rs | Off-main-thread features; optional Rust/WASM path with fallback | P2. Worker build, WASM ABI and deployment differ; start with JS and profile first. |
| services/subtitles.ts | Timestamped subtitle interchange | P3. Adapt parsing only if needed; ReaCut MIT attribution required if copied. Not phoneme alignment. |
| services/musicSemantic.ts | Optional local vocal-presence analysis pattern | P3. Not transcription or lyric/rhyme recognition; model download and privacy review required. |

## Integration decisions

1. JonaAudio transport/tap/loop concepts first, then a unified rhythm adapter; do not run both analyzers by default. Compare candidates on a small manually reviewed beat set before selecting a default. Use actual beat times when available and user-confirmed grid otherwise.
2. Beat-slot pacing is a new language-training application of rhythmic event allocation, not a video module dependency. Keep prompt schedule and artist schedule independent.
3. The phonetic graph, cadence constraints and live linguistic recognition are original work. Neither inspected app supplies the full engine.
4. Avoid FFmpeg, video export, camera/vision, server Director, telemetry, unrelated PWA isolation and heavy model bundles. No cloud API required.
5. Before any source import: clear public transfer (#23), pin source file revision/blob, check license/third-party notices, list dependency closure and remove unrelated app coupling; record adapted path, modifications and one local/manual check. Never expose secrets or private assets. If permission uncertain, implement independently from the documented high-level behavior.

## Research record template (append as work proceeds)

Date / researcher / source URL or private path / commit + blob / inspected entry points / what it does / evidence limits / dependency and license notes / destination / copy vs adapt vs independent implementation / issue / local checks actually run / remaining unknowns.

## Outstanding questions

- Device performance on a real phone, tempo ambiguity in drill/Jersey club and bar-phase accuracy remain unmeasured.
- Compare JS vs WASM only after latency/memory measurements; no performance claim yet.
- Loop-wrap scheduling and external instrumental resync need a real cypher check.
- Live mic transcription remains separate research; no audio upload by default.
