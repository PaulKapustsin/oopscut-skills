# Timeline Editing, Transitions, Compounds & Checkpoints

## Bounded Timeline Inspection

Avoid repeatedly fetching full `project_get` snapshots on large timelines:
- `timeline_video_clip_contexts_get` — scan every video clip's edit, animation, target, and link badges in timeline order in one call.
- `timeline_selection_context_get` — audit direct edits and related state for one `video`, `audio`, `graphic`, `effect`, `audio_effect`, `caption`, `adjustment`, or `transition` item.
- `timeline_frame_context_get` — explain exact renderer contributors, source times, and bypassed/hidden/offline reasons at an exact `sequence_time`.
- `timeline_segments_query` / `timeline_audio_segments_query` — paginated clip queries.
- `timeline_get` — track IDs and enabled, muted, solo, and lock flags where applicable.
- `timeline_markers_list` — timeline flags in time order with exact times, labels, colors, and provenance. Page with `offset` and `limit`. Start again if the returned `revision` changes between pages.
- `editor_context_get` — timeline playhead, selected timeline items and media, source preview identity and position, and export In/Out marks from the open editor. `context: null` means there is no recent observation for the current revision. An export Out mark is inclusive. Convert to a half-open export range by adding one sequence frame before subtracting In.

## Moving, Trimming, Slipping & Rippling

- For reordering an existing clip on its video track, check `timeline.insert.clip`. For closing a gap before a clip or all gaps on a video track, check `timeline.close.gaps`. Both move linked media. Simulate and verify which independent layers stay in place.
- **Track insertion**: `track.add` and `audio.track.add` accept `insert_index` (zero-based). The editor allows up to 12 video tracks. Use the track's ID when moving or inserting clips in the same batch.
- **Mixed selection (`timeline.items.move` → `timeline_items_move`)**
  For a three-second intro at 25 fps, use the following command inside the envelope. Include each `video`, `audio`, `graphic`, `caption` or `adjustment` you want to shift. Leave independent music out to keep it at zero. Linked A/V partners follow once, even when selected explicitly. The 500-item batch limit includes linked partners. Local animation keys, clicks and word offsets keep their timing. Use a negative delta to move earlier. Locked audio, negative starts and invalid final overlaps reject the batch.

  ```json
  {"type":"timeline_items_move","version":1,
   "items":[{"kind":"video","id":"host"},{"kind":"graphic","id":"panel"},{"kind":"caption","id":"line"}],
   "timeline_delta":{"value":"75","rate":{"num":25,"den":1}}}
  ```
- **Multi-clip move (`timeline.clips.move` → `timeline_clips_move`)**:
  Pass `video_clip_ids` and `audio_clip_ids` separately (empty array for unused kind), a signed exact `timeline_delta`, and optional `track_moves` (`[{clip_id, track_id}]`). Use zero delta for a track-only move. To create a track and move clips into it atomically, place `track.add` / `audio.track.add` before `timeline.clips.move` in the same batch.
- **Trim (`clip.trim` / `audio.clip.trim`)**:
  Uses absolute resulting ranges (`timeline_start`, `source_in`, `duration`), respecting sequence zero, known source duration, and linked A/V handles. For speed-curve clips, keep `source_in` unchanged and supply the retained timeline interval. When an audio trim changes `source_in`, clip-local gain keys shift with the retained source (accounting for speed). Reread the keys after the trim before updating the automation.
- **Ripple trim (`clip.ripple_trim`)**:
  Keeps the clip's `timeline_start` and shifts downstream items (including markers) across all tracks. Affected audio tracks must be unlocked; crossing video/overlay/link/transition/fade items can reject the edit atomically.
- **Slip (`clip.slip` → `clip_slip`)**:
  Pass `clip_id` and signed exact `source_delta` to shift source content while keeping timeline positions, durations, transitions, speed maps, and clip-local animation/mask timing unchanged. Still images and compounds are unsupported.
- **Paste / Duplicate (`timeline.items.paste` → `timeline_items_paste`)**:
  Pass `source_revision` (must still exist in history), typed `items`, and a fresh `id_prefix`. Supply `timeline_at` to paste at a specific frame, or omit it to duplicate right after the copied selection.
- **Bulk delete (`timeline.items.delete` → `timeline_items_delete`)**:
  Atomically delete 1..=500 timeline items of any kind.

## Cut dialogue without losing action

1. Use the transcript to find candidate cuts and repeated takes. Mark the complete wanted take, including action before and after the words. Inspect original source frames and listen to source audio around both boundaries. A pause in dialogue can contain a visible action, a sync sound, or a reaction.
2. Keep the shot and its native sound from the same source range. Prefer editing the existing linked A/V group or using embedded audio. If separate source ranges must be rebuilt, match the source timestamps and retiming, keep only the intended copy of the sound, and check its trim, mute and gain keys.
3. Review a short composed motion preview around each changed cut, plus the audio where available. Check the first and last retained frames and the audible transient on the visible action. Use transcript gaps as candidates and preserve intentional pauses.

## Transitions

- **Catalog transitions (`transition.set` / `transition.delete`)**:
  Discover kinds via `effects_list`. Requires two adjacent video clips on the same track; duration must match the overlap. Put `clip.move` and `transition.set` in one atomic batch when creating or changing overlap.
- **Masked transitions (`transition.mask.create` → `transition_mask_create`)**:
  Supply adjacent `from_clip_id`, `to_clip_id`, unique `id_prefix`, exact `duration` (2 frames to 5 s), `direction` (`left`, `right`, `up`, `down`), `feather` (`0`–`0.25`), and optional `shape` (`rectangle` or `ellipse`). Atomically builds an outgoing-tail overlay, mask, and animation without moving the cut or duplicating audio. Requires ordinary speed on the outgoing clip and verified source handles.

## Compound Clips

- `compound.create` / `compound.explode` preserve editable child sources.
- Outer color (`effect.exposure.set`, `effect.primary.set`, `effect.curve.set`, unmasked `effect.advanced.set`), explicit outer catalog effects (`effect.video.set` targeting the compound ID), `animation.presets.set`, and constant/curve speed (`clip.speed.set`, `clip.speed_curve.set` with `resample` audio and `shutter_angle: 0`) are supported.
- Dissolving (`compound.explode`) requires removing outer effects/presets and resetting placement/masks first.
- Trim/split, nesting, direct interior editing, LUTs/local grades, and subject-history effects are unsupported on compounds.

## Checkpoints, History & Library State

- `history_list` returns revisions, command names, authors, and undo status. Page backwards with `limit` and `before_revision`. Pass a retained revision to `project_revision_get` to inspect its saved contents or compare it with another revision without restoring either one.
- `checkpoint_create` saves the current revision under a name. `checkpoint_list` lists the named points and their revision numbers.
- Restore via standalone `project.checkpoint.restore` (`checkpoint_restore`) in `commands_execute` (undoable; keeps project name and library status; does not alter grants or exported files).
- Read library flags (`pinned`, `trashed`) from `projects_list` or the full `project_get` response. Edit them with `project.pinned.set` (`project_pinned_set`) or `project.trash.set` (`project_trash_set`). Rename with `project.rename` (`project_rename`).
- Timeline markers: `marker.set` (`marker_set`) / `marker.delete` (`marker_delete`). Pass optional `color`: `""` (default), `"red"`, `"orange"`, `"yellow"`, `"green"`, `"blue"`, `"purple"`, or `"#RRGGBB"`.
- `project_undo` / `project_redo` are live service operations taking `project_id`, `expected_revision`, and `idempotency_key`.

### Restore just one part of an older version

1. Get the live revision and the affected items with `project_overview_get` and `timeline_selection_context_get`. Use `history_list` to locate the previous look and `project_revision_get` to read its saved values.
2. Compare the old and current items by ID, track, target and time. Identify which objects and fields the user wants restored. Start with current objects and copy only those fields. For removed items, recreate only the requested items with the saved properties and check their current dependencies.
3. Build one targeted batch against the live revision. Use the command schema for replacements and keep complete objects where a set command requires them. Simulate and check that affected IDs and retained manual changes match the request. Render representative frames before and after for visual reverts.
4. Commit with a clear action note. On a revision conflict, reread the affected state and rebuild the batch. Reserve checkpoint restore and project undo for requests to restore a whole version or undo an entire operation.
