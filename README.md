<p align="center">
  <img src="assets/detailx-banner.svg" alt="DetailX — Every frame matters. AI video super-resolution up to 4K–12K and 60 FPS." width="100%">
</p>

<p align="center">
  <strong>Sharper detail. Smoother motion. Inside your workflow.</strong><br>
  AI video super-resolution (up to 4K–12K) and 60 FPS frame interpolation for creators, developers, and AI assistants.
</p>

<p align="center">
  <a href="https://www.detail-x.ai/">Website</a> ·
  <a href="https://www.detail-x.ai/video-upscaler/">Live comparisons</a> ·
  <a href="https://www.detail-x.ai/compare/ai-video-upscalers/">5-Dim Benchmark</a> ·
  <a href="https://www.detail-x.ai/api-mcp/">API &amp; MCP</a> ·
  <a href="https://www.detail-x.ai/pricing/">Pricing</a> ·
  <a href="https://www.detail-x.ai/download">Desktop app</a> ·
  <a href="MCP.md">MCP guide</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

# DetailX Video Upscaler

[![M8ven Score](https://m8ven.ai/badge/mcp/detailx-video-upscale-detailx-video-upscaler-js7z7s?v=e6d2fc4841a0f0abb6f3a5f8700ce295)](https://m8ven.ai/mcp/detailx-video-upscale-detailx-video-upscaler-js7z7s?s=readme)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-detailx-video-upscale-detailx-video-upscaler-284ba148/badge.svg)](https://www.tensorblock.co/mcp/servers/github-detailx-video-upscale-detailx-video-upscaler-284ba148)

DetailX enhances camera footage, archival clips, and AI-generated videos (Seedance, Kling, MiniMax H3, Wan) with **up to 4K–12K super-resolution and motion-compensated 60 FPS frame interpolation**, preserving natural skin/hair micro-textures and optical depth-of-field bokeh.

Across 32 real-world and AI-generated test clips evaluated over 5 visual dimensions, DetailX leads **17/19 measured metrics** — inspect synchronized results in the [5-Dimension AI Video Upscaler Benchmark](https://www.detail-x.ai/compare/ai-video-upscalers/).

Use the **Web Studio**, native **Windows/macOS desktop app**, **Direct REST API** (`POST /api/v1/developer/generations`), or the **Official Streamable HTTP OAuth 2.1 MCP server** (22 tools). Cloud processing handles inference, so no local RTX GPU is required.

## Engine modes & capabilities

| Engine Mode | Best For | Resolutions & Controls |
| --- | --- | --- |
| **DetailX Professional** (`professional`, default) | Flagship skin, hair, fabric & foliage detail restoration with optical bokeh preservation | `720p`, `1080p`, `2K`, `4K` · `detail_enhance`, `light_correct`, `flow_smooth`, `trajectory_smooth` |
| **DetailX Plus** (`plus`) | High-speed batch processing at **0.5× credit cost** | `720p`, `1080p`, `2K`, `4K` · `light_correct`, `flow_smooth`, `trajectory_smooth` |
| **DetailX Cinema** (`cinema`) | Commercial post-production & **4K–12K** cinema upscaling (requires `≥ 1K` input: long edge `≥ 1920` or short edge `≥ 1080`) | `4K`, `6K`, `8K`, `10K`, `12K` · 5-level `cinema_sharpness` (`0` filmic → `0.75` default → `1.0` crisp) + `trajectory_smooth` |

Additional workflow capabilities:
- **Frame interpolation & slow motion**: Keep source FPS (`-1`) or output `24`, `30`, or `60 FPS`, plus `0.5×` and `0.25×` slow motion in Web/Desktop.
- **Zero surcharge on controls**: All optional enhancement controls add **$0 extra fee**; failed or timed-out jobs refund 100% of DetailX credits.
- **Preview, compare & batch**: Single-frame 4K preview, synchronized original/enhanced split-screen comparison, and up to 100-clip batch queues.
- **Transparent pay-as-you-go**: Free sign-in trial (no card required) and integer credits (`$1 = 25 credits` on `detail-x.ai`; `¥1 = 80 credits` via Alipay/WeChat on `detail-x.cn`). See [Pricing & Cost Calculator](https://www.detail-x.ai/pricing/).

## See the difference

These are original and enhanced frames from DetailX's public video examples. Open the [live 4K comparisons](https://www.detail-x.ai/video-upscaler/) to inspect motion stability, temporal consistency, and full-resolution detail; still images cannot demonstrate frame interpolation.

| Original · 480p | DetailX · 4K / 60 FPS output |
| :---: | :---: |
| <img src="assets/flower-original.webp" alt="Original floral portrait frame" width="360"> | <img src="assets/flower-detailx.webp" alt="DetailX enhanced floral portrait frame" width="360"> |

| Original · 720p | DetailX · 4K / 60 FPS output |
| :---: | :---: |
| <img src="assets/portrait-original.jpg" alt="Original close-up portrait frame" width="360"> | <img src="assets/portrait-detailx.webp" alt="DetailX enhanced close-up portrait frame" width="360"> |

## Get started

| Your workflow | Start here |
| --- | --- |
| Upload, preview & enhance in a browser | [DetailX Web Studio & 4K Upscaler](https://www.detail-x.ai/video-upscaler/) |
| Process local folders on Windows or macOS | [Download Desktop App](https://www.detail-x.ai/download) |
| Integrate Direct REST API (`input_video_url`) or Official MCP | [REST API & MCP Ecosystem Hub](https://www.detail-x.ai/api-mcp/) |
| Enhance videos from Claude Code, Codex, or Cursor | [Complete MCP Setup Guide](MCP.md) |
| Compare measured quality across 5 dimensions | [2026 AI Video Upscalers Benchmark](https://www.detail-x.ai/compare/ai-video-upscalers/) |

## Connect with Official MCP

**Remote server URL — keep the trailing slash:**

```text
https://www.detail-x.ai/api/v1/mcp/
```

Transport: **Streamable HTTP**. Authentication: **browser OAuth 2.1 with S256 PKCE** (no manual API key required). Listed on the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.DetailX-Video-Upscale%2Fdetailx-video-upscaler/versions/latest) (`io.github.DetailX-Video-Upscale/detailx-video-upscaler`) and [Glama](https://glama.ai/mcp/connectors/io.github.DetailX-Video-Upscale/detailx-video-upscaler).

### Codex

```sh
codex mcp add detailx --url "https://www.detail-x.ai/api/v1/mcp/"
codex mcp login detailx
codex mcp list
```

Complete the browser login and authorization, then start a new Codex session.

### Claude Code

```sh
claude mcp add --transport http --scope local detailx "https://www.detail-x.ai/api/v1/mcp/"
claude
```

In the session, run `/mcp`, select `detailx`, and follow **Authenticate** to log in and authorize.

### Try a first conversation

> Use DetailX to show my credit balance and recent video assets. Do not generate anything yet.

> Estimate enhancing my selected clip to 4K at 60 FPS using DetailX Professional with camera smoothing. Show the source, settings, and credit quote before submitting.

> Proceed with that quoted enhancement once, then track the same task and give me its result link.

Clients with local file, command, and network access can also upload videos through the official local multipart upload helper (`get_upload_instructions` + `get_local_upload_client`). Video bytes go directly to OSS, never through MCP JSON-RPC messages.

Read the **[complete MCP guide](MCP.md)** for configuration files, local uploads, 22-tool map, quoting, retries, connection management, and troubleshooting. [中文接入指南](MCP.zh-CN.md).

## Official Ecosystem & Practical Notes

- **Official GitHub Organization**: [DetailX (`github.com/detailx-ai`)](https://github.com/detailx-ai)
- **Official MCP Registry**: `io.github.DetailX-Video-Upscale/detailx-video-upscaler` ([Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.DetailX-Video-Upscale%2Fdetailx-video-upscaler/versions/latest))
- **Glama MCP Directory**: [DetailX Video Upscaler on Glama](https://glama.ai/mcp/connectors/io.github.DetailX-Video-Upscale/detailx-video-upscaler)
- **Postman Public API Network**: [DetailX Public API Workspace](https://www.postman.com/detailx-video-upscale-1309706/detailx-public-api/overview)
- **Replicate Adapter**: [detailx-video-upscale/detailx-video-upscaler](https://replicate.com/detailx-video-upscale/detailx-video-upscaler)
- **Hugging Face Space**: [detail-x/Video-Enhancement](https://huggingface.co/spaces/detail-x/Video-Enhancement)

Generation uses DetailX credits. Available parameters, quotes, capacity, upload limits, and expiry are determined by the live service (`get_capabilities`, `get_generation_capacity`, `get_upload_instructions`). This repository contains product documentation, public comparison assets, and MCP integration guides; video processing and the remote MCP server run inside the hosted DetailX service.

[Website](https://www.detail-x.ai/) · [API & MCP Hub](https://www.detail-x.ai/api-mcp/) · [Help center](https://www.detail-x.ai/help/website) · [Pricing](https://www.detail-x.ai/pricing/) · [Privacy](https://www.detail-x.ai/privacy/) · [Enterprise ZDR](https://www.detail-x.ai/zdr/) · [Terms](https://www.detail-x.ai/terms/) · [Support](mailto:support@detail-x.ai)
