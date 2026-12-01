# DiggzVibez

**Spatial soundscapes. Sacred frequencies. Binaural audio.**

Version 0.3.2 — a browser-based spatial audio workstation from Diggz.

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

## v0.3.1 — open recording library

Five audio assets from Blanket, verified against original source declarations and copied byte-for-byte (Git blob SHA matched). No Blanket application code is included. `sounds.js` is the standalone audio manifest; `sound-credits.html` is the in-app credit page. Each audio asset retains its original license. No additional restrictions or endorsement implied.

- [Ambience_Sea_Boat_Night_Ropes_4.wav](https://freesound.org/people/Falcet/sounds/439365/) — Falcet; edited by Porrumentzio; CC0 1.0 ([license](https://creativecommons.org/publicdomain/zero/1.0/)); source [Blanket credits](https://github.com/rafaelmardojai/blanket/blob/master/SOUNDS_LICENSING.md); blob `d79e378a66d725d2957eebe4e7da55ec22226b24`.
- [Restaurant Ambiance](https://soundbible.com/1664-Restaurant-Ambiance.html) — stephan; Public domain; source [Blanket credits](https://github.com/rafaelmardojai/blanket/blob/master/SOUNDS_LICENSING.md); blob `a93acfbde2c3cddf4ac31bc27d14f19b44121aa5`.
- [Fireplace](https://soundbible.com/1543-Fireplace.html) — ezwa; Public domain; source [Blanket credits](https://github.com/rafaelmardojai/blanket/blob/master/SOUNDS_LICENSING.md); blob `10890350b03b3644bc11299637a915a8738faceb`.
- [Crickets Chirping At Night](https://soundbible.com/2083-Crickets-Chirping-At-Night.html) — Lisa Redfern; Public domain; source [Blanket credits](https://github.com/rafaelmardojai/blanket/blob/master/SOUNDS_LICENSING.md); blob `303abbe962245dcc1bbb60f1ae3d8e4250d7fd28`.
- [Wind blowing in a field in Texas, USA](https://freesound.org/people/felix.blume/sounds/217506/) — felix.blume; edited by Porrumentzio; CC0 1.0 ([license](https://creativecommons.org/publicdomain/zero/1.0/)); source [Blanket credits](https://github.com/rafaelmardojai/blanket/blob/master/SOUNDS_LICENSING.md); blob `349b7d398194e60e60629b8952fadf2b54b64fd9`.

Only CC0, public-domain dedication and explicitly reviewed CC BY recordings are approved by default. No NC, ND, unclear standalone-redistribution licenses or AI-generated library samples without permission. Other candidate libraries remain unimported until specific assets and license/performer terms are verified.

## v0.3.2 — city and transit recordings

- [NYC_street leve02l.wav](https://freesound.org/people/gezortenplotz/sounds/44796/) — gezortenplotz; edited by Porrumentzio; [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); [Blanket credits](https://github.com/rafaelmardojai/blanket/blob/master/SOUNDS_LICENSING.md); blob `e73d1bf8f4a315d11c198ef1c1bf75512899ac77`.
- [Trains of the Yamanote Line](https://freesound.org/people/SDLx/sounds/259988/) — SDLx; [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); [Blanket credits](https://github.com/rafaelmardojai/blanket/blob/master/SOUNDS_LICENSING.md); blob `87ea7f1774fd3dc6f3f180c4360cf10db4d11f12`.

The thunderstorm candidate by digifishmusic remains excluded because its creator's profile specifies additional rehosting and contact conditions. No permission has been obtained. The asset-specific license policy remains unchanged.
