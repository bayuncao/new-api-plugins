---
changelogVersion: 1
plugin: "kling"
version: "1.2.2"
locale: "zh-CN"
---
# Changelog

## [1.2.2]

### Added

- 新增 `kling-4.5-preview`，支持可灵官方路径 `POST /text-to-video/kling-4.5-preview` 和 `POST /image-to-video/kling-4.5-preview`，通过 `GET /tasks?task_ids=` 查询任务，同时也支持通过 OpenAI Responses 和 OpenAI 视频接口调用。
- `kling-4.5-preview` 支持 3 到 45 秒整数时长以及 `480p`（Draft）或 `1080p`（默认）分辨率。未传时长时先按 30 秒预扣，并保持请求体中不传时长，由可灵自行决定。
- `kling-4.5-preview` 仅按输出视频秒数计费：`480p` 每秒 0.42 单位、`1080p` 每秒 1.57 单位，无输入视频计费项。任务完成后优先按 `usage.output_duration` 结算，其次按 `unit` 扣减记录，最后回退到返回视频的 `duration`，不使用现金 `list_price` 结算。

### Changed

- Kling (50) 渠道在密钥以 `sk-` 开头时现在也直接请求可灵原生路径，不再强制拼接 `/kling` 前缀，以兼容签发 `sk-` 令牌的第三方可灵原生接口服务商；未区分 New API (60) 渠道的旧版网关仍沿用 `sk-` 前缀判定。

### Migration

- 启用 `kling-4.5-preview` 前，请为它设置单位单价，并将该模型添加到对应渠道的模型列表中。
- 如果现有 Kling (50) 渠道使用 `sk-` 令牌转发至仅提供 `/kling/...` 路径的旧版 New API 网关，请将该渠道类型改为 New API (60)。
