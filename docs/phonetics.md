# Phonetic engine specification (planned)

Input: a word, phrase or pronunciation anchor; output: ranked candidate words/phrases and connected sound families.

- Import a pinned CMU Pronouncing Dictionary revision with license and attribution. Retain all pronunciation variants and stress markers (0 unstressed, 1 primary, 2 secondary). English dialects and slang may differ from dictionary entries.
- Perfect rhyme: match phonemes from the final stressed vowel through the end, with a differing onset where appropriate. Do not conflate spelling with sound.
- Assonance: matching vowel or stressed vowel sequence without requiring identical codas. Slant rhyme: a documented phonetic distance, with separate vowel and consonant components.
- Phrase anchors: align stressed vowel sequences across word boundaries, with optional unstressed syllables and timing constraints. Not every matching vowel pair is a perfect multisyllabic rhyme.
- Graph edges: exact, slant, vowel-only, phrase alignment, semantic. Label them visibly and rank by match strength, familiarity, variety and artist preferences. Semantic edges must not masquerade as rhymes.
- Preserve user pronunciation overrides; unknown pronunciation is unknown, not an invented certainty.

Examples: light/fight (exact), light/life (assonance/slant), light/ride/time/shine (shared EYE nucleus, different codas), high note/light show (phrase-level vowel anchors). Dialect matters.

Acceptance: inspect a small fixture locally, verify provenance and variant handling; benchmark lookup on a typical phone before optimizing. No automatic CI. Related: #4–#8.

Integration: phonetics provides ranked candidates and typed vowel/phoneme anchor sequences to cadence and training through the contracts in architecture.md. Do not infer rhythmic placement or actual vocal stress from the dictionary alone. See cadence-trainer.md (#22) and beat-slot-pacing.md (#21). Keep lookup independent from audio transport.
