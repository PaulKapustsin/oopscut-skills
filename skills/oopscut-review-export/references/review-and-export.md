# Visual Review, Motion Preview, Edit Review & Export

## Still Frame Inspection

- **`timeline_frame_render`**: renders the complete composed sequence at exact `timeline_time`.
- **`commands_preview_frame`**: renders one composed frame from a typed command envelope at its `expected_revision`, with `timeline_time`, `max_width` and `max_height` at the top level. It leaves project revision, history and undo state intact. The disclosure identifies the saved base revision and the candidate `project_state_sha256`. Use the same envelope and frame time to compare layout choices before committing; use `timeline_frame_render` for the saved baseline. It requires edit access and frame disclosure permission.
- **`source_frame_render`**: renders an uncomposed source frame at `source_time` (`mode: "exact"` default, or `mode: "nearest"` to snap to the nominal source-frame grid).
- **Resolution bounds**: `max_width` and `max_height` each in `64..=1280`, total area ≤ `1,048,576` pixels (e.g. `1280×720` landscape or `720×1280` portrait; preserves aspect ratio without upscaling).
- Pass the returned `artifact_id` to `disclosure_get` to view the image in the chat.
- Inspect previously published frames/audio/transcripts with `disclosures_list`.

## Motion & Sound Review

- **`timeline_preview_start`**:
  Freezes the canonical sequence + audio mix at `expected_revision` and starts a cancellable `preview_range` job (up to 30 s; `quality`: `draft` 360p, `standard` 720p, `high` 1280p; optional `audio_only: true`).
- Poll `job_get`. Inspect metadata with `media_result_get` and play locally with `media_result_open`.
- Preview grants expire after 1 hour; concurrency is bounded (2 jobs, 2-minute deadline, 512 MiB preview cache).

## Automated Edit Review (`edit_review_get`)

1. Call `edit_review_get` with `project_id` and `options: {"expected_revision": "REV"}` (plus optional `start`/`duration` for timelines > 30 s / 1,800 frames).
2. It immediately reports whole-timeline structural gaps, source overruns, and export freshness, and starts a 720p review job. `picture_coverage_gap` describes ranges without an enabled video clip or a static opaque full-canvas rectangle. `overlaps_graphics: true` identifies gaps that intersect an enabled overlay which may render. Text and animated graphics can compose intentional frames in those ranges.
3. Poll `job_get` until complete, then call the named tool in the response’s `next.operation` and pass the remaining fields as its arguments to get measured black frames, highlight/shadow warnings, and audio sample peaks with exact timecodes.
4. Measured `black_frame` warnings come from the composed image. Confirm structural and measured warnings with a rendered frame or motion preview before editing, especially on title cards and finales.

## Desktop UI Sync (`ui_sync_status`)

- Poll `ui_sync_status` with your own bounded deadline after committing edits.
- `committed_revision` = database state, `projected_revision` = desktop UI model, `presented_revision` = rendered timeline frame.
- `visible: true` means the current revision has reached the desktop presentation callback. Do not claim visual confirmation solely from `commands_execute` succeeding.

## Canonical Export & Delivery

1. Check `resource_grants_list` if delivering to a user-approved destination, or omit `export_destination_grant_id` (empty string) to write into OopsCut's managed Exports folder.
2. Call `export_start` with `project_id`, `expected_revision`, optional `export_destination_grant_id`, and optional `settings` (`ExportDeliverySettings` — see the tool’s input schema).
3. Poll `job_get` with bounded backoff until terminal status. Completed jobs carry immutable revision and output SHA-256 evidence.
4. Use `media_result_open` to open the finished video in the system player. For an editable timeline, use `interchange_export` and review its loss report.
5. Keep client concurrency bounded: the local service admits 4 active connections and 4 queued sockets.
