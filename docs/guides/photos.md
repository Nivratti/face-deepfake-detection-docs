# Photos that work

Send the original photo of one clear, upright face. Every time a photo is cropped, filtered or compressed, traces that the service looks for can be lost or added.

## What the service accepts

<div class="df-figs df-figs--four" markdown>
<figure class="df-fig" markdown>
![One upright face inside a green box](../assets/images/photo-good.svg){ width="200" height="240" }
<figcaption><strong><span class="df-dot df-dot--ok"></span>One clear face</strong>Upright, with space around it.</figcaption>
</figure>
<figure class="df-fig" markdown>
![Two people in one photo](../assets/images/photo-multiple.svg){ width="200" height="240" }
<figcaption><strong><span class="df-dot df-dot--bad"></span>Several faces</strong><code>multiple_faces</code></figcaption>
</figure>
<figure class="df-fig" markdown>
![A very small person far away](../assets/images/photo-small.svg){ width="200" height="240" }
<figcaption><strong><span class="df-dot df-dot--bad"></span>Too small</strong><code>face_too_small</code></figcaption>
</figure>
<figure class="df-fig" markdown>
![A face cut off by the edge of the photo](../assets/images/photo-cut.svg){ width="200" height="240" }
<figcaption><strong><span class="df-dot df-dot--bad"></span>Cut off</strong><code>invalid_face_crop</code></figcaption>
</figure>
</div>

| If you get | Do this |
|---|---|
| `no_face` | Use a brighter, sharper photo with the whole face in view. |
| `multiple_faces` | Ask for a photo of one person. Posters and bystanders count as faces too, however small. |
| `face_too_small` | Move closer. The shorter side of the face box must be at least 112 pixels. |
| `invalid_face_crop` | Show the whole face and leave space on every side. |

The service never picks one face out of several, because it could pick the wrong one.

## Capture rules

| Do | Avoid |
|---|---|
| Send the file as the camera saved it | Screenshots and photos sent through a chat app |
| Keep the face well above 112 pixels | Enlarging a small face to reach the limit |
| Leave space around the whole head | Tight close-ups and round avatar crops |
| Use a plain camera mode | Beauty filters, face effects and replaced backgrounds |

Filters change the face, so a filtered photo of a genuine person can be labelled `fake`.

## Turned photos

<div class="df-figs df-figs--two" markdown>
<figure class="df-fig" markdown>
![A tilted face inside a detection box](../assets/images/stage-detect.svg){ width="200" height="240" }
<figcaption><strong><span class="df-dot df-dot--ok"></span>Tilted head</strong>A moderate tilt is corrected.</figcaption>
</figure>
<figure class="df-fig" markdown>
![An upside-down face that fills the frame](../assets/images/photo-upside.svg){ width="200" height="240" }
<figcaption><strong><span class="df-dot df-dot--warn"></span>Upside down and tight</strong>Can be read wrongly. Send it upright.</figcaption>
</figure>
</div>

The EXIF orientation of a file is applied first. Send photos the right way up, above all when the face fills the frame.

## What the service does not judge

It does not measure blur, light, pose or covered faces. A poor photo with a usable face still gets a score, without any warning. Check quality in your capture app.

<div class="df-next" markdown>
[Image requirements](../reference/rest-api.md#image-requirements)
[Scores and decisions](decisions.md)
</div>
