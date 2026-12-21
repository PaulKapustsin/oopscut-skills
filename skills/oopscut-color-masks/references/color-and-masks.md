# Color Grading, Color Operations, LUTs & Masks

## Color Spaces & Inspection

- Run `color_spaces_list` to list supported input color spaces (`source_encoded`, `srgb_rec709`, `apple_log`, `arri_log_c4`, `bmd_film_wide_gamut_gen5`, `s_log3_s_gamut3_cine`, `panasonic_v_log_v_gamut`).
- Assign input color space with `media.input_color.set`. When an input color space is assigned, working space is scene-linear ACEScg float32; with `source_encoded`, processing stays source-encoded.
- Inspect a clip's current grade and color operations with `clip_color_get`.

## Base Grade & Ordered Color Operations

- **Simple/base clip grades**: `effect.exposure.set` (`stops` in `[-10, 10]`), `effect.primary.set` (`contrast`, `saturation` in `[0, 4]`), `effect.curve.set` (up to 17 points), `effect.advanced.set` / `effect.advanced.patch` (temperature/tint `[-1, 1]`, 6 HSL bands, shadows/midtones/highlights wheels), `effect.keyframes.set` (`parameter: "stops"`), `effect.lut.set` (user-granted 3D `.cube` LUT via `resource_grants_list`).
- **Ordered masked color operations (`color.operations.set` → `color_operations_set`)**:
  Replaces a clip's ordered `operations` array (up to 8 operations) while preserving the base grade.
  - Each operation has `id`, optional `name`, `enabled`, `exposure_stops`, `contrast`, `saturation`, `grade`, and `mask` (shared mask-stack schema).
  - Operation masks currently support static content-space geometry, HSL/luma qualifiers, and paint; animation, tracking, and external mattes are rejected on color operation masks.
  - Do not combine a legacy clip-level color mask with `color_operations_set` — migrate it into an operation first. Clip alpha masks remain independent.

## Linked Scene Grades

- Select video clips on the desktop timeline and open **Scene grade**. Name the scene, adjust exposure, contrast, saturation, temperature and tint, and review the clip list before saving. From the Color inspector of any linked clip, open the scene by name to edit the shared controls or membership.
- Scene controls run in each clip's working RGB after its input transform and before its individual grade. Clip keyframes, local corrections, masks and LUTs retain their own values. Both sides of a clip-level color mask receive the scene controls.
- Read `state.scene_grades` from `project_get` or the scene reference from `clip_color_get`. Use `scene.grade.set` with the scene ID, name, controls and full list of clip IDs. A clip belongs to one scene at a time. Use `commands_simulate` to see affected clip IDs before saving, and `scene.grade.delete` to unlink the entire scene in one undoable edit.
- Splitting a linked clip keeps both pieces in the scene. Making a compound preserves the links of its child clips. Deleting a clip removes its membership.

## Creative LUT Library

- In the desktop Color inspector, import a 3D `.cube` and declare its common input and output RGB space. Import accepts 2–33 points per axis. The project keeps the library entry and checksum. The original file stays in its approved location.
- Read `state.creative_luts` from `project_get`. Use `creative.lut.apply` with the library SHA‑256, a clip ID and strength in `[0, 1]`. Space `acescg` matches clips with a managed input profile. Space `source_rgb` records an explicit assumption about the unmanaged clip RGB. A camera conversion has a different input and output and does not qualify as a creative look.
- Strength blends the RGB before and after the LUT in that working space. At zero the renderer bypasses the LUT. Preview via the desktop inspector, or use `commands_simulate` to validate an agent edit before committing it. `creative.lut.remove` unlists an unused entry and retains the original file.
- **Export grade as .cube** samples the committed scene grade, static clip grade and applied creative LUT on a 17³ or 33³ grid over RGB 0–1. A cube carries a per-pixel transform. Keep spatial and animated adjustments in the project when you need to transfer those edits. Delivery uses the desktop save dialog and a new filename.

## Non-Destructive Visual Verification

- **`color_trial_compare`**: renders before/after frames at `timeline_time` without changing project revision. Pass `patch` to preview an `AdvancedGradePatch`, or pass `operation_id` without a patch to compare that operation disabled vs enabled.
- **`mask_alpha_render`**: renders a clip alpha mask or color-operation mask (`operation_id`) as a grayscale matte PNG at `timeline_time`.
- **`subject_detect`**: detects foreground subject masks at an exact `source_time` for an `asset_id`.

## Clip Masks & Placement

- **Clip alpha masks (`clip.masks.set`)** and **placement (`clip.placement.set`)**:
  - Fetch exact bounds, units, and examples via `command_schema` for `clip.masks.set` and `clip.placement.set`.
  - Animation time uses `coordinate_space: "clip_local"`; geometric mask `space` is a separate enum.
  - Validation errors return `details.path`, `details.received`, and `details.expected` (including batch indices like `commands[0].placement.opacity`).
- **Hide moving objects**: use an additive rectangle or ellipse with mask purpose `object_blur` or `object_mosaic` in `clip.masks.set`, then track its mask ID. See the mask workflow in the editor for manual corrections.
- **Mask tracking (`mask_track_start`)**: starts an async tracking job; poll `job_get`.
- **Catalog video effects (`effect.video.set` / `effect.video.delete` / `effect.video.reorder`)**:
  Discover all kinds, defaults, and pre/post-mask stages via `effects_list`. Empty `clip_ids` targets all clips within the required `range`.
