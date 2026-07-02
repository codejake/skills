# SKILL.md — ffmpeg.transcode

## Skill name
**ffmpeg.transcode**

## Purpose
Convert media files (video/audio) into a different format, codec, resolution, and/or bitrate using `ffmpeg`.

This skill is used for:
- Creating web-friendly MP4s (H.264/AAC)
- Making smaller versions for sharing
- Extracting audio (MP3/AAC/WAV)
- Normalizing loudness for spoken audio
- Creating proxy files for editing

---

## When to use
Use this skill when the user needs to:
- Convert a file type (e.g., MOV → MP4)
- Reduce filesize (bitrate/CRF, resolution)
- Change codecs (H.265 → H.264)
- Extract audio from video
- Create a consistent output profile

Do **not** use this skill when:
- The task is purely metadata inspection (use `ffprobe.inspect`)
- The user needs a GUI editor workflow
- The user asks for DRM removal or bypassing access controls

---

## Inputs
Required:
- `input_path` (string) — path to the source media file
- `output_path` (string) — path to write the converted file

Optional:
- `container` (string) — `mp4 | mkv | mov | webm | mp3 | wav | m4a`
- `video_codec` (string) — `libx264 | libx265 | libvpx-vp9 | copy | none`
- `audio_codec` (string) — `aac | libopus | libmp3lame | copy | none`
- `crf` (number) — common range: 18–28 (lower = higher quality)
- `video_bitrate` (string) — e.g. `"2500k"` (use when CRF is not desired)
- `audio_bitrate` (string) — e.g. `"160k"`
- `preset` (string) — `ultrafast | superfast | veryfast | faster | fast | medium | slow | slower | veryslow`
- `scale` (string) — e.g. `"1280:-2"` or `"-2:720"`
- `fps` (number) — e.g. 30
- `two_pass` (bool) — for bitrate-targeted encodes
- `faststart` (bool) — move MP4 moov atom to the front for streaming
- `copy_subtitles` (bool) — attempts to keep subtitle streams if compatible
- `strip_metadata` (bool) — remove metadata (`-map_metadata -1`)
- `overwrite` (bool) — overwrite output if it exists (default: false)

---

## Outputs
- `output_path` (string)
- `command` (string) — the actual ffmpeg command executed
- `stderr_summary` (string) — key warnings/errors (if any)
- `duration_seconds` (number | null)
- `success` (bool)

---

## Defaults / Recommended presets

### Web-friendly MP4 (general purpose)
- Container: `mp4`
- Video: `libx264`
- Audio: `aac`
- `crf=20`
- `preset=medium`
- `faststart=true`

### Small file (more compression)
- `crf=24`
- `preset=slow`
- `scale=1280:-2` (optional)

### Audio-only extraction
- Container: `m4a` or `mp3`
- Video: `none`
- Audio: `aac` (m4a) or `libmp3lame` (mp3)

---

## Safety & constraints
- Never claim conversion succeeded without checking `ffmpeg` exit code.
- Never overwrite files unless `overwrite=true`.
- Do not attempt to decrypt DRM-protected content.
- Prefer deterministic outputs: explicitly set codecs and container.
- If input is unknown, run `ffprobe` first to identify streams.

---

## Verification checklist
After running:
1. Confirm `ffmpeg` returned exit code 0.
2. Confirm output file exists and has non-zero size.
3. If possible, probe output streams:
   - video codec matches requested codec
   - audio codec matches requested codec
   - resolution/fps matches requested parameters

---

## Common workflows

### 1) Convert MOV → MP4 (H.264 + AAC)
Command template:
```bash
ffmpeg -hide_banner -y \
  -i "INPUT.mov" \
  -c:v libx264 -preset medium -crf 20 \
  -c:a aac -b:a 160k \
  -movflags +faststart \
  "OUTPUT.mp4"
