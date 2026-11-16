# Transcription & Media

## Video Playback

Davar embeds a hardware-accelerated video player powered by **FlyleafLib / FFmpeg**:

- Attach or replace a video anytime via **Media → Attach Video...**.
- Standard transport controls include **Play / Pause**, **-5s / +5s** step buttons, and a **playback speed selector** (`0.5x`–`2.0x`+).
- Clicking anywhere on the **Timeline**, **Chapters**, **Findings**, or **Transcript** seeks the player directly to that timestamp.

---

## Importing Existing Transcripts

Use **Media → Import Transcript (.vtt / .srt / .json)...** to load existing subtitles or Whisper JSON transcripts.

---

## Local Whisper Transcription

Use **Tools → Transcribe Video (Whisper)...** to generate a transcript directly from the attached video:

- **Models**: Manage and download models (`tiny`, `base`, `small`, `medium`, `large-v3`, `large-v3-turbo`) in **Tools → Program Settings & Model Manager... → Models**.
- **Language**: Set to `auto` for automatic detection or specify a language code (e.g., `en`, `de`, `es`, `fr`).
- **Granularity**:
  - **Standard**: Sentence / phrase segments.
  - **Word-level**: One segment per word.
  - **Larger chunks**: Merged ~20s / paragraph blocks.
- **GPU Acceleration**: Toggle GPU usage in **Program Settings → Transcription**.
- **Compress Transcript**: Use **Tools → Compress Transcript (Merge Into Longer Blocks)** to merge fine-grained segments into larger readable blocks.

---

## Synchronized Transcript View

- **Live Search & Filtering**: Filter transcript lines by keyword or speaker. When the loaded transcript has no speaker labels, the speaker column and speaker dropdown are hidden automatically.
- **Follow Playhead**: Automatically scrolls the transcript to keep the currently playing segment visible. Clicking a timestamp in the timeline or summary also scrolls the transcript to that time.
