# Cadence Trainer: variable-density accent-anchored phrasing (planned, #22)

## Skill

Keep recognizable accent/vowel anchors while changing the syllables, timing and language around them. Artists learn a reusable phonetic-rhythmic structure rather than memorizing a verse.

Separate four things: dictionary lexical stress, artist-performed accent, vowel/phoneme anchor, and rhythmic placement. The same spelling or vowel is not evidence that the same accent was performed. No microphone required for initial drill.

## Data and mechanics

Use CadenceTemplate from architecture. Meter, bars, subdivisionsPerBeat (quarter/eighth/sixteenth initially), anchorSlots (beat/subdivision position, vowel sequence, optional allowed match type), optionalSlots (available spaces, not required syllables), densityMode and assistance level. Build on the confirmed or assumed beat map. Template variants retain the exact anchor slots and vowel identities; vary optional slot density/position between them. Density modes: sparse, dense, variable, free. Density and prompt refresh are independent; a dense delivery need not have rapid prompt changes.

Example: EYE / OH anchors at subdivision indices 4 and 12 of a 16-slot 4/4 bar (illustrative, zero-based). Sparse may offer one intervening optional slot, dense several, variable different counts across bars. All preserve the chosen anchors. Candidate phrases: high note, light show, eyes low, tightrope, psycho; distinguish approximate phrase-vowel alignment from perfect rhyme and actual performance timing. Artist may adapt dialect, stretch syllables, leave rests or ignore suggestion. Later templates may support syncopation, pickups, triplets and other meters, not assumed in first release.

## Session loop

1. Choose instrumental/manual tempo, family and anchor pattern (or pick a template).
2. Select sparse/dense/variable or free-flow; preview anchors with visible beat position.
3. Start solo or two-player. Highlight current slot without requiring eyes on screen continuously. Next template and handoff shown unobtrusively.
4. Lock, skip, repeat, pause or change density at next safe boundary. Optional blackout hides candidates while keeping pulse; artist can restore prompts.
5. After session record self-report and prompt usage, not unobserved vocal quality. Optional live analysis comes later (#11–#12).

## UI and accessibility

Readable mobile grid (quarter grouping, distinguish anchor markers with text as well as color), current and next pattern, large touch targets, keyboard controls, reduced motion, optional metronome. Do not force verse generation. Keep rhyme bank and navigation available; retain artist control.

## Acceptance

- Same template rendered in sparse/dense/variable with invariant anchors.
- Candidate phrase anchor sequence and match type visible; optional syllable slots not falsely scored as actual speech.
- Responsive grid, usable while music plays; lock/skip/repeat and two-person relay work.
- Manual beat and imported beat-map modes; graceful fallback when no downbeat available.
- Real practice feedback and one local/manual smoke pass; no automatic Actions.

Dependencies #7–#8, #17, #20–#21. Progression #9 and session history #10 consume the drill.
