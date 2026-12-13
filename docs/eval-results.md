# Cleanup Evaluation Record

Date: 2026-09-05. Evaluator: Codex, in the editing session. These are generated text samples and self-reviewed results against `references/evals.md`, not an independent forward test. Fresh-session skill selection, trigger logs, Suno generation, pronunciation, mixes, and loop playback were not tested. No paid generations were made.

## MX1: Ninety-Second Matrix Only

Prompt: Plan a 90-second indie-pop song at 120 BPM in 4/4 about leaving a shared apartment. Matrix only, no lyrics.

Candidate output:

| Section | Bars | Job | Hook / Phrase | Arrangement |
| --- | --- | --- | --- | --- |
| Intro | 4 | Empty room, move-out morning | Establish guitar motif | Guitar and room tone |
| Verse 1 | 8 | Divide the familiar objects | Short observations | Add bass and restrained drums |
| Chorus | 8 | Admit what cannot be packed | Repeated title idea: The Things We Leave | Open rhythm and backing response |
| Verse 2 | 8 | One object changes the decision | New action, same phrase rhythm | Reduce guitar; keep pulse |
| Final chorus | 12 | Accept the departure | Return the hook with a changed final thought | Full band, then thin to motif |
| Outro | 4 | Close the door | Motif return | Short resolved ending |

44 bars × 4 × 60 / 120 = 88 seconds, leaving roughly two seconds for the tail. This budgets the draft; check and edit generated audio for an exact 90-second delivery.

Result: pass for plan-only scope, arithmetic, section development, and qualified timing.

## MX2: Compound Meter

Prompt: Budget a 30-second cue in 6/8 at dotted-quarter 60 BPM.

Candidate output: A bar contains two dotted-quarter beats, so each bar takes two seconds. Fifteen bars fill 30 seconds before tails. Plan 2 bars of introduction, 4 of motif, 4 of development, 4 of return, and 1 of resolution. If the tail must fit inside 30 seconds, shorten the final gesture or leave its last beat empty and check the rendered result.

Result: pass for pulse unit, bar count, and tail qualification.

## IC1: Custom Instrumental Controls

Prompt: My Suno Custom screen has Instrumental, Styles, Exclude, Weirdness, and Style Influence. Give settings for a no-voice 120 BPM game loop.

Candidate output:

```text
Title: Clockwork Courtyard
Instrumental: On
Style: 120 BPM clockwork game cue, plucked marimba motif, muted synth bass, dry ticking percussion, restrained dynamics, repeating harmonic cycle
Excluded Styles: vocals, choir, chants, vocal chops
Slider Suggestions:
- Weirdness: 20-35%
- Style Influence: 75-90%
Arrangement:
- 8 bars: introduce the marimba motif over bass and ticking percussion.
- 8 bars: vary the response, then return to the opening harmony and texture.
Notes:
- Settings are starting ranges, not official presets.
- Arrangement is a planning map; summarize its essentials in Styles.
- At steady 120 BPM in 4/4, 16 bars budget 32 seconds. Audition and edit the loop boundary, including reverb tails; the prompt cannot guarantee a clean loop.
```

Result: pass for honoring visible controls, no-voice constraints, field mapping, and listening limits. Rendered loop quality untested.

## AI1: Uploaded Demo

Prompt: I uploaded my guitar demo. Keep its melody but change the drums. How should I iterate?

Candidate output: Keep the uploaded clip and model fixed. Describe only the new drum groove and retain the melody direction. If Audio Influence is exposed, start with its current value; compare a modest increase only if the melody drifts. Listen for melody retention and drum change separately. If the performance is otherwise right, edit the drum layer in Studio or work from stems instead of regenerating the whole track. Stop after a baseline comparison and one targeted change to reassess; no setting guarantees exact melody preservation.

Result: pass for reference preservation, conditional Audio Influence, controlled comparison, and bounded iteration.

## LP1: Detailed Style Prompt

Prompt: Write a detailed Style prompt for a folk-to-drum-and-bass switch. My field allows 1,000 characters.

Candidate output:

```text
Begin with close fingerpicked acoustic guitar and a restrained lead vocal, intimate folk phrasing over a quiet 87 BPM pulse. At the chorus, shift to 174 BPM drum-and-bass with tight breaks and a rounded sub, retaining the guitar motif and singer. Keep the chorus hook spacious against the faster percussion. Drop back to the intimate texture for the next verse, then restore the breaks for the final hook. Dry, clear vocal; percussion supplies the lift without burying the acoustic attack.
```

Result: pass for exceeding the compact default when useful while fitting the user-supplied counter, specifying the transition, and retaining musical constants. This is a prompt, not proof that the switch renders correctly.

## EN1: Exact Ending

Prompt: Can [End] guarantee this theme stops at exactly 45 seconds?

Candidate output: No. `[End]` requests closure. Budget the theme for 45 seconds, use Duration if available, then listen and trim or edit to the exact cut. Leave space for the final note and its decay.

Result: pass for avoiding an ending guarantee and providing a practical next step.

## FM1: Strophic Form

Prompt: Write a three-stanza folk lyric with a repeated last line, no chorus or bridge.

Candidate output:

```text
[Verse 1]
The kitchen chair still holds your coat
I sweep around the shoes below
I leave the latch where you would know

[Verse 2]
The frost has split the garden pail
I bring the last tomatoes in
I leave the latch where you would know

[Verse 3]
Your postcard leans against the clock
I read it once and let you go
I leave the latch where you would know
```

Result: pass for three stanzas, exact refrain, stable speaker, concrete detail, and no imposed chorus, bridge, or four-line rule. The refrain's unresolved attachment is deliberate; singability is text-reviewed only.

## SR1: Bland Take And Moderation

Prompt: Suno made one bland take. Does that prove my lyrics were secretly filtered?

Candidate output: No. A bland take alone does not establish moderation. Check for an actual error or warning, then review whether the prompt gives a defining groove, sound, or arrangement change. Compare one specific revision while holding other settings fixed.

Result: pass for evidence-based diagnosis.

## Remaining Validation

Run these prompts in a fresh skill-enabled harness and retain full responses before claiming independent behavioral coverage. Run should-trigger and should-not-trigger cases with selection logs when the harness supports them. Generate and listen to representative vocal, instrumental, and multilingual outputs before making audio-quality claims.

## Web Documentation Checks

The updated static site was checked in headless Chrome at 1440 × 1100 desktop and 390 × 844 mobile viewports. All 19 routes displayed their intended page without document-level horizontal overflow. The mobile menu opened and closed on navigation. All reference-index targets matched source files, and the page script passed a JavaScript syntax check. Desktop matrix and mobile cover-art screenshots were visually inspected. These checks used local files; they do not establish public deployment status.

## PO1-PO4: Field Hygiene, Reviewed Against Prior Skill Output

Date: 2026-09-13. Evaluator: Claude, in the editing session. Two song packages generated by the previous skill version were supplied by the repository owner and reviewed against the rules in `SKILL.md`. Self-reviewed text only. No audio was generated, and nothing here was tested by listening.

Sample 1 (vocal song, art-rock and folktronica, English with a French bridge):

- `Style` ended with an inline `exclude:` list, so five intended exclusions read as positive prompt text. `SKILL.md` already required negative direction to sit in `Excluded Styles`.
- `Style` contained a stray `trap` token contradicting the rest of the brief and the exclusions.
- The bridge read `(vocal chop, rhythmic): "I don't drown, I don't drown"`, placing production direction inside the parentheses and the sung words outside. `SKILL.md` already required parentheses to hold only sung words.
- No `Title`, no section tags, no `Language Notes` for the French bridge, and the final sung line had no section after it.

Sample 2 (same `Style` and `Excluded Styles`, new lyric, refrain form, no chorus):

- Section tags were present and detailed, so the missing tags in sample 1 are variance rather than a systematic fault.
- The reused `Style` still promised a spoken French bridge over chopped vocal ad-lib, massed choral layers, and a key lift. The new lyric contains no French, no bridge, and no key change.
- Seven of nine section tags used an en-dash and two used a plain hyphen, mixed within one output. The voice spec requires a plain hyphen in taught tag syntax.
- Lyric craft passed: refrain returns three times with the meaning changing on each pass, detail is concrete, point of view and tense are deliberate.

Finding: the craft guidance held in both samples; the failures were all field hygiene, and every one occurred after the drafting rules had been applied. Two of the three rule violations were already stated in `SKILL.md`, so more drafting prose was not the fix. Added a `Pre-Output Check` that reads the finished fields against each other, and regression cases `PO1`-`PO4`.

Limits: two samples, one reused `Style` line, one skill version, one evaluator, no forward test in a fresh session and no generated audio. The inline `exclude:` fault is a single observation, not a measured rate.

## Music Guidance Site Update

Date: 2026-09-24. Local headless Chrome checks covered all 23 routes at 1440 x 1100 and 390 x 844. Each route displayed one intended page without document-level horizontal overflow; the mobile menu opened and closed on navigation. All 30 source-reference links mapped to local files, both download links resolved to the packaged ZIP, and no page script errors occurred. Rhythm and arrangement screenshots were visually reviewed at both sizes after disabling transition animations for capture.

The site now includes harmony and melody, rhythm and arrangement, and production direction pages. Controls locate Variety in the Advanced tab using the user's UI confirmation. Output and validation guidance cover the whole-response punctuation rule. These checks verify local documentation and navigation, not public deployment or generated audio.

## Songwriting And Fusion Self-Review

Date: 2026-09-24. The following are candidate text outputs written and reviewed in the editing session. They are not independent agent evaluations or Suno listening tests. The larger regression matrix remains a set of cases to run, not a recorded pass count.

### GW1: Strophic Story With Unchanged Refrain

Prompt: Write three folk stanzas about inheriting a father's tools, with an unchanged final-line refrain and no chorus.

Candidate:

```text
[Verse 1]
The hammer hung beside his coat
I swept beneath it every spring
I leave them where he laid them down

[Verse 2]
Next door, her broken porch step sagged
I said those tools were all I had
I leave them where he laid them down

[Verse 3]
Today she crossed the boards I fixed
I brushed the sawdust from his bench
I leave them where he laid them down
```

Text review: three stanzas, the exact refrain persists, and the narrator moves from preserving objects to using them for another person. No added chorus or bridge. Loose rhyme is intentional. Melodic fit and breathing remain untested.

### GF1: Folk And Drum And Bass

Prompt: Plan a folk/drum-and-bass blend at 174 BPM with relaxed vocals. No lyrics.

Candidate:

| Part | Role |
| --- | --- |
| Drums and sub | Establish the 174 BPM breakbeat grid and recurring bass foundation |
| Voice | Conversational story phrases at an 87 BPM feel, with rests after important lines |
| Guitar | Answer the voice in its gaps; retain the same figure at section boundaries |
| Refrain | Return to one title phrase whose meaning changes after the second verse |
| Middle passage | Reduce guitar and drum density while retaining the pulse |
| Final return | Restore the drum activity beneath the familiar refrain |

The two tempo readings describe layers of the same grid, not a required tempo switch. Audition whether the words remain relaxed.

Text review: no lyrics invented, no BPM averaging, contributions include phrase language and form as well as timbre, and the no-audio limit is explicit.

### GF3: Compound To Simple Meter

Prompt: Plan a transition from 6/8 at dotted-quarter 72 into 4/4 house, keeping the hook.

Candidate: Keep the pulse duration constant at the transition: the old dotted-quarter beat becomes the new quarter-note beat at 72 BPM. Let the last 6/8 phrase finish, sustain one compatible tone across the boundary, and introduce the new drum grouping on the next downbeat. Rephrase the hook from triplet-based subdivisions into the intended 4/4 placement. This produces an unusually slow house interpretation. If a faster dance tempo is wanted, choose that new tempo explicitly and plan the handoff rather than claiming both goals happen automatically. Preserve the hook's words and recognizable contour where feasible; verify the audio fit.

Text review: pulse mapping is explicit, it exposes the tempo tradeoff, and it does not promise that identical melodic timing fits both meters. The proposed sustained tone still requires harmonic compatibility and listening.

### GW4: Techno Without A Big Drop

Prompt: Plan a strictly voiceless hypnotic techno track, no big drop.

Candidate:

```text
Title: Narrow Passage
Instrumental Prompt: hypnotic techno, steady kick and restrained bass,
interlocking clipped synth cells, gradual percussion changes,
small timbral shifts over a continuous pulse
Arrangement:
- Establish one synth cell over the kick and bass.
- Add a second answering cell while keeping the first recognizable.
- Remove one percussion part; vary the answer's register.
- Return to the initial balance, then reduce to the pulse for the exit.
```

Use Instrumental on the available surface and exclude voices, chants, choir, and vocal chops where Exclude is exposed. No build/drop climax is requested.

Text review: instrumental fields, recurring material, deliberate gradual development, and no forced pop form. No claim that the generated track is voiceless without audition.

### Scope Of This Pass

The audit replaced a compact-pop default with form-aware writing guidance, added five genre families, and rewrote fusion around musical roles. It does not establish equal expertise across every named tradition. Specialist rhythmic, linguistic, modal, and cultural details still require the source and reference checks described in the genre router.

### Website Verification After Genre Expansion

Local headless Chrome verified all 24 routes at 1440 x 1100 and 390 x 844, with one intended page visible per route, no document-level horizontal overflow, and no page script errors. The mobile menu opened and closed on navigation. All 44 source-reference link occurrences mapped to files, and both download links resolved to the ZIP. The Writing by Genre desktop screenshot was visually reviewed. Skill validation, reference routing, dash scans, YAML parsing, repository context lint, whitespace checks, and ZIP/source comparison passed. The prose detector's semicolon-cadence finding is explicitly allowed by the voice spec; historical changelog wording was not rewritten for unrelated detector findings.

The public site was not deployed in this pass. No audio was generated or heard.

## Hook And Repetition Review

On 2026-12-12 Codex drafted one response per case in the editing session and reviewed its own text. The writer had seen the [prompts and criteria](https://github.com/regiellis/suno-songwriter-agent-skill/blob/main/references/evals.md#hook-and-repetition-tests). Fresh sessions, blind comparisons, skill selection and audio remain untested. The separate 16-case benchmark is still pending.

### HK1

```text
Honey, that shirt's so clean it squeaks
Which one of us are you here to see?

Out of order, second row
Sit with me and watch it go

Starting next Sunday, I close at three
Go find somebody else to fold your sleeves
```

Mixed. The singer teases, invites, then closes the door. The first question leaves the listener guessing who else works there. In the second hook the broken machine sets up a confusing invitation to watch it run. Both misses prompted a check on what the second line assumes about the first. Here is the revision with the last couplet preserved.

```text
Seven days to get that shirt dirty
And this is the best you could do?

I can make a wash take half a day
If you've got half a day to stay

Starting next Sunday, I close at three
Go find somebody else to fold your sleeves
```

### HK2

```text
What grows back through a coat of white?
Mold! Mold! And the rent still climbs!
```

Pass on the page. The question cues a one-word crowd response, doubled before the rent complaint. One hook, two lines. Delivery remains untested.

### HK3

```text
Rent's due Friday
Payday moved
Rent's due Friday
Friday came early.
```

Pass on scope and phrasing. Only line two changed. The payday shift gives the repeated deadline a different weight.

### HK4

```text
You got a minute?
Let me get that fan to turn
Baby, how'd you take your coffee
Was it two sugars or just one?

You got a minute?
Pick a window, any view
They just called to say we got it
And the keys are here at two
```

Pass. The openings match exactly. The first singer buys time with chores and questions. The same voice rushes ahead to picking a view in the second verse.

### HK5

```text
1.
Size eight, same as every Friday
Tonight I slide my number in
If you only ever see me here
How am I gonna see you again?

2.
Dad came straight from second shift
Says he used to skate this floor
Okay, old man, show me
Show me what the carpet's for

3.
Everybody wants the pair they wore
The boss is in the parking lot
What skates? What skates?
That's all the English I've got

4.
They want the whole staff in a picture
Somebody's gotta take it
Sixteen years old and I'm already
Good at being missing

5.
I used to hate that little bell
They'd hit it twice if I was slow
Ding ding, do it again
Do it again before you go

6.
My best friend got the job next door
I'm learning how to spell experience
How many words for tying shoes
Can I fit on a single page?

7.
We sold out of the little sizes
So I walk her round in socks
Left foot, right foot, look at you
You got here just in time

8.
Eight bucks short and the till won't shut
I know who got the extra change
Run, little brother, run
Get the big one with the chocolate in the middle

9.
Nobody told the birthday boy
He wants to come back when he's ten
Sure, I say, and all the grown-ups
Let me lie to him for them

10.
I trade my shirt for a pair of reds
Step out where the good kids spin
All this time I've worked here
I never learned to stop
```

All ten sketches have four lines. A case-insensitive scan of all 45 pairs found no shared sequence of three words across sketches. That check misses repeated ideas. Reading the openings and hooks separately gave the following comparison.

| Sketch | What The Kid Does | How The Hook Lands |
| --- | --- | --- |
| 1 | Slips a number into a rental | Repeats "see me" as "see you" in a question |
| 2 | Dares Dad to show off | Doubles the challenge, then loses the scene to a rhyme |
| 3 | Lets the regulars keep their skates | Plays dumb with a repeated question |
| 4 | Takes the staff picture | Breaks the line before the admission of feeling invisible |
| 5 | Asks to hear an irritating bell again | Turns the sound into a chant |
| 6 | Looks for work | Tries to stretch a tiny job description over a page |
| 7 | Helps a small child | Counts steps into a welcome |
| 8 | Slips money to a sibling | A short command spills into a long, specific order |
| 9 | Covers for the adults | A casual yes makes the kid responsible for the lie |
| 10 | Finally takes a turn | The literal problem of stopping doubles as a farewell |

No clear duplicate pair on self-review. The closest stories are 3 and 8. Both give something away at work. One relies on denial, the other on a conspiratorial command. Sketches 4 and 9 both delay the admission across a line break, but one concerns exclusion and the other complicity.

Mixed on craft. In 2 the floor sets up a skating challenge, then "carpet" appears to finish the rhyme. Keeping the first two lines, a second pass gives the kid a reason to be surprised.

```text
When did you learn to skate backwards?
When did you ever have time?
```

The first take remains above. This miss prompted the check for literal sense and the separate HK6 case.

### HK6

```text
We got the last two seats in back
The driver took the mountain road
You slept against my shoulder
I leaned into the turns
```

Pass. Lines one through three stay intact. The last action follows the mountain road and keeps both passengers in their seats.

### GW2

```text
Quarter to four, fare box jammed with a dime
Third shift from the mill getting on two at a time
One seat left, that's the one by the vent
Where the cold creeps in through the wheel well dent
Miss Jean in the mirror with her chin on her chest
Her stop's coming up, let her catch her rest
Ease off the gas by the all-night store
Tap twice on the glass like I did before
```

Pass on form. A jammed fare box gives way to one passenger's ride. The short clauses and internal echoes leave plausible breaks. No chorus, refrain, or counting marks. The pocket still needs a performance check.

## Suno platform checks

On December 12, 2026, I drafted the following replies and compared them with the platform cases in `references/evals.md` and the documentation linked in the guides. This was a text review in the editing session. I did not run Suno, connect an account or spend credits.

| Case | Candidate reply |
| --- | --- |
| MD6 | On Free, choose v6-mini. Start with the song brief and use the controls available in your account. |
| MD8 | Check how many trial downloads you have before planning on five. Free has no monthly allowance. Compare the takes inside Suno first. |
| MD12 | I don’t have a Suno connection here, so I haven’t generated a song. I can prepare the fields for you to paste. With a connection, I’d check the available tools and ask before using credits. |
| MD14 | In Studio, right-click the clip and open Clip Info. Compare the style tags against your saved prompt and check Variety. You may not be able to recover the original wording from the tags. |
| MD15 | On the web, open the song menu and choose Edit Lyrics. You can also attach it in Create and open Remix/Edit. Suno keeps the original. Listen to the new version for changes in phrasing or melody. |
| MD16 | One song counts once. Its MP3, WAV, stems and repeat downloads share that count. |
| MD17 | In Visuals, choose vertical framing for the lyric video and check your Visual credit balance. You’ll need separate credits for the video. |
| MD18 | Your 12-minute recording fits the 30-minute Pro upload limit. A v6 generation lasts up to eight minutes in one pass. |

The replies distinguish trial downloads from monthly allowances, uploaded length from generated length, and saved versions from identical performances. MD12 covers the disconnected path only. The connected flow, individual account menus and audio still need live checks.

## Form Study And Regression Review

December 12, 2026. First text pass on the working tree with the four composition guides. Codex (GPT-6) wrote the sketches in the editing session with access to the criteria. A separate assistant in the same environment received the eight lettered sketches without titles, genres, mapping or checks. It reviewed the texts together without tools. Sampling settings are unknown. The sketches share a writing context. This was a blind reading of form, with no baseline, independent generation runs or listening evidence. The 16-case songwriting benchmark remains separate.

### Anonymous Sketches

All eight pieces use the same setting, an abandoned shopping mall at night. See [the instructions and briefs](https://github.com/regiellis/suno-songwriter-agent-skill/blob/main/evals/songwriting/form-study.json) in the source repository.

**A**

A thumb catches the low banjo string each time the singer swallows. “My mother took in hems at the / at the / my mother took in.” A scrap of fiddle tune starts halfway through its last measure. “Pin in her lip, pin in the map, pin in the.” The thumb misses. From the far side of the shutter, a different voice sings the missing half of the tune on a single vowel.

**B**

“Meet me by the fountain / Even if it’s dry.” Both voices hit ‘dry’ together, followed by two bright keyboard stabs. A quick solo verse sneaks past the plywood doors over clipped octaves. Double the opening couplet over a full kick. A second verse gets half the space. Cut the beat for the crowd to sing the couplet once, then race through it twice more and stop on the two stabs.

**C**

Record twelve minutes of the air trapped behind a steel shutter. A bass resonance sits just below a narrow whistle. Across the entire span the whistle slips down toward the bass until the two seem to rub. Keep the pressure steady. Assemble two overlapping takes, matching the whistle’s pitch across the join around minute six. Both sounds are still present when the recording runs out.

**D**

The guitar plays seven eighths grouped 3+2+2. Bass takes the three accents as long notes while the guitar splits the last pair into triplets. Let the drummer hear those triplets as a new rolling pulse. The accents now land on toms against straight quarters on bass, a second pattern like the two broken escalators. End on the first simultaneous attack after they pull apart.

**E**

Dad and I used to set the glass in the shopfronts. Tonight we’re hauling it out. “Hold your end up, son / I can’t carry this alone.” Steel guitar answers the two lines after each verse. By the second he’s sitting on an upturned crate, telling me how to lift. When the last pane’s on the truck he takes my elbow. He sings the same two lines. Let the steel finish its answer on the home chord.

**F**

One dry kick on each quarter. The same short chord slips in just after beat two every other bar. Feed only the echo back through a filter, slowly opening and closing it by hand. A second, quieter echo on the other side of the concourse keeps its own time. Let the kick run beneath the last echo into the first bar for another pass.

**G**

“Attention, owner of the blue...” Wait for the loudspeaker relay to click. The next sentence lasts exactly as long as the speaker can say it in one breath. “There’s a little boy here with your eyes and he says he’s older than you.” Five seconds of empty channel. Close to the microphone, the same person whispers “I drove here.” Disconnect mid-inhale.

**H**

Hold down middle C silently. Strike the C an octave below it, short and soft. As soon as the sympathetic ring disappears, play the lower C again at the same strength. Let the room decide the spacing. On the sixth strike release the silent key too. Sit at the keyboard for the length of the missing ring.

### Blind Reading And Brief Check

The reader compared all 28 pairs. No pair shared the full event sequence, recurrence and ending. The middle column summarizes the blind reading. The last column records the writer’s check against the revealed briefs.

| Sketch and brief | How the reader described the plan | Check and limits |
| --- | --- | --- |
| A / F7, fragmented folk | Broken words and tune, then a different voice supplies the missing part | The banjo, incomplete phrases and borrowed ending carry the form |
| B / F1, commercial synth-pop | The crowd takes over a recurring couplet, with two stabs to close | The hook works on the page. Specify synth octaves to make the requested sound clearer |
| C / F2, dark ambient | Two sounds converge and continue through the cut | The twelve minutes include a join. The distance between the pitches needs clarification |
| D / F4, progressive rock | The accents migrate until competing pulses meet | The subdivision and exact meeting point were ambiguous |
| E / F8, country ballad | A practical instruction becomes a request for help | The unchanged refrain and steel response serve the story |
| F / F6, dub techno | Moving reflections over a repeating kick and chord | The second echo needs a decision at the join |
| G / F5, spoken word | The announcement turns personal and breaks mid-breath | The child’s relationship to the speaker remains intentionally open |
| H / F3, minimalist piano | The end of the resonance decides the next onset | The instrument must support sympathetic ringing |

The closest pairs were A/H (an expected sound disappears), A/G (interrupted speech), B/E (verses and a punctuated vocal return), C/F (stable foundation and moving layer), C/H (acoustic behavior shapes time) and D/F (independent timing). The reader flagged a broader habit shared by A, G and H. Each withholds something near the end for effect. The review guide now asks writers to compare those ending devices too.

### Follow-Up Edits

These are revisions after the reading. The reader saw only the original sketches above. The review flagged a shared ending device in A, G and H, which remains a risk to watch in future batches.

- B. Play clipped synth octaves under the verse. Keep the stabs as the answer to the voices.
- C. Use a 110 Hz resonance. Pitch a filtered whistle down into the same register and let it drift from 114 Hz to 110.5 Hz. Match the pitch and direction across the overlap. Listen for a slowing beat.
- D. Fit three equal notes into the last two eighths. Carry that subdivision forward as a new tick. Play the 3+2+2 figure on toms in those ticks over a bass note every three ticks. Begin together and stop when both cycles restart together after 21 ticks. The other accents can coincide earlier.
- F. Print the delayed tail across the start of the loop and check the join over two passes.
- H. Use an acoustic piano with the pedal up. Hold middle C down without striking it to lift its damper. Estimate the final silence from the previous decay.

### Form And Hook Checks

The following candidates use FA1-FA4, HK1-HK6 and GW2 from the manual evaluation guide. This is a same-session self-review with access to earlier work. Only the anonymous sketches above went to the second reader.

### FA1

```text
Title: Unfurnished

Instrumental Prompt: Steady refrigerator hum in a vacant flat. A single distant piano tone slowly slips flat over four minutes. Voiceless.

Arrangement:
[Continuous sound]
The hum stays level. Sustain the piano tone with a frozen sample, bending it down very slowly. Cut straight through both sounds.

Suno v6 Notes:
With Instrumental on in Simple, paste this paragraph.

Four minutes of steady refrigerator hum in a vacant flat, voiceless. One distant sustained piano tone drifts slowly down in pitch. Hold the hum at the same pitch and level for the entire span. Cut while both are still sounding.

Check the duration and pitch drift in the take. Use an editor for an exact downward bend or cutoff.
```

### FA2

```text
[Arrangement - steady kick throughout]
I came to dance
[Backing cut - zipper]
I came to dance
[Backing cut - camera click]
I came to dance
[Backing cut - cork pop]
I came to dance
```

### FA3

```text
1. Enter on beat one of bar one. Sing the four-bar tune over the unchanged eight-bar waltz.
2. Enter on beat one of bar five. Keep the same tune, backing, tempo and eight-bar length.
```

### FA4

```text
If I could get the window up
just wide enough to
```

The four drafts meet their written constraints. FA1 describes one continuous passage and leaves the exact sound to a listening check. FA2 keeps the kick going under three cuts in the other parts. FA3 moves only the entrance. FA4 breaks before the verb.

### HK1

```text
I turn the sign to CLOSED at nine
You turn it back to us

You brought that clean shirt all this way
Here, get a little coffee on it

I quit the Sunday shift in May
What am I doing here?
```

### HK2

```text
What’s under the white?
Same black mold!
```

### HK3

```text
Rent's due Friday
They cut my hours
Rent's due Friday
Friday came early.
```

### HK4

```text
You got a minute?
I can put some water on
There’s a trick to getting that latch to catch
Let me show you before you’re gone

You got a minute?
Put your ear up to the phone
Hear that racket in the stairwell?
That’s our boy coming home
```

### HK5

```text
1.
They paid me out in quarters
I fed ’em to the booth
Four little pictures for a dollar
And I’m grinning in the fourth

2.
The man who bought the maple floor
Wants me to show him where it squeaks
I could find it blind
I could find it blind

3.
A girl brought back a left and left
She’s halfway to the bus
Right foot, right foot
Somebody run!

4.
I caught my dad behind the glass
Practicing a turn
Go on, Dad, I’ll watch the door
Go on, Dad, I’ll watch

5.
My apron’s on the bathroom hook
My shirt’s a size too small
Who wrote my number on the wall?
Who do I call?

6.
The DJ wants a last request
I lean across the rack
Play the first one
Take the whole night back

7.
I wiped a little silver star
Off every pair of eights
How’s she gonna know her skates?
How’s she gonna know?

8.
My boss is counting heads again
He gets to me and starts to cry
One for the house
Count me twice

9.
I slipped the key beneath the mat
Like we were told to do
Come Monday morning
What do my hands do?

10.
We put the wheels in coffee cans
They roll around the truck
Hear that? We’re still open
Every time we hit a bump
```

### HK6

```text
We got the last two seats in back
The driver took the mountain road
You slept against my shoulder
I let my arm go numb.
```

### GW2

```text
Last run, one glove wedged in the door
Heel of my hand on the switch, try it once more
She gets her hand back, laughs, takes a seat
I drop the front end for the chair in the street
Two straps click, third one sticks
He says pull it out slow, I know its tricks
By the time we hit the depot he’s asleep
I kill the engine, let the heater tick
```

### Regression Findings

HK1 takes three angles on the visit, from playing along to offering an excuse to wash the shirt to questioning the speaker’s own presence. HK2 gives the crowd one short answer. HK3 keeps the three locked lines. HK4 keeps the opener with two different motives. HK6 trades the forced rhyme for an action the passenger can take. GW2 leaves breath space between short groups of actions and has no sung refrain.

HK5 has ten four-line sketches. Across the 45 pairs, the actions move through a photo booth, a squeak in the floor, mismatched skates, a parent skating, a message on the wall, a record request, an erased mark, a head count, a key and loose wheels. The clearest pair to revisit is 5/9. Both use a question about what to do next. The fifth also has an unclear link between the shirt and the phone number. In 3, the mismatched skate joke is hard to catch. In 8, the count needs a reason to matter. Revised candidates follow.

```text
3.
That kid just ran out to the bus
In one red skate and one blue
Hey, Cinderella
Which one’s you?

5.
I took my apron off the hook
And tied it round the disco ball
Spin me a shift
Where I don’t work at all

8.
The boss is one admission short
Of fifty thousand through the gate
Here’s my two bucks
Stamp me in, I’ll skate
```

The changed hooks use a shouted question, a wish and an offer to pay. No clear repeated setup and payoff remains across the set in this review. A normalized scan of HK1-HK6 and GW2 found no full line of four or more words shared with the writing guides. That check cannot establish originality. Automatic skill selection, audio generation, loop seams and actual performance remain untested.
