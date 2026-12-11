# PEREHVAT (ПЕРЕХВАТ)

**An 8-bit style SIGINT radio-monitoring station simulator. Bilingual UI: Russian / English.**

A cross-platform web application written from scratch in TypeScript / React / Next.js,
inspired by [Game_SIGINT](https://github.com/YD1RUH/Game_SIGINT) (Octacons / YD1RUH).
The original ships as a Windows exe; PEREHVAT runs in any modern browser on Windows,
macOS, Linux and Android — no installation required.

> All operations, agencies, satellites and data are fictional. The simulator is built for
> training purposes and does not connect to real radio equipment. Intercepting someone
> else's radio transmissions without permission is prohibited by law.

The Russian version of this file: [README.ru.md](README.ru.md).

## Features

- **Operator room** — a pixel-art scene with four monitors, coffee, a cat, a lo-fi player
  and a focus meter. Keys `1–4` open the monitors, `5` the training briefcase, `Esc`
  returns to the room. Day/night lighting, a sunbeam through the window by day, glowing
  screens and a desk lamp by night.
- **SDR** — build the receiving chain: 7 receivers, 8 antennas, 4 cables, LNA, gain,
  span. Canvas spectrum + waterfall: dBm and frequency scales, classic SDR palettes
  (PHOSPHOR, VIRIDIS, INFERNO, OCEAN, GRAY, AMBER), signal markers, peak-hold,
  a crosshair readout, a draggable bandpass filter, and **Ctrl+wheel span zoom**.
  A built-in HELP screen explains how to read the spectrum and the waterfall.
- **Demodulator** — signal identification, data reception (needs SNR headroom and
  focus), cryptanalysis: Caesar (with frequency analysis), Vigenere (with index of
  coincidence), XOR stream cipher (known-plaintext recovery), rail fence + Caesar.
  Pulse oscilloscope and an ELINT library for radar operations, 90-second telemetry
  recording.
- **GEO** — direction finding: three DF posts, bearing lines, click the map to mark the
  target, two bearing refinements per operation. Satellite tracker: TLE, world map
  (world-atlas), ground track, visibility circle, AOS/LOS, AZ/EL, auto-tracking, Doppler,
  SDR-tracker link, time warp up to x600 and a "TO AOS" jump.
- **Mail** — Center briefings, a report form checked field by field, an attempt log,
  operation abort, 1–3 star grading.
- **Briefcase** — 11 training modules with quiz questions.
- **Sound** (Web Audio API): ether noise, Morse with real timing, an FSK beeper,
  a voice-like signal, Doppler tone shift, 5 procedural lo-fi tracks.
- **Autosave** — progress and settings live in localStorage (resettable in Settings).
- **Bilingual interface** — the `RU / EN` button in the top bar switches everything,
  including mission briefings, report forms and the messages you decrypt (ciphers work
  over both the Russian and the Latin alphabet). The choice is remembered.

## Operations

| Code | Target | Analysis |
| --- | --- | --- |
| OP-01 | VHF jammer in a harbour | jamming class from the spectrum |
| OP-02 | HF numbers station | Caesar cipher |
| OP-03 | Fake cell tower | registration traffic analysis |
| OP-04 | GPS spoofing | spoofing proof |
| OP-05 | X-band radar | ELINT library |
| OP-06 | FSK data burst | Vigenere cipher |
| OP-07 | Drone telemetry | XOR with known plaintext |
| OP-08 | Morse on HF | rail fence + Caesar |
| OP-09 | GEO satellite, L-band | unauthorized transponder |
| OP-10 | LEO satellite 437 MHz | Vigenere + telemetry recording |

Every attempt is freshly generated: frequencies, coordinates, keys and decoys are random.

## Spectrum & waterfall: a quick cheat sheet

- **Spectrum (top pane)** — frequency horizontally, level in dBm vertically. The dashed
  line is the noise floor; anything steadily poking above it is a signal. A dim amber
  trail is the peak-hold of maxima (reveals blinking signals).
- **Waterfall (bottom pane)** — the same frequency, but time runs downward. A solid
  ribbon is a constant signal; dashed rows mean a blinking signal (radar); a "snake"
  means the frequency drifts (sweep jammer, Doppler); a bright "hat" is a strong carrier.
- **Controls**: drag on the spectrum to tune; the blue square handles at the filter edges
  or the mouse wheel change the filter width; **Ctrl + wheel zooms the span** (peaks
  spread apart, narrow signals separate; the RESET button restores the view);
  ← → fine-tune (Shift for bigger steps), ↑ ↓ the filter. 0.5/3/12/50 kHz presets are buttons.
- **Waterfall palette**: the PALETTE button on the SDR monitor (or in Settings) switches
  the color scale — classic SDR palettes. The choice is remembered.
- **Lock**: the filter covers the signal + SNR ≥ 6 dB → the frame turns green,
  "SIGNAL IN FILTER". Data reception requires SNR ≥ 12 dB; the SNR meter shows 6/12 dB marks.
- Signal types and their appearance: the HELP button on the SDR monitor.

## Running (any OS: Windows / macOS / Linux)

Node.js 18+ required.

```bash
npm install
npm run dev        # development: http://localhost:3000
```

Production:

```bash
npm run build
npm start          # http://localhost:3000
```

The offline build: `OFFLINE=1 npm run build` (the config in `next.config.mjs` enables
`output: 'export'` and a relative `assetPrefix`), output in `out/` — open `index.html`
by double-click; no internet needed, the map data is bundled. A ready-made archive
`perehvat-offline.zip` can be built with `python scripts/make_offline.py` (see below)
or downloaded from the project Releases.

If the double-click does not work, serve the folder locally:

```bash
# Python:
cd /d E:\path\to\perehvat-offline && python -m http.server 8000
# then http://localhost:8000

# Node.js:
npx serve .    # inside the perehvat-offline folder
```

## Tech

- Next.js 14 (App Router) + React 18 + TypeScript
- zustand + persist (state and autosave)
- Canvas API — spectrum, waterfall, oscilloscope
- SVG + world-atlas (topojson) — maps, bearings, satellite tracks
- Web Audio API — all sound is synthesized, no audio files
- Simplified Keplerian orbits + GMST (simulation-grade accuracy, as in the original)

## Structure

```
app/                 # Next.js: layout, page, 8-bit styles
components/          # Spectrum (canvas), WorldMap (SVG), game/* (room and monitors)
hooks/useReceiver.ts # shared receiving-chain model
lib/game/            # core: mission generator, ciphers, orbits, audio, store, i18n
public/              # pixel font Press Start 2P (Cyrillic), map data
```

## Credits

The idea and spirit — [Game_SIGINT](https://github.com/YD1RUH/Game_SIGINT) by Octacons / YD1RUH.
PEREHVAT is an independent implementation with different code, different graphics and a bilingual interface.

73!
