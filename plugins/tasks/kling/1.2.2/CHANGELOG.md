---
changelogVersion: 1
plugin: "kling"
version: "1.2.2"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.2]

### Added

- Add `kling-4.5-preview` at Kling's paths `POST /text-to-video/kling-4.5-preview` and `POST /image-to-video/kling-4.5-preview`, queried at `GET /tasks?task_ids=`. It is also available through OpenAI Responses and the OpenAI video API.
- `kling-4.5-preview` supports 3 to 45 whole seconds and `480p` (draft) or `1080p` (default) output. Requests without a duration reserve 30 seconds and leave the duration unset for Kling to decide.
- `kling-4.5-preview` charges 0.42 units per output second at `480p` and 1.57 units per output second at `1080p`, with no input video charge. Completed tasks settle on `usage.output_duration` first, then reported `unit` deductions, then the returned video duration, ignoring cash `list_price`.

### Changed

- Kling (50) channels now send Kling's vendor paths even when the API key starts with `sk-`, so Kling-compatible providers that issue `sk-` tokens work without adding `/kling`. Older gateways that do not distinguish New API (60) channels still use the `sk-` prefix rule.

### Migration

- Set a unit price for `kling-4.5-preview` before enabling it, and add the model to the channel that will serve it.
- If an existing Kling (50) channel uses an `sk-` token to forward tasks to an older New API gateway that only serves `/kling/...`, change that channel's type to New API (60).
