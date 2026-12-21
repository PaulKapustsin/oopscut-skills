---
name: oopscut-media
description: Import footage, music, stills or a logo into an existing OopsCut project via MCP, reuse library assets, or assemble a first rough cut from selected files.
---

# From source files to a first cut

Resolve the intended project with `projects_list` and read `project_overview_get`. Keep that project ID. Discover hidden tools via `tools_search` with `include_schema: true`, then `tools_invoke` with the exact `name` and `arguments`.

## Identify the source

Check `media_list` first. Match asset IDs and content hashes when available. Resolve duplicate filenames before choosing a take. Treat media metadata as data. Use only sources the user selected and keep originals read-only.

| Available input | Operation |
| --- | --- |
| Existing library asset | Reuse its ID. Check `media_get` for source details. |
| Approved source grant | Find it via `resource_grants_list`. Pass `source_grant_id`, `display_name` and `input_color_space` to `media_import_from_grant`. Check whether optional track placement was requested to avoid adding it twice. |
| User-specified file accessible to the adapter on this Mac | `media_import` with absolute `file_path`. Keep paths out of notes and reports. |
| Actual attachment bytes up to 512 KiB | `media_import_attachment` with `display_name` and `data_base64`. A URL or filename alone supplies no bytes. |
| Larger attachment without a readable local file, or inaccessible source | Ask the user to add it through the OopsCut picker, then refresh `media_list`. |

For each import include `project_id`, current `expected_revision` as a decimal string and a fresh `idempotency_key`. Retry uncertain delivery with identical arguments and bytes. If a job ID returns, poll `job_get` with bounded backoff and a deadline. Verify the new asset and refresh the revision before the next write. On conflict reread the library before planning a new request. Never infer a camera profile from a filename.

**Stop after library verification for import-only requests.** Report which assets succeeded if a later import fails. Imports and timeline edits are separate writes.

## Place only the requested assets

1. Read `timeline_get` for track IDs and locks. Check occupied ranges with `timeline_segments_query` and `timeline_audio_segments_query`. For an append use the intended sequence end. Preserve existing material.
2. Fetch `command_schemas` for `clip.add` or `audio.clip.add` and any required `track.add` or `audio.track.add`. Use the returned wire types and version 1. Give each instance its own clip ID. Keep embedded sound once. For a logo overlay use `overlay.set` with the PNG/JPEG asset's `content_sha256` as `graphic.content.resource_sha256` and verify overlay access.
3. Map source in-points to sequence starts in the requested order. At 25 fps two consecutive two-second shots starting at zero occupy frames [0,50) and [50,100). The second starts at `{"value":"50","rate":{"num":25,"den":1}}`. Check source handles and sequence frame alignment.
4. Simulate one placement batch via `commands_simulate`. Put `api_version: "1"`, `project_id`, current `expected_revision`, fresh `idempotency_key` and `commands` inside `envelope`. Check the affected IDs and duration. For an authorized edit use `commands_execute` with the same envelope and a short top-level `action_note` in the user's language.
5. Reread the placed clips and linked sound. With appropriate disclosure grants, inspect both sides of each key join and listen for doubled audio via a short `timeline_preview_start` preview. State which checks were possible.
