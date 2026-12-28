# Hauz Audio Studio

**An audio editor that runs in your browser: a single HTML file with no installation, no sign-up and no audio uploads.**

[**▶ Open online**](https://hauzi4ek.github.io.github.io/Hauz-Audio-Studio/) · [Русский](README.md) · version 1.1

![Editor: waveform, selection and markers](docs/screenshots/01-editor.png)

Record from your microphone, edit, reduce noise, equalize, adjust loudness and export to WAV or FLAC. All processing happens on your device: the app makes no network requests and uses no third-party libraries.

> The user interface is currently in Russian only.

## Features

**Recording**
- Microphone recording: append to the end, insert at the cursor, or replace the selection.
- Checkpoints while recording: after a tab crash the app offers to restore the recording.

**Editing**
- Cut, copy, paste, delete, silence, fade in and fade out.
- Undo and redo (up to 30 steps, limited by memory).
- Markers, mouse-wheel zoom, numeric input for selection boundaries.

**Views**
- Waveform, spectrogram, or both.
- Linear or logarithmic frequency scale, 60 / 90 / 120 dB range.

![Waveform and spectrogram](docs/screenshots/02-spectrogram.png)

**Processing**
- 5-band parametric EQ with low and high cut and real-time preview.
- Spectral noise reduction based on a noise profile.
- Gain in dB or percent with clipping protection.
- Peak, RMS or LUFS normalization.
- Pitch shifting without changing length, tempo change without changing pitch.
- Noise gate.
- Re-applying the same effect replaces the previous pass instead of stacking (optional).

![Equalizer](docs/screenshots/03-equalizer.png)

**Saving**
- Export to WAV (16-bit, 24-bit, 32-bit float) and FLAC (16-bit and 24-bit).
- `.hauz` project files store audio, markers, EQ and gate settings.
- Autosave in browser storage.

**Extras**
- Remappable keyboard shortcuts that work with any keyboard layout.
- Built-in diagnostics (Файл → Диагностика…) for microphone problems.

![Keyboard shortcut settings](docs/screenshots/04-hotkeys.png)

## Running it

**Online.** Follow the “Open online” link and allow microphone access when the browser asks.

**Locally.** Download `index.html` and open it in Chrome or Edge. If the microphone does not work, serve the folder and open `http://localhost:8000`:

```
python -m http.server 8000
```

Browsers only grant microphone access in a secure context: HTTPS, `localhost`, or (in desktop Chrome and Edge) a local file. Also check the microphone permission in your operating system.

## Privacy and storage

Autosave and settings stay in your browser and are separate for each address. Clearing site data removes the autosave, so save a project or export important work. The app itself sends nothing; the hosting provider may keep its own access logs.

## Limitations

- Mono only: stereo files are mixed down on import.
- Supported input formats depend on your browser; imported audio may be resampled to your audio system’s rate.
- No MP3 export.
- Tested with automated Chromium tests using synthetic signals and a simulated microphone. Firefox, Safari and real phones have not been tested.
- Long recordings need a lot of memory (about 640–690 MB per hour, roughly double while editing). Cutting in an hour-long track pauses for about a second, and only one undo step is kept.
- Noise reduction is designed for steady noise.
- Pitch and tempo changes sound best on voice within ±3 semitones.

Screenshots use synthetic demo audio.
