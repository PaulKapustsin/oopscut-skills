---
name: oopscut-timeline
description: Inspect and edit OopsCut timelines, timeline flags/markers, clips, transitions, compound clips, checkpoints, and revision history via local MCP tools. Use when the user asks to inspect a project, act on timeline flags, trim/move/slip/ripple clips, cut dialogue without losing action, add transitions, create compounds, or restore checkpoints/revisions.
---

# OopsCut Timeline Editing

Use this skill for structural timeline edits, flag-driven workflows, and history/checkpoint management in OopsCut.

## Workflow

1. **Resolve project & state**:
   - Call `projects_list` to find the target `project_id`, then `project_overview_get` for the current `revision`, canvas, frame rate, duration, and counts.
   - Use `timeline_markers_list` for saved timeline flags (colors, labels, exact times).
   - Use `editor_context_get` when the user refers to the current playhead, selection, source preview position, or export In/Out marks (expires after 3 seconds without a fresh desktop report).
   - Use `timeline_segments_query`, `timeline_selection_context_get`, or `media_list` for bounded inspection rather than dumping huge timelines.
2. **Checkpoint first**:
   - Before multi-clip or structural edits, call `checkpoint_create` so the user has a named restore point.
3. **Discover exact schemas**:
   - Check `command_list` for `wire_type` and `command_schema` for exact parameters.
   - Use exact rational `ExactTime` values and half-open ranges `[start, start + duration)`.
4. **Simulate & execute atomically**:
   - Validate complex or multi-track batches with `commands_simulate`.
   - Commit related edits in a single `commands_execute` envelope with `expected_revision`, a fresh `idempotency_key`, and a clear user-facing `action_note`.
5. **Verify**:
   - Confirm `ui_sync_status` reaches `visible: true` on the desktop canvas and spot-check key cuts with `timeline_frame_render` + `disclosure_get`.

## Detailed Reference

Read [timeline-editing.md](references/timeline-editing.md) for:
- Bounded timeline inspection patterns
- Moving, trimming, slipping, and rippling clips
- Cutting dialogue without losing visual action
- Transitions and compound clips
- Checkpoints, revision history (`history_list`, `project_revision_get`), and selective item restore
