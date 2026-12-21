# Audio Finishing, Analysis, Transcripts & Captions

## Clip Audio & Extraction

- **Mute a video clip's audio (`clip.audio_mute.set` → `clip_audio_mute_set`)**:
  Suppresses the video clip's embedded audio and any sound in its A/V link group without erasing linked audio clip settings.
- **Clip finishing (`audio.clip.finish.set` → `audio_clip_finish_set`)**:
  Works on standalone audio clips and video clips with embedded sound. Sets `gain_db` (`[-60, 50]`), `pan` (`[-1, 1]`), mute and fades.
- **Clip gain automation (`audio.clip.gain.set` → `audio_clip_gain_set`)**:
  Set `audio_gain.keyframes` as ordered clip-local exact times with `offset_db` relative to the clip's manual level. Gain interpolates linearly in dB and holds outside the keys. The separate `audio_gain.normalization` stores `enabled`, `target_lufs` and the measured `gain_db` correction.
- **`effect.audio.set`** accepts `enhance_voice` and `fill_left` / `fill_right`. Target one clip. Channel fill uses `amount: 1`. Voice enhancement accepts a 0–1 mix and requires the local DeepFilterNet3 model to be ready in OopsCut before rendering.
- **`audio_finishing_analyze`** in loudness mode accepts `options.clip_ids` to measure each selected clip independently. Pass `relative_clip_gain: true` in the options to calculate corrections from each clip's authored level, including keyframes. Apply the result with `audio.clip.gain.set` at the measured revision. With the default option, results are absolute recommendations for `audio.clip.finish.set`. A null gain means the clip had no measurable integrated loudness.
- **Audio effects (`effect.audio.set` / `effect.audio.delete`)**:
  Pass `audio_clip_ids` (video or audio clip IDs) for per-clip effects, or `[]` for whole-mix master effects. Includes `low_pass` (`amount` `0..1` maps logarithmically 20 kHz → 400 Hz; `0` bypasses). Discover all kinds via `effects_list`.
- **Extract audio from video (`media_extract_audio`)**:
  Service operation taking `project_id`, `expected_revision`, `idempotency_key`, `source_asset_id`, and `display_name` ending in `.wav` (512 MiB limit). Creates a separate WAV library asset without altering existing clips. Supports `async_mode: true` and automatically promotes to a pollable `job_id` (`job_get` / `job_cancel`) if it exceeds `wait_ms` (default 15 s).

## Beat / Peak Analysis & Audio Preview

- **`audio_analyze`**:
  Takes `expected_revision`, `asset_id`, exact source `start` and `duration` (up to 30 s, representable at 48 kHz), optional `timeline_start`, and `include_envelope` (default `false`, max 3,000 bins).
  Returns envelope peaks, broadband attacks, 35–180 Hz bass attacks, and heuristic 60–200 BPM candidate beat grid (10 ms resolution). Does not model clip retiming or final mix.
- **`audio_preview_create`**:
  Takes `expected_revision`, `asset_id`, exact `start` and `duration` (up to 15 s) to generate a 48 kHz stereo PCM WAV disclosure. Fetch with `disclosure_get`. (For the final timeline mix, use `timeline_preview_start` with `audio_only: true`.)

## Loudness Finishing & Dialogue Ducking

- **`audio_finishing_analyze`**:
  Starts a read-only background job for loudness or dialogue/music ducking; poll `job_get`.
- Apply `result.analysis.suggested_finishing` via `audio.settings.set` using `result.project_revision` (reanalyze if the timeline changes). Ducking envelope points use absolute rational timeline times.
- **`audio_meters_get`**: reads current desktop playback audio meter observations for `expected_revision`. Use `audio_finishing_analyze` for a measured loudness result from a specific revision.

## Local Whisper Transcription & Captions

- **`transcript_generate`**:
  Transcribes an approved media asset locally with Whisper and publishes a transcript disclosure artifact. Optional `language` hint, plus `async_mode: true` / `wait_ms` (automatically promotes to a `job_id` if transcription takes longer than `wait_ms` — poll `job_get`). Read the transcript via `disclosure_get` using `segment_offset` / `segment_limit` (default 50) and optional `include_words: true`.
- **`export_transcript_generate`**:
  Transcribes a completed export job's audio (also supports `async_mode` / `wait_ms` → `job_get`).
- **`transcript_suggestions`**:
  Suggests gaps in speech from a transcript `artifact_id` given `min_gap` (`ExactTime`). Check the complete A/V take before cutting a gap.
- **Captions**:
  - Manage tracks with `caption.track.add` / `caption.track.delete`, styles with `caption.style.set` / `caption.style.delete`, cues with `caption.set` / `caption.delete`.
  - Bulk creation: `caption.import` (SRT/WebVTT up to 256 KiB) or `caption.generate` (from transcript segments, up to 100 assets / 500 segments).
  - Caption `font_size` is an integer (`8`–`240`) in pixels for a 1080 px-high canvas. The renderer multiplies it by output height / 1080. Visibility is controlled by track `enabled` (`track.state.set`).
  - `safe_area_percent` (`0`–`40`) is the bottom inset as a percentage of output height. Higher values move cues upward. Horizontal wrapping uses about 84% of the width, with about 8% margin on each side regardless of this setting. Alignment comes from typography.
  - Render the longest cues in the delivery aspect ratio, including multiline and simultaneous cues and any cue overlapping the final summary. For a requested placement-only change, keep the current typography and cue timing and update the intended inset. For platform-safe placement, also check the visible frame against a current UI overlay or the user's reference.
  - Export plain-text subtitles with `captions_export` and the track ID and format (`srt` or `vtt`).
