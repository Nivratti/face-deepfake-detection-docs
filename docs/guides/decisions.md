# Scores and decisions

Every analysed photo gets a score from 0 to 100 and a label. The score shows how much evidence of manipulation the service found. The label compares it with the threshold.

<div class="df-scale" role="img" aria-label="With threshold 50, scores from 0 to below 50 give real. Scores from 50 to 100 give fake.">
<div class="df-scale__labels"><strong>real</strong><strong>fake</strong></div>
<div class="df-scale__bar"></div>
<div class="df-scale__ticks"><span>0</span><span>threshold 50</span><span>100</span></div>
</div>

## Three outcomes

<div class="df-outcomes">
<div class="df-outcome df-outcome--ok"><div class="df-outcome__title"><span class="df-dot df-dot--ok"></span>real</div><span class="df-outcome__meta">HTTP 200 · success: true</span><p>Too little evidence of manipulation. Continue with your other checks.</p></div>
<div class="df-outcome df-outcome--bad"><div class="df-outcome__title"><span class="df-dot df-dot--bad"></span>fake</div><span class="df-outcome__meta">HTTP 200 · success: true</span><p>The score reaches the threshold. Route the case for review.</p></div>
<div class="df-outcome df-outcome--warn"><div class="df-outcome__title"><span class="df-dot df-dot--warn"></span>No answer</div><span class="df-outcome__meta">HTTP 4xx or 5xx · success: false</span><p>There is no decision. Follow the <a href="../../reference/errors/">error code</a>.</p></div>
</div>

## Read it correctly

- **`real` is not proof.** It means too little evidence was found. It does not prove that the photo or the person is genuine.
- **`fake` is not proof either.** Genuine photos can be labelled `fake`.
- **The score is not a probability.** A score of 80 does not mean an 80% chance that the photo is fake.
- **Use the label, not the number shown.** The label uses full precision and the response shows two decimals. A score of 49.999 reads `50.0` and is `real`.
- **Small differences mean nothing.** The same photo can score slightly differently on another host or version.

## The threshold

The threshold is 50 and belongs to the installed release. Neither a request nor a setting can change it. Each answer reports it in `details.deepfake_info.threshold`.

!!! warning "The threshold is provisional"
    It is a starting value, not the result of an accuracy qualification. A noticeable share of genuine photos can score above it. Do not reject people automatically on this label.

Before you rely on the result, test it with photos that represent your people, cameras and app, and with the attacks you expect. Use only photos you are allowed to process. Measure two things, also for each relevant group of people:

- how many genuine photos are labelled `fake`
- how many manipulated photos are labelled `real`

Agree with your vendor on how to act on the results.

## Rules for your integration

- Never treat an error as `real`. Without a decision, `label` and `score` are `null`.
- Treat an unknown label as unresolved.
- Send `fake` to a person for review, and give genuine users a way to continue.
- Do not retry a `fake` photo until it passes.
- Do not show the score to end users. It helps attackers to improve their images.

<div class="df-next" markdown>
[Use it in an eKYC flow](ekyc-flow.md)
[Handle errors](../reference/errors.md)
</div>
