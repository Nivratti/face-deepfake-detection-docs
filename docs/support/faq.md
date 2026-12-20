# Common questions

## Does `real` mean the photo is genuine?

No. It means too little evidence of manipulation was found. See [how to read the result](../guides/decisions.md#read-it-correctly).

## Can a genuine photo be labelled `fake`?

Yes. The threshold is provisional, and filters or heavy compression can raise the score. Let a person review `fake` results.

## Is a score of 80 an 80% chance that the photo is fake?

No. The score is not a probability. [Use the label](../guides/decisions.md#read-it-correctly).

## Does it replace a liveness check?

No. A photo of a screen, a print or a mask can be `real` here. [Use both](../guides/ekyc-flow.md).

## Which deepfakes does it find?

It looks for digital manipulation of the face, such as face swaps. It does not name the type, and results differ between tools. Test it with the attacks that matter to you.

## Can I send a video?

No. Send one photo per request. Results for single video frames have not been qualified.

## Can I change the threshold?

No. It belongs to the installed release. You can apply your own stricter or looser rule to the score in your system, after [testing it](../guides/decisions.md#the-threshold).

## Does it need a GPU?

No. It runs on the host CPU.

## Which image formats can I send?

JPEG, PNG, WebP and BMP, up to 15 MiB by default. HEIC is not supported. See [image requirements](../reference/rest-api.md#image-requirements).

## Are photos saved?

Not by default. The service does keep an audit record of each request. See [privacy and records](privacy.md).

## Can I call the API from a phone?

Send the photo to your backend over a protected connection, and let the backend call the service. This keeps the API key out of the app.

## Why did `fake` return HTTP 200?

The photo was analysed. `fake` is a normal answer, not an error.
