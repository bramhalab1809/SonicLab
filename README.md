# SonicLab

An independent browser-based audio workspace starter. It uses a distinct UI and does not copy VocalRemover.org source code, branding, assets, or private APIs.

## Run locally
Because microphone recording requires a secure context, run through localhost:

```bash
python -m http.server 8000
```

Open http://localhost:8000

No build step or npm install is required.

## Implemented in this starter
- Audio file upload and browser decoding
- Waveform rendering
- Play / pause preview and volume
- Start/end time selection and WAV trim export
- Multi-file audio joining and WAV export
- Microphone recording (WebM where supported)
- Playback speed preview
- Basic BPM estimate (experimental)
- Responsive layout and light/dark theme

## Not yet implemented
- AI vocal / stem separation
- Independent pitch shifting and high-quality time stretching
- Reliable musical key detection
- Karaoke vocal removal / synchronized lyrics
- Production-grade queues, backend processing, and automated test suite

These require dedicated DSP/model components and must not be represented as complete until integrated and tested.

## Notes
- Browser codec support varies. WAV is the safest input/output format.
- Audio is processed locally in the browser in this starter.
- Large files may exceed available browser memory.
- Microphone access requires HTTPS or localhost.
- The BPM result is a heuristic estimate and may be wrong, especially for complex or changing-tempo audio.
