# How Duplicate Detection Works

Video Duplicate Finder does **not** compare files byte by byte. It analyzes the **visual content** of videos and images, which is why it finds duplicates even when they were re-encoded, resized or saved in a different format.

## For videos

The scanner samples a number of frames spread evenly across each video (**Frames sampled per video** in Settings > Scanning; 1 = midpoint only, 3 = at 25/50/75% and so on). Each sampled frame is stored in the database as a small grayscale fingerprint (16x16 or 32x32 pixels, chosen on first launch).

Two videos count as duplicates when their frames are similar enough, controlled by the **Similarity threshold**. 100% only finds near-identical frames, around 95% catches typical re-encodes, and lower values also surface watermarked or cropped copies at the cost of false positives. The [scan profiles](Setup-&-Use#what-to-look-for) set this for you: 98% for *Exact & near duplicates*, 92% for *Edited & altered copies*.

More sampled frames mean fewer coincidental matches but a slower scan and a bigger database. 1 to 3 frames work well for most collections.

## For images

Images are compared the same way as individual video frames, purely by visual content. Resolution and file format don't matter.

## Two comparison algorithms

- **Grayscale difference** *(default)* - compares the sampled frames pixel by pixel. Works well for re-encodes, watermarks and most common duplicate cases.
- **pHash** (Settings > Matching) - a perceptual hash whose comparison is much faster on large libraries. Neither algorithm is strictly more accurate: pHash is more robust to brightness, contrast and scaling changes, while the grayscale difference is more sensitive to fine detail. Requires the 32x32 database format. In pHash mode the **Required matching samples** setting controls what fraction of the sampled frame positions must individually pass the threshold (60% by default), which suppresses matches based on a single coincidental frame.
- **Combined mode** (Settings > Matching > "Run both algorithms") - runs grayscale AND pHash on every pair in a single comparison pass. A match by either algorithm counts, and each result group shows badges naming the algorithm(s) that found it, so you can see directly which one works better for your library. Because the pHashes are derived from the same stored grayscale samples, this costs one extra comparison per pair, not a second scan of the files. The scan log also reports how many matches each algorithm contributed. Requires the 32x32 database format, like pHash.

Images always use the grayscale comparison regardless of this setting (in combined mode their groups therefore always carry the grayscale badge).

## Duration filtering

Videos whose lengths differ by more than the **Duration tolerance** (default 20%) are never compared at all. This is a big speedup for large collections, but it also means a heavily trimmed copy will not be found by the standard comparison; that is what [partial clip detection](Partial-Clip-Detection) and the [AI partial pass](AI-Matching) are for. A floor and cap in seconds are available for fine-tuning, and setting the percentage to 0 disables the percent rule.

## Optional matching features

- **Compare horizontally flipped** - catches mirror-image re-uploads. Matches are marked as flipped in the results. Roughly doubles the comparison work.
- **Ignore black / white pixels** - lets letterboxed or bordered copies match their clean originals. Rarely causes false positives; slightly slower.
- **[AI matching](AI-Matching)** - an additional pass with neural image embeddings that finds cropped, zoomed and heavily edited copies the methods above miss, plus a visual clip detection that needs no audio.
- **[Partial clip detection](Partial-Clip-Detection)** - audio-fingerprint matching for clips cut from longer videos.

## What it can and cannot detect

**Can detect:**
- Re-encoded or re-compressed duplicates
- Duplicates at different resolutions or frame rates
- Videos with overlaid watermarks or logos
- Horizontally flipped/mirrored versions (if enabled)
- Phone videos and photos stored sideways with a rotation tag, against copies whose pixels were turned when they were re-encoded. Every frame is turned upright before it is compared, the same way FFmpeg shows it, whether VDF decodes with the native FFmpeg libraries or the FFmpeg program
- Letterboxed/bordered copies (with black/white pixel handling enabled)
- Cropped, zoomed or heavily edited copies (with [AI matching](AI-Matching) enabled)
- Clips cut from a longer video (via [audio fingerprinting](Partial-Clip-Detection) or the [AI partial pass](AI-Matching))

**Cannot detect:**
- Speed-adjusted or time-stretched copies
- Audio-only duplicates (different visuals, same soundtrack, on purpose: see the visual confirmation in partial clip detection)
- HDR vs. SDR versions of the same video (the tone difference is too large for frame comparison)
- Duplicates whose frames simply look too different
