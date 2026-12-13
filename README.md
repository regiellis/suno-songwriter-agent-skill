# Suno Songwriter

> [!NOTE]
> I built this skill for the music I listen to. I don’t use Suno for professional production.

Write a song, try a few hooks or revise one verse. Suno Songwriter gives you lyrics, style prompts and arrangement notes you can use in Suno v6.

Use it with Claude, Codex or another assistant that can read `SKILL.md` and its `references/` folder.

## Documentation

See the [documentation site](https://regiellis.github.io/suno-songwriter-agent-skill/) for [installation](https://regiellis.github.io/suno-songwriter-agent-skill/#/quick-start), sample prompts, song fields and Suno controls. GitHub Pages serves the site directly from `docs/`.

## What It Covers

- Song planning matrices: story movement, hooks, energy, arrangement, and timing
- Suno v6 song packages for Simple or Advanced mode
- Lyrics, hooks, section structure, and singable rewrites
- Competing hooks tested against their lead-ins and a check for recycled setups, phrasing, and payoffs across songs
- Practical harmony and melody: chord motion, modes, motif development, vocal range, and chorus contrast
- Rhythm and arrangement: meter, subdivision, pocket, instrumental roles, and section transitions
- Songwriting craft: lyric angles, hook placement, section development, rhyme architecture, prosody, and revision diagnostics
- Five genre-writing families covering pop/roots/soul, rap/rock/heavy, electronic/experimental, regional/diasporic, and jazz/stage/screen directions
- Genre fusion through shared pulse, phrasing, harmony, form, and timbral roles, with conflict resolution and worked blends
- Instrumental prompts and arrangements for lofi, OST, game loops, ambience, and background music
- `Style` and `Excluded Styles` separation for vocal and Advanced modes
- Model choice across `v6`, `v6-wild`, and `v6-mini`, Weirdness and Style Influence starting ranges, Variety control for prompt comparisons, and Audio Influence when an upload exposes it
- Multilingual lyrics, translation, adaptation, dialect, script, and pronunciation notes
- Reference-lyrics transformation without copying the source too closely
- Song forms built around a hook, story, groove, texture, evolving process or sustained sound
- Optional writing constraints and revision techniques including the Rule of 3 and 80/20
- Individual audio samples and sound effects (Suno Sounds), matched to the Sounds screen's description, Type, BPM, and Key fields
- Spoken pieces with background music in Suno Speech
- Prompts for still and animated covers, plus guidance for Suno Visuals
- Reusable artist personas and cohesive album/EP planning, with notes on publishing an album on Suno
- An optional [Suno MCP connection](https://suno.com/mcp) for working with your library and generating songs with your approval
- Portable prompts for other AI music tools

## How Agent Harnesses Should Use It

At minimum, a harness should:

1. Read the YAML frontmatter in `SKILL.md`.
2. Use `name` and `description` to decide when the skill should trigger.
3. Load the body of `SKILL.md` when triggered.
4. Follow the routing instructions in `SKILL.md` to load only relevant files from `references/`.
5. Return outputs in the skill's requested shape: vocal songs use `Title`, `Style`, `Excluded Styles`, and `Lyrics`; instrumentals use `Title`, `Instrumental Prompt`, and `Arrangement`; add notes, slider suggestions, language notes, and checks only when useful and supported by the mode.

The `references/` directory is intentionally split for progressive disclosure. Do not load every reference for every request unless your harness has no selective loading mechanism.

## Harness Metadata

Harness-specific metadata belongs in `agents/`.

- `agents/openai.yaml` - OpenAI harness metadata

Other harnesses can add their own files, for example:

```text
agents/
  openai.yaml
  claude.yaml
  local-agent.json
```

Keep the portable behavior in `SKILL.md` and `references/`; keep product-specific configuration in `agents/`.

## How The Skill Is Organized

`SKILL.md` holds the workflow, output contract, quality criteria, and routing table. [The reference index](references/templates.md) lists focused guidance loaded only when needed.

Useful starting points:

- [Song matrix](references/song-matrix.md): connect section purpose, hooks, energy, phrasing, arrangement, and bar/time budgets.
- [Songwriting craft](references/songwriting-craft.md): lyric revision, stress, rhyme, concrete detail, and groove narrative.
- [Output templates](references/output-templates.md): vocal, instrumental, and multilingual skeletons.
- [Suno controls](references/suno-v6-controls.md): model choice, field mapping, official sources, sliders, Max Mode, and personalization.
- [Production direction](references/v6-production-direction.md): community field notes on instrument activity, verse energy, production clauses, and ending buffers.
- [Studio and iteration](references/studio-and-iteration.md): take comparison, section repair, MIDI reference workflows, and stopping criteria.

For music without voices, turn on Instrumental in Simple and paste the paragraph from `Suno v6 Notes`. It combines the `Instrumental Prompt` and `Arrangement`. For vocal tracks, the skill aims for about 200 characters in Style. Follow the counters in your app. Listen back to check the tempo, key, duration and section changes.

## Choosing A Form

Tell the assistant what the listener should hear. You can ask for a chorus a crowd can sing back, an unbroken sound or a melody that appears only in the last bar. No mode switch is needed.

- [Compositional approaches](references/compositional-approaches.md) connects the listening goal to a form.
- [Experimental composition](references/experimental-composition.md) covers silence, stasis, shifting pulses and abrupt cuts.
- [Creative constraints](references/creative-constraints.md) offers ways to change a draft while protecting the parts you like.
- [Review by form](references/form-aware-review.md) gives different listening checks for a hook, a groove, a process and a sustained texture.

## Typical Invocations

Vocal song:

```text
Use $suno-songwriter to write a Suno v6-ready song about protecting a child from the world.
Genre: modern country.
Vocal: male.
Return title, style, excluded styles, lyrics, slider suggestions, and checks.
```

Instrumental:

```text
Use $suno-songwriter to create a no-vocal OST cue for a snow-covered village before a boss fight.
Use orchestral strings, celesta, low brass, and taiko.
Return title, instrumental prompt, arrangement, and useful notes or checks.
```

Multilingual adaptation:

```text
Use $suno-songwriter to adapt this chorus into Mexican Spanish for a singable Latin pop hook.
Keep the emotional meaning, not the exact wording.
Return language notes and pronunciation notes if needed.
```

Prompt controls:

```text
Use $suno-songwriter to improve this Suno v6 prompt.
Suggest Style, Excluded Styles, Weirdness, and Style Influence.
The song should be polished dance pop but not EDM or hyperpop.
```

## Installing in Claude Desktop and Codex Desktop

Use the **Download Skill ZIP** button on the [documentation site](https://regiellis.github.io/suno-songwriter-agent-skill/) for the bundled skill, or get a tagged version from the [latest release](https://github.com/regiellis/suno-songwriter-agent-skill/releases/latest). The zip contains the skill folder at its root, which is the layout both desktop apps expect.

### Claude Desktop

1. Download `suno-songwriter.zip` from the docs or a tagged release.
2. Open **Plugins**, then **Add** and **Upload plugin**. If your sidebar shows **Customize**, open **Skills**, click **+**, then **Create skill** and **Upload a skill**.
3. Select the ZIP with the folder intact. See [Claude’s installation guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) if your menus differ.
4. Toggle the skill on. Claude reads the name and description from `SKILL.md` and triggers it on songwriting requests.

### Codex (desktop app and CLI)

For a [personal Codex installation](https://developers.openai.com/codex/skills/), run this from the folder where you saved the ZIP.

```bash
unzip suno-songwriter.zip -d ~/.agents/skills/
```

Codex matches your prompt against the skill description and loads it on demand. Invoke it explicitly with `$suno-songwriter` in a prompt.

### Claude Code and other harnesses

Clone or unzip into the harness's skills directory:

```bash
# Claude Code
unzip suno-songwriter.zip -d ~/.claude/skills/

# Generic agents directory
unzip suno-songwriter.zip -d ~/.agents/skills/
```

Installed copies are separate from this source checkout. When updating one, confirm its destination, copy the runtime files, and review stale references before removing them. Repository guidance and local writing tools are not part of the skill package.

## Validation

Basic validation:

```bash
ruby -e 'require "yaml"; YAML.load_file("SKILL.md"); YAML.load_file("agents/openai.yaml"); puts "YAML OK"'
```

Check source and installed copies:

```bash
diff -rq SKILL.md ~/.agents/skills/suno-songwriter/SKILL.md
diff -rq references ~/.agents/skills/suno-songwriter/references
```

Manual smoke tests should cover:

- vocal lyric output
- instrumental arrangement output
- multilingual adaptation
- Suno controls and sliders
- reference-lyrics transformation
- style selection without repeating the same sonic palette

For the behavioral test set, use [references/evals.md](references/evals.md). Text checks do not verify generated audio; keep listening results separate.

## Development Notes

- Keep `SKILL.md` concise and route deeper guidance to `references/`.
- Prefer adding new focused reference files over making one large reference file.
- Update `references/templates.md` whenever a new reference file is added.
- Update harness metadata under `agents/` without putting harness-specific behavior in `SKILL.md`.
- Update an installed copy only when that is part of the task.
