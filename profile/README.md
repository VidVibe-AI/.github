<h1 align="center">VidVibe</h1>

<p align="center">
  <strong>Turn one idea into a finished video — script, voice, avatar and cut, on one canvas.</strong>
</p>

<p align="center">
  <a href="https://vidvibe.io">vidvibe.io</a> ·
  <a href="https://app.vidvibe.io">Open the app</a> ·
  <a href="https://docs.vidvibe.io">Docs</a>
</p>

---

Making a short video is not one task — it's a dozen, and every one of them
lives in a different tool. Write the script somewhere. Generate a voice
somewhere else. Find a face, film a clip, cut it vertical, burn in subtitles,
export, upload, repeat for the next platform.

**VidVibe** collapses that into a single canvas. You describe what you want;
the pieces — script, image, voice, avatar, lip-sync, reframe, subtitles — are
nodes that hand their output to each other, and you can open any one of them
and change your mind without starting over.

### What it does

- **A canvas, not a timeline** — each step is a card that shows its own output.
  Select one to adjust it; the rest stay out of your way.
- **Generation built in** — images, video, voice and talking-head avatars from
  the current frontier models, wired together rather than bolted on.
- **Smart reframe** — landscape footage recropped to vertical by tracking the
  subject, so nobody's head leaves the frame.
- **Subtitles from real transcription** — word-level timings, not guesses.
- **Brand kits** — colors, voice and characters reused across everything you make.
- **Publish** — straight to TikTok and YouTube.
- **Built for agents** — the same operations are reachable over MCP and A2A,
  not only through the UI.

### Repositories

VidVibe is developed as a **workspace of separate repos**. Start with
[**workspace**](https://github.com/VidVibe-AI/workspace): clone it, run
`./scripts/bootstrap.sh`, and every part below is cloned into one checkout.

| Repo | What | Where |
| --- | --- | --- |
| [workspace](https://github.com/VidVibe-AI/workspace) | Shared context, planning and scripts | — |
| [frontend](https://github.com/VidVibe-AI/frontend) | Next.js product app | app.vidvibe.io |
| [backend](https://github.com/VidVibe-AI/backend) | NestJS API + BullMQ worker | api.vidvibe.io |
| [admin](https://github.com/VidVibe-AI/admin) | Operations panel | admin.vidvibe.io |
| [landing](https://github.com/VidVibe-AI/landing) | Marketing site | vidvibe.io |
| [docs](https://github.com/VidVibe-AI/docs) | User + technical documentation | docs.vidvibe.io |
| [ml](https://github.com/VidVibe-AI/ml) | Speech-to-text + smart reframe | internal |

Every repo has `main` and `production`. Work lands on `main`; pushing
`production` is the only thing that deploys.
