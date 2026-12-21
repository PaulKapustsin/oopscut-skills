---
name: oopscut-motion-titles
description: Configure speed curves, reverse playback, stabilization, 2D/3D motion-tracked overlays, animated titles, progress bars, keyframes, and timed sound cues in OopsCut via local MCP tools. Use when the user asks to ramp speed, stabilize footage, add titles/lower thirds/progress bars, animate overlays, or attach 3D scene text.
---

# OopsCut Speed, Motion Tracking & Titles

Use this skill for retiming, stabilization, 2D/3D motion tracking, animated graphics, and title design in OopsCut.

## Workflow

1. **Inspect timing & canvas**:
   - Call `project_overview_get` for canvas dimensions, frame rate, and `revision`.
   - Remember that clip-local, source, and sequence positions can differ after trims or retiming—always compute exact rational `ExactTime` coordinates.
2. **Check unit constraints & wire schemas**:
   - Look up `wire_type` in `command_list` (e.g., `overlay.set` → `graphic_set`) and exact fields via `command_schema`.
   - Graphic text font size is a **fraction of canvas height**: `0.01`–`1.5` for modern 2D title layouts, up to `0.5` legacy, and up to `0.08` for source-attached 3D text.
3. **Async analysis & tracking**:
   - Use `clip_analysis_start` (stabilization/analysis) or `overlay_track_start` (2D/3D overlay tracking), keeping `job_id` and polling `job_get` with bounded backoff.
4. **Preview & commit**:
   - Render candidate frames with `commands_preview_frame` to check typography, safe margins, and alignment before committing.
   - Commit atomically via `commands_execute` with a concise `action_note`, then verify with `ui_sync_status` and `timeline_frame_render`.

## Detailed References

- Read [speed-and-motion.md](references/speed-and-motion.md) for constant speed, speed curves, reverse, stabilization, and 2D/3D motion-tracked overlays.
- Read [titles-and-motion.md](references/titles-and-motion.md) for building/previewing titles, progress bars driven by item arrivals, keyframes, grouped movement, and timed sound cues.
