# Detect a deepfake

<div class="df-endpoint">
<span class="df-method df-method--post">POST</span>
<span class="df-endpoint__path">/detect_deepfake</span>
<span class="df-endpoint__meta"><span class="df-badge df-badge--required">API key</span><span class="df-badge df-badge--optional">multipart/form-data</span></span>
<p class="df-endpoint__desc">Looks for digital manipulation of the one face in a photo.</p>
</div>

## Request

```bash
curl -sS -H "X-API-Key: $FDD_API_KEY" \
  -F image=@selfie.jpg \
  http://127.0.0.1:18084/detect_deepfake
```

| Field | | Value |
|---|---|---|
| `image` | <span class="df-badge df-badge--required">Required</span> | [Image file](rest-api.md#image-requirements) with exactly one face |
| `pipeline` | <span class="df-badge df-badge--optional">Optional</span> | Leave unset, unless your vendor gives you a value |

## Response

```json
{
  "success": true,
  "request_id": "8d4305e3a0ad4cb3a5e62b6a30137034",
  "api_version": "1.0",
  "deepfake": {"label": "real", "score": 16.52},
  "details": {
    "deepfake_info": {"pipeline": "...", "threshold": 50.0},
    "face_detection": {"count": 1, "faces": ["..."]}
  }
}
```

A `fake` photo has the same shape and is also HTTP 200 with `success: true`.

## Common problems

| Code | What to do |
|---|---|
| `no_face` | Use a clearer photo with the whole face in view. |
| `multiple_faces` | Ask for a photo of one person. |
| `face_too_small` | Use a photo where the face is at least 112 pixels wide and high. |
| `invalid_face_crop` | Show the whole face and leave space around it. |
| `unsupported_image_format` | Send JPEG, PNG, WebP or BMP. HEIC is not supported. |

!!! danger "An error is not `real`"
    Without a decision, `success` is `false` and `label` and `score` are `null`.

<div class="df-next" markdown>
[Read the response](responses.md)
[Scores and decisions](../guides/decisions.md)
[All error codes](errors.md)
</div>
