# OopsCut Agent Skills

Public Agent Skills for editing video in [OopsCut](https://oopssys.net/oopscut/) — a free, offline-first Mac video editor (Apple silicon, macOS 26 or later) with local MCP support.

## Install

```bash
npx skills add PaulKapustsin/oopscut-skills
```

To use these skills, install OopsCut and connect your MCP client (Codex, Claude Code, Antigravity, Cursor, or any stdio MCP client) under **Project → Agent Access**.

## Included Skills

| Skill | What it covers |
| --- | --- |
| `oopscut` | Core MCP protocol rules, `ExactTime`, wire types, revision safety, and verification |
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
