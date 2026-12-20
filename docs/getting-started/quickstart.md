# First request

You need a running service and its API key. Open a Bash shell on the host and use a photo you are allowed to process. Name it `selfie.jpg`, with one clear face in it.

<div class="df-steps" markdown>
<div class="df-step" markdown>

## Load the API key

Use the key from your installation. This keeps it out of the shell history:

```bash
read -rsp 'API key: ' FDD_API_KEY && export FDD_API_KEY
```

</div>
<div class="df-step" markdown>

## Check readiness

```bash
curl -sS -H "X-API-Key: $FDD_API_KEY" http://127.0.0.1:18084/ready
```

Continue when `status` is `ready`. If it is not, [check the service](../support/help.md).

</div>
<div class="df-step" markdown>

## Analyse the photo

```bash
curl -sS -H "X-API-Key: $FDD_API_KEY" \
  -F image=@selfie.jpg \
  http://127.0.0.1:18084/detect_deepfake
```

</div>
<div class="df-step" markdown>

## Read the answer

```json
{
  "success": true,
  "request_id": "8d4305e3a0ad4cb3a5e62b6a30137034",
  "api_version": "1.0",
  "deepfake": {"label": "real", "score": 16.52},
  "details": {"...": "..."}
}
```

Read `success` first. When it is `true`, `deepfake.label` is `real` or `fake`. Otherwise `error.code` says what went wrong. [See the whole response](../reference/responses.md).

</div>
<div class="df-step" markdown>

## Clear the key

```bash
unset FDD_API_KEY
```

</div>
</div>

<div class="df-next" markdown>
[Understand the score](../guides/decisions.md)
[Photos that work](../guides/photos.md)
[Browse code examples](../guides/examples.md)
</div>
