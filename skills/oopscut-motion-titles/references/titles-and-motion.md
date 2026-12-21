# Titles, Graphics and Timed Sound Cues

## Build and preview a title

- Read the schema for `overlay.set` (`graphic_set`). The overlay center and base size are normalized to the canvas. The origin is top left. The two base `size` values must each be between 0.01 and 2.0. For a taller-than-zero line below the 1% minimum, start with a legal base height and use constant `scale.y` on a version 2 graphic. Title font size is separately normalized to canvas height.
- Use `wrap` for a fixed text box and review the longest string. Use `auto_width` when the width should follow the text. Keep font, weight, text and effect colors consistent for labels with the same role. Inspect the requested font and all scripts used in the title on a composed frame to catch a fallback.
- A background rectangle and its text may be two overlays. Set their order, start/end frames and movement together. For version 2, put curves in `animation` with `coordinate_space: "graphic_local"`. Time offsets are relative to each overlay start. To fly several layers as one card, use the same local key times, easing and displacement, preserving the initial relative offsets. For scaling a card around a shared center, scale each layer's offset from that center as well as its size.
- Render variants with `commands_preview_frame` and open the staged results with `disclosure_get`. Check the first readable frame, longest label, contact with the destination and final frame. Commit the selected variant in one batch.

## Animated highlights and tap paths

Use `graphic_set` with a version 2 graphic. Set `content.type` to `highlight_box` with `color` (straight sRGB RGBA), `radius` (0–0.5 of the shorter side), `glow`, `pulse` and `shimmer` (0–1). Use `click_ripple` with `color`, `radius` (0.005–0.25), `glow`, `connect` and 1–64 timed `points`. Each point has a normalized `position` within the overlay and an exact frame `offset` from its start. Sort offsets strictly inside the duration, starting at zero or later. A center of [0.5, 0.5] and size [1, 1] span the frame.

Set `content.clip_id` to follow an animated clip transform, or omit it for canvas coordinates. Fit the overlay within its parent clip. Validate the first tap, a connecting beam and the last pulse with `commands_preview_frame`.

## Procedural motion

Check the connected schema for supported motion types. Send `graphic_set` version 1 with a version 2 graphic. Discover the closed `MotionKind` list via `command_schemas` for `graphic_set`. Use `content.type = "motion"`, an optional `content.clip_id` and a `content.design` object. The design takes `kind`, straight RGBA `color` and `strength` from 0 to 1. Its optional arrays depend on the kind. Use exact local frame offsets, ordered strictly inside the graphic's half-open range. Select the underlying clip before inserting a source-space effect. Lenses, zoom, glass, tilt and parallax sample the picture below the overlay.

| Kinds | Design inputs |
| --- | --- |
| `smart_cursor`, `step_numbers`, `gesture_trail` | 2–64 `points` with `offset` and normalized `position` inside the box. Set `style` to `pinch` for two fingers. |
| `animated_arrow`, `zoom_callout` | Three points for start, control and end of the arrow. Two for zoom source and destination. |
| `magnifying_lens`, `focus_spotlight`, `smart_tooltip` | One or more points. Add a single tooltip label. |
| `keyboard_shortcuts`, `notification_stack`, `timeline_reveal` | One label per key, notification or date. Up to eight, at least two for dates and notifications. |
| `scroll_indicator`, `marker_highlight`, `hand_draw` | Set position and size on the overlay. Hand drawing accepts `standard` (circle), `arrow` or `underline`. |
| `text_scramble`, `liquid_reveal`, `glass_card` | One label, optional for glass. |
| `typewriter_pro`, `kinetic_typography` | One label per successive text revision or spoken word. For speech, supply a point for each word onset, centered at [0.5, 0.5] unless shifting it. |
| `price_ticker`, `rolling_numbers`, `progress_ring` | Two `values` for initial and final amounts, with an optional label. Tickers require a nonzero starting price. Rings take a single percentage from 0 to 100. |
| `animated_chart`, `comparison_bars` | 2–32 nonnegative values with matching labels, at least one positive. Use chart style `line` for a line plot. |
| `news_lower_third`, `social_post`, `quote_card` | Ordered labels for category and headline, account and post and exact highlighted substring, or quote and author and source. Supply a portrait for the quote. |
| `map_route`, `logo_constellation` | 2–64 geographic `locations` in [longitude, latitude] degrees, optional matching labels and optional equirectangular map. For logos supply a horizontal strip with 3–12 equal cells and matching labels, center first. |
| `card_tilt`, `depth_parallax` | Optional screenshot for tilt. For parallax supply an aligned grayscale depth map with near areas in white. |
| `object_isolation`, `light_sweep`, `motion_echo`, `particle_dissolve`, `animated_outline`, `freeze_frame_breakdown` | Supply a transparent PNG cutout. Breakdown also needs a clip ID and one point per label. It holds the picture at graphic start and preserves audio. |

Supply image bytes through approved still import. Set `design.resource_sha256` to the asset content hash. Use a matching aspect ratio and placement for cutouts and depth maps. Inspect several rendered frames and verify any held picture resumes after the range.

An optional `graphic.rig` applies to 2D layers. `path` contains four cubic Bézier offsets relative to the keyed center. `spring`, `blur`, `audio_scale` and `audio_fade` are normalized. Supply an ordered `envelope` of up to 900 local `{offset,level}` samples from measured RMS or beats aligned to the timeline. Use `entrance`, `cycle` and `exit` independently with an exact `duration` and a `mode` of `fade`, `rise`, `zoom` or `spin`. For a group, set each child's `parent` to the leader's original `{id,position,size,rotation_degrees}`, and stagger with exact `delay` values. Leader and children share the same space. The leader must cover the child range. Save and reuse animation combinations via `animation_preset_save` and `animation_presets_set`. Use `overlay_track_start` for tracked position.

## Example of a progress bar driven by item arrivals

1. Map each displayed item price to an exact sequence frame where its card or animation reaches the destination. Keep the values in integer currency units. At each contact, add the new price to the cumulative total and divide by the final total. Check every cumulative value and confirm the last fraction is exactly 1.
2. For a bar anchored on the left at x = L with full width W, use base width W, `scale.x = cumulative / total`, and `position.x = L + W * scale.x / 2`. Put matching keys in both curves with `hold` interpolation. Start the bar and its labels on first contact if they should be hidden before it. This also avoids encoding a zero scale, which is outside the curve's valid range (0.001–16). If a visible zero state is needed, show the track with no fill graphic. End the bar and its labels at the first frame of the final summary when the summary replaces it.
3. Replace the amount with a new text state on each contact. Make the old state end on the same frame the new state starts. For the flying card, use a short eased movement ending at the destination, with opacity/scale or the clip boundary hiding the card when it lands. Keep the held bar state unchanged during the flight.
4. Place the whoosh onset at the start of motion and the register transient at contact. Preview/listen to the SFX itself to find the transient. If it is after the start of the selected sound, subtract that offset from the sound clip's timeline start or trim its leading silence. Use the exact same contact frame for the bar fill, amount and register. If the summary calls for a whoosh only, omit its register cue.
5. Check the composed frame immediately before and at each representative contact. Review a short motion preview around it with sound. Compare the bar immediately before the final summary with the last cumulative amount, then render the summary over the intended picture.
