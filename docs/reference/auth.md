# Authentication

Send the API key of your installation in the `X-API-Key` header.

```http
X-API-Key: <your-api-key>
```

| Endpoint | API key |
|---|---|
| `POST /detect_deepfake` | <span class="df-badge df-badge--required">Required</span> |
| `GET /ready`, `GET /info` | <span class="df-badge df-badge--required">Required</span> |
| `GET /health`, `GET /live` | <span class="df-badge df-badge--optional">Not used</span> |

For an application, inject the key through your backend's secret manager. `FDD_API_KEY` in the examples is a variable of the client, not a setting of the service.

!!! danger "Keep the key on your backend"
    Keep API keys out of URLs, browser scripts, mobile apps and logs.

## Admin key

An installation can have a second key for operators, sent in the `X-Admin-Key` header. It is needed for metrics and for [erasing records](../support/privacy.md#erase-one-request). It does not allow detection. Never give it to an application.

## Authentication errors

| HTTP | Code | Action |
|---|---|---|
| 401 | `authentication_required` | Add the `X-API-Key` header. |
| 401 | `invalid_credentials` | Use the current key of this installation. |
| 403 | `access_denied` | The service or its license does not permit this. Ask the operator. |

<div class="df-next" markdown>
[Test the key with readiness](health.md)
[Detect a deepfake](detect-deepfake.md)
</div>
