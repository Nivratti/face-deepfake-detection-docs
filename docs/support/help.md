# Troubleshooting

Start with the [readiness check](../reference/health.md) and the `error.code` of the failed request.

## Requests fail

| Symptom | Likely cause | Recovery |
|---|---|---|
| Connection refused | The service is stopped or still starting, or the host is wrong | Confirm the service is running. Loading takes several seconds. Inside another container, `127.0.0.1` is that container itself. |
| HTTP 401 | Missing or wrong API key | Check the `X-API-Key` header and the [current key](../reference/auth.md). |
| `invalid_request` | A misspelt field, a field sent twice, or a parameter in the URL | Check the [request rules](../reference/rest-api.md#request-rules). |
| `unsupported_image_format` with iPhone photos | The file is HEIC | Capture or export JPEG. |
| `multiple_faces` with one person in view | A poster, screen or bystander in the background | Ask for a photo with a plain background. |
| `face_too_small` with a sharp photo | The face is a small part of the picture | Move closer. At least 112 pixels are needed. |
| `service_busy` or `queue_timeout` | More requests than the service can take | Reduce concurrency and retry with a bounded delay. |

## The answer looks wrong

| Symptom | Likely cause | Recovery |
|---|---|---|
| `fake` for a genuine photo | A filter or repeated compression, or a false alarm | Try [the original file](../guides/photos.md#capture-rules). The threshold is [provisional](../guides/decisions.md#the-threshold), so review such cases. |
| `real` for a known deepfake | A manipulation that the service does not recognise | Report the tool that was used to your vendor. |
| `real` for a photo of a screen | This is an attack on liveness, not a digital change of the face | Add a [liveness check](../guides/ekyc-flow.md). |
| The score reads `50.0`, with `real` | The score shown is rounded | [The label is right](../guides/decisions.md#read-it-correctly). |
| The score differs slightly between two hosts | Another CPU or version | This is expected. |

!!! tip "Keep the request ID"
    Every response has a `request_id`. Record it with the time so that support can trace a single request.

## Contact support

Use the contact that supplied your installation. Include the time with time zone, the `request_id`, the HTTP status and `error.code`.

!!! warning "Do not send"
    Photos of people, API keys or license files.
