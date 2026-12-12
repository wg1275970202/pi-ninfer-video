# pi-ninfer-video

A tiny pi extension that adds a `read_video` tool: it reads a local video file
and sends it (base64 `video_url`) to a **video-capable OpenAI-compatible model**,
returning the model's description / transcription.

**No hardcoded keys or endpoints.** The endpoint and API key are inherited from
pi's **active provider** — the live `ctx.model` (which follows in-session `/model`
switches) resolved via `ctx.modelRegistry`, falling back to `settings.json`
(`defaultProvider` / `defaultModel`) plus the pi agent dir's `models.json`. So if
pi is using a local ninfer instance, `read_video` automatically uses that
instance's base URL and key.

**Tested against a local [NInfer](https://github.com/Neroued/ninfer)** serving
Qwen3.8-27B (video-capable), and against a **Strata** endpoint serving Qwen4
(video-capable build, `input_modalities: text/image/video`). The mechanism is
provider-agnostic — it inherits whatever provider pi is currently using — but
with one hard requirement: that provider's model must genuinely accept **video**
input. Endpoints that only take text/image connect fine but cannot see video
frames.

## Install

Add the npm package to the `packages` array in `~/.pi/agent/settings.json`:

```
"npm:pi-ninfer-video"
```
then `/reload` (new sessions load it automatically).

(Or the git source: `"git:github.com/wg1275970202/pi-ninfer-video"`.)

Or manually: clone / copy this directory to `~/.pi/agent/extensions/pi-ninfer-video/`
(entry point `extensions/read-video.ts`).

## How it picks the endpoint + key

Resolution order (first non-empty value wins), tried in this priority:

1. **Env overrides** — `READ_VIDEO_BASE_URL` / `READ_VIDEO_API_KEY` / `READ_VIDEO_MODEL`.
2. **pi live state** — the *active* model from `ctx.model` (this reflects in-session
   `/model` switches), resolved through `ctx.modelRegistry.getProviderAuth()` /
   `getProvider()`. This is the same source pi itself uses to send requests, so it
   covers `baseUrl`, `apiKey`, and any custom auth headers, including for providers
   registered via `pi.registerProvider()`.
3. **Legacy fallback** — `PI_PROVIDER` env when set, otherwise `settings.json`'s
   `defaultProvider` (both read from the pi agent dir, `PI_CODING_AGENT_DIR`); its
   `baseUrl`/`apiKey` come from `models.json`. Kept for older pi versions where
   `ctx.model` is not injected.

> **Note on step 2 vs step 3.** `settings.json`'s `defaultProvider` is the *global*
> default and does **not** follow an in-session `/model` switch. The extension prefers
> the live `ctx.model` precisely so that switching models mid-session (e.g. to a
> video-capable provider) is honored without editing `settings.json`. The legacy
> fallback only kicks in when `ctx.model` is unavailable.

Each user's pi reads **their own** `models.json` — no key ever ships inside the package.

Every resolution attempt is written to `~/.pi/read-video-diag.json` (including which
source won and the resolved `baseUrl`), and `fetch`/HTTP errors include the target URL
and source, so a misrouted endpoint is diagnosable after the fact.

So on a machine where pi's active provider is a local ninfer endpoint,
`read_video` just works with zero configuration.

## Configuration (optional overrides)

Set any of these to override the inherited values:

```bash
export READ_VIDEO_BASE_URL="http://127.0.0.1:8080/v1"
export READ_VIDEO_MODEL="qwen3.8-27b"
export READ_VIDEO_API_KEY="sk-..."
```

## Usage

Just tell pi to describe a video by path, e.g. `describe clip.mp4`. The model
calls `read_video({"video": "<path>", "question": "..."})`.

## Requirements

- Node.js 18+ (uses built-in `fetch` + `fs`; zero npm dependencies)
- A video-capable OpenAI-compatible backend — the current provider must actually
  understand `video_url` inputs (e.g. a Qwen-VL class model served locally)

## Limitations

- Single file up to 48 MB (client-side cap).
- Sends the video bytes to the resolved endpoint (privacy depends on your backend).
- The current provider must genuinely support video input; otherwise the model
  cannot see the frames.

## Compatibility

`read_video` sends an OpenAI-standard `video_url` (base64). It works with any
OpenAI-compatible backend whose model actually accepts video input:

| Backend | Video input | `read_video` |
|---------|-------------|--------------|
| NInfer  | yes         | ✅ tested |
| vLLM (Qwen2.5-VL / Qwen3-VL) | yes | ✅ supported |
| llama.cpp / mtmd (new) | yes | ⚠️ version-dependent |
| LocalAI (new) | yes | ⚠️ version-dependent |
| Ollama (stock) | no | ❌ |
| Strata (Qwen4, video-capable build) | yes | ✅ tested |
