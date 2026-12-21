---
name: oopscut-audio-captions
description: Edit clip audio, run beat/peak analysis, assemble Beat Cut montages, finish loudness and dialogue ducking, transcribe with local Whisper, and style or export captions in OopsCut via local MCP tools. Use when the user asks to cut to the beat, build a Beat Cut montage, clean/duck/normalize audio, transcribe speech, add styled captions, or export SRT/WebVTT.
---

# OopsCut Audio, Beat Cuts & Captions

Use this skill for audio finishing, beat-synced montages, local Whisper transcription, and caption workflows in OopsCut.

## Workflow

1. **Inspect project & audio material**:
   - Call `project_overview_get` and `media_list` / `timeline_segments_query`.
   - For beat/peak analysis, call `audio_analyze` and inspect exact beat grid times (note that half-time and double-time can fit the same track; verify with an audio excerpt if needed).
2. **Beat Cut montage**:
   - Call `beat_cut_prepare` with `project_id` and `options: {expected_revision, batch_id, music_asset_id, visual_asset_ids, seconds}` (new UUID, 2–64 distinct video/still assets in order, 2–30 whole seconds).
   - Validate the returned envelope with `commands_simulate` (or preview key frames with `commands_preview_frame`), then commit via `commands_execute` with a clear `action_note`.
3. **Loudness finishing & ducking**:
   - Run `audio_finishing_analyze` and poll `job_get` until complete, then apply finishing/ducking commands atomically.
4. **Local Whisper transcription & captions**:
   - Generate transcripts via `transcript_generate` and inspect disclosure content.
   - Style captions with `caption.set` / `caption.style.set`: font size is an **integer in pixels at 1080p reference height (`8`–`240`)**, and visibility uses track `enabled` (never `muted`).
   - Verify caption framing and legibility with `timeline_frame_render` + `disclosure_get`.

## Detailed Reference

Read [audio-and-captions.md](references/audio-and-captions.md) for:
- Clip audio and extraction
- Beat/peak analysis and audio preview
- Loudness finishing, Enhance Voice, and dialogue ducking
- Local Whisper transcription, caption styling, and SRT/WebVTT export
