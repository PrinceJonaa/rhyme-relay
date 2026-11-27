# Modular architecture

## Status and boundary

The current implementation is a standalone index.html with curated vocabulary, family selection, timing and two-player state. The following structure is the approved target; none of these new modules is claimed implemented yet. Preserve the runnable baseline while extracting it. No backend, package installation or account required for core features.

## Target structure

```
index.html                 # entry and minimal shell
src/
  audio/                   # local source owner, decode, transport, loops, metronome
  rhythm/                  # canonical beat map, subdivisions, clock, tempo evidence
  phonetics/               # pronunciation index, typed graph, candidate ranking
  cadence/                 # accent anchors, slot templates, density constraints
  training/                # prompt planner, beat-slot policy, progression, drills
  session/                 # artist turns, event log, preferences and local recovery
  workers/                 # cancellable audio/lexicon analysis adapters
  ui/                      # rendering and explicit user interactions
data/                      # versioned lexicon/artifacts, attribution
docs/                      # specs, research ledger, decisions
```

Start with native ES modules and a static server. TypeScript/React or a bundler may be considered if complexity warrants them; neither is required for v0.1. Do not import both existing apps wholesale.

## Dependency direction

```
UI -> session orchestration -> training prompt planner
              |                     | -> phonetics
              |                     | -> cadence -> rhythm (grid types only)
              |                     | -> rhythm (slot policy inputs)
              | -> rhythm clock -> audio transport or manual clock
              | -> session persistence
audio/lexicon analysis -> workers -> versioned evidence -> rhythm/phonetics
optional mic adapter -> timestamped transcript -> anchor candidates
```

Audio/rhythm/phonetics do not import UI, session storage or cloud services. Workers return evidence, not UI decisions. No direct runtime dependency on JonaAudio or RhythmCut. Prefer pure domain functions with injected clock and worker interfaces; no global mutable session state in analysis modules. A shared audio library is a future option, not an early migration requirement.

## Proposed interfaces (language-neutral / TypeScript-like shapes)

```
TransportSnapshot { sourceId, revision, state, positionSec, rate, loopEpoch }
TempoCandidate { bpm, source, score?, evidenceKind, relation? }
BeatMap { revision, durationSec, beatsSec[], barsSec[], sections[],
          meter?, downbeatPhase?, tempoCandidates[], selectedTempo?,
          source, evidenceStatus, manualOverride? }
Section { startSec, endSec, energy?, onsetDensity?, evidenceStatus }
ClockSnapshot { epoch, beatOrdinal, beatFraction, barOrdinal?, positionSec,
                gridRevision, source, state }
RhymeCandidate { text, pronunciationVariants[], matchType,
                 scoreComponents, source, anchorSequence[] }
CadenceTemplate { meter, bars, subdivisionsPerBeat, anchorSlots[],
                  optionalSlots[], densityMode }
PromptEvent { id, epoch, startBeat, endBeat, mode, candidates,
              template?, reasons[], locked }
TurnEvent { id, epoch, startBeat, endBeat, artistId }
SessionEvent { id, epoch, beatOrdinal?, type, payload, source }
```

All seconds use one declared source clock; beats are zero-based within a session epoch and positions strictly ascending. Loop count extends session beat ordinals across wraps. Unknown meter/downbeat is not a confirmed bar. Manual grid may explicitly assume 4/4 and a chosen phase. Distinguish evidence score from calibrated probability. Preserve confirmed settings when new estimates arrive until user accepts a change.

Transport supplies playback position; rhythm derives musical position; training decides prompt intervals; session owns artist handoffs; UI renders only and routes deliberate controls. Pause freezes progression, seek/resync rebases epoch, stale worker results ignored by revision, prompt lock never stops the artist-turn clock. See [beat-slot pacing](beat-slot-pacing.md) for exact transition rules.

## Performance and recovery

Use asynchronous workers for expensive local audio and pronunciation processing. Cache by source identity + analysis version; avoid duplicate PCM copies, bound memory/time, report progress and support cancellation. JS baseline first; use Rust/WASM only when profiling justifies it. Use versioned IndexedDB for local decisions and preferences; no raw PCM or recordings persisted by default. Keep offline core available if audio analysis fails.

Keep microphone/transcription, remote rooms and paid services optional and isolated. Consent and costs precede integration. See [reuse ledger](research/audio-reuse.md) for verified source paths and constraints, [decisions](decisions.md) for rationale.

Implementation: #17–#23, #4–#14.
