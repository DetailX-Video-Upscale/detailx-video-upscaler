<p align="center">
  <img src="assets/detailx-banner.svg" alt="DetailX — 让每一帧更出色。AI 视频超分最高 4K–12K、60 FPS。" width="100%">
</p>

<p align="center">
  <strong>细节更清晰，运动更流畅，融入你的创作流程。</strong><br>
  面向创作者、开发者和 AI 助手的 4K–12K AI 视频超分与 60 FPS 智能插帧服务。
</p>

<p align="center">
  <a href="https://www.detail-x.ai/">国际站官网</a> ·
  <a href="https://www.detail-x.cn/">中国大陆站</a> ·
  <a href="https://www.detail-x.ai/video-upscaler/">真实效果对比</a> ·
  <a href="https://www.detail-x.ai/compare/ai-video-upscalers/">5 维画质横评</a> ·
  <a href="https://www.detail-x.ai/api-mcp/">API 与 MCP</a> ·
  <a href="https://www.detail-x.ai/download">桌面客户端</a> ·
  <a href="MCP.zh-CN.md">MCP 接入指南</a> ·
  <a href="README.md">English</a>
</p>

# DetailX 视频超分与增强

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-detailx-video-upscale-detailx-video-upscaler-284ba148/badge.svg)](https://www.tensorblock.co/mcp/servers/github-detailx-video-upscale-detailx-video-upscaler-284ba148)

DetailX 为实拍视频、老旧素材以及 AI 生成视频（即梦 Seedance、可灵 Kling、海螺 MiniMax H3、通义万相 Wan）提供最高 **4K–12K 超分辨率与 60 FPS 智能插帧**，自然还原肤质毛发与材质微纹理，保护光学景深焦外。

在覆盖 32 组实拍与 AIGC 样本的 5 维量化评测中，DetailX 取得 **17/19 项第一**，可在 [5 维 AI 视频超分横评](https://www.detail-x.ai/compare/ai-video-upscalers/) 查看完整实测数据。

支持通过 **网页工作台**、**Windows/macOS 桌面客户端**、**直连 REST API**（`POST /api/v1/developer/generations`）或 **官方 Streamable HTTP OAuth 2.1 MCP 服务**（22 个标准工具）调用。所有推理在云端完成，无需本机显卡。

## 三档引擎模式与核心能力

| 引擎模式 | 适用场景 | 分辨率与画质参数 |
| --- | --- | --- |
| **DetailX Professional**（`professional`，默认） | 精细发丝、肤质、织物还原与光学焦外保护，旗舰 4K 60fps 质量 | `720p`、`1080p`、`2K`、`4K` · `detail_enhance`（细节增强）、`light_correct`（光照校正）、`flow_smooth`（光流平滑）、`trajectory_smooth`（相机平滑） |
| **DetailX Plus**（`plus`） | 高速批量处理，默认约 **0.5× 积分成本** | `720p`、`1080p`、`2K`、`4K` · `light_correct`、`flow_smooth`、`trajectory_smooth` |
| **DetailX Cinema**（`cinema`） | 影视商业后期与 **4K–12K** 电影级超分（要求输入视频 `≥ 1K`，即长边 `≥ 1920` 或短边 `≥ 1080`） | `4K`、`6K`、`8K`、`10K`、`12K` · 五档 `cinema_sharpness`（`0` 电影感 → `0.75` 默认高锐度 → `1.0` 极致清晰）+ `trajectory_smooth` |

更多能力与计费特点：
- **智能插帧与慢动作**：支持保留原帧率（`-1`）或输出 `24`、`30`、`60 FPS`，网页与桌面端支持 `0.5×`、`0.25×` 慢动作。
- **画质微调 0 附加费**：全部可选增强参数不额外收费；失败或超时任务 100% 自动退分。
- **单帧预览、同步对比与批处理**：支持单帧 4K 预览、原片/成片同步分屏对比与单批 100 条队列。
- **透明按秒计费**：登录即享免费试用（免绑卡）；国际站 `detail-x.ai`（`$1 = 25 积分`），中国大陆站 `detail-x.cn`（支付宝/微信 `¥1 = 80 积分`，无包月订阅，与国际站账号及授权各自独立）。详见 [透明定价与计算器](https://www.detail-x.ai/pricing/)。

## 看真实效果

以下均为 DetailX 公开样例视频的原片与增强帧。请打开 [在线动态对比](https://www.detail-x.ai/video-upscaler/) 检查运动流畅度、帧间一致性与完整分辨率细节；静态图片无法展示插帧效果。

| 原片 · 480p | DetailX · 4K / 60 FPS 成片 |
| :---: | :---: |
| <img src="assets/flower-original.webp" alt="花卉人像原始帧" width="360"> | <img src="assets/flower-detailx.webp" alt="DetailX 花卉人像增强帧" width="360"> |

| 原片 · 720p | DetailX · 4K / 60 FPS 成片 |
| :---: | :---: |
| <img src="assets/portrait-original.jpg" alt="近景人像原始帧" width="360"> | <img src="assets/portrait-detailx.webp" alt="DetailX 近景人像增强帧" width="360"> |

## 选择你的使用方式

| 使用场景 | 入口 |
| --- | --- |
| 浏览器选片、预览与 4K 增强 | [DetailX 网页工作台](https://www.detail-x.ai/video-upscaler/) · [中国大陆站](https://www.detail-x.cn/) |
| 在 Windows/macOS 批量处理本地大视频 | [下载桌面客户端](https://www.detail-x.ai/download) |
| 为应用接入直连 REST API 或官方 MCP | [REST API 与 MCP 生态总览](https://www.detail-x.ai/api-mcp/) |
| 在 Claude Code、Codex、Cursor 中调用 MCP | [完整 MCP 接入指南](MCP.zh-CN.md) |
| 查阅 5 维量化评测与模型说明 | [2026 视频超分 5 维横评](https://www.detail-x.ai/compare/ai-video-upscalers/) |

## 官方 MCP 快速接入

**国际站远程服务地址，保留末尾 `/`（中国大陆站替换为 `https://www.detail-x.cn/api/v1/mcp/`）：**

```text
https://www.detail-x.ai/api/v1/mcp/
```

传输协议为 **Streamable HTTP**，认证使用带 **S256 PKCE 的浏览器 OAuth 2.1 授权**（无需手动配置 API Key）。已上架 [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.DetailX-Video-Upscale%2Fdetailx-video-upscaler/versions/latest)（`io.github.DetailX-Video-Upscale/detailx-video-upscaler`）与 [Glama](https://glama.ai/mcp/connectors/io.github.DetailX-Video-Upscale/detailx-video-upscaler)。

### Codex

```sh
codex mcp add detailx --url "https://www.detail-x.ai/api/v1/mcp/"
codex mcp login detailx
codex mcp list
```

在浏览器完成登录与授权，再进入新的 Codex 会话。

### Claude Code

```sh
claude mcp add --transport http --scope local detailx "https://www.detail-x.ai/api/v1/mcp/"
claude
```

在会话中输入 `/mcp`，选择 `detailx`，按 **Authenticate** 提示登录并授权。

### 连上后可以这样说

> 使用 DetailX 查询我的积分余额和最近的视频素材，先不要生成。

> 把选中的视频按 DetailX Professional 模式、4K、60 FPS、开启相机平滑估价，先告诉我来源、参数和所需积分，不要提交。

> 按刚才的报价生成一次，持续查询同一条任务，完成后给我结果链接。

具备本地文件、命令和网络访问权限的客户端，可使用官方本地分片上传脚本（`get_upload_instructions` + `get_local_upload_client`），视频字节直传 OSS，不经过 MCP 消息传输。

完整的配置文件、本地上传、22 个工具一览、估价与重试规则、授权管理及排查方法见 **[MCP 接入指南](MCP.zh-CN.md)**。[English guide](MCP.md)。

## 官方生态与使用说明

- **GitHub 官方组织**：[DetailX（`github.com/detailx-ai`）](https://github.com/detailx-ai)
- **Official MCP Registry**：`io.github.DetailX-Video-Upscale/detailx-video-upscaler`（[官方条目](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.DetailX-Video-Upscale%2Fdetailx-video-upscaler/versions/latest)）
- **Glama MCP 目录**：[DetailX Video Upscaler on Glama](https://glama.ai/mcp/connectors/io.github.DetailX-Video-Upscale/detailx-video-upscaler)
- **Postman Public API Network**：[DetailX Public API Workspace](https://www.postman.com/detailx-video-upscale-1309706/detailx-public-api/overview)
- **Replicate 适配器**：[detailx-video-upscale/detailx-video-upscaler](https://replicate.com/detailx-video-upscale/detailx-video-upscaler)
- **Hugging Face Space**：[detail-x/Video-Enhancement](https://huggingface.co/spaces/detail-x/Video-Enhancement)

生成消耗 DetailX 积分。实际参数、报价、并发、上传限制和有效期以在线服务为准（通过 `get_capabilities`、`get_generation_capacity`、`get_upload_instructions` 实时获取）。本仓库提供产品说明、公开对比素材和接入文档；视频推理与远程 MCP 服务运行在 DetailX 托管服务中。

[国际站官网](https://www.detail-x.ai/) · [中国大陆站](https://www.detail-x.cn/) · [API 与 MCP](https://www.detail-x.ai/api-mcp/) · [帮助中心](https://www.detail-x.ai/help/website) · [隐私政策](https://www.detail-x.ai/privacy/) · [企业零数据保留](https://www.detail-x.ai/zdr/) · [服务条款](https://www.detail-x.ai/terms/) · [联系支持](mailto:support@detail-x.ai)
