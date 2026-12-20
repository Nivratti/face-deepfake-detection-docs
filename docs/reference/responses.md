# Read the response

Check the HTTP status and `success` before reading the label. The values in the examples are illustrative, and `"..."` stands for content left out.

## Decision returned

<div class="df-annotated" markdown>

```json
{
  "success": true,
  "request_id": "8d4305e3a0ad4cb3a5e62b6a30137034",
  "api_version": "1.0",
  "deepfake": {"label": "fake", "score": 87.42},
  "details": {
    "deepfake_info": {
      "pipeline": "...",
      "threshold": 50.0
    },
    "face_detection": {
      "count": 1,
      "faces": ["..."]
    }
  }
}
```

<ol class="df-legend">
<li><code>success</code> is <code>true</code> when the photo was analysed.</li>
<li><code>request_id</code> is made by the server. It is also in the <code>X-Request-Id</code> header. Log it for support.</li>
<li><code>deepfake.label</code> is <code>real</code> or <code>fake</code>. Use it to branch.</li>
<li><code>deepfake.score</code> runs from 0 to 100. Higher means more evidence of manipulation. It is not a probability.</li>
<li><code>deepfake_info</code> says which analysis and threshold made the decision.</li>
<li><code>face_detection</code> holds the analysed face.</li>
</ol>

</div>

## No decision

<div class="df-annotated" markdown>

```json
{
  "success": false,
  "request_id": "9563699ceed240fca7a1d33a7adb664b",
  "api_version": "1.0",
  "error": {
    "code": "no_face",
    "message": "No face detected in image.",
    "field": "image"
  },
  "deepfake": {"label": null, "score": null}
}
```

<ol class="df-legend">
<li><code>success</code> is <code>false</code>.</li>
<li><code>error.code</code> is the value to branch on. See <a href="../errors/">all codes</a>.</li>
<li><code>error.message</code> explains the problem for logs. It never repeats submitted content.</li>
<li><code>error.field</code> names the request field at fault, or is <code>null</code>.</li>
<li><code>label</code> and <code>score</code> are <code>null</code>: there is no decision.</li>
</ol>

</div>

!!! warning "Compare with `real`, not with `fake`"
    Let a case continue only when `success` is `true` and the label is exactly `real`. A test such as "not `fake`" would also let errors through.

## Face and coordinates

```json
{
  "box": [180.9, 58.7, 320.4, 238.9],
  "confidence": 0.8364,
  "landmarks": [
    [217.7, 122.3], [284.6, 125.2], [248.3, 164.2],
    [215.2, 179.7], [280.5, 182.7]
  ]
}
```

| Field | Meaning |
|---|---|
| `box` | `[x1, y1, x2, y2]`: the left, top, right and bottom edge |
| `confidence` | How sure the service is that this is a face, up to 1. It says nothing about manipulation. |
| `landmarks` | Left eye, right eye, nose, left mouth corner, right mouth corner, as seen in the picture |

Coordinates are pixels of the image **after** its EXIF orientation is applied, measured from the top left corner. Apply the orientation before you draw a box on the original file.

The box marks the face that was analysed, not a manipulated area.

<div class="df-next" markdown>
[Scores and decisions](../guides/decisions.md)
[Look up an error](errors.md)
</div>
