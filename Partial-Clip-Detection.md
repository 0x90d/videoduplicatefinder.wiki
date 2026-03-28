## What it does

Partial clip detection finds videos that are **excerpts of a longer video** — for example, a highlight reel, a trailer, or a segment cut from a full recording. It works independently of visual similarity: it uses **audio fingerprinting** to compare the audio tracks, so it works even when the clip has been re-encoded, cropped, or has different visual quality from the source.

When a match is found, both videos appear together in the duplicate list. The shorter video is tagged with a **Clip Offset** (e.g., `@ 00:04:54`) showing exactly where in the longer video the clip begins.

## Requirements

- Both videos must have an audio track
- The clip must be at least as long as the **Min clip / source ratio** setting (default 10% of the source duration)
- FFmpeg must be available (required for audio extraction — same requirement as the rest of VDF)

## How to enable

1. Open **Settings → Scanning**
2. Scroll to the **Partial Clip Detection** section at the bottom
3. Check **Enable Partial Clip Detection**
4. Optionally adjust the two thresholds (see below)
5. Run a scan as normal — partial clip detection runs automatically as a second phase after visual duplicate detection

> **Note:** On the first scan with this feature enabled, VDF extracts and caches an audio fingerprint for every video in your database. This takes extra time proportional to the number and length of your videos. Subsequent scans reuse the cached fingerprints, so they are much faster.

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Min clip / source ratio (%)** | 10 | The clip must be at least this percentage of the source duration. Raise this to ignore very short excerpts; lower it to catch shorter clips. |
| **Min audio similarity (%)** | 80 | How closely the audio fingerprints must match. Lower this if clips were re-encoded with heavy compression or audio processing. 70–75% is a reasonable minimum. |

## Interpreting results

Partial clip results appear in the normal duplicate list alongside visual duplicates. Look for:

- **Clip Offset column** — shows `@ hh:mm:ss` for the shorter video, indicating where within the source it starts. The longer (source) video has no offset shown.
- **Similarity column** — reflects how closely the audio fingerprints matched (lower than visual duplicates is normal; re-encoding always introduces some divergence).
- The group always contains the source video plus all detected clips. The source video is automatically considered "best" by duration-based auto-selection, so **Check lower quality / duration** will mark all clips for deletion.

## Limitations

- Detection quality depends on how similar the audio tracks are after re-encoding. Heavy lossy compression, pitch shifts, or significant EQ changes will reduce the similarity score and may require lowering the threshold.
- Files without audio tracks are automatically skipped and flagged; they do not cause errors.
- Partial clip detection only runs on videos not already matched by visual duplicate detection. If two videos are already in the same visual duplicate group, they are not re-examined as clip/source pairs.
- Very short clips (under ~5 seconds of audio) may not produce enough fingerprint data to match reliably.

## Troubleshooting

**A clip is not detected even at low similarity thresholds**
- Enable **Extended FFTools Logging** in Settings → Scanning and re-run the scan. The log will show the fingerprint block count for each eligible video and the similarity score for each pair tested.
- If the block count for a file is 0 or missing, the audio could not be extracted — check that FFmpeg can read the file and that the file has an audio stream.
- If the block count looks correct but similarity is very low (below 50%), the audio tracks may have been processed too differently (e.g., different pitch, time-stretched) for fingerprint matching to work.

**The scan database needs to be reset**
If you enabled partial clip detection after your database was already built, the first rescan will extract fingerprints for all files. If files that existed before the feature was enabled are still not getting fingerprints extracted, delete the scan database (Settings → Custom Database Folder, or the default location) and run a fresh scan.
