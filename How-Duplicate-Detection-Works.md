## Overview

Video Duplicate Finder does **not** compare files byte-by-byte. Instead, it
analyzes the **visual content** of videos and images — meaning it can find
duplicates even if they were re-encoded, resized, or have different file formats.

---

## For Videos

The app samples a number of frames spread evenly across each video (configurable
via **Thumbnail Count** in settings). Each frame is then compared against the
corresponding frame of every other video.

Two videos are considered duplicates when their frames look similar enough —
controlled by the **Similarity Threshold** setting (default: 96%). A higher
value means the videos must look almost identical; a lower value is more lenient
and will catch more duplicates, but may also produce false positives.

> **Tip:** 1–3 thumbnails with a 95–97% threshold works well for most
> collections. Use a lower threshold if your duplicates have visible differences
> like watermarks or slight color grading.

---

## For Images

Images are compared the same way as individual video frames — purely by visual
content. Resolution and file format don't matter.

---

## Duration Filtering

Videos that differ significantly in length are skipped before any visual
comparison takes place (configurable via **Duration Difference** in settings,
default: 20%). This speeds up scanning for large collections.

---

## What It Can and Cannot Detect

**Can detect:**
- Re-encoded or re-compressed duplicates
- Duplicates at different resolutions
- Videos with overlaid watermarks or logos
- Horizontally flipped/mirrored versions (if enabled in settings)
- Partial clips from a longer video (via audio fingerprinting — see
  [Partial Clip Detection](https://github.com/0x90d/videoduplicatefinder/wiki/Partial-Clip-Detection))

**Cannot detect:**
- Videos with heavy edits, color changes, or speed adjustments
- Audio-only duplicates
- Duplicates where frames look visually very different