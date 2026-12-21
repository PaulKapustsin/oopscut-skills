---
name: oopscut-review-export
description: Review frames and motion previews, run automated edit QA, verify desktop UI sync, export finished videos, and generate OTIO/FCPXML interchange in OopsCut via local MCP tools. Use when the user asks to QA an edit, check for black frames or audio peaks, preview motion/sound, export a project, or hand off timelines to another NLE.
---

# OopsCut Review, QA & Export

Use this skill for visual/technical review, automated QA, desktop sync verification, and final export or NLE interchange in OopsCut.

## Workflow

1. **Inspect project & review flags**:
   - Call `project_overview_get`, `timeline_markers_list`, and `editor_context_get` (for export In/Out marks; Export Out identifies the last included frame).
2. **Run automated & visual QA**:
   - Run `edit_review_get` (async job → poll `job_get`) to detect black frames, audio clipping/peaks, or timeline issues.
   - Spot-check critical cuts, titles, captions, and transitions using `timeline_frame_render` + `disclosure_get`, or `timeline_preview_start` for motion and sound review.
   - Verify the desktop canvas matches the latest committed revision via `ui_sync_status` (`visible: true`).
3. **Export & deliver**:
   - Start canonical export via `export_start`, retain `job_id`, and poll `job_get` with bounded backoff until terminal success.
   - Open or deliver the finished output via `media_result_open` (or download authorized results).
   - For OTIO/FCPXML interchange, inspect any interchange loss report before handing off the exported timeline to another editor.

## Detailed Reference

Read [review-and-export.md](references/review-and-export.md) for:
- Still frame inspection and disclosure handling
- Motion & sound preview jobs
- Automated edit review (`edit_review_get`)
- Desktop UI sync (`ui_sync_status`)
- Canonical export, downloads, and delivery
