# How it works

The service looks for signs that the face in a photo was digitally manipulated, such as a face swap. It analyses one photo with one face and returns a score and a label.

<div class="df-figs df-figs--two" markdown>
<figure class="df-fig" markdown>
![A portrait with a detection box](../assets/images/photo-good.svg){ width="200" height="240" }
<figcaption><strong><span class="df-dot df-dot--ok"></span>real</strong>The score is below the threshold. Too little evidence of manipulation was found.</figcaption>
</figure>
<figure class="df-fig" markdown>
![A portrait whose face area was replaced, marked with a dashed line](../assets/images/photo-manipulated.svg){ width="200" height="240" }
<figcaption><strong><span class="df-dot df-dot--bad"></span>fake</strong>The score reaches the threshold. This is a normal answer, not an error.</figcaption>
</figure>
</div>

The dashed line is only an illustration. The service does not say where or how a photo was changed.

## From photo to label

<div class="df-figs df-figs--four" markdown>
<figure class="df-fig" markdown>
![A tilted face inside a detection box](../assets/images/stage-detect.svg){ width="200" height="240" }
<figcaption><strong>1. Detect</strong>Find the one face in the photo.</figcaption>
</figure>
<figure class="df-fig" markdown>
![Five points on the eyes, nose and mouth corners](../assets/images/stage-landmarks.svg){ width="200" height="240" }
<figcaption><strong>2. Check</strong>Large enough and completely visible?</figcaption>
</figure>
<figure class="df-fig" markdown>
![The same face upright in a square crop](../assets/images/stage-align.svg){ width="200" height="240" }
<figcaption><strong>3. Align</strong>Turn and scale the face.</figcaption>
</figure>
<figure class="df-fig" markdown>
![A gauge from 0 to 100](../assets/images/stage-score.svg){ width="200" height="240" }
<figcaption><strong>4. Score</strong>Rate the evidence of manipulation.</figcaption>
</figure>
</div>

## The words used here

| Term | Meaning |
|---|---|
| Deepfake | A photo in which the face was swapped, generated or changed with software |
| Score | Evidence of manipulation from 0 to 100. Higher means more. |
| Threshold | The score from which a photo is labelled `fake` |
| Liveness | Whether a live person was in front of the camera. This service does not check it. |

## Where it runs

The service runs on your own Linux host. Your backend calls it with an API key and tells your app how to continue. Keep the key on the backend.

Your vendor supplies the service with its license and installation instructions. This documentation starts from a running service.

## What it does not do

| Not checked | Use instead |
|---|---|
| A printed photo, screen or mask in front of the camera | A liveness check |
| A photo or video stream injected past the camera | Protection in your capture app |
| Whether two photos show the same person | A face match service |
| Video, audio and lip movement | Not supported. Send a single photo. |

The service does not name the type of manipulation. No detector finds every deepfake, and new tools can produce images it does not recognise. [Test it](../guides/decisions.md#the-threshold) with the attacks that matter to you.

<div class="df-next" markdown>
[Send a first request](quickstart.md)
[Use it in an eKYC flow](../guides/ekyc-flow.md)
</div>
