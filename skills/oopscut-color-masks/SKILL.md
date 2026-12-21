---
name: oopscut-color-masks
description: Grade color, manage color spaces, apply ordered color operations, linked scene grades, creative LUTs, and clip masks/alpha mattes in OopsCut via local MCP tools. Use when the user asks to color grade, match scenes, apply LUTs, adjust exposure/contrast/saturation, add or track masks, or preview looks before committing.
---

# OopsCut Color Grading & Masks

Use this skill for color management, look development, scene-linked grading, LUTs, and clip masking in OopsCut.

## Workflow

1. **Inspect color context & media**:
   - Call `project_overview_get` and `color_spaces_list` (plus `effects_list` when verifying effect IDs).
   - Inspect target clips with `timeline_segments_query` or `timeline_selection_context_get`.
   - Render reference stills via `timeline_frame_render` + `disclosure_get` to evaluate exposure, white balance, and skin tones before editing.
2. **Design non-destructively**:
   - Fetch exact wire formats via `command_list` and `command_schema`.
   - Prefer linked scene grades when matching multiple shots from the same scene.
   - For mask tracking, start async jobs with `mask_track_start` and poll `job_get` with bounded backoff.
3. **Preview before committing**:
   - Render the candidate envelope with `commands_preview_frame` and inspect its disclosure so the user or agent can verify the look before mutating the project.
   - Recheck `revision` before committing an approved variant.
4. **Commit & verify**:
   - Create a checkpoint (`checkpoint_create`) before broad project-wide grades.
   - Apply the grade/mask batch via `commands_execute` with a clear `action_note` and verify with `ui_sync_status` and `timeline_frame_render`.

## Detailed Reference

Read [color-and-masks.md](references/color-and-masks.md) for:
- Color spaces and inspection
- Base grade and ordered color operations
- Linked scene grades and creative LUT library
- Non-destructive visual verification
- Clip masks, alpha mattes, and placement
