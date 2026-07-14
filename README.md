# Chord Garden

Plant chili peppers that grow into looping arpeggios. Heat level = harmonic tension.

A single-file audio toy (Tone.js + Canvas, no build step). Tap the soil to plant the
selected seed; the plant grows to maturity over ~6 seconds, then loops its arpeggio.
Tap a mature plant to pull it. Every plant is quantized to a shared key (C) and tempo
(104 BPM, 8-step 8th-note cycle), so any combination of peppers sounds intentional.

## The roster (Scoville → tension)

| Pepper | Chord | Voicing | Character |
|---|---|---|---|
| Hatch | major add9 | C E G D | Warm, open, roasted — the comfort chord |
| Jalapeño | minor 7th | A C E G | A little bite |
| Cayenne | dominant 7th | G B D F | Bright, sharp heat |
| Habanero | 7♯9 (Hendrix chord) | C E B♭ E♭ | Appropriately spicy |
| Ghost | diminished shimmer | B D F A♭ | Rarely plant more than one |
| Carolina Reaper | chaotic cluster | chromatic, random walk | A musical dare |

## Mappings

- Plant X position → stereo pan and arpeggio phase offset (same-type plants interlock).
- Per-variety visual signatures: Reaper jitter-on-pulse, heat shimmer on the hot three,
  Hatch smoke wisps, Ghost translucency flicker.

## Running

Open `index.html` in a browser — that's it. Tone.js loads from the jsDelivr CDN;
audio starts on the first tap (browser autoplay policy). Deploys as a static site
(Netlify: publish directory is the repo root).

## Design

`docs/mockup.html` is the approved silent UI mockup that serves as the visual spec
(dusk-garden palette: plum-ember sky, warm soil). The real build keeps its visuals
and adds the audio engine.

**Explicitly deferred:** watering/pruning, seasons, seed unlocks, saving garden state,
grown-up mode with custom chords. Backlog: occasional char/smoke on mature Hatch
plants with a low-passed "roasted" arpeggio warmth.
