# SJinn Skills

[![License](https://img.shields.io/github/license/sjinn-ai/skills?label=license)](./LICENSE)
[![Version](https://img.shields.io/github/v/release/sjinn-ai/skills?label=version)](https://github.com/sjinn-ai/skills/releases)
[![Skills](https://img.shields.io/badge/skills-6-purple)](./skills)

Open source agent skills for image, video, and audio generation with SJinn. They work with Codex, Claude Code, Gemini, OpenCode, Hermes, OpenClaw, and other agents that load Markdown-based skills.

These skills teach your agent how to use the official `sjinn` CLI: install and authenticate, create image/video/audio jobs, poll async tasks, and return generated output URLs in a useful format.

The skills are open source. The `sjinn` CLI is the official closed-source execution layer and handles browser login, uploads, API calls, polling, and result formatting.

## Install

Recommended, cross-agent:

```bash
npx skills add sjinn-ai/skills
```

Install a pinned release:

```bash
npx skills add sjinn-ai/skills@<version>
```

### For Humans

Copy and paste this prompt to your LLM agent:

```text
Install SJinn skills with:
npx skills add sjinn-ai/skills

If you need details, follow the instructions here:
https://raw.githubusercontent.com/sjinn-ai/skills/main/INSTALL.md
```

Or read the [Installation Guide](INSTALL.md) and install manually.

### For LLM Agents

Fetch the installation guide and follow it:

```bash
curl -fsSL https://raw.githubusercontent.com/sjinn-ai/skills/main/INSTALL.md
```

## Requirements

- Node.js 18 or newer
- npm
- `@sjinn-build/cli` 0.1.22 or newer
- An SJinn account with access to the official CLI

## Skills

| Skill | Invoke | Description |
| --- | --- | --- |
| `sjinn-setup` | `$sjinn-setup` | Install the official CLI, complete browser authorization, and verify the account with `sjinn auth whoami`. |
| `sjinn-image-generation` | `$sjinn-image-generation` | Generate images from prompts, reference images, URLs, or local files; supports sync, async, and optional downloads. |
| `sjinn-video-generation` | `$sjinn-video-generation` | Generate, edit, or extend videos from text, start images, local files, URLs, optional end frames, Kling 4 Omni references and Frames controls, HappyWan generation/edit/extend, and multimodal references with Seedance 2.5, MiniMax H3, or Wan3; supports long-running async jobs. |
| `sjinn-compose` | `$sjinn-compose` | Concatenate 2 or more videos in order. |
| `sjinn-audio-generation` | `$sjinn-audio-generation` | Generate audio from text, reference audios, or a reference image with `sjinn audio generate`. |
| `sjinn-task-status` | `$sjinn-task-status` | Check task progress, inspect failures, and extract final output URLs from `sjinn status <task_id> --json`. |

## Quick Reference

| What you want | Use | Notes |
| --- | --- | --- |
| Set up SJinn on this machine | `sjinn-setup` | Uses browser login only: `sjinn auth login`. |
| Generate an image from text | `sjinn-image-generation` | Runs `sjinn image generate --prompt ... --json`. |
| Transform or restyle an image | `sjinn-image-generation` | Pass an input URL or local file with `--image`. |
| Start a long image job and come back later | `sjinn-image-generation` | Add `--async --json`, then check with `sjinn-task-status`. |
| Generate a video from text | `sjinn-video-generation` | Prefer `--async --json` for long-running video jobs. |
| Animate an image | `sjinn-video-generation` | Use the selected model's image option; Kling 4 Omni, MiniMax H3, Wan3, and HappyWan require `--image-urls`. |
| Generate an end-frame video | `sjinn-video-generation` | Use `veo3`, `kling3`, or `kling4-frames` with `--image` and `--end-image`. |
| Generate a video with Kling 4 image/video references | `sjinn-video-generation` | Use `kling4` with a prompt and optional `--image-urls` / `--video-urls`; reference inputs with `@image_1` / `@video_1`. |
| Control ordered intermediate frames | `sjinn-video-generation` | Use `kling4-frames` with `--image`, ordered `--keyframe-urls`, and optional `--end-image`; the prompt is optional. |
| Generate a video from image, video, and audio references | `sjinn-video-generation` | Use Seedance 2.5, MiniMax H3, Wan3, or HappyWan (`happywan`) with `--image-urls`, `--video-urls`, and `--audio-urls`; check model-specific limits. Wan3 and HappyWan can omit the prompt when required references are provided. |
| Edit or extend an existing video | `sjinn-video-generation` | Use `happywan-edit` or `happywan-extend` with one `--video-urls` input, optional `--prompt`, references, and `--audio` (`true`/`false`); add `--duration` for `happywan-extend`. |
| Concatenate multiple videos | `sjinn-compose` | Pass an ordered comma-separated list with `--video-urls`. |
| Generate audio from text | `sjinn-audio-generation` | Runs `sjinn audio generate --prompt ... --json`. |
| Generate audio from references | `sjinn-audio-generation` | Use `--audio-urls` for reference audios or `--image-urls` for one reference image. |
| Retrieve a finished result | `sjinn-task-status` | Returns status, errors, and output URLs when available. |

## Quick Start

Ask your agent:

```text
Use sjinn-setup to check whether SJinn is installed and authenticated.
```

Or run the setup commands directly:

```bash
node --version
npm install -g @sjinn-build/cli
sjinn --version
sjinn auth login
sjinn auth whoami
```

If `sjinn --version` reports a version older than `0.1.22`, upgrade with `npm install -g @sjinn-build/cli@latest` before using the skills.

Then create jobs through the CLI or the matching skill:

```bash
sjinn image generate --prompt "a clean product render of a glass lamp" --json
sjinn video generate --prompt "a cinematic dolly shot through a neon studio" --async --json
sjinn audio generate --prompt "a short upbeat intro sound" --async --json
sjinn status <task_id> --json
```

## Boundary

These skills only call stable public CLI commands. They do not document or call SJinn internal service endpoints, storage signing details, provider-specific dispatch fields, custom API base URLs, or token-based login flows.

## Versioning

Versions are GitHub tags and releases. Use `main` for the latest skills, or pin a release with `npx skills add sjinn-ai/skills@<version>`. See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

MIT - see [LICENSE](LICENSE).
