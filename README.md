# OopsCut Agent Skills

Public Agent Skills for editing video in [OopsCut](https://oopssys.net/oopscut/) — a free, offline-first Mac video editor (Apple silicon, macOS 26 or later) with local MCP support.

## Connect and install

1. Open OopsCut on the Mac. Choose **Agents** on Home or **Project → Agent Access** in the editor. Select your client, the projects it may access and the permissions it needs. Keep OopsCut running.
2. Restart your client if the tools are missing. Sharing frames, audio or transcripts can send them to your model provider.
3. Install the instructions in a client that supports Agent Skills. If OopsCut already installed its bundled `oopscut` skill, keep it and select the specialist skills you need to avoid replacing it.

```bash
npx skills add PaulKapustsin/oopscut-skills
```

Installing skills does not grant project access. A client with stdio MCP support can use the tools even if it cannot load skills.

## Try a read-only first session

> In OopsCut, inspect my project “Harbor”. Report its duration, frame rate, clip count and timeline flags. Use metadata only and leave the project unchanged.

Replace “Harbor” with your project name. If the agent cannot find it, check project access. If only a few tools appear, ask it to use `tools_search` to discover the rest.

For a first edit, try “Preview a two-second opening title over the first shot. Show me a frame and wait before saving.” This requires edit and frame disclosure permissions.

## Included Skills

| Skill | What it covers |
| --- | --- |
| `oopscut` | Connection, discovery, proposals, `ExactTime`, wire types, revision safety, and verification |
| `oopscut-media` | Reuse or import assets, place a logo, assemble a first cut and check linked audio |
| `oopscut-timeline` | Project inspection, flags/markers, trimming, slipping, rippling, transitions, compounds, checkpoints |
| `oopscut-audio-captions` | Beat/peak analysis, Beat Cut montages, loudness/ducking, local Whisper transcription, captions & SRT/VTT |
| `oopscut-color-masks` | Color spaces, ordered color operations, linked scene grades, LUTs, and masks/alpha mattes |
| `oopscut-motion-titles` | Speed curves, reverse playback, stabilization, 2D/3D tracked overlays, animated titles, keyframes |
| `oopscut-review-export` | Frame/range previews, automated edit QA, desktop UI sync checks, export, and OTIO/FCPXML interchange |

## Links

- OopsCut: https://oopssys.net/oopscut/
- OopsCut Guide: https://oopssys.net/oopscut/docs/
- MCP reference: https://oopssys.net/oopscut/docs/mcp/
- `llms.txt`: https://oopssys.net/llms.txt
- Full Markdown docs: https://oopssys.net/llms-full.txt

## License

MIT
