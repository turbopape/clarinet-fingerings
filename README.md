# Clarinet fingering finder

A static, single-file HTML5 app: pick a note on a piano keyboard (or type `F#5`, `Bb4`, `G`) and see the clarinet fingering, with alternates where they exist.

- Written E3 to A6, standard + alternate fingerings
- 3D hands: switch any fingering from the chart to two hands that move to the note, with the thumb shown from behind
- Hand position page (`#hands`): finger pads vs piano-style tips vs flat fingers, each hand, the thumbs, and whether the tone hole seals
- Written / concert pitch toggle for B♭, A, E♭ and bass clarinet
- Keyboard shortcuts: ← → semitone, ↑ ↓ octave
- Works on phone, tablet and desktop; no build step; the 3D view loads three.js r128 from a CDN on first use, everything else works without it

Live: https://turbopape.github.io/clarinet-fingerings/

Fingering drawings from Yamaha's public clarinet fingering chart.
