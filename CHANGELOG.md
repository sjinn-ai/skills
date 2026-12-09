# Changelog

## v0.1.11 - 2026-12-09

- Added Nano Banana 3 (`nano-banana-3`) image generation guidance, including examples, 15 supported aspect ratios, `1K`/`2K`/`4K`/`8K` resolutions, up to 14 reference images, pre-upload validation, and no-auto-retry notes.
- Updated the minimum supported `@sjinn-build/cli` version to 0.1.22 across setup, image generation, and the README.

## v0.1.10 - 2026-12-09

- Added HappyWan (`happywan`) video generation guidance for text prompts, multimodal references, duration/aspect/resolution options, and `--audio` toggling.
- Added HappyWan Edit (`happywan-edit`) and HappyWan Extend (`happywan-extend`) guidance for single-video editing and extension with optional prompts and references.
- Updated the minimum supported `@sjinn-build/cli` version to 0.1.21 across setup, video generation, and the README.

## v0.1.9 - 2026-10-19

- Added Kling 4 Omni (`kling4`) video generation guidance for text prompts and image/video references.
- Added Kling 4 Frames (`kling4-frames`) guidance for first frames, optional end frames, and ordered intermediate keyframes, including generation without a prompt.
- Updated the minimum supported `@sjinn-build/cli` version to 0.1.20 across setup, video generation, and the README.

## v0.1.8 - 2026-09-15

- Added GPT Image 2.5 Flare and Sunburst image generation guidance, including examples, supported options, defaults, and reference image limits.
- Updated the minimum supported `@sjinn-build/cli` version to 0.1.19 across setup, image generation, and the README.

## v0.1.7 - 2026-09-08

- Added MiniMax H3 and Wan3 video generation guidance, including reference inputs, supported options, and media duration limits.
- Documented Wan3 generation from references without a prompt.
- Updated the minimum supported `@sjinn-build/cli` version to 0.1.18 across setup, video generation, and the README.

## v0.1.6 - 2026-08-21

- Added Seedance 2.5 multimodal reference video guidance for image, video, and audio inputs.
- Updated the minimum supported `@sjinn-build/cli` version to 0.1.17 for Seedance 2.5 reference inputs.
- Documented Seedance 2.5 prompt references with `@Image 1`, `@Video 1`, and `@Audio 1`.

## v0.1.5 - 2026-07-10

- Added `sjinn-compose` guidance for ordered multi-clip video composition.
- Documented the unified `--video-urls` input with at least 2 videos.
- Documented that separate audio, background music, and transitions are not supported in the first release.
- Updated the minimum supported `@sjinn-build/cli` version to 0.1.16.

## v0.1.4 - 2026-07-07

- Added `sjinn-audio-generation` guidance for `sjinn audio generate`.
- Documented Seed Audio 1.0 prompt, reference audio, reference image, async, and download usage.
- Documented that these skills require `@sjinn-build/cli` 0.1.15 or newer for audio generation guidance.

## v0.1.3 - 2026-07-01

- Documented `gemini-omni-video` for video generation with reference images and one reference video.
- Removed obsolete `sora2` video model guidance.
- Documented that these skills require `@sjinn-build/cli` 0.1.14 or newer for Gemini Omni Video guidance.

## v0.1.2 - 2026-06-23

- Documented Seedance 2.0 multi-reference media inputs through `--media-urls`.
- Documented that these skills require `@sjinn-build/cli` 0.1.13 or newer.
- Clarified supported image, video, and audio reference paths or HTTP(S) URLs, with a 9-item total limit.
- Documented that Seedance 2.0 users should use either `--image` or `--media-urls`, putting all multi-reference inputs in `--media-urls`.
- Clarified HTTP(S) URL wording for image reference inputs.

## v0.1.1 - 2026-05-12

- Updated image and video generation model reference tables with supported option values.
- Renamed the video generation `seedance` model reference to `seedance2`.

## v0.1.0 - 2026-05-11

- Initial public SJinn skills release.
- Added setup, image generation, video generation, and task status skills.
- Documented GitHub-based installation with `npx skills add sjinn-ai/skills`.
