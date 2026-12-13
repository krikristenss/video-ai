# Football “this or that” Shorts

This repository prepares a reusable Remotion workflow for 1080 × 1920 YouTube Shorts. [Skill inventory and pinned sources](.agents/skills/SOURCES.md)

## Plan a 20–25 second episode

Use 30 fps as a starting point. At 22 seconds the composition has 660 frames. Treat these frame ranges as a first pass and adjust the reveal frames against the final narration in Remotion Studio.

| Frames at 30 fps | Action |
| --- | --- |
| 0–194 | Start with the first split-screen matchup visible on frame one. Give viewers the choice in the first second, then animate each portrait or nameplate when the narrator names the player. |
| 195–389 | Bring in matchup two with a short transition. Reveal each card on its narration beat and hold both sides on screen while the countdown runs. |
| 390–584 | Repeat for matchup three. Give viewers time to choose after the second reveal. |
| 585–659 | End with the spoken and on-screen line “Subscribe to claim your side.” |

Keep both sides legible during countdown ticks and reserve the strongest motion for player reveals. Keep captions clear of the cards and YouTube controls. When displaying percentages, use real poll results with a recorded source and sample size if available, or label the values “Prediction” on screen. Omit percentages when neither is available.

## Produce locally without paid APIs

1. **Script and layout.** Use `youtube-shorts` for opening and pacing ideas and `motion-art-direction` for a repeatable reveal, split-screen transition, countdown, and poll animation. In Remotion, keep player names, art paths, reveal cues, timer lengths, and optional poll data in composition props.
2. **Artwork.** Use [ComfyUI](https://github.com/comfyanonymous/ComfyUI) locally with a checkpoint that permits your intended use. Keep the model, camera angle, lighting, crop, and prompt structure consistent. Generate a reusable vertical stadium plate separately, with space for card labels and captions. Export portraits as RGBA PNGs and check their edges over light and dark backgrounds. Use `comfyui-sdk` if automating the local workflow, and `rembg-ops` for illustrated cutouts. For photoreal portraits, use a portrait-capable [rembg](https://github.com/danielgatis/rembg) model or refine the mask locally.
3. **Narration and captions.** Reuse an existing voiceover MP3, record a local take, or synthesize one with [Piper](https://github.com/OHF-Voice/piper1-gpl) and a voice licensed for the project. Get word timings locally with [whisper.cpp](https://github.com/ggml-org/whisper.cpp), or mark them manually in Studio. Check player names against the final audio. Convert timings to Remotion caption JSON in milliseconds and use the same cue times for the reveals. If trimming the MP3, align against the trimmed track or apply the same offset to the captions and cues.
4. **Mix and export.** Use local FFmpeg to make short ticks, trim and fade effects, and mix music and transitions below the voiceover. Check that the final mix avoids clipping and that player names stay clear on phone speakers. Preview the beat timing in Studio, render H.264 MP4 locally, and verify dimensions, frame rate, duration, and audio with FFprobe.

For future production, install Node.js and the project’s Remotion dependencies, a compatible browser for Remotion rendering, and FFmpeg/FFprobe. Local image generation and speech tools also need their runtimes and model files. Allow network access for initial package, browser, and model downloads, or provision them locally. Choose model, voice, music, and asset licenses for the intended publication. Remotion offers free local use to eligible users under its [license](https://github.com/remotion-dev/remotion/blob/1402acd644f01f0e0fec2df408af22825b178c2b/LICENSE.md).

The optional ElevenLabs references require an `ELEVENLABS_API_KEY`, outbound API access, and plan terms that cover the intended use. Free tiers may limit quota and publication rights. If using ElevenLabs, its [timestamped TTS endpoint](https://elevenlabs.io/docs/api-reference/text-to-speech/convert-with-timestamps) returns character alignment for new narration. Its [forced alignment endpoint](https://elevenlabs.io/docs/api-reference/forced-alignment/create) accepts existing audio and a transcript. The imported speech-to-text skill also covers word timestamps for an existing MP3. The local workflow above requires no ElevenLabs account.
