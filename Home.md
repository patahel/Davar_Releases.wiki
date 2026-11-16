# Davar — Transcript Analysis Studio

**Davar** is a Windows desktop application (.NET 10 / WPF) for transcribing video/audio, structuring content into chapters and subchapters with Google Gemini AI, annotating timelines with notes and video clips, and exporting formatted reports and video segments.

---

## Key Capabilities

- **Local Whisper Transcription & Transcript Import**: Transcribe videos locally with downloadable Whisper models (`tiny` through `large-v3-turbo`) or import existing `.vtt`, `.srt`, and `.json` transcripts.
- **Two-Pass AI Analysis (Google Gemini)**:
  - **Pass 1**: Segments the transcript into main chapters.
  - **Pass 2**: Runs sequentially chapter-by-chapter to generate subchapters, summaries, tags, and timestamped findings/flags—updating the UI live as each chapter finishes.
- **Custom Finding Triggers**: Define reusable triggers (e.g., specific streamers, sponsors, or topics) with severities (`Info`, `Warning`, `Critical`) to flag relevant segments with start and end timestamps.
- **Interactive Timeline & Overview Minimap**: Scrub video, zoom and pan across chapters/subchapters, view findings as start-to-end span lines, and create timestamped **Notes** and **Clips**.
- **Flexible Exports**:
  - **Documents**: Word (`.docx` with native Table of Contents and customizable style templates), PDF (`.pdf`), Markdown (`.md`), and standalone transcripts (`.txt`, `.srt`, `.vtt`, `.json`).
  - **Video Clips**: Preview clips in-app and batch-export selected segments as `.mp4` or `.mkv` using FFmpeg.

---

## Wiki Pages

- [[Getting Started|Getting-Started]]
- [[Transcription & Media|Transcription-and-Media]]
- [[AI Analysis & Finding Triggers|AI-Analysis-and-Triggers]]
- [[Timeline & Annotations|Timeline-and-Annotations]]
- [[Exporting Documents & Clips|Exporting-Documents-and-Clips]]
- [[Settings & Word Templates|Settings-and-Templates]]
- [[Project Format & Autosave|Project-Format-and-Autosave]]
