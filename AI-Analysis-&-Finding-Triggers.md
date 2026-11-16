# AI Analysis & Finding Triggers

Davar uses a **two-pass Google Gemini workflow** to organize long transcripts into structured chapters and extract actionable findings.

---

## Two-Pass Analysis Workflow

Launch analysis from **Analysis → Run AI Analysis...**:

1. **Pass 1 — Chapter Segmentation** (default: `gemini-3.5-flash`)
   - Identifies top-level chapters with `start`, `end`, `title`, `tags`, and `summary`.
   - Main chapters appear in the UI immediately while Pass 2 begins.
2. **Pass 2 — Sequential Deep Analysis** (default: `gemini-4-hydrogen`, with automatic fallback if needed)
   - Processes each main chapter **sequentially** using only that chapter's transcript slice (`StartSeconds - 5s` to `EndSeconds + 5s`).
   - Generates **subchapters** and **findings/flags** (`Info`, `Warning`, `Critical`) with both `start` and `end` timestamps.
   - As each chapter completes, its subchapters, findings, and timeline markers are added to the UI immediately.

---

## Per-Chapter & Combine Actions

- **Create Sub-Chapters / Additional Deep Analysis**: Run Pass 2 on a single selected chapter without re-running the entire project.
- **Combine Chapters**: Enter **Analysis → Combine Chapters Mode**, select multiple main chapters, and run **Combine Selected Chapters** to merge them with AI.
- **Raw JSON & Archives**: Every AI run is archived inside the project; inspect the latest combined JSON in the **Raw JSON** tab or import external JSON via **Media → Import Analysis JSON...**.

---

## Custom Finding Triggers

To automatically flag recurring topics, sponsors, or specific people/streamers during Pass 2:

1. Open **Tools → Program Settings & Model Manager...** and select the **Finding Triggers** tab.
2. Enter a **Category / Trigger Name** (e.g., `Streamer Mention`), choose a **Severity** (`Info`, `Warning`, or `Critical`), and describe the **Keywords or Condition** (e.g., `Any mention of streamers X, Y, or Z`).
3. Click **+ Add Trigger**.
4. Use the checkbox next to any trigger to enable or disable it without deleting it.

Enabled triggers are injected into Pass 2 prompts so Gemini creates a finding spanning the start and end timestamps of every matching mention.
