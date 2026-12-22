# 8D Audio Mix — Web Studio

**Turn any song into 8D audio, right in your browser.**

Live demo: **[https://8d-audiomix.netlify.app](https://8d-audiomix.netlify.app/)**

By [Kotti Satyanarayana](#author)

---

## Contents

- [About](#about)
- [Features](#features)
- [Quick start](#quick-start)
- [Using the studio](#using-the-studio)
- [Presets](#presets)
- [Export formats](#export-formats)
- [How it works](#how-it-works)
- [Audio quality](#audio-quality)
- [Browser support](#browser-support)
- [Deployment](#deployment)
- [Privacy](#privacy)
- [License](#license)

---

## About

8D Audio Mix is a complete 8D audio studio in **one file: `index.html`**.

Drop in a track and it starts orbiting around your head. Pick a preset or dial every
parameter by hand, hear the change as it plays, then render and download the result as
MP3 or WAV.

- No build step, no dependencies, no server, no tracking.
- Nothing is uploaded. Decoding, processing and encoding all happen in the tab.
- Works offline, straight from a folder, or from any static host.
- The one file you deploy is the entire application.

---

## Features

**Sound**

- Orbits any track: MP3, WAV, M4A, AAC, OGG, FLAC or Opus
- 25 presets, each a complete parameter set
- 31 controls across Feel, Motion, Space, Tone and Output, every one explained in place
- Speed from 0.5× to 1.5×, pitch following the speed, stretched by the studio itself
- Six orbit shapes: circle, ellipse, figure-8, pendulum, spiral, Lissajous
- Reverb on or off, with a tail up to six seconds
- Head shadow, interaural delay, pinna notch, crossfeed and optional mono bass
- Look-ahead limiter holding output at −1.0 dBFS true peak

**Interface**

- Top-down orbit visualiser showing where the sound is right now — blue for the left ear,
  coral for the right
- Every preset draws its own path on the dial before you commit to it
- A/B bypass for an instant comparison against the dry track
- Shuffle to build a fresh setting, and Save preset to keep your own as the dashed
  *My Preset* chip
- Phone layout: shorter page, player docked to the bottom with a seek bar, a small live
  dial while you scroll, and finger-sized buttons everywhere
- Settings and your saved preset come back on your next visit

**Export**

- MP3 at 128 / 192 / 256 / 320 kbps, or *match source* to keep your file size
- WAV at 16-bit, 24-bit or 32-bit float
- Exact output size shown before you render
- Renders several times faster than real time

---

## Quick start

1. Open the [live studio](https://8d-audiomix.netlify.app/) — or download
   [`index.html`](index.html) and open it in your browser.
2. Drop an audio file onto the dial, or tap it to browse.
3. Playback starts immediately. Choose a preset or adjust the controls.
4. Choose MP3 or WAV, name the file, and hit **Render & download**.

🎧 **Use headphones.** On speakers both ears hear both drivers, the level and delay
differences cancel out, and the effect collapses back to the middle of the room.

---

## Using the studio

### Presets

Start with **Classic** for the familiar 8D feel; **Subtle** is best for real listening.
**Slowed + Reverb** drops the pitch 8 % (0.92×) and adds a warm tail, **Slowed** drops the
pitch with no reverb, and **Reverb** gives you the tail at full speed. **Space** and
**Headphone test** push the effect as far as it goes.

Press **Reset** to return every control — speed included — to its default.
**Save preset** keeps your own setting as the dashed *My Preset* chip.

### Controls

Everything applies while the track plays. Six of the finer controls sit under *More*
inside their group, and each control has a **?** that opens a one-line explanation.

| Group | What it sets |
|---|---|
| **Feel** | Speed (slow-mo) and the reverb switch |
| **Motion** | Seconds per lap, sync to BPM, shape, width, depth, direction, starting angle |
| **Space** | Head shadow, interaural delay, swirl, distance behind the head, elevation, crossfeed, mono bass, reverb size, mix, damping, pre-delay, width and tail lag |
| **Tone** | Bass and air |
| **Output** | Output trim, normalise to −1 dBFS, soft limiter |

### On a phone

The player is docked to the bottom of the screen: seek bar, Stop / Play / A/B / loop within
thumb reach, and a small live dial that stays put once the big one has scrolled away — tap
it to jump back to the top. Swiping over the dial scrolls the page instead of moving the
dial, and a slider only moves when you mean to move it.

---

## Presets

| | | |
|---|---|---|
| Classic | Subtle | Wide |
| Intimate | Figure-8 | Pendulum |
| Spiral | Vertigo | Chaos |
| Slowed | Reverb | Slowed + Reverb |
| Nightcore | — | — |
| Hall | Cathedral | Cave |
| Tunnel | Space | Underwater |
| Rave | Sleep | Café |
| Lo-fi | Boom bap | Headphone test |

Each preset sets **every** parameter, not just one or two. Measured over a full render,
Subtle and Sleep stay deliberately gentle while Wide and Space push right to the edge.

---

## Export formats

| Format | Options | Notes |
|---|---|---|
| **MP3** | 128 · 192 · 256 · 320 kbps · *match source* | Compressed, identical duration, the right choice most of the time |
| **WAV** | 16-bit · 24-bit · 32-bit float | Uncompressed and lossless |

### Why a WAV is so much bigger than an MP3

Nothing is going wrong — WAV simply is not compressed:

```
8 MB MP3   ≈ 3m20s at ~320 kbps   (compressed: discards what you can't hear)
53 MB WAV  = the same 3m20s       (raw PCM: 44,100 samples/sec × 2ch × 3 bytes)
```

The duration and the audio are identical. The size panel shows all three numbers before
you render, and **match source** picks the MP3 bitrate that reproduces your input file's
size.

---

## How it works

- **One file.** `index.html` is ~419 KB and self-contained: styles, markup, the engine, an
  embedded Archivo font and the MP3 encoder are all inlined.
- **The engine** is a hand-written DSP chain on the Web Audio API: bass and air shelving,
  head-shadow filters, fractional-delay interaural time difference, a pinna notch, a
  Freeverb-style reverb, crossfeed, mono bass and a limiter.
- **The limiter** looks 384 samples ahead, holds its gain for 15 ms and recovers over
  150 ms, applying the same gain to both ears. It only acts on peaks that reach the
  ceiling, so ordinary material passes through untouched.
- **Speed** is handled by the studio rather than the browser. At 1.00× the browser plays
  the song itself; at any other speed the studio resamples it in half-second pieces and
  keeps up to 30 seconds ready, so there is no gap and no treble fizz. Speed changes
  crossfade over 0.12 s, and the export uses the very same resampler — what you hear is
  what you get.
- **Playback** runs on an `AudioWorklet` when the browser offers one, which includes a file
  opened straight from disk. Where there is no audio thread (very old browsers, a page on
  plain `http://`), a look-ahead queue on the page keeps output smooth and gap-free.
- **Latency.** The page asks for a generous audio buffer, about 0.24 s of output delay, so
  a busy device never runs dry; that is why a control change is heard a moment after you
  make it.
- **MP3 encoding** is LAME compiled to JavaScript and bundled inside the file, which is why
  MP3 export needs no server and no ffmpeg.
- **State** lives in `localStorage` under `orbit8d.v2` and `orbit8d.mine`.

---

## Audio quality

- **No hiss at any speed.** Slowed, Slowed + Reverb, Nightcore, the shuffles and the Speed
  slider are resampled by the studio, not by the browser, so the treble stays clean.
- **Loud songs stay clean.** The limiter holds every peak at −1.0 dBFS true peak instead of
  clipping, so heavily limited masters do not crackle.
- **Exports are transparent.** A track that never reaches the limiter exports
  byte-identical to a straight render of the engine. Very loud tracks come out up to about
  1.4 dB quieter, at the same file size and the same peak.
- **No stray clicks.** Play, Pause, Stop, seeking, A/B, loop, preset and speed changes all
  fade in 3–12 ms, so the loudest click sits below −60 dBFS.
- **No dropouts.** The output stays clean even when the device is busy, for example while a
  render runs in the background.
- **Normalise** targets −1.0 dBFS *true* peak — the inter-sample peak, not the sample
  peak — which is the standard ceiling for lossy delivery.

---

## Browser support

Works in current Chrome, Edge, Firefox and Safari (14.1+), at phone and desktop sizes.
MP3 encoding is the most demanding part of the app; WAV export works everywhere. For the
smoothest live playback, keep the tab in the foreground.

---

## Deployment

The studio is a single static file, so any static host can serve it:

- **Netlify** — drag `index.html` onto [app.netlify.com/drop](https://app.netlify.com/drop)
- **GitHub Pages, Cloudflare Pages, Vercel** — upload the file to the repository root
- **Your own server** — copy it into any web directory

Keep `index.html` at the root of what you publish so the site's main URL serves it
directly. HTTPS is recommended for downloads and for browser features in general; the
studio sounds the same opened from a folder on your own machine.

---

## Privacy

There is no backend, no analytics and no upload. Your audio is decoded, processed and
encoded inside your browser tab, and nothing about it leaves your device.

---

## License

Free to use, modify and share. The bundled MP3 encoder is LAME, compiled to JavaScript,
distributed under the LGPL (see `vendor/lame.min.js` in the full project).

---

## Author

**Kotti Satyanarayana**

- Live: **[https://8d-audiomix.netlify.app](https://8d-audiomix.netlify.app/)**
- Studio: [`index.html`](index.html)

Headphones on. 🎧
