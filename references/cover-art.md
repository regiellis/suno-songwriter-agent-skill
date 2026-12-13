# Cover Art And Animated Covers

Use this reference when the user wants visuals to go with a Suno track: a still cover image, an animated (looping video) cover, or a prompt for Suno's **Generate Cover Art** / **Animate** tools: text-to-image, text-to-video, or image-to-video.

This is the *visual* side of a release. It is not music; route here only the artwork/video-prompt part of a request and keep the song itself on the normal song/instrumental contract.

## What Suno's Cover/Video Tools Do

For album artwork, compose for a square thumbnail unless the user specifies another format. Use Generate Cover Art or Animate if the song menu offers them. Start from text for a new image or clip. For an existing cover, describe what moves and what stays fixed.

[Suno Visuals](https://suno.com/visuals) supports images, video clips and lyric videos. Its [video timeline](https://suno.com/release-notes) can extend a clip. Choose the aspect ratio, length and resolution for the destination. Use the visible controls and counters. Visual credits are separate from song credits. Confirm the cost and get authorization before generating.

## Make The Visual Match The Song

Pull the cover concept from the same place as the Style line: genre, era, mood, palette, the song's central image. The artwork and the music should read as one release:

- Translate the song's **lane** into a visual medium: a grimy boom-bap track might be a scratched photocopy / zine collage; a city-pop song a 1980s airbrushed magazine illustration; a folk record a hand-developed film photo; a hyperpop track a glossy 3D render with chromatic aberration; an OST cue a painterly key-art landscape. Don't default every cover to the same look.
- Echo a concrete image from the lyrics or the brief (the box fan, the empty pool, the bus window) rather than a generic mood board.
- Match energy: a ballad cover is still and spacious; a club track can be saturated and kinetic.
- If there's a persona or album spec, use its stated visual identity / palette and keep it consistent across tracks.

## Writing The Image Prompt (Text to Image / the cover still)

Give it, roughly in this order: **subject and composition → art style / medium → color palette → lighting → mood / era → framing notes.**

- Name the subject and place it in the frame. For a square cover, leave space beside or above the subject if you plan to add type.
- Name a medium and style explicitly (35mm film photo, oil painting, risograph print, anime cel, charcoal sketch, vaporwave 3D render, Letraset collage). "Album cover" alone gives the model nothing.
- Specify a small, deliberate color palette and the light (warm low sun, cold fluorescent, single neon sign as the only source).
- **Typography:** Default to an image with room for type added in a layout tool. If the user requests generated lettering, include the exact text and inspect readability; do not assume either perfect rendering or inevitable failure.
- **No real artist names, band names, logos, brands, or trademarked characters**: same copyright filter logic as the Style field; describe the *look* (era, scene, technique) instead.
- Avoid the anti-generic word list in the visual too (`neon`, `fire`, `flames`, `shadows`, `echoes`, `broken`, `fading`, `forever`) unless the user asks, and avoid the AI-art clichés: not every cover is a neon-lit rainy city street, a lone astronaut, or a glowing portal.
- One coherent idea beats a pile of elements. A cover is read in a thumbnail.
- Keep it concise and obey the visible field counter; ~800 characters was a prior UI observation. One subject, one medium, one palette, one light source: that fits comfortably; a paragraph of stacked atmosphere does not.

## Writing The Motion Prompt (Text to Video / Image to Video)

The motion prompt describes **how the existing (or generated) image moves**, not a new scene. Keep it loop-friendly: the end should land back near the start.

- Pick one or two gentle motions: slow camera push-in or pull-back, lateral drift / parallax between layers, a slow tilt, light flicker, drifting fog or smoke, falling snow / ash / dust, rippling water, a flickering sign, hair or fabric moving in wind, film grain and gate weave.
- Tie the motion to the song's feel: a slow ballad gets a barely-there drift; an uptempo track can pulse, flicker, or push in faster.
- Say it should loop cleanly, with no visible seam. Avoid hard cuts, scene changes, fast action, text, and anything that morphs faces or hands (it goes wrong).
- For Image to Video, also note what should stay locked (the subject's face, the composition) vs what may move (background, light, atmosphere).
- Match the loop length to the movement and the available duration choices.

## Output Shape

Standalone visual request: return:

1. `Cover Concept:` one or two lines tying the image to the song (lane, era, key image, palette).
2. `Image Prompt:` the still-image prompt, ready to paste into Text to Image (or to describe the cover before Image to Video).
3. `Motion Prompt:` the animation prompt, for Text to Video / Image to Video: omit if the user only wants a still.
4. `Settings:` starting image or text, framing, length and quality when available.
5. `Notes:` only if useful: e.g. "generate the still first, then Animate it"; persona/album visual-consistency notes; that results vary and you may need a few rolls.

When the user asked for a full song *package* and a cover too, append a `Cover Art:` block with `Image Prompt:` / `Motion Prompt:` / `Settings:` after the song's `Checks:` rather than replacing the song contract.

Checks for a visual output:
- Image prompt names a medium/style, palette, lighting, and composition (not just "album cover")
- Image prompt and motion prompt fit the visible field limits
- Check requested lettering for accuracy. Leave out unrequested text, logos and branding.
- Match the requested aspect ratio. Use a square by default for album art.
- Motion prompt describes motion only, loops, and avoids faces/hands morphing and hard cuts
- Visual lane matches the song's genre/era/mood; not an AI-art cliché
- Persona/album visual identity respected when one exists

## Related Suno Visual Features

- **Suno Scenes** is the *reverse* of cover art: you point your phone camera at a photo or video and Suno writes a *song* inspired by it. That's a song-creation entry point (iOS app, "Camera mode"), not artwork generation: handle the resulting song on the normal song contract; this file is only about generating visuals *for* a track.
- For multi-scene work, check whether Visuals offers the timeline and captions the user needs. Suggest an external editor for precise cuts or compositing. The skill supplies prompts unless an editing tool is available and authorized.
