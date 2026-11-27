# Beat-slot pacing (planned, #21)

## Intent

Apply the musical-time event allocation principle to freestyle training. The system chooses when to expose optional rhyme directions, not what the artist must rap. Fixed is the default; adaptive is opt-in. Artist handoffs are separate from prompts.

## Inputs and policies

- Canonical ClockSnapshot and BeatMap from rhythm/ (see architecture). Loaded track uses audio transport; external track uses monotonic clock, confirmed BPM and manual phase.
- Confirmed meter or explicit user assumption (4/4 default); actual beat timestamps/subdivisions when available.
- Artist turn length (1/2/4/8/16 bars), prompt interval (beats or bars), pacing mode (fixed/adaptive), difficulty/density (independent), family lock, skip/repeat, optional section energy/onsets.
- Output: deterministic PromptEvents and TurnEvents with unique IDs, start/end beat ordinals and reason codes. Candidate generation is separate and prefetches the next prompt.

## Scheduling contract

Use an epoch + monotonic beat ordinal. Derive beat intervals from adjacent observed timestamps or manual 60/BPM; interpolate subdivisions only inside the current interval. Do not pretend constant BPM when detected beats vary. If no confirmed downbeat, explicitly show assumed bar phase and allow resync.

Fixed policy: prompt cadence is exactly selected interval; turns use their own bar duration. Adaptive policy: recommend bounded changes (initial default 4-bar base, low energy 8 bars, high energy 2 bars, medium 4; clamp to selected range). Energy alone does not determine lyric syllable density. Apply a new policy only at an eligible prompt boundary, preferably confirmed section/bar boundary; do not interrupt current prompt or retroactively change a turn. If evidence unavailable/weak, fixed fallback. Preview next family and countdown.

At a boundary, choose next event from absolute beat index, never accumulate interval drift from UI callbacks. Rendering can poll clock but must not own timing. On pause retain position. On loop wrap increment loopEpoch and keep session ordinal continuous. On seek or manual resync start a new event epoch from current position, retain artist unless explicit reset, invalidate stale prompt schedule. On suspended tab resume, derive current active slot and do not replay missed events or generate a burst. Deduplicate IDs. On family lock retain current family but allow scheduled turn handoffs; skip changes prompt immediately without changing turn or resetting canonical transport. Stop invalidates pending work.

## Example

In 4/4 with four-bar turns, turn boundaries are beats 0,16,32,48. Fixed 2-bar prompts change at 0,8,16,24,32... Independent schedules. At a high-energy section, opt-in adaptive prompts may shorten from four to two bars at next eligible boundary; artist turns remain unchanged. At loop wrap, beat ordinal continues rather than restarting the artist at 1.

## UI

Large current family and prompt words; next family/artist; bar + beat count, pacing badge, reason (e.g. fixed / section cue / manual override), lock/next/pause, fixed/adaptive toggle, resync. No mandatory density changes. Avoid flashing distractors or intrusive modal controls while rapping.

## Minimal acceptance

- Manual grid at known BPM, imported variable beat timestamps and an ambiguous/missing phase fallback.
- 4/8/16-bar loops, two-player handoffs, prompt intervals independent, no duplicate events on pause/seek/wrap/background resume.
- Locked family survives turn switch; skip and repeat do not disturb playback.
- Adaptive changes bounded at eligible boundaries, fixed mode unaffected; no misleading automatic accuracy claims.
- Real two-artist trial; capture friction (#3), no recordings required. Use one local/manual smoke pass, no automatic Actions.

Dependencies: #2 #17–#20, #7/#8 for expanded candidates. Cadence Trainer #22 consumes the same grid.
