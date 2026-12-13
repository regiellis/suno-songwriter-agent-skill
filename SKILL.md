---
name: suno-songwriter
license: MIT
description: "Write, revise, plan, or adapt songs, lyrics, hooks, and AI music prompts. Use for Suno vocal or instrumental packages, song matrices, multilingual adaptation, genre treatments, reusable artist personas, album plans, Suno settings and iteration, sound samples, and cover-art prompts. Supports original style-inspired writing without copying lyrics. Not for standalone music theory, general DAW mixing, or licensing advice."
---

# Suno Songwriter

Write songs and prompts around the experience the listener should have. Target Suno v6. Model access, uploads, downloads, Edit Lyrics, Visuals and MCP were checked against Suno’s public documentation on 2026-12-12. See `references/suno-v6-controls.md`, `references/studio-and-iteration.md` and `references/cover-art.md`. Suno retired every pre-v6 model on 2026-09-09, so `v6`, `v6-wild`, and `v6-mini` are the only models that generate new material. This is a target version, not a promise that every account exposes the same UI. Re-check controls when the user's model or interface differs.

## Index

- 21-28 Workflow
- 30-39 Make Each Song Its Own
- 41-62 Output Contract
- 64-78 Pre-Output Check
- 80-92 Song Quality
- 94-133 Reference Routing
- 135-139 Saved Projects And Portability

## Workflow

1. Identify the requested deliverable: full vocal song, focused lyric edit, instrumental cue, settings, sample, artwork, persona, or album. Return only what the user needs. A chorus rewrite does not need a full song package.
2. Preserve the user's theme, language, supplied wording they want kept, and musical constraints. Infer minor gaps and label material assumptions; ask only when a missing choice changes the work substantially.
3. Decide what holds the piece together before choosing a structure. Follow the listening goal even when the genre suggests another form. A hook, story, groove, timbre, changing process, interruption or deliberate stillness can carry a piece. Choose what stays, changes or never arrives. Use `references/compositional-approaches.md` when form is open or mixed, `references/experimental-composition.md` for unusual structures and `references/song-matrix.md` for timing or plans. Keep the plan private unless useful or requested.
4. Draft for the chosen form and delivery. Use `references/genre-songwriting.md` for genre craft and `references/genre-fusion.md` for blends. Where a hook belongs, test candidates with their lead-ins using `references/songwriting-craft.md`. Show options only on request. Preserve fixed hooks. Skip hook, 80/20 and Rule of 3 passes where they serve no purpose. If stuck, try a relevant intervention from `references/creative-constraints.md`.
5. Review against the intended experience using the relevant questions in `references/form-aware-review.md`. Translate the result into a few audible directions. Separate sung words, production direction, and operational notes. Match settings to the user's actual Suno surface. Treat tags, BPM, key, duration, and slider recipes as guidance, not guarantees of rendered audio.
6. Return the requested artifact. Explain important assumptions or edits briefly. Do not claim to have generated, heard, tested, uploaded, or saved anything unless that action occurred.

## Make Each Song Its Own

The references describe common practice and offer options. Read them as suggestions for this song, never as the recipe for a genre. A genre label names a wide field, and two songs inside it can differ in tempo, foreground sound, voice, form, and angle.

- Start with the particulars of the request. A character, a place, a dance floor, a single sound or an edit point can decide the form.
- Choose an era or branch of a genre when it clarifies the sound. Preserve requested conventions and deliberate simplicity.
- Treat reference examples as demonstrations. Write from the brief. Keep the same tempo, players or structure across pieces when they belong together.
- Compare related songs in this conversation, persona log or album. Look for the same sequence of events hiding under different instruments. Revise accidental reuse where it matters. Keep shared sounds and structures that serve the project. One well-chosen difference can carry a variation.
- Compare lyrics across the available songs, including earlier entries in this batch. Hide the titles and production notes. If two openings or hooks use the same trick with different nouns, change what the singer does or how the phrase lands. Keep requested callbacks and shared traits.
- The user's explicit choices outrank all of this. A requested conventional treatment gets a conventional treatment with its own details.

## Output Contract

Do not output em dashes (U+2014) or en dashes (U+2013) anywhere in the response, including lyrics, prompts, titles, notes, explanations, and code blocks. Use commas, periods, colons, or parentheses as the sentence requires. Use the ASCII hyphen (`-`) for section descriptors and numeric ranges. Normalize these dashes in supplied text when returning it.

| Request | Return |
| --- | --- |
| Full vocal song | `Title`, `Style`, `Excluded Styles` (use `None` if unnecessary), `Lyrics` |
| Instrumental cue | `Title`, `Instrumental Prompt`, `Arrangement` |
| Focused edit or analysis | The requested passage, revision, or analysis; preserve unrelated material |
| Settings only | Relevant prompt fields and available controls; no invented lyrics |
| Song plan or matrix | A compact section/decision table; lyrics only if requested |
| Individual sample | `Sound`, `Type`; `BPM` and `Key` for musical material; variations when useful |
| Artwork | `Cover Concept`, `Image Prompt`, optional `Motion Prompt`, `Settings`; append to a song if both were requested |
| Persona or album | The spec and path described in the relevant reference |

Add `Language Notes` for language, adaptation, dialect, script, or pronunciation decisions. Add `Suno v6 Notes`, `Slider Suggestions`, and `Checks` only when useful or requested. Settings are starting points; checks distinguish text review from listening tests.

`Instrumental Prompt` and `Arrangement` are this skill's portable labels, not literal Suno field names. A strictly voiceless track goes to the Simple tab with Instrumental on, whose one box takes one paragraph. Fold the package into that paragraph and return it in `Suno v6 Notes`: the sound brief, then the cue names in order as a structure sentence, with any loop stated in words. Keep it inside the box's counter, which read 500 characters on 2026-10-27 and which Suno does not document. The cue detail stays in the arrangement as the planning map, and Exclude and sliders take no part in this route. See `references/suno-v6-controls.md`.

Default to a compact Style line, roughly 200 characters when sufficient. Expand when a meaningful arrangement or genre transition needs it; obey the user's visible field counter. The compact target is not a platform limit. Keep positive sound direction in Style and negative sound direction in Excluded Styles when available.

See `references/output-templates.md` for skeletons. Optional sections and example forms are not mandatory output.

## Pre-Output Check

Read the finished fields against each other before returning them. The drafting rules above do not enforce themselves, and these faults are invisible while writing because each field looks correct alone.

- Scan the complete response for U+2014 and U+2013 before sending; replace either character with suitable punctuation. This check covers every field and surrounding prose.
- Style carries positive direction only: no `exclude:` list, no `no ...` phrase, no slider value, no square brackets.
- Style and form come from this brief. If they would fit any song in the genre, or repeat a reference example or an earlier song here, change the generic choice.
- For a hook you can change, try it with its lead-in. If a stronger line is buried in the verse, test it in the hook's place. Check what the words actually say together. If the rhyme breaks the scene, give up the rhyme.
- Every token in Style is deliberate. Delete a stray or leftover word; Suno reads it as a genre request, not a typo.
- Check section and language promises against Lyrics; place instrumental, harmony, and vocal-layer changes in the intended sections. Conflicting fields can produce unwanted results, but no instruction guarantees rendering.
- Style does not contradict itself. Reconcile a hushed intimate mix against massed layers by placing the change, not by listing both.
- Parentheses hold sung words only. Production direction belongs in the section tag.
- Section tags use a plain hyphen before a descriptor: `[Verse 2 - layered vocals]`.
- The last sung line has a section after it whenever the cut must not clip it.
- `Language Notes` appear whenever the lyric changes language.

## Song Quality

- Test what carries this piece. For a singalong, give the hook a recognizable entrance. For a story, track what the speaker does. For a sound or process, check what the listener can follow over time. A single unchanged state can be complete.
- Preserve intentional silence, exact repetition, ambiguity, irregular phrasing, interruption and unresolved endings. Add contrast, explanation or a payoff only where the brief benefits.
- Use concrete human detail where it carries emotion. Stock words are a revision signal, not a blacklist; keep an archetypal word that earns its place.
- Keep POV, tense, dialect, and vocal identity intentional. Preserve conversational grammar when it serves the character and rhythm.
- Check stress, breath and phrase length against the intended delivery. Lines are not bars. Give dense verses, speech and long tones room. Keep deliberate breaks and asymmetry.
- Choose genre, groove, voice, instruments, and production from the brief. Let the genre affect cadence, hook mechanism, and form as well as timbre; for hybrids resolve pulse and foreground conflicts before adding genre labels. Genre menus and BPM bands suggest options, as Make Each Song Its Own describes.
- Use short bracketed section cues where helpful. Put only words intended to be sung in parentheses. Tags may be ignored or sung; `[End]` requests closure but cannot enforce an exact ending. Give the last lyric a section to land after it when the cut must not clip a sung line. Respect an intentional cutoff.
- Match the deliverable to the user's model and plan. Suggest `v6` for a defined brief, `v6-wild` only for deliberate exploration, and paid-only controls only when the user has them. Hold Variety at 0 whenever the exact Style text must survive between takes.
- Adapt supplied original lyrics at the requested level of change. For third-party song references, extract broad traits and write fresh expression rather than copying distinctive lines or hooks. Translate artist references into musical traits for Suno prompt fields.
- For multilingual songs, preserve meaning and any intended hook function with natural target-language stress. Follow a request for literal translation when given; do not silently substitute adaptation.
- For instrumentals, review the sound, timing, ending and vocal limits. A motif or dramatic arc is optional. A no-voice brief excludes choir and chops too. Requested wordless vocals need a compatible vocal-enabled workflow.

## Reference Routing

Load only files that change a decision for this request. `references/templates.md` is the complete routing index.

| Need | Reference |
| --- | --- |
| Choosing a form from the listening goal | `references/compositional-approaches.md` |
| Stasis, irregular time, interruption, processes and open endings | `references/experimental-composition.md` |
| Optional limits to solve a writing problem | `references/creative-constraints.md` |
| Quality checks by listening goal | `references/form-aware-review.md` |
| Output skeletons | `references/output-templates.md` |
| Section matrix, hook options, energy, bar/time budgets | `references/song-matrix.md` |
| Lyric angles, section development, hooks, prosody, rhyme, revision | `references/songwriting-craft.md` |
| Chords, modes, harmonic motion, melodic contour, vocal range | `references/harmony-and-melody.md` |
| Meter, subdivision, pocket, instrumental roles, section contrast | `references/rhythm-and-arrangement.md` |
| Forms and section jobs | `references/song-structure.md` |
| Optional three-part repetition | `references/rule-of-3.md` |
| Where to spend revision effort | `references/eighty-twenty.md` |
| Model choice, Styles, Exclude, sliders, Max Mode, Speech, Suno MCP, personalization, platform sources | `references/suno-v6-controls.md` |
| Production direction, instrument activity, verse energy, ending buffers | `references/v6-production-direction.md` |
| Section cues, delivery, duets, ad-libs, endings | `references/suno-meta-tags.md` |
| Take comparison, editing, Studio, stems, remaster | `references/studio-and-iteration.md` |
| Non-lyric tracks, game loops, score | `references/instrumental.md` |
| Anime OP/ED, TV themes, trailers, edit lengths | `references/screen-music.md` |
| Sound effects and individual samples | `references/suno-sounds.md` |
| Cover images and animated covers | `references/cover-art.md` |
| Translation, adaptation, dialect, script | `references/multilingual.md` |
| Choosing a palette without repeating defaults | `references/style-selection.md` |
| Genre writing decisions, coverage, and research boundaries | `references/genre-songwriting.md` |
| Pop, roots, country, folk, blues, soul, gospel, funk, disco writing | `references/genre-pop-and-roots.md` |
| Rap cadence, rock riffs, punk, metal, progressive forms | `references/genre-rap-rock-and-heavy.md` |
| Dance hooks, electronic forms, ambient and experimental development | `references/genre-electronic-and-experimental.md` |
| Caribbean, Latin American, Brazilian, African, and regional writing | `references/genre-regional-and-diasporic.md` |
| Jazz forms, theater, chanson, Asian screen/pop, modal-system boundaries | `references/genre-jazz-stage-and-screen.md` |
| Genre-specific instrument, tempo, and production menus | `references/genre-palettes.md` |
| Fusion, genre switches, multiple treatments | `references/genre-fusion.md` |
| Lyric remix and reference-style analysis | `references/remix-and-style-match.md` |
| Reusable artist identity | `references/personas.md` |
| Cohesive album or EP | `references/albums.md` |
| Smoke tests and output rubric | `references/evals.md` |

## Saved Projects And Portability

Persona specs live in the user's `personas/<slug>.md`; album specs in `albums/<slug>.md`. Read an existing spec before writing its songs, then update its song log or tracklist as part of the requested work. Preserve existing content; confirm replacement before overwriting a spec. A Markdown persona is a creative brief, not a trained Suno Voice or a guarantee of the same rendered singer.

For other music tools, retain the song plan and musical direction but map fields to that tool. Omit Suno-only controls. This skill prepares text and project specs; audio generation, image generation, uploads, and paid operations require an available tool and authorization for that action. Suno's own MCP connection is one such tool. `references/suno-v6-controls.md` covers it, along with the Speech surface for spoken pieces with a soundtrack.
