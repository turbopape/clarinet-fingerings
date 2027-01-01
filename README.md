# Clarinet fingering finder

A static, single-file HTML5 app: pick a note on a piano keyboard (or type `F#5`, `Bb4`, `G`) and see the clarinet fingering, with alternates where they exist.

- Written E3 to A6, standard + alternate fingerings
- 3D hands: switch any fingering from the chart to two hands that move to the note, with the thumb shown from behind
- Left E♭ lever switch for 18-key clarinets: adds the lever to the 3D clarinet and its fingerings to G♯3, D♯5 and the altissimo
- Hand position page (`#hands`): the good position and the two bad ones explained with drawings, then finger pads vs piano-style tips vs flat fingers in 3D, each hand, the thumbs, and whether the tone hole seals
- Two step-by-step lessons on that page: the turned left wrist as the basic position, with the index rolling onto A and G♯, and rocking the left thumb onto the register key
- Written / concert pitch toggle for B♭, A, E♭ and bass clarinet
- Keyboard shortcuts: ← → semitone, ↑ ↓ octave
- Works on phone, tablet and desktop; no build step; the 3D view loads three.js r128 from a CDN on first use, everything else works without it

Live: https://turbopape.github.io/clarinet-fingerings/

Fingering drawings from Yamaha's public clarinet fingering chart. Extra alternates (B4 and C5 trills with the top side key, F♯6 and G♯6 with side keys) after the Woodwind Fingering Guide, https://www.wfg.woodwind.org/
