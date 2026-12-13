# Studio And Iteration

See `SKILL.md` for the latest checks on editing and downloads.

Use this reference for what happens after the first generation: choosing between takes, extending, restyling, fixing a section, splitting stems, and deciding whether to edit or re-roll. This is workflow guidance to fold into `Suno v6 Notes:` when the user is iterating or preparing a production, not something to dump on every request.

## Index

- 23-29 Two Clips Per Run
- 31-43 Extend
- 45-57 Remix And Cover
- 59-75 Replace Section / Edit / Inpainting
- 77-79 Crop / Trim
- 81-90 Stems
- 92-94 Remaster
- 96-104 What Still Works On Pre-v6 Songs
- 106-112 Download Budget
- 114-127 Edit-vs-Re-roll Decision
- 129-140 Output Note
- 142-152 Studio 2.0: When Text Is Not Enough
- 154-165 Take Comparison And Stopping Rule

## Two Clips Per Run

A standard generation gives you two takes. Listen to both before changing anything. If one gets the performance right, save it and work on the part that needs fixing.

When a prompt is close but not landing, change **one** lever at a time between runs: the prompt, or, when exposed, Weirdness, Style Influence, or Audio Influence (see `references/suno-v6-controls.md` § Troubleshooting).

Set Variety to 0 when comparing exact Style text. Suno documents that Variety can rewrite Styles; its per-model defaults are unverified. Hold the source, model, visible controls, and personalization constant. Generation remains stochastic at 0, so a better single take does not prove the prompt change caused the improvement. Compare both candidates and repeat only when the decision warrants the credit cost.

## Extend

Continues an existing track from a chosen point.

Use for:
- a take that ends too early or fades awkwardly
- adding a bridge, solo, or outro that the original didn't generate
- building a longer arrangement in stages

Tips:
- Feed the continuation only the *new* sections in the lyrics box, with section tags, so the model knows what comes next.
- Keep the Style line consistent with the original take or the seams will be obvious.
- Use `[End]` on the final extension to request closure, then listen for unwanted additions.

## Remix And Cover

Use [Cover](https://help.suno.com/en/articles/2872257) under [Remix/Edit](https://help.suno.com/en/articles/6050497) to try another style while aiming to keep the melody and structure. Check access in the song menu.

Use for:
- "same song, different genre": write a fresh Style line for the target lane (see `references/genre-palettes.md`)
- turning a demo idea into a polished version
- A/B-ing two production directions for the same lyrics

Tips:
- The new Style line does the work here; keep it specific.
- Expect melody to drift somewhat on heavy genre changes; lower Weirdness if it drifts too far, and confirm Variety is at 0 before blaming the Style line.
- Max Mode is aimed at covers that must stay close to the source; suggest it here rather than during prompt calibration.

## Replace Section / Edit / Inpainting

Regenerates a selected span (a verse, a chorus, a few bars) inside an otherwise-finished track.

Use for:
- one weak verse in an otherwise good take
- fixing a mumbled or mispronounced line: rewrite that line simpler, then replace just that section
- swapping a section's energy without re-rolling the song
- removing or replacing a section the model invented

Tips:
- Keep the replacement lyrics' syllable count and line shape close to the original span so the new audio fits the surrounding bars.
- This is the fix for "everything's good except ___": reach for it before regenerating.

For a change to the words alone, try [Edit Lyrics](https://suno.com/release-notes/edit-lyrics) on the web. Open the song’s three-dot menu, or attach the song in Create and look under Remix/Edit. Suno saves a new version and keeps the original. Listen for changes to melody, delivery and arrangement before choosing the new take.

For a change to the performance or instrumentation, describe the section and the change in plain language. See the [v6 FAQ](https://help.suno.com/en/articles/13924481).

## Crop / Trim

Cuts the track to a span: for grabbing a clean loop, a stinger, or removing a bad intro/outro tail. Mention when the user needs a specific length or a loop for game/video use.

## Stems

Splits a finished track into separate audio layers (commonly vocals, drums, bass, other / instrument groups).

Use for:
- handing the track to a DAW for mixing, re-arranging, or scoring to picture
- isolating an instrumental from a vocal take (or vice versa) without re-generating
- replacing one layer with live performance

Mention stems in `Suno v6 Notes` when the user plans to mix individual parts. [Plan access](https://suno.com/pricing) determines which separation tools are available. Pro includes Auto and Split from Mix. Premier and Platinum add [Advanced Split](https://help.suno.com/en/articles/13670529) and Studio. Stems count with the song download.

## Remaster

Creates variations focused on sound and production while retaining the song. The [official Remaster guide](https://help.suno.com/en/articles/8105281) describes Model and Variation strength controls: Subtle, Normal, and High. Start with Subtle for a keeper whose balance or clarity needs refinement; stronger variation may change vocal or musical details. Use section editing for lyric changes.

## What Still Works On Pre-v6 Songs

Suno retired the pre-v6 models for generation, not the songs. Existing tracks stay in the library unchanged and are never modified by any of these operations.

Officially guaranteed on a song made with a retired model, per the [v6 FAQ](https://help.suno.com/en/articles/13924481) and the [Upcoming Changes FAQ](https://help.suno.com/en/articles/13614785): listen, share, Remaster, Cover, Extend, Remix. Each runs on v6, so warn the user that the result can drift from the original character even when the source is untouched.

Suno documents nothing either way about Replace Section, Crop, stems, or the new plain-language editing applied to a pre-v6 song. Say that it is undocumented and suggest a trial rather than promising it works or refusing it.

A v5.5-era recipe cannot be rerun for comparison. When a user misses an old track's sound, treat the old song as the reference and rebuild toward it on v6 rather than claiming the settings can be restored.

## Download Budget

Compare takes in Suno before downloading. Song credits and downloads have separate balances. Check the [plan table](https://suno.com/pricing) and the remaining allowance on the account.

- Free has no monthly download allowance. Accounts created before September 3, 2026 could receive up to seven trial downloads. Newer accounts may receive occasional trials. Check [trial eligibility and Studio exemptions](https://help.suno.com/en/articles/13876865-how-do-downloads-work).
- Pro includes 20 song downloads a month, Premier 60 and Platinum 120. Studio workflows are exempt.
- [Suno counts each song once](https://help.suno.com/en/articles/13926209), including other formats, its stems and repeat downloads. Failed transfers do not count.

## Edit-vs-Re-roll Decision

| Situation | Do this |
| --- | --- |
| One verse/chorus is weak, rest is good | Replace Section |
| Only the words need changing | On web, use Edit Lyrics and compare with the original |
| One line is mumbled / mispronounced | Try a new performance with Replace Section |
| Song ends early or fades wrong | Extend (with `[End]`) |
| Model added verses you did not write | Crop an unwanted tail; edit or remove an internal span. Request closure with `[End]` on future generations. |
| Right song, wrong genre | Cover / Remix with a new Style line |
| Need a loop or specific length | Crop |
| Going to a DAW | Stems |
| Whole vibe is off, structure too | New prompt: change one lever, re-roll |
| Old take, low fidelity, otherwise liked | Remaster |

## Output Note

When iteration matters, add a compact plan to `Suno v6 Notes:`, e.g.:

```text
Suno v6 Notes:
- Generate, keep the stronger of the two takes.
- If the bridge is missing, Extend with the [Bridge]/[Final Chorus] block and [End].
- If V2 mumbles, simplify those lines and Replace Section.
```

Keep it to a few lines. Do not narrate the whole Studio feature set unless the user asks.

## Studio 2.0: When Text Is Not Enough

Suno's [Studio 2.0 announcement](https://suno.com/blog/studio-2), released 2026-08-13, describes MIDI import/recording/editing, MIDI clips as generation prompts, automation, audio effects, and a beta chat bar. Check [current Studio access](https://suno.com/pricing) before recommending it.

- Exact motif or bass rhythm: use a MIDI clip or recorded reference to communicate notes and timing.
- Precise section lift: arrange layers and automate parameters rather than requesting the same change repeatedly in text.
- One instrument needs work: compare stems and edit that part while preserving the useful performance.

Suno's [October 2026 Studio update](https://suno.com/release-notes/more-studio-updates-oct26) added a Clip Info panel that shows a clip's lyrics, style tags, and stem separation. It opens from the right-click menu or from the bottom of the Clip Settings sidebar, and shows what is attached to the clip. Save the original prompt separately for comparison. The same update added fine pitch in semitones and cents, and an auto-stretch setting that decides whether added library or uploaded audio is stretched to the project tempo. Generated clips are unaffected by that setting.

Offer this route when the brief needs it. This skill prepares the musical brief; it does not operate Studio or create a MIDI file unless an available tool is used for that action.

## Take Comparison And Stopping Rule

For iteration requests, agree on the most important two or three listening criteria: hook delivery, intelligibility, groove, identity, ending, or a specific cue. Compare the available takes before changing the prompt.

| Take | Source / Model / Mode | Prompt And Settings | One Change | Heard Result | Keep / Next Step |
| --- | --- | --- | --- | --- | --- |
| A | User's clip or take ID | Exact prompt; visible controls; selected Voice/upload | Baseline | User observation or actual listening note | Keep the strongest section |
| B | Same source and model | Same except the tested variable | Shorter chorus phrasing | Record after listening | Keep, edit, or revert |

Retain the final expanded Style text if My Taste was used. Record Audio Influence only with an audio reference. Text-only review cannot score the rendered mix, pronunciation, or loop boundary; mark these pending if no audio was heard.

For an unspecified iteration budget, propose a baseline comparison and one targeted change, then reassess. Stop when the priority criteria pass or comparisons cease to improve them; use an edit for a local defect. Do not recommend endless paid re-rolls. A user's explicit credit or attempt budget takes precedence.
