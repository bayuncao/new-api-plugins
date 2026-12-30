---
translations:
  zh-CN: README.zh-CN.md
---
# Kling

Generates videos from text or images with Kuaishou Kling, including Kling 4.0 and Kling 4.5 preview.

## Channel setup

- Choose the Kling (50) channel type.
- The key is the access key and secret key from the Kling developer platform, written as `AccessKey|SecretKey`, or a single bearer API key (including `sk-` tokens from Kling-compatible providers).
- Leave the API address empty to use `https://api.klingai.com`.
- To use another New API gateway as the upstream, choose New API (60) and enter that gateway's address and one of its tokens. That gateway needs this plugin too.
- On older gateways without New API (60) task-plugin channels, a Kling (50) key that starts with `sk-` is read as a token for another New API gateway and adds the `/kling` prefix.

## Models and endpoints

| Endpoint | What it does | Models |
| --- | --- | --- |
| `POST /v1/videos` | Creates a video from a prompt. For image to video, send `input_reference`, or upload it as a file in a multipart request. | All models below |
| `POST /v1/responses` | Creates a video through the Responses API, as a stream, a blocking call or a background call. A second image sets the last frame. | All models below |
| `POST /v1/videos/text2video`, `POST /v1/videos/image2video` | Creates a video with Kling's own body, which needs `model_name`. | `kling-v2-5-turbo`, `kling-v2-6`, `kling-v3` |
| `GET /v1/videos/text2video/{task_id}`, `GET /v1/videos/image2video/{task_id}` | Reads a task. | `kling-v2-5-turbo`, `kling-v2-6`, `kling-v3` |
| `POST /text-to-video/kling-4.0`, `POST /image-to-video/kling-4.0`, `POST /omni-video/kling-4.0` | Creates a Kling 4.0 video with Kling's own body. | `kling-4.0` |
| `POST /text-to-video/kling-4.5-preview`, `POST /image-to-video/kling-4.5-preview` | Creates a Kling 4.5 preview video with Kling's own body. | `kling-4.5-preview` |
| `GET /tasks?task_ids={task_id}` | Reads a Kling 4.0 or Kling 4.5 preview task. | `kling-4.0`, `kling-4.5-preview` |

The models are `kling-v2-5-turbo`, `kling-v2-6`, `kling-v3`, `kling-4.0` and `kling-4.5-preview`.

Clients poll `GET /v1/videos/{task_id}` and download the file from `GET /v1/videos/{task_id}/content`.
A finished Responses result contains a gateway link to the video. Background responses are read with `GET /v1/responses/{response_id}`.
Kling's own paths also work under `/kling`.

## Billing

"Kling credit unit price" is charged per Kling resource unit.

- When the task starts, the gateway holds an estimate. For `kling-v2-5-turbo`, `kling-v2-6` and `kling-v3` it uses the model, `mode`, duration, native audio (`sound: "on"`) and reference voices (`voice_list`). A missing duration counts as 5 seconds.
- For Kling 4.0 the estimate uses the duration, the resolution and any input video. A request without a duration holds 30 seconds.
- For `kling-4.5-preview` the estimate uses the output duration and resolution (`480p` draft or `1080p` default), with no input video charge. A request without a duration holds 30 seconds.
- When the video is ready, `kling-v2-5-turbo`, `kling-v2-6`, `kling-v3` and `kling-4.0` settle on the units Kling reports deducting (with Kling 4.0 falling back to reported video durations). `kling-4.5-preview` settles on `usage.output_duration` when present, then reported `unit` deductions, then the returned video duration, ignoring cash `list_price`.

## Example

```bash
curl https://your-gateway.example.com/v1/videos \
  -H "Authorization: Bearer sk-..." \
  -H "Content-Type: application/json" \
  -d '{"model": "kling-v2-6", "prompt": "A lantern floating over a quiet lake at dusk", "seconds": 5, "mode": "pro", "size": "1280x720"}'
```

Poll the task with the `id` from the reply, then download the video:

```bash
curl https://your-gateway.example.com/v1/videos/{task_id} \
  -H "Authorization: Bearer sk-..."

curl -o video.mp4 https://your-gateway.example.com/v1/videos/{task_id}/content \
  -H "Authorization: Bearer sk-..."
```

## Limits

- Durations are whole seconds. Kling 4.0 takes 3 to 30 seconds. `kling-4.5-preview` takes 3 to 45 seconds. Kling checks the durations of the other models.
- `mode` is `std` when the request leaves it out.
- Write `size` as WIDTHxHEIGHT. Text-to-video requests use the nearest supported aspect ratio. All models support 16:9, 9:16 and 1:1. Kling 4.0 and `kling-4.5-preview` also support 21:9, 4:3 and 3:4. On Kling 4.0, a shorter side under 900 pixels selects 720p and a shorter side of 900 pixels or more selects 1080p. On `kling-4.5-preview`, a shorter side under 780 pixels selects 480p and a shorter side of 780 pixels or more selects 1080p; explicit `resolution` accepts `480p` or `1080p`.
- An uploaded `input_reference` file is at most 10 MiB.
- Requests with `callback_url` or `external_task_id` are refused. Poll the task instead.
