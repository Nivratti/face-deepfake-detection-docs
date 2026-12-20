# Error codes

Branch on `error.code`. Treat a missing or unreadable response as an unanswered request.

!!! danger "An error is not a decision"
    Never treat an error as `real`. No decision was returned.

<div class="df-outcomes">
<div class="df-outcome df-outcome--bad"><div class="df-outcome__title">Fix the request</div><span class="df-outcome__meta">400 · 401 · 403 · 404 · 405 · 413</span><p>The request, key or file needs to change. Do not retry unchanged.</p></div>
<div class="df-outcome df-outcome--warn"><div class="df-outcome__title">Use another photo</div><span class="df-outcome__meta">422</span><p>The request was understood, but this photo cannot be analysed.</p></div>
<div class="df-outcome df-outcome--info"><div class="df-outcome__title">Service problem</div><span class="df-outcome__meta">408 · 500 · 503</span><p>The service could not finish. Some codes allow a retry.</p></div>
</div>

## Fix the request

| HTTP | Code | Recovery |
|---|---|---|
| 400 | `invalid_request` | A field is missing, unknown, repeated or badly typed, or is in the URL. Check the [request rules](rest-api.md#request-rules). |
| 400 | `invalid_image` | The file is empty or cannot be read. Export a valid JPEG or PNG. |
| 400 | `unsupported_image_format` | Convert to a [supported format](rest-api.md#image-requirements). Animated images are refused too. |
| 400 | `invalid_pipeline` | Remove the `pipeline` field, or use a value supplied by your vendor. |
| 401 | `authentication_required`, `invalid_credentials` | Check the [API key](auth.md). |
| 403 | `access_denied` | The service or its license does not permit this. Ask the operator. |
| 404 | `not_found` | Check the path. |
| 405 | `method_not_allowed` | Use the method in the [overview](rest-api.md). |
| 413 | `image_too_large`, `request_too_large` | Send a smaller image. |

## Use another photo

| HTTP | Code | Recovery |
|---|---|---|
| 422 | `no_face` | [Use a clearer photo](../guides/photos.md). |
| 422 | `multiple_faces` | Ask for a photo of one person. |
| 422 | `face_too_small` | Move closer. The face must be at least 112 pixels wide and high. |
| 422 | `invalid_face_crop` | Show the whole face and leave space around it. |

## Service problem

| HTTP | Code | Retry | Recovery |
|---|---|---|---|
| 408 | `upload_timeout` | Yes | The upload took too long. Check the connection and send a smaller file. |
| 503 | `service_busy`, `queue_timeout`, `inference_timeout` | Yes | Reduce concurrency and retry with a bounded delay. Honor `Retry-After`. |
| 503 | `engine_not_ready`, `audit_unavailable` | Later | Pause traffic and check [readiness](health.md). |
| 503 | `license_invalid` | No | Ask the operator to check the license and the host clock. |
| 500 | `inference_failed`, `internal_error` | No | Keep the `request_id` and [contact support](../support/help.md#contact-support). |

`error.field` names the field at fault, such as `image`, or is `null`.

<div class="df-next" markdown>
[Troubleshooting](../support/help.md)
[Photos that work](../guides/photos.md)
</div>
