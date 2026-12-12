# HallowedKlanker

A builder shipping AI-assisted apps. The two public projects below were built with Grok Bot.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)

## Projects

### [Q Clock Gann](https://github.com/HallowedKlanker/Q-Clock-Gann)

Native Android Q Clock. Q drops sit on a pinch-zoom spiral, a Gann Square of 9 can rotate over the dial, and post times are scored against chance.

- Pinch, pan, and optional two-finger rotation over the drop spiral. Tap a day for its drops and the posts on that date.
- Drag-to-rotate Square of 9, with degree snap and an on-clock overlay. Levels use `(√P + °/180)²`. A live XRP-USD pivot is read from Coinbase, then Kraken, then CoinGecko.
- Daily delta notification for big-drop days, pinned cycles, riddler alignments, and optional XRP level crosses.
- Hit rates for riddler, official X, and Truth Social posts, shown next to the chance baseline.
- Gzipped SQLite content built from the bundled drop and post archives. Riddler posts can be refreshed from Settings without a rebuild.

**Stack:** Kotlin, Jetpack Compose, Material 3, AndroidX DataStore, WorkManager, Gradle, Python. Android minSdk 26, targetSdk 37.

[Source](https://github.com/HallowedKlanker/Q-Clock-Gann)

### [Wave Synesthesia Lab](https://github.com/HallowedKlanker/Wave-Synesthesia-Lab)

A pitch-to-color and color-to-tone instrument. A note is painted by shifting its frequency up into visible light, and a color is heard by shifting that light back down into a musical octave.

![A note painted as its octave-shifted color](https://raw.githubusercontent.com/HallowedKlanker/Wave-Synesthesia-Lab/main/docs/screenshots/01-sound-to-light.png)

- Octave map between pitch and wavelength, plus chords, beats, consonance, Lissajous figures, and a Chladni plate. Sound is the Web Audio API, and there is no backend.
- Voice and birdsong color trace, image-to-sound, and an expression in `t` that can be plotted and heard.
- In-browser score reader for a photo, scan, or PDF, with correction and MusicXML export. Also imports MusicXML, MIDI, ABC, and ASCII guitar tab. It does not run a neural model.
- Fractals, number spirals, and a circle of fifths share those hues. A Schumann clock model (a simulation, not a live feed) sits beside a cached Tomsk ELF sonogram, and the moon is computed in the browser.
- Static Vite site with a service worker, on GitHub Pages, and the same lab as a Capacitor Android app with the microphone, camera, and photo picker. Version 4.2 adds a four-octave keyboard, a polyphonic wavetable synth, and an approximate Pantone match for a live chord blend.

**Stack:** TypeScript, React, Vite, Vitest, Web Audio API, Capacitor, pdf.js.

[Live site](https://hallowedklanker.github.io/Wave-Synesthesia-Lab/) · [Source](https://github.com/HallowedKlanker/Wave-Synesthesia-Lab)

## GitHub

![GitHub stats for HallowedKlanker](https://github-readme-stats.vercel.app/api?username=HallowedKlanker&show_icons=true&hide_border=true)
