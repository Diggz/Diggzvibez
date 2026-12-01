# DiggzVibez

**Spatial soundscapes. Sacred frequencies. Binaural audio.**

Version 0.3.0 — a browser-based spatial audio workstation from Diggz.

## Features

- Interactive top-down soundstage with draggable sound objects, spatial spread, distance and elevation.
- Independent layer volume, mute/solo and automated motion.
- True binaural beats, monaural and isochronic tones, sacred frequencies and chakra presets.
- Procedurally synthesized environmental sounds, singing bowls, gongs and vocal textures.
- Factory soundscapes, room acoustics, sleep timer and session import/export.

## Getting started

Open `index.html` in a modern browser, connect stereo headphones, and select **Start audio**. Start at a low listening volume. Audio is generated locally using the Web Audio API. No dependencies, accounts, API keys or build step are required.

For local development, run `python3 -m http.server 8000` from this directory and visit `http://localhost:8000`.

## Deployment

Create a GitHub repository and commit the files in this directory. In Netlify, import the repository and deploy its `main` branch. The supplied `netlify.toml` publishes the repository root; leave the build command empty.

## Current limitations

Choirs, chant-like sounds and environmental textures are synthetic approximations, not authentic liturgical or field recordings. The presets are creative listening experiences, not medical treatments. Physical headphone audition and Safari/iOS testing are still needed.

## Roadmap

Authentic licensed sound packs, multiple binaural generators, audio imports, WAV/stem rendering, time-based automation, customizable panels, immersive visualization and MIDI performance controls.

## v0.2 — hybrid audio engine

- Import audio as a spatial layer or attach it to an existing synthesized layer.
- Synthesized, recorded and hybrid modes; equal-power blend, adjustable playback speed, and loop crossfade.
- Local files are stored in IndexedDB when available. Session JSON references them; it does not embed audio. Files must be reattached on another device.
- Import limit: 30 MiB per file; playback uses up to the first 90 seconds, downmixed to mono for spatial rendering and normalized. Decoding occurs on demand.
- Starter recordings are fetched from Wikimedia Commons when selected. Network availability and browser codec support are required; supported synth layers fall back to synthesis if loading fails.

### Recording credits

- [The sound of a singing bowl](https://commons.wikimedia.org/wiki/File:The_sound_of_a_singing_bowl.wav) — Valera N. Trubin, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Johannes hymn, Gregorian chant](https://commons.wikimedia.org/wiki/File:Johannes.Hymnus.ogg) — Membeth, public domain.
- [Rain, thunder and birds](https://commons.wikimedia.org/wiki/File:Rain_thunder_and_birds.ogg) — ezwa, public domain.
- [Walk in the rainforest](https://commons.wikimedia.org/wiki/File:Walk_in_the_rainforest.ogg) — ezwa, public domain.

Runtime adaptations: mono downmix, normalization, crossfaded looping, optional speed change and truncation to 90 seconds. No endorsement implied.

## v0.3 — recorded soundscapes

- Manual one-shot and randomized recording playback, with average interval and jitter controls.
- Three new recorded presets: Coastal Sanctuary, Temple Bells, Gregorian Sanctuary.
- Apple devices try MP3 transcodes before original formats. Actual playback depends on browser/network support.

### Additional recording credits

- [SingingBowl1.ogg](https://commons.wikimedia.org/wiki/File:SingingBowl1.ogg) and [SingingBowl2.ogg](https://commons.wikimedia.org/wiki/File:SingingBowl2.ogg) — BambooBeast, public domain.
- [Gong or bell vibrant (short)](https://commons.wikimedia.org/wiki/File:Gong_or_bell_vibrant_(short).ogg) — PDSounds contributor, shortened by Ocaasi, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Oceanwavescrushing.ogg](https://commons.wikimedia.org/wiki/File:Oceanwavescrushing.ogg) — Luftrum, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- [Water on Rocks.ogg](https://commons.wikimedia.org/wiki/File:Water_on_Rocks.ogg) — Dsw4, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

Runtime adaptations remain mono downmix, normalization, optional speed change, truncation and crossfading. One-shot playback applies short attack/release envelopes.
