# 🎵 Audio Visualizer

A real-time audio visualizer built with the **Web Audio API**. Zero dependencies — pure HTML, CSS, and JavaScript in a single file.

## Features

- **4 Visualization Modes**
  - **Bars** — frequency spectrum bars with color-coded intensity
  - **Wave** — oscilloscope-style time-domain waveform
  - **Circle** — radial frequency display
  - **Mirror** — symmetrical bar visualization
- **Mic Input** — visualize live microphone audio
- **File Input** — drag & drop or browse any audio file (MP3, WAV, OGG, etc.)
- **Gain Control** — boost the signal for quiet inputs
- **Peak Meter** — live peak level readout
- Retro CRT aesthetic with scanline overlay

## Usage

1. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari)
2. Click **Mic** to visualize live microphone input, or **File** to load an audio file
3. Switch between visualization modes using the mode buttons
4. Adjust **Gain** to increase sensitivity
5. You can also drag & drop an audio file onto the page

> **Note:** Microphone access requires HTTPS or localhost in most browsers.

## Tech Stack

- Web Audio API (`AudioContext`, `AnalyserNode`)
- Canvas 2D API
- Vanilla JS / HTML / CSS — no build step needed

## Browser Support

| Browser | Support |
|---------|---------|
| Chrome  | ✅ Full |
| Firefox | ✅ Full |
| Safari  | ✅ Full |
| Edge    | ✅ Full |

## License

MIT
