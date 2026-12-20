# Code examples

Each example analyses one photo and handles the three possible outcomes. They expect `selfie.jpg` in the working directory and the [API key](../reference/auth.md) in `FDD_API_KEY`. Run them on the host of the service.

| Language | Requirements |
|---|---|
| cURL | cURL |
| Python | Python 3 with Requests |
| JavaScript | Node.js 22 or newer, in an `.mjs` file |
| PHP | PHP 8 with the cURL extension |

## Analyse a photo

=== "cURL"

    ```bash
    curl -sS -H "X-API-Key: $FDD_API_KEY" \
      -F image=@selfie.jpg \
      http://127.0.0.1:18084/detect_deepfake
    ```

=== "Python"

    ```python
    import os
    import requests

    with open("selfie.jpg", "rb") as image:
        response = requests.post(
            "http://127.0.0.1:18084/detect_deepfake",
            headers={"X-API-Key": os.environ["FDD_API_KEY"]},
            files={"image": image},
            timeout=60,
        )
    body = response.json()
    if body["success"]:
        print(body["deepfake"]["label"], body["deepfake"]["score"])
    else:
        print("No decision:", body["error"]["code"])
    ```

=== "JavaScript"

    ```javascript
    import { readFile } from "node:fs/promises";

    const form = new FormData();
    form.append("image", new Blob([await readFile("selfie.jpg")]), "selfie.jpg");
    const response = await fetch("http://127.0.0.1:18084/detect_deepfake", {
      method: "POST",
      headers: {"X-API-Key": process.env.FDD_API_KEY},
      body: form,
      signal: AbortSignal.timeout(60000)
    });
    const body = await response.json();
    if (body.success) {
      console.log(body.deepfake.label, body.deepfake.score);
    } else {
      console.log("No decision:", body.error.code);
    }
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://127.0.0.1:18084/detect_deepfake');
    curl_setopt_array($ch, [
        CURLOPT_HTTPHEADER => ['X-API-Key: ' . getenv('FDD_API_KEY')],
        CURLOPT_POSTFIELDS => ['image' => new CURLFile('selfie.jpg')],
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 60,
    ]);
    $raw = curl_exec($ch);
    if ($raw === false) {
        throw new RuntimeException(curl_error($ch));
    }
    $body = json_decode($raw, true);
    if ($body['success']) {
        echo $body['deepfake']['label'], ' ', $body['deepfake']['score'], PHP_EOL;
    } else {
        echo 'No decision: ', $body['error']['code'], PHP_EOL;
    }
    ```

## Decide what happens next

This Python function turns every result into one of three actions. It never lets a case continue without a decision.

```python
import os
import time

import requests

URL = "http://127.0.0.1:18084/detect_deepfake"
NEW_PHOTO = {"no_face", "multiple_faces", "face_too_small", "invalid_face_crop",
             "invalid_image", "unsupported_image_format", "image_too_large"}
RETRY = {"upload_timeout", "service_busy", "queue_timeout", "inference_timeout"}


def next_step(photo: bytes, attempts: int = 3) -> str:
    """Returns "continue", "new_photo" or "review"."""
    for attempt in range(attempts):
        if attempt:
            time.sleep(2 ** attempt)
        try:
            body = requests.post(URL, headers={"X-API-Key": os.environ["FDD_API_KEY"]},
                                 files={"image": photo}, timeout=60).json()
        except (requests.RequestException, ValueError):
            continue
        if body.get("success") is True:
            return "continue" if body["deepfake"]["label"] == "real" else "review"
        code = body.get("error", {}).get("code")
        if code in NEW_PHOTO:
            return "new_photo"
        if code not in RETRY:
            break
    return "review"
```

!!! tip "From sample to production"
    These samples are for local testing. In your application, keep photos and scores out of logs, set a timeout that fits your load, and limit how often one person can send a new photo.

<div class="df-next" markdown>
[Use it in an eKYC flow](ekyc-flow.md)
[Error codes](../reference/errors.md)
</div>
