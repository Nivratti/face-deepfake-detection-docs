---
title: Face Deepfake Detection
hide: [navigation, toc]
---

<section class="df-hero" markdown>
<div class="df-hero__text" markdown>
<p class="df-hero__eyebrow">Self-hosted · REST API 1.0</p>
<h1>Face <span>Deepfake Detection</span></h1>
<p class="df-hero__lead">Was the face in this photo digitally manipulated? Send one selfie and get a score and a label from a service that runs on your own Linux host.</p>
<div class="df-actions" markdown="span">
[Get started](getting-started/quickstart.md){ .md-button .md-button--primary }
[Explore the API](reference/rest-api.md){ .md-button }
</div>
</div>
<figure class="df-hero__art" markdown="span">![A photo of a face is analysed and gets a low score and the label real](assets/images/hero.svg){ width="436" height="332" }</figure>
</section>

<ul class="df-caps" aria-label="Capabilities" markdown>
<li markdown="span"><strong>:lucide-scan-face: One selfie</strong>One photo with one face. No video needed.</li>
<li markdown="span"><strong>:lucide-gauge: Score and label</strong>`real` or `fake`, with a score from 0 to 100.</li>
<li markdown="span"><strong>:lucide-braces: REST API</strong>One upload, one JSON response.</li>
<li markdown="span"><strong>:lucide-cpu: CPU inference</strong>Runs on the host CPU. No GPU required.</li>
<li markdown="span"><strong>:lucide-server: Self-hosted</strong>Photos are processed on a host you control.</li>
</ul>

<h2 class="df-section-title" id="how-a-check-works">How a check works</h2>

<ol class="df-flow df-flow--numbered">
<li><strong>Collect</strong>Your app takes a selfie.</li>
<li><strong>Your backend</strong>Adds the API key and forwards it.</li>
<li class="df-flow__accent"><strong>Deepfake Detection</strong>Analyses the face on your host.</li>
<li><strong>Result</strong><code>real</code>, <code>fake</code> or an error code.</li>
</ol>

!!! note "`real` does not prove a genuine person"
    It means that too little evidence of manipulation was found. The service does not check liveness or identity. Use it as one signal beside those checks.

<h2 class="df-section-title" id="start-here">Start here</h2>

<div class="df-cards df-cards--three" markdown>
[:lucide-terminal: **Send a first request** <span>Check readiness and analyse a photo with cURL.</span>](getting-started/quickstart.md){ .df-card }
[:lucide-braces: **API reference** <span>Routes, fields, responses and error codes.</span>](reference/rest-api.md){ .df-card }
[:lucide-gauge: **Scores and decisions** <span>What the score means, and what it does not.</span>](guides/decisions.md){ .df-card }
[:lucide-workflow: **Use it in an eKYC flow** <span>Combine it with liveness and face match.</span>](guides/ekyc-flow.md){ .df-card }
[:lucide-code-xml: **Code examples** <span>cURL, Python, JavaScript and PHP.</span>](guides/examples.md){ .df-card }
[:lucide-life-buoy: **Troubleshooting** <span>Symptoms, causes and recovery steps.</span>](support/help.md){ .df-card }
</div>

Video, audio, liveness, injection detection and identity matching are not part of this service.
