# OopsCut Agent Skills

Edit video with an AI agent in [OopsCut](https://oopssys.net/oopscut/), a free video editor for Apple silicon Macs running macOS 26 or later. Ask your agent to assemble a rough cut, add captions or match colors across shots. You can adjust every edit on the same timeline.

[Download OopsCut](https://oopssys.net/download/oopscut) · [Read the guide](https://oopssys.net/oopscut/docs/) · [Browse on skills.sh](https://skills.sh/paulkapustsin/oopscut-skills)

[![Codex edits a hiking video in OopsCut, adding a diagonal wipe to a ridge shot and placing the title behind the hiker.](assets/oopscut-codex.gif)](https://oopssys.net/oopscut-codex-demo.mp4)

[Watch the full 15-second demo](https://oopssys.net/oopscut-codex-demo.mp4)

## Install

Choose skills from the collection with the [skills CLI](https://github.com/vercel-labs/skills).

```bash
npx skills add PaulKapustsin/oopscut-skills
```

If OopsCut already installed the bundled `oopscut` skill, keep it and add just the specialist skills you need. This command installs only the timeline skill.

```bash
npx skills add PaulKapustsin/oopscut-skills --skill oopscut-timeline
```

## Connect your agent

Skills teach your agent how to edit. OopsCut’s local MCP server gives it access to the projects you choose.

1. Open **Agents** on the OopsCut Home screen or **Project → Agent Access** in the editor.
2. Select your client, choose the projects and permissions, then connect. Keep OopsCut running.
3. Restart your client if the OopsCut tools don’t appear. See the [connection guide](https://oopssys.net/oopscut/docs/agents/) for setup and troubleshooting.

**Privacy** — Installing skills grants no project access. If you allow your agent to inspect frames, audio or transcripts, your client may send that material to its model provider.

## Try it on your footage

Start with a read-only request in an open project.

> In OopsCut, tell me the duration, frame rate and clip count of the open project. List the timeline flags. Use metadata only and leave the project unchanged.

Then try a task that fits your footage.

- **Rough cut** — “Assemble the three selected takes in order. Keep the original sound and leave the music track where it is.”
- **Dialogue** — “Find repeated lines in the interview. Show me the proposed cuts before removing anything.”
- **Music** — “Preview a 15-second montage of the selected shots cut to the beat of the music.”
- **Color** — “Match the second shot to the first. Show me before and after frames before saving.”
- **Captions** — “Transcribe the interview, add captions and show me the longest cue in the vertical preview.”
- **Delivery** — “Check the marked range for black frames and audio peaks. Report the timecodes before exporting.”

## Choose a skill

| Skill | When to use it |
| --- | --- |
| [oopscut](skills/oopscut/SKILL.md) | Find a project, inspect a selection or preview a change before applying it. |
| [oopscut-media](skills/oopscut-media/SKILL.md) | Import footage, reuse library assets, place a logo or assemble a first cut. |
| [oopscut-timeline](skills/oopscut-timeline/SKILL.md) | Trim and reorder clips, edit around flags, add transitions or recover earlier edits. |
| [oopscut-audio-captions](skills/oopscut-audio-captions/SKILL.md) | Cut to music, lower music under dialogue, transcribe speech or export SRT and WebVTT subtitles. |
| [oopscut-color-masks](skills/oopscut-color-masks/SKILL.md) | Match shots, apply LUTs or track a mask to blur a moving object. |
| [oopscut-motion-titles](skills/oopscut-motion-titles/SKILL.md) | Create speed ramps, stabilize footage, animate titles or attach text to a moving surface. |
| [oopscut-review-export](skills/oopscut-review-export/SKILL.md) | Review picture and sound, export video or hand off a timeline via OTIO or FCPXML. |

For a walkthrough of how an agent previews, applies and verifies a change, see the [MCP editing guide](https://oopssys.net/oopscut/docs/mcp/).

## License

[MIT](LICENSE)
