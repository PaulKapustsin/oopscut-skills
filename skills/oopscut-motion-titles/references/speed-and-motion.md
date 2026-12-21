# Speed Curves, Stabilization & 3D Scene Text

## Constant Speed & Speed Curves

- **Constant speed (`clip.speed.set`)**: sets uniform speed and audio pitch policy (`preserve_pitch` or `resample`). The service fits the duration to the nearest sequence frame and preserves the exact source span. Pass the requested ratio and omit the service-computed `fitted_ratio` from the edit. Reset constant speed to 1× with `preserve_pitch` before enabling a curve.
- **Speed curves (`clip.speed_curve.set`)**:
  - Pass `preserve_source: true` (and optional `ripple: true`) for source-preserving retiming: preserves the selected source range, adjusts linked A/V duration, and fits duration to the nearest sequence frame.
  - Curve audio **requires `resample`** (pitch-following); `preserve_pitch` is rejected on nonlinear curves.
  - Outgoing point `smoothing` (`0..1000`) blends linear speed toward smoothstep cubic.
  - Outgoing `direction`: `forward`, `reverse`, or `hold` (freeze sections are silent; at least one segment must move).
  - `shutter_angle` (`0..360`): `0` bypasses temporal motion blur; nonzero renders 8 scene-linear samples along the speed map (distinct from the single-frame Motion Blur catalog effect).
  - Run `commands_simulate` to inspect `speed_preview` (resulting duration and exact source endpoints) before committing.
- **Pin a moment to a beat/frame (`clip.speed_curve.pin`)**:
  Pass `local_time` (clip-local source moment) and `target_time` (absolute timeline time) plus optional `ripple`. Stretches the portion before the pin and shifts the remainder.
- **Saved Auto Velocity curves** can be edited or reset with `clip.speed_curve.set`.
- **Known limitations**: source-timed captions, clip analysis/tracking, pitch-preserving curve audio, and OTIO/FCPXML interchange are unsupported on speed-curve clips. Remove retimed audio fades before splitting/trimming through them.

## Clip Analysis & Stabilization

- **`clip_analysis_start`**: starts an async job for `stabilize`, `reframe`, or `deflicker`. Poll `job_get`.
- Source stabilization (enhancement v2) runs in source stage before speed ramps, effects, and placement; supports speed curves and existing transforms/masks (up to 680 source samples). Reanalyze if you extend the clip's source range.
- `reframe` and `deflicker` require 1× unit speed.
- Apply or adjust enhancement settings via `clip.enhancements.set`.

## 2D & 3D Motion-Tracked Graphic Overlays

- Create a plain graphic overlay first via `overlay.set` (`graphic_set`) with empty animation.
- Start tracking via **`overlay_track_start`** (async job, poll `job_get`):
  - Provide `expected_revision`, `idempotency_key`, `graphic_id`, `clip_id`, and `region` (`[x, y, w, h]` normalized).
  - For **source-attached 3D text**, pass `scene_3d`:
    - `focal_length` (`0.2`–`4`, focal pixels / longest oriented source side)
    - `text_center` (normalized original-source `[x, y]`)
    - `text_width` (`0.05`–`1` of source width)
    - `thickness_ratio` (`0.005`–`0.2`)
  - In 3D mode, `region` must select a textured, non-reflective planar surface in the **oriented original source** (up to 900 source frames; requires parallax and SDR `source_encoded` input).
  - Use **`scene_graphic_guide`** to read revision-bound 3D camera and output-to-source geometry without exposing local paths.
