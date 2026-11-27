# Architecture

## Current implementation
Standalone index.html contains presentation, curated word/phrase families, timing and interaction state. No backend or remote services are needed to run the prototype.

## Proposed modular architecture
```
UI / session controls
    -> Session controller + beat clock
    -> Prompt planner -> Phonetic graph -> offline pronunciation index
    -> Local preference/history store
Optional opt-in audio -> timestamped transcript -> anchor candidates -> prompt planner
```
Keep the phonetic engine deterministic, independent of UI and network. Extract modules when the dictionary work warrants it; TypeScript and React are candidate choices, not mandatory. Store compact versioned data locally (IndexedDB candidate). Use a monotonic clock with user resync; BPM does not automatically detect an external beat. Web Audio can later provide an optional metronome.

Represent word, pronunciation, syllable/stress sequence, phrase and typed graph edge separately. Preserve pronunciation variants and provenance. A ranking result should include match type, score components, source and candidate text. Semantic relationships are distinct from phonetic ones.

Optional cloud multiplayer and transcription adapters must not be dependencies of the core. No recording or upload by default. Costs, credentials and consent need explicit decisions before integration.

See #4–#8, #11–#14.
