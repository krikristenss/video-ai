# Skill inventory

## Imported from GitHub

Each directory is copied in full at the listed commit. The repository-level MIT license is included in each imported folder.

| Local skill | Workflow | Pinned source |
| --- | --- | --- |
| `youtube-shorts` | Opening hook, retention, and script templates | [SahilFruitwala/content-skills · e7613660a16a709c833ca7f69aa52283d2c9a9a8](https://github.com/SahilFruitwala/content-skills/tree/e7613660a16a709c833ca7f69aa52283d2c9a9a8/youtube-shorts) |
| `motion-art-direction` | Motion hierarchy, reveal rhythm, transitions, and shot inspection | [iart-ai/motion-skills · eaa73411fc299ef205c89ada88f0d74f018378d1](https://github.com/iart-ai/motion-skills/tree/eaa73411fc299ef205c89ada88f0d74f018378d1/skills/motion-art-direction) |
| `comfyui-sdk` | Local ComfyUI workflow inputs and asset retrieval | [comfy-addons/comfyui-sdk · 225455546f57c283e1226b7491703a5e0a4b27b7](https://github.com/comfy-addons/comfyui-sdk/tree/225455546f57c283e1226b7491703a5e0a4b27b7/.skills/comfyui-sdk) |
| `rembg-ops` | Transparent illustrated portraits and flat-background cutout fallback | [0xDarkMatter/claude-mods · 25a03abe26f6c595243a81104e831ab8c597bdbf](https://github.com/0xDarkMatter/claude-mods/tree/25a03abe26f6c595243a81104e831ab8c597bdbf/skills/rembg-ops) |
| `ffmpeg` | Local fades, voice-first mixing, and encoding recipes | [n0an/ffmpeg-skill · 452914a187c31964b42130ce4a0ba409ef64bd45](https://github.com/n0an/ffmpeg-skill/tree/452914a187c31964b42130ce4a0ba409ef64bd45/ffmpeg) |
| `text-to-speech` | Optional ElevenLabs narration and voice settings | [elevenlabs/skills · 19f67eb4da5a6f66466f2f57baf01909d137241f](https://github.com/elevenlabs/skills/tree/19f67eb4da5a6f66466f2f57baf01909d137241f/text-to-speech) |
| `speech-to-text` | Optional ElevenLabs word timestamps from an existing MP3 | [elevenlabs/skills · 19f67eb4da5a6f66466f2f57baf01909d137241f](https://github.com/elevenlabs/skills/tree/19f67eb4da5a6f66466f2f57baf01909d137241f/speech-to-text) |

## Task-provided plugins

The repo originally contained no committed skills. The task’s Remotion plugin provided all seven baseline skills. The public skill mirror and canonical package had no skill-specific redistribution grant verified during discovery, so this workflow loads the baseline from the plugin. The upstream commit below records the public source inspected during discovery. Plugin versions can differ from that revision. [Official Remotion skill source at 95b307d6c8b2de01548b5c8f8a1e396c18c83bbd](https://github.com/remotion-dev/skills/tree/95b307d6c8b2de01548b5c8f8a1e396c18c83bbd/skills)

| Plugin skill | Use |
| --- | --- |
| `remotion-best-practices`, `remotion-docs` | Project structure, frame-based motion, and implementation references |
| `remotion-create` | Reusable vertical composition and props |
| `remotion-captions` | Word-timed captions |
| `remotion-multimedia` | Narration, music, effects, and visual media handling |
| `remotion-studio` | Preview and timing adjustments |
| `remotion-render` | Local MP4 export |

The task also exposed vidIQ Shorts inspiration and Runway generation. They are optional plugin capabilities. The repo’s scripting and artwork workflow can run without either service.

## Discovery and script review

Find Skills was absent from the task catalog. Its public guide informed the GitHub fallback after the skills.sh index returned HTTP 403. Searches covered short hooks and pacing, sports motion and card reveals, ElevenLabs alignment, local generation and alpha cutouts, and FFmpeg mixing. Generic overlapping skills and hosted generation workflows were skipped. [Find Skills guide](https://github.com/vercel-labs/skills/tree/d6a9216cb6f70efaec9906aa923dd4a3d4b1f5a3/skills/find-skills)

Bundled scripts were reviewed before verification. The rembg test creates and removes its own temporary fixtures and exercises the local color-key path. The optional ML path may download model weights. Motion inspection helpers can overwrite destination images, and the standalone HTML screenshot helper may fetch Playwright and needs a browser. Use Remotion Studio for composition previews.
