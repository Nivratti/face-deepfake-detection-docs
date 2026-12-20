# Health and service information

Use readiness to decide when to send traffic. Use health and live checks for process monitoring.

<div class="df-endpoints">
<div class="df-endpoint">
<span class="df-method df-method--get">GET</span>
<span class="df-endpoint__path">/ready</span>
<span class="df-endpoint__meta"><span class="df-badge df-badge--required">API key</span></span>
<p class="df-endpoint__desc">200 with <code>status</code> set to <code>ready</code> when the service can answer requests, otherwise 503.</p>
</div>
<div class="df-endpoint">
<span class="df-method df-method--get">GET</span>
<span class="df-endpoint__path">/health</span>
<span class="df-endpoint__meta"><span class="df-badge df-badge--optional">No key</span></span>
<p class="df-endpoint__desc">200 with <code>status</code> set to <code>ok</code> while the process runs. <code>/live</code> gives the same answer.</p>
</div>
</div>

## Check readiness

```bash
curl -i -H "X-API-Key: $FDD_API_KEY" http://127.0.0.1:18084/ready
```

```json
{"status": "ready", "request_id": "0bb5995cf0f9489c81926b0b204453de", "api_version": "1.0"}
```

A healthy process can still have a problem with its license or record storage.

| Response | Action |
|---|---|
| 503 `engine_not_ready` | Pause traffic and check again after a short wait. |
| 503 `license_invalid` | Ask the operator to check the license and the host clock. |
| 503 `audit_unavailable` | Ask the operator to check the storage for records. |
| 401 | Correct the [API key](auth.md). |

## Service information

<div class="df-endpoint">
<span class="df-method df-method--get">GET</span>
<span class="df-endpoint__path">/info</span>
<span class="df-endpoint__meta"><span class="df-badge df-badge--required">API key</span></span>
<p class="df-endpoint__desc">What this installation offers. Read it instead of hard-coding limits.</p>
</div>

```bash
curl -sS -H "X-API-Key: $FDD_API_KEY" http://127.0.0.1:18084/info
```

| Field | Use it to |
|---|---|
| `pipelines[].threshold` | See the threshold in use |
| `pipelines[].threshold_status` | See whether the threshold is still `provisional` |
| `pipelines[].min_face_size` | Read the minimum face size in pixels |
| `image_formats` | See the accepted formats |
| `limits` | Read `max_upload_bytes`, `max_image_pixels` and `max_image_side` |

<div class="df-next" markdown>
[Error codes](errors.md)
[Troubleshooting](../support/help.md)
</div>
