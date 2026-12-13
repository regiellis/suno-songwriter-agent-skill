# Instrumental And Score

Use this reference for non-lyric or mostly non-lyric tracks: lofi beats, OST cues, game loops, ambient, trailer music, underscore, menu themes, battle themes, meditation music, and background music.

For music tied to picture and to an edit length (anime openings/endings, TV theme songs, idents, trailer cuts, game themes) see also `references/screen-music.md`; this file owns the purely instrumental cue craft, that one owns the screen-specific forms (including vocal ones like anime OP/ED).

## Index

- 21-29 Instrumental Mode Rules
- 31-56 Lofi / Chillhop
- 58-86 OST / Soundtrack Cue
- 88-107 Game Loop
- 109-113 Ambient / Meditation
- 115-133 Trailer / Epic Cue
- 135-143 Idents / Stings / Bumpers
- 145-155 Vocal Chops And Non-Lexical Vocals
- 157-159 Stems And Handoff
- 161-166 Instrumental Output Checks
- 168-180 Example Instrumental Prompts

## Instrumental Mode Rules

- Use `Arrangement:` instead of `Lyrics:`.
- Default to the portable prompt/arrangement package. For a strictly voiceless track, return it folded into one paragraph for the Simple tab with Instrumental on: the prompt, then the cue names in order as a structure sentence, with a loop stated in words. Keep that paragraph inside the box's counter and put it in `Suno v6 Notes:`. See `suno-v6-controls.md`.
- Return `Instrumental Prompt:` as the natural-language sound brief. `Arrangement:` is a planning map, not a guaranteed Suno input field.
- Put `instrumental`, `no lead vocals`, or precise vocal texture instructions inside `Instrumental Prompt:`.
- Write section tags as musical cue directions, not sung lyrics.
- Describe the sound and how it occupies time. Add a motif, pulse, transition, loop or dynamic change only when the piece needs one.
- Use checks only when useful for form, cue clarity, loopability, instrumentation, and vocal-texture consistency.

## Lofi / Chillhop

Instrumental prompt ingredients:
- BPM: 68-88
- groove: dusty drums, swung hats, soft kick, vinyl texture
- harmony: Rhodes, felt piano, jazz guitar, muted keys
- bass: upright bass, soft sub, warm electric bass
- mood: cozy, rainy, late-night, study, reflective
- structure: loopable, subtle A/B variation, no big climax

Section form:

```text
[Intro]
[Theme A]
[Theme B]
[Breakdown]
[Theme A Variation]
[Loop Point]
```

Checklist:
- Can it loop without a hard ending?
- Is the melody simple enough for focus?
- Are transitions subtle?
- Are vocals excluded unless requested?

## OST / Soundtrack Cue

Define the scene function first:
- title screen
- village exploration
- reveal
- chase
- boss battle
- aftermath
- credits
- emotional flashback

Prompt ingredients:
- ensemble: strings, brass, woodwinds, choir, synths, percussion
- motif: short memorable phrase or interval
- arc: mystery to danger, grief to hope, calm to battle
- dynamics: sparse intro, swelling development, full climax, soft resolution
- cinematic texture: orchestral, hybrid, chiptune, ambient, post-rock

Section form:

```text
[Intro]
[Theme A]
[Development]
[Climax]
[Resolution]
[Outro]
```

## Game Loop

Game loops need clear repeat points and usually avoid big final endings.

Section form:

```text
[Intro]
[Loop A]
[Loop B]
[Intensity Layer]
[Breakdown]
[Loop Return]
```

Rules:
- Make `[Loop Return]` explicit.
- Avoid a final cadence unless the user asks for a stinger.
- Keep melody memorable but not fatiguing.
- Use layers for intensity rather than totally new sections.

## Ambient / Meditation

Choose what holds attention. A sustained band of air can stay still. Two nearby pitches can produce a shifting beat. A field recording can carry a single distant event. Preserve the requested level of activity.

For stasis, one cue such as `[Continuous texture]` can cover the entire arrangement. Describe what is sounding at the cut. For drift, name the property that changes and the ones that stay fixed. For meditation, check attacks for interruptions. Use `experimental-composition.md` for discontinuity, timed processes and long spans.

## Trailer / Epic Cue

Prompt ingredients:
- tempo: 90-140 depending on action level
- percussion: taiko, toms, hybrid impacts
- harmony: low strings, brass, choir, synth pulses
- arc: tension bed, build, drop, climax, button ending

Section form:

```text
[Tension Intro]
[Pulse Build]
[Break]
[Full Climax]
[Final Hit]
```

For the screen-specific three-beat trailer structure (setup → turn/braam → action build → climax → button), teaser vs full-trailer length, and when a licensed vocal song goes over the cut instead, see `references/screen-music.md` § Trailer Cuts.

## Idents / Stings / Bumpers

3-15 seconds: channel idents, logo audio, segment bumpers, app sounds. One motif, one gesture, a clean resolution or a clean loop. Treat as a micro-cue: describe the single sound idea, name the exact length, and end with `[End]` (or mark `[Loop Point]` if it must loop).

```text
[Logo Hit]
[Resolve]
[End]
```

## Vocal Chops And Non-Lexical Vocals

A mostly instrumental brief may still request human voice as texture. Many tracks want wordless vocals as texture: chopped/pitched samples, choir "aahs", "oohs", "la la" hooks, chants, hums, breaths.

If the user wants these, choose a vocal-enabled workflow rather than assuming the Simple tab's Instrumental switch will preserve them:
- Do **not** put a blanket `no vocals` in the instrumental prompt: that fights the request.
- Describe the wordless vocal in `Instrumental Prompt:`: `ethereal vocal chops`, `wordless choir aahs`, `chanted "hey" hook`, `breathy hums`.
- In `Arrangement:`, mark where they enter: `[Theme B] add chopped vocal stabs over the groove`, `[Climax] full wordless choir`.
- If you need actual syllables sung, put them in `Lyrics:` with section tags and keep them non-lexical (`Ooh, ah, na na na`), and say so in `Suno v6 Notes:`.

If the user wants nothing vocal at all, say `instrumental, no lead vocals, no choir, no vocal chops, no chants` in `Instrumental Prompt:`.

## Stems And Handoff

When the instrumental is headed for a DAW, a video edit, or layering with live performance, mention stems in `Suno v6 Notes:` (e.g. `Plan: generate, pick take, split stems, score to picture`). For loops and stingers, note that Crop can trim the take to length. See `references/studio-and-iteration.md` for the full post-generation workflow.

## Instrumental Output Checks

- Does the sound brief match the arrangement and the vocal limits?
- Can the listener follow the intended pulse, sustained sound or change?
- Is the ending, loop or deliberate interruption clear?
- Are exact timing and joins marked for listening when relevant?

## Example Instrumental Prompts

```text
instrumental lofi chillhop study beat, relaxed 78 BPM, dusty drums, mellow Rhodes, soft upright bass, vinyl texture, loopable, no lead vocals
```

```text
instrumental orchestral fantasy OST cue, 92 BPM, strings, harp, low brass, taiko swells, mysterious village-to-battle arc, no lead vocals
```

```text
instrumental dark ambient drone, slow 55 BPM pulse, evolving pads, bowed textures, distant bells, slow tension build, no drums, no lead vocals
```
