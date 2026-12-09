---
name: sjinn-video-generation
description: Generate videos with SJinn using the official sjinn video generate CLI command.
---

# SJinn Video Generation

Use this skill when the user wants to create a video from text or reference media, animate an image, control start, end, or intermediate frames, edit or extend an existing video, or download a generated video through SJinn.

## Prerequisites

Before generating, quickly verify the CLI and login:

```bash
sjinn --version
sjinn auth whoami
```

The CLI must be `0.1.21` or newer for HappyWan. If either command fails or the CLI version is older, use `sjinn-setup` first.

## Workflow

1. Choose a model and options. For model-specific options, see `references/models.md`.
2. Prefer JSON output so results are easy to parse.
3. Use `--async` for long-running jobs unless the user explicitly wants to wait.
4. Use `--download [path]` only when the user asks to save the result locally.

## Commands

Text to video:

```bash
sjinn video generate --prompt "a cinematic dolly shot through a neon studio" --model veo3 --aspect 16:9 --async --json
```

Image to video from a URL:

```bash
sjinn video generate --prompt "slow camera push in, soft evening light" --image "https://example.com/frame.png" --model kling3 --duration 5 --json
```

Image to video from a local file:

```bash
sjinn video generate --prompt "animate this character turning toward camera" --image-urls "./character.png,./style-ref.png" --model gemini-omni-video --aspect 16:9 --duration 6 --async --json
```

Seedance 2.0 with multiple local references:

```bash
sjinn video generate --prompt "two consistent characters walking through a research lab" --model seedance2 --media-urls "./character-a.png,./character-b.png,./lab-reference.mp4" --duration 5 --mode fast --resolution 480p --async --json
```

Seedance 2.5 with image, video, and audio references:

```bash
sjinn video generate --model seedance2.5 --prompt "Use @Image 1 for the presenter and @Image 2 for the showroom styling, follow the movement in @Video 1, and use @Audio 1 as the soundtrack." --image-urls "./presenter.jpg,./showroom.png" --video-urls "./camera-motion.mp4" --audio-urls "./music-bed.wav" --duration 8 --aspect 16:9 --resolution 720p --async --json
```

For Seedance 2.5, use `--image-urls`, `--video-urls`, and `--audio-urls` for reference inputs. Reference markers map to each option's comma-separated order and count independently by media type: the first image is `@Image 1`, the first video is `@Video 1`, and the first audio file is `@Audio 1`. Only reference resources provided in the command. Do not combine them with `--image`, `--media-urls`, or `--mode`.

MiniMax H3 with a reference image (2K output):

```bash
sjinn video generate --model minimax-h3 --prompt "the character turns as the camera moves closer" --image-urls "./character.png" --duration 6 --async --json
```

Wan3 with a reference image and no prompt:

```bash
sjinn video generate --model wan3 --image-urls "./scene.png" --duration 10 --resolution 720p --async --json
```

For MiniMax H3 and Wan3, use `--image-urls`, `--video-urls`, and `--audio-urls` for references, including a single image. Do not use `--image`, `--mode`, `--multi-shot`, `--end-image`, or `--media-urls`. Of these two models, only Wan3 can omit `--prompt`, and only when at least one reference is provided. Check `references/models.md` for reference counts and duration limits before submitting.

Kling 4 Omni with image and video references:

```bash
sjinn video generate --model kling4 --prompt "Animate @image_1 following the camera movement in @video_1" --image-urls "./character.png" --video-urls "./camera-motion.mp4" --duration 8 --aspect 16:9 --resolution 720p --async --json
```

Kling 4 Frames with a first frame, intermediate frames, and an end frame (no prompt required):

```bash
sjinn video generate --model kling4-frames --image "./start.png" --keyframe-urls "./middle-1.png,./middle-2.png" --end-image "./end.png" --duration 8 --resolution 720p --async --json
```

Choose `kling4` for text generation or image/video references; references do not fix specific frames. Choose `kling4-frames` for explicit frame control: `--image` is required, `--keyframe-urls` contains ordered intermediate frames only, and `--end-image` is optional. Before submitting, read [Kling 4 References and Frames](references/models.md#kling-4-references-and-frames) for reference markers, frame counts, and unsupported options.

HappyWan with a reference image:

```bash
sjinn video generate --model happywan --prompt "slow camera orbit around the scene with gentle ambient motion" --image-urls "./scene.png" --duration 8 --aspect 16:9 --resolution 720p --async --json
```

HappyWan Edit on an existing video without generated audio:

```bash
sjinn video generate --model happywan-edit --video-urls "./clip.mp4" --prompt "shift the lighting to golden-hour sunset" --audio false --async --json
```

HappyWan Extend on an existing video:

```bash
sjinn video generate --model happywan-extend --video-urls "./clip.mp4" --prompt "continue the camera push forward into the studio" --duration 6 --resolution 720p --async --json
```

Choose `happywan` for text-to-video or multimodal reference generation, `happywan-edit` to edit one input video, and `happywan-extend` to extend one input video. Use `--image-urls`, `--video-urls`, and `--audio-urls` for references, and `--audio true|false` (default `true`) to toggle generated audio. Before submitting, read [HappyWan Generation, Edit, and Extend](references/models.md#happywan-generation-edit-and-extend) for required inputs, duration limits, and unsupported options.

End-frame video:

```bash
sjinn video generate --prompt "transition from morning to sunset" --image "./start.png" --end-image "./end.png" --model veo3 --json
```

## Output Handling

On success, return the task ID, primary URL, any additional URLs, model, and elapsed time. If `status` is `created`, tell the user to query the task with `sjinn-task-status`.

On error, summarize the CLI error plainly and suggest `sjinn-setup` only when the error indicates the CLI is missing or unauthenticated.

For Kling 4 and HappyWan, a network or response-decoding error during creation can leave the submission outcome unknown. Do not automatically resubmit: the task may already exist. If a task ID is available, query that task with `sjinn-task-status`; otherwise, ask the user to check their SJinn task history before submitting again.
