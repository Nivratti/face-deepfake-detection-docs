# REST API overview

API version 1.0. The examples use the default local address `http://127.0.0.1:18084`. Use the address of your installation, and HTTPS whenever requests leave the host. Answers are JSON.

Send your [API key](auth.md) in the `X-API-Key` header.

## Detection

<div class="df-endpoints" markdown>
<div class="df-endpoint" markdown="span"><span class="df-method df-method--post">POST</span> <span class="df-endpoint__path">[/detect_deepfake](detect-deepfake.md)</span> <span class="df-endpoint__desc">Look for digital manipulation of the one face in a photo.</span></div>
</div>

## Service

<div class="df-endpoints" markdown>
<div class="df-endpoint" markdown="span"><span class="df-method df-method--get">GET</span> <span class="df-endpoint__path">[/ready](health.md)</span> <span class="df-endpoint__desc">200 when requests can be served, otherwise 503.</span></div>
<div class="df-endpoint" markdown="span"><span class="df-method df-method--get">GET</span> <span class="df-endpoint__path">[/health](health.md)</span> <span class="df-endpoint__desc">200 while the process runs.</span></div>
<div class="df-endpoint" markdown="span"><span class="df-method df-method--get">GET</span> <span class="df-endpoint__path">[/info](health.md#service-information)</span> <span class="df-endpoint__desc">Threshold, image formats and limits.</span></div>
</div>

## Request rules

- Send `multipart/form-data` with one image file.
- Put every field in the body. URL parameters are refused.
- Unknown and repeated fields are refused, so a misspelt field or a second photo is never ignored.
- A request cannot change the [threshold](../guides/decisions.md#the-threshold).

## Image requirements

| Item | Requirement |
|---|---|
| Formats | JPEG, PNG, WebP and BMP |
| Not supported | HEIC, AVIF, GIF, TIFF and animated images |
| File size | Up to 15 MiB by default. Your installation may set another limit. |
| Dimensions | Up to 64 million pixels and 30,000 pixels per side by default |
| Orientation | The EXIF orientation is applied |
| Content | Exactly one face, at least 112 pixels on the shorter side of its box and completely visible. See [photos that work](../guides/photos.md). |

!!! tip "Photos from an iPhone"
    iPhones can save photos as HEIC, which is not supported. Let your app capture or export JPEG.

## Versions

Every detection answer carries `api_version`. Ignore response fields you do not know, so that a later release can add some.

<div class="df-next" markdown>
[Detect a deepfake](detect-deepfake.md)
[Look up an error](errors.md)
[Browse code examples](../guides/examples.md)
</div>
