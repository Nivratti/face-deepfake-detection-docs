# Use it in an eKYC flow

Deepfake detection answers one question: was this face changed digitally? An onboarding flow needs more answers than that, so combine it with other checks.

## What each check covers

| Check | Question | Example of an attack |
|---|---|---|
| Face liveness | Is a live person in front of the camera? | A printed photo, a screen or a mask |
| **Deepfake detection** | Was the face changed digitally? | A swapped face in the submitted photo |
| Face match | Is it the same person as on the ID? | Someone else's ID document |

Liveness and face match are separate services. None of the three replaces another: a photo of a mask can be `real` here, and a good face swap can match the ID photo.

## A typical order

<ol class="df-flow df-flow--numbered">
<li><strong>Capture</strong>Take the selfie in your own app.</li>
<li><strong>Liveness</strong>Check for a live person.</li>
<li class="df-flow__accent"><strong>Deepfake</strong><code>POST /detect_deepfake</code></li>
<li><strong>Face match</strong>Compare the selfie with the ID photo.</li>
</ol>

Send the same original file to every check. If each check gets another photo, an attacker can pass each one with a different image.

## Act on the result

| Result | Suggested action |
|---|---|
| `real` | Continue with the other checks |
| `fake` | Hold the case and send it to a person for review |
| HTTP 422 | Ask for a new photo and say what to change. Limit the number of attempts. |
| HTTP 408, 503 | Retry with a bounded delay, then hold the case |
| Any other error | Hold the case and alert your team |

!!! danger "Never continue because a check failed to answer"
    An error, a timeout or a missing response is not `real`. If the flow continues without a decision, an attacker only needs to cause an error.

## Keep for later

Store the `request_id`, label, score, threshold and time with the case. They let you explain a decision and measure how often genuine people are held.

<div class="df-next" markdown>
[Scores and decisions](decisions.md)
[Code examples](examples.md)
[Privacy and records](../support/privacy.md)
</div>
