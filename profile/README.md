# eroq

**eroq (eroq.ai) is a private, uncensored AI image and video generator with its own engines; free to start with 40 credits, no card.**

<p align="center">
  <a href="https://eroq.ai"><img src="assets/eroq-video.gif" width="640" alt="eroq brand film: video, made on eroq"></a>
</p>

<p align="center">
  <a href="https://eroq.ai/studio">Studio</a> ·
  <a href="https://eroq.ai/docs">API docs</a> ·
  <a href="https://eroq.ai/docs/mcp">MCP server</a> ·
  <a href="https://eroq.ai/pricing">Pricing</a> ·
  <a href="https://eroq.ai/legal/aup">Acceptable-use policy</a>
</p>

eroq is an AI studio in the browser and a public API on the same credits: video, images, voice, music, character swap and lip-sync. Its own engines (eroq Motion One, eroq Replace Pro, Eroq One, Eroq Uncensored…) sit next to named video models (Seedance, Veo, Wan). On its own engines, Private mode keeps no file and no library entry of the render. The rules are written: fiction only; nothing involving minors, no real identifiable people without consent, nothing illegal; 18 or older.

<p align="center">
  <img src="assets/eroq-image.gif" width="200" alt="eroq brand film: images">
  <img src="assets/eroq-voice.gif" width="200" alt="eroq brand film: voice">
  <img src="assets/eroq-replace.gif" width="200" alt="eroq brand film: character swap">
  <img src="assets/eroq-private.gif" width="200" alt="eroq brand film: Private mode">
</p>

## Repositories

### Connect an AI assistant

| Repository | What it is |
| --- | --- |
| [eroq-mcp](https://github.com/eroqai/eroq-mcp) | The eroq MCP server: generate images, videos, voice and music from Claude, Cursor, VS Code or any MCP client. Remote at `https://eroq.ai/mcp`, or local with `npx -y @eroq/cli mcp`. |
| [n8n-nodes-eroq](https://github.com/eroqai/n8n-nodes-eroq) | eroq nodes for n8n: run Flows, generate images and videos, start a workflow when a render finishes. |

### Call the API

| Repository | What it is |
| --- | --- |
| [eroq-api-examples](https://github.com/eroqai/eroq-api-examples) | Working examples: images, video, webhooks, OpenAI-compatible chat streaming, MCP and CLI, with the live model list and prices. |
| [uncensored-video-generation-api](https://github.com/eroqai/uncensored-video-generation-api) | Text-to-video and image-to-video with sound on eroq Motion One and eroq Motion Phone, Private mode, signed webhooks. |
| [uncensored-image-generation-api](https://github.com/eroqai/uncensored-image-generation-api) | Images on Eroq Uncensored, Eroq One and Eroq Phone Uncensored, with reference pictures and Private mode. |
| [seedance-2-api](https://github.com/eroqai/seedance-2-api) | Seedance 2.0 and 2.5 through one API key: prices compared across providers, curl / Python / Node. |
| [seedance-2-5-prompts](https://github.com/eroqai/seedance-2-5-prompts) | Seedance 2.5 prompts with the clip each one made: camera moves, a multi-shot clip, video-effect recipes. |
| [ai-character-swap-api](https://github.com/eroqai/ai-character-swap-api) | Put your character in any clip with eroq Replace Pro: up to four faces, gestures, lips and sound kept. |
| [ai-voice-cloning-api](https://github.com/eroqai/ai-voice-cloning-api) | Clone a voice from a short sample and make it speak, priced per 1,000 characters. |
| [ai-lip-sync-api](https://github.com/eroqai/ai-lip-sync-api) | Make a photo talk from a picture and a sound: eroq Talk, or HeyGen Avatar 6 in 1080p and 2K, priced per second. |
| [ai-video-dubbing-api](https://github.com/eroqai/ai-video-dubbing-api) | Dub a clip into 15 languages in the speaker's own voice, lip sync on a switch, priced per second. |

### Lists and comparisons

| Repository | What it is |
| --- | --- |
| [awesome-private-uncensored-ai](https://github.com/eroqai/awesome-private-uncensored-ai) | A reviewed list of private and uncensored AI tools: chat, images, video, voice, local models. |
| [uncensored-midjourney-alternatives](https://github.com/eroqai/uncensored-midjourney-alternatives) | Midjourney alternatives without its content filter, compared, with API examples. |

## Start

In the browser: [eroq.ai/studio](https://eroq.ai/studio), 40 free credits, no card.

From code: create a key at [eroq.ai/dashboard/keys](https://eroq.ai/dashboard/keys), then

```bash
curl https://eroq.ai/v1/models
```

From an assistant: add `https://eroq.ai/mcp` as a remote MCP server, or run `npx -y @eroq/cli mcp`.
