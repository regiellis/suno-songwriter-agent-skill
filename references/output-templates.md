# Output Templates

Apply the punctuation rule to every filled template and surrounding explanation: no em dashes (U+2014) or en dashes (U+2013). Use sentence punctuation where needed and ASCII hyphens for section descriptors and numeric ranges. Check the whole response before sending.

Use these templates as starting points. Keep final outputs focused on the user's request rather than dumping every field when it is not needed.

Choose the form before filling fields. Replace the entire example section chain with the material the piece needs. A single uninterrupted texture may use one arrangement cue. A continuous vocal can follow breaths without a refrain. Keep the same field labels.

## Index

- 19-29 Core Suno v6 Style Template
- 31-77 Vocal Song Output Skeleton
- 79-118 Groove-Narrative Vocal Skeleton
- 120-140 Instrumental Output Skeleton
- 142-183 Multilingual Output Skeleton
- 185-196 Quick Vocal Prompt Pattern
- 198-207 Quick Instrumental Prompt Pattern

## Core Suno v6 Style Template

```text
[genre/subgenre], [mood], [tempo or BPM], [vocal style or instrumental ensemble], [instruments], [production feel], [theme or cue function]
```

Example:

```text
<chosen genre/subgenre>, <specific mood>, <BPM>, <vocal identity or instrumental ensemble>, <2-4 key instruments>, <production feel>, <song theme or cue function>
```

## Vocal Song Output Skeleton

This example uses a chorus. A continuous text can go directly under `Lyrics:` with only the delivery cues it needs.

```text
Title: <short title>

Style: <genre, mood, BPM, vocal style, instruments, production, theme; compact by default; expand if needed>

Excluded Styles: <unwanted genres, instruments, vocal traits, moods, or production traits; use None if not needed>

Language Notes: <include only for non-English, bilingual, translated, dialect, script, or pronunciation-sensitive requests>

Lyrics:
[Intro - <short delivery/texture descriptor>]
...

[Verse 1 - <delivery descriptor if useful>]
...

[Pre-Chorus - <build descriptor if useful>]
...

[Chorus - <energy descriptor if useful>]
...

[Verse 2]
...

[Bridge - <contrast descriptor if useful>]
...

[Final Chorus]
...

[Outro]
...

Suno v6 Notes:
- <only include if useful>

Slider Suggestions:
- <include only when useful or requested; model, Weirdness and Style Influence ranges, and Variety 0 in the Advanced tab when the exact Style text must survive between takes>

Checks:
- <include only when useful or requested; keep compact>
```

## Groove-Narrative Vocal Skeleton

Use this when the song is carried by R&B/neo-soul/jazz-hop pocket, spoken-sung storytelling, city-life vignettes, or environmental sound design.

```text
Title: <short title>

Style: <genre, groove, BPM, vocal setup, instruments, production, scene/theme; compact by default; expand if needed>

Excluded Styles: <unwanted genres, vocal traits, instruments, production traits; use None if not needed>

Lyrics:
[Intro - <bars/texture/environment/groove cue>]
<optional non-lyrical cue>
[<vocalist cue if useful>]

[Verse 1]
[<vocalist>]
<8-16 lines; couplet-driven, rhythmic, concrete scene movement>

[Chorus - <delivery/energy cue>]
[<vocalist>]
<words for the response, sized to its rhythm>
(<backing vocal cue if useful>)

[Verse 2]
...

[Bridge - <arrangement drop/build cue>]
[<spoken or sung cue>]
...

[Final Chorus - <fuller instrumentation cue>]
...

[Outro - <fade/spoken/environment cue>]
...

[End or Fade Out]
```

## Instrumental Output Skeleton

Keep the portable labels. Use the cues the piece needs. For a voiceless track, turn the sound and arrangement into one paragraph for Simple with Instrumental on. Put that paragraph in Suno v6 Notes.

```text
Title: <short title>

Instrumental Prompt: <paste-ready natural-language prompt; genre/mood/BPM/instruments/production/cue function/vocal texture; opens the Simple paragraph>

Arrangement:
[<cue for a whole span or the first event>]
<what plays, what holds and any change or cut>
<add cues only for further events or a loop the piece actually needs>

Suno v6 Notes:
- Simple paste (Instrumental on): <Instrumental Prompt as one line>. Structure: <cue names in order, then loop back to a cue or end>. <inside the box's counter, 500 characters when read on 2026-10-27>
- <other notes only if useful>

Checks:
- <include only when useful or requested; instrumental prompt, arrangement form, intended continuity, changes, ending or loop, instrumentation consistency, vocal-texture consistency>
```

## Multilingual Output Skeleton

```text
Title: <title in target language, with English gloss if helpful>

Style: <genre, target-language vocal, mood, BPM, instruments, production, theme; compact by default; expand if needed>

Excluded Styles: <unwanted language drift, vocal traits, genres, instruments, or production traits>

Language Notes: <language, dialect/region, native script vs romanization, adaptation choices, pronunciation notes>

Lyrics:
[Intro]
...

[Verse 1]
...

[Pre-Chorus]
...

[Chorus]
...

[Verse 2]
...

[Bridge]
...

[Final Chorus]
...

Suno v6 Notes:
- <only include if useful>

Slider Suggestions:
- <include only when useful or requested; model, Weirdness and Style Influence ranges, and Variety 0 in the Advanced tab when the exact Style text must survive between takes>

Checks:
- <include only when useful or requested; structure, singable phrase length, hook clarity if relevant, language/dialect fit, natural stress and vowel flow, field separation>
```

## Quick Vocal Prompt Pattern

```text
Use $suno-songwriter to write a <genre> song about <theme>.
Mood: <mood>.
Vocal: <vocal identity or trained Voice>.
Language: <language, dialect/region, script preference>.
Include these details: <detail 1>, <detail 2>.
Avoid in lyrics: <words or themes>.
Exclude from sound: <genres, instruments, vocal traits, moods, or production choices>.
Return title, Suno v6 style line, excluded styles, section-tagged lyrics, and any useful notes, slider suggestions, or checks.
```

## Quick Instrumental Prompt Pattern

```text
Use $suno-songwriter to create a Suno v6 instrumental <lofi beat / OST cue / ambient track / game loop>.
Mood: <mood>.
Use: <instruments, tempo, production texture>.
Scene or use case: <study loop, boss battle, title screen, sad film cue, menu music>.
Exclude from sound: <vocals, genres, instruments, moods, or production choices>.
Return title, instrumental prompt, arrangement, and any useful notes or checks.
```
