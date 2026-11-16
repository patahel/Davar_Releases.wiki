# Exporting Documents & Clips

All export workflows are available under the **Export** menu (and the toolbar **Export** button).

---

## Export Documents (`Export → Export documents...`)

Choose your **Destination folder**, **Base file name**, and any combination of output formats:

- **Word (`.docx`)**: Formatted with native Word Heading styles (`Heading 1`–`Heading 3`), optional native Table of Contents with page numbers and a page break after the TOC, `#tag` styling, and optional custom `.docx` template support.
- **PDF (`.pdf`)**: Styled to match the Word export settings, including Table of Contents with page numbers.
- **Markdown (`.md`)**: Clean plain-text report with `#tag` hashtags.
- **Transcript (Separate file)**: Export the working transcript independently as `.txt`, `.srt`, `.vtt`, or `.json`.

### Document Contents

Toggle exactly which sections to include:
- **Table of contents** (Word & PDF)
- **Chapters & subchapters**
- **Findings & flags**
- **Timeline notes**
- **Clips & timespans**
- **Tags & hashtags**
- **Full transcript**

Enable **Open folder when done** in the footer to open the destination directory in File Explorer immediately after export.

---

## Export Clips (`Export → Export clips...`)

Opens the dedicated clip export window:

- **Left Panel (Preview Player)**: Click any clip on the right to seek to its start time and preview it directly inside the dialog (playback only starts when you click a clip).
- **Right Panel (Clip Checklist)**: Review clip titles, time ranges, and descriptions; use **Select All / Select None** or individual checkboxes to choose which clips to export.
- **Output**: Choose the destination folder and video format (`.mp4` or `.mkv`) to render each selected clip via FFmpeg.

---

## Quick Single-Format Exports

The **Export** menu also provides one-click shortcuts for **Markdown (`.md`)**, **PDF (`.pdf`)**, **Word (`.docx`)**, and **DaVinci Resolve Markers (`.csv`)**.
