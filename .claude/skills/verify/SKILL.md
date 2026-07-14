---
name: verify
description: Build/launch/drive recipe for verifying Chord Garden end-to-end.
---

# Verifying Chord Garden

Single static file, no build. Surface is the browser page (`index.html`).

## Launch & drive (headless Playwright)

- `npm install playwright` in a scratch dir (npm registry is reachable from the
  remote sandbox; CDNs like jsdelivr are NOT).
- Chromium executable: `/opt/pw-browsers/chromium-1194/chrome-linux/chrome`
  (the `PLAYWRIGHT_BROWSERS_PATH` symlink dir may not match the installed pw version;
  glob for `chromium-*/chrome-linux/chrome`).
- Launch args: `--autoplay-policy=no-user-gesture-required --no-sandbox`.
- Tone.js loads from jsdelivr; in the sandbox, `page.route('**cdn.jsdelivr.net/npm/tone**', ...)`
  and fulfill with a local copy pulled from
  `https://registry.npmjs.org/tone/-/tone-14.8.49.tgz` (path `package/build/Tone.js`).
- Load via `file:///.../index.html`, viewport 1280x800 → soil line is at y = 0.78·H = 624.

## Flows worth driving

- Plant: click soil (y between 0.35·H and SOIL+30). First click also starts audio —
  check `Tone.context.state === 'running'`, `Tone.Transport.state === 'started'`, bpm 104.
- Observe notes: monkeypatch `Tone.Synth.prototype.triggerAttackRelease` to push note
  names to `window.__notes` (app state like `plants` is script-scoped, not on `window`).
  Plants are silent until mature (~6s), so wait ≥6.5s before expecting arpeggio notes.
- Pull: click within ±34px of the plant's x, y between ~(SOIL − h·1.15) and SOIL+14 —
  y≈590 is safe. Its notes should stop (allow ~1 lookahead note).
- Note-filter gotcha: voicings overlap across varieties (e.g. D4 is in both Cayenne
  and Reaper) — filter on notes unique to the variety under test.
- Probes that held: 25 rapid plants (cap is 14), sky/tray clicks (no-ops), viewport resize.
