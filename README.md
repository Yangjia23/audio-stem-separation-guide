# Audio Stem Separation & Vocal Removal Guide

A concise, practical reference for **AI vocal removal**, **4-stem separation** (vocals, drums, bass, other), **FFmpeg instrumental mixing**, and **client-side BPM / musical key detection**.

> Looking for a hosted browser tool without local Python/GPU setup? Try **[Duostem](https://duostem.app/)** (powered by `htdemucs`, 5 free guest minutes/day, automatic 24-hour file deletion) or the 4-stem mixer at **[duostem.app/stem-splitter](https://duostem.app/stem-splitter)**.

---

## 1. Mixing True Instrumentals with FFmpeg

When running 4-stem separation (`vocals`, `drums`, `bass`, `other`), a common mistake is using only the `other` stem as an instrumental—which drops percussion and bass. To rebuild a true full-groove instrumental, sum `drums + bass + other` without clipping:

```bash
ffmpeg -i drums.wav -i bass.wav -i other.wav \
  -filter_complex "amix=inputs=3:duration=longest:dropout_transition=0:normalize=0" \
  -c:a libmp3lame -b:a 320k instrumental.mp3
```

### Extracting Audio from Video (MP4 / MOV) Before Separation

```bash
ffmpeg -i input.mp4 -vn -c:a flac extracted-audio.flac
```

---

## 2. Local Demucs (`htdemucs`) Quick Start

```bash
pip install -U demucs

# 2-stem vocal/instrumental split
demucs --two-stems=vocals -n htdemucs "track.mp3"

# Full 4-stem split (vocals, drums, bass, other)
demucs -n htdemucs "track.mp3"
```

---

## 3. Server-Side GPU vs. In-Browser Web Audio

| Task | Recommended Runtime | Why |
| :--- | :--- | :--- |
| **Vocal Removal / 4-Stem Splitting** (`htdemucs`) | Server GPU (or local GPU) | 80–160 MB model weights + high float32 tensor memory cause slowdowns or tab crashes on mobile browsers. |
| **BPM & Tempo Detection** | 100% Browser (Web Audio API) | Instant local decoding, zero upload latency, zero server cost ([try in-browser BPM Finder](https://duostem.app/bpm-finder)). |
| **Musical Key & Camelot Wheel** | 100% Browser (Web Audio API) | Chroma feature extraction runs locally in seconds ([try in-browser Song Key Finder](https://duostem.app/song-key-finder)). |

---

## 4. Technical Deep Dives

- [Why Vocal Removal Still Can't Run Fast in the Browser](https://duostem.app/blog/why-vocal-removal-cant-run-in-browser)
- [Demucs Vocal Bleed Test & Quality Notes](https://duostem.app/blog/vocal-bleed-test-demucs)
- [Why BPM and Musical Key Detection Belongs in the Browser](https://duostem.app/blog/why-bpm-key-detection-runs-in-browser)

## License

MIT
