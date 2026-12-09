# SJinn Image Models

Use these public model names with `sjinn image generate --model`.

| Model | Best for | Supported options and values |
| --- | --- | --- |
| `gpt-image-2` | General image generation and edits | `--prompt`, `--image`; `--aspect` `auto`, `1:1`, `16:9`, `9:16`, `3:2`, `2:3` |
| `gpt-image-2.5-flare` | Image generation and reference-based edits | `--prompt`, `--image` (up to 16); `--aspect` `1:1` (default), `3:4`, `9:16`, `4:3`, `16:9`; `--resolution` `1K` (default), `2K`, `4K` |
| `gpt-image-2.5-sunburst` | Image generation and reference-based edits | Same options, defaults, and limits as `gpt-image-2.5-flare` |
| `nano-banana` | Fast image generation and variations | `--prompt`, `--image`; `--aspect` `auto`, `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `9:21`, `21:9`, `2:3`, `3:2` |
| `nano-banana-pro` | Higher quality image generation | `--prompt`, `--image`; `--aspect` same as `nano-banana`; `--resolution` `1K`, `2K` |
| `nano-banana-2` | Higher resolution image generation | `--prompt`, `--image`; `--aspect` same as `nano-banana`; `--resolution` `1K`, `2K`, `4K` |
| `nano-banana-3` | High-resolution image generation (up to 8K) and multi-reference edits | `--prompt`, `--image` (up to 14); `--aspect` `auto` (default), `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `21:9`, `2:3`, `3:2`, `4:5`, `5:4`, `1:4`, `4:1`, `1:8`, `8:1`; `--resolution` `1K` (default), `2K`, `4K`, `8K` |
| `seedream` | Stylized image generation | `--prompt`, `--image`; `--aspect` `16:9`, `9:16`, `1:1`, `4:3`, `3:2`, `2:3`, `3:4` |
| `seedream-v4` | Image generation and edits | `--prompt`, `--image`; `--aspect` `16:9`, `9:16`, `1:1`, `4:3`, `3:2`, `2:3`, `3:4` |

## Nano Banana 3 Requirements

`nano-banana-3` requires CLI `0.1.22` or newer. Use the full model name; short aliases are not supported.

- `--prompt` must not be empty after trimming whitespace.
- Omit `--image` (or pass a blank list) for text-to-image generation. For reference-based edits, pass up to 14 comma-separated local paths or HTTP(S) URLs. Comma-separated lists preserve order and duplicate entries.
- Local references must be readable `.jpg`, `.jpeg`, `.png`, or `.webp` files. Remote references must be complete HTTP(S) URLs without embedded usernames or passwords (signed URLs are accepted). The CLI checks parameters and all references before uploads begin.
- `--aspect` defaults to `auto`. Supported values are `auto`, `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `21:9`, `2:3`, `3:2`, `4:5`, `5:4`, `1:4`, `4:1`, `1:8`, and `8:1`; `9:21` is not supported.
- `--resolution` defaults to `1K`. Values are case-sensitive: use `1K`, `2K`, `4K`, or `8K`, not lowercase values. `8K` is supported only by `nano-banana-3`.
- Task creation does not automatically retry on transient errors to avoid duplicate charges. Prefer `--async --json` for high-resolution or long-running jobs.

## GPT Image 2.5 Requirements

Both `gpt-image-2.5-flare` and `gpt-image-2.5-sunburst` require CLI `0.1.19` or newer. Use the full model names; short aliases are not supported.

- `--prompt` must not be empty after trimming whitespace.
- Omit `--image` for text-to-image generation. For reference-based edits, pass up to 16 comma-separated local paths or HTTP(S) URLs.
- Local references must be readable `.jpg`, `.jpeg`, `.png`, or `.webp` files. Remote references must be complete HTTP(S) URLs without embedded usernames or passwords.
- `--aspect` defaults to `1:1`. Only `1:1`, `3:4`, `9:16`, `4:3`, and `16:9` are supported; `auto`, `3:2`, and `2:3` are not supported.
- `--resolution` defaults to `1K`. Values are case-sensitive: use `1K`, `2K`, or `4K`, not `1k`, `2k`, or `4k`.

## Common Options

- `--prompt <text>`: Required image description.
- `--image <paths-or-urls>`: Optional reference images. Local paths and HTTP(S) URLs are supported. Multiple values are comma-separated.
- `--aspect <ratio>`: Output aspect ratio. Use only values listed for the selected model.
- `--resolution <res>`: Supported by `nano-banana-3` (`1K` default, `2K`, `4K`, `8K`), `gpt-image-2.5-flare` and `gpt-image-2.5-sunburst` (`1K` default, `2K`, `4K`), `nano-banana-pro` (`1K`, `2K`), and `nano-banana-2` (`1K`, `2K`, `4K`).
- `--async`: Return a task ID without waiting.
- `--download [path]`: Download the result when complete.
- `--json`: Emit machine-readable output.
