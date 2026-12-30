---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I'm a second year Ph.D. student at the University of Maryland, College Park, working under the supervision of Professor [Ang Li](https://www.ang-li.com/) in the [CASE Lab](https://www.ang-li.com/lab/).

My research focuses on efficient and robust foundation models. I study how architecture, data, modalities, and computational constraints shape the behavior of large models, with the goal of understanding how they can be compressed, adapted, and deployed without sacrificing their core capabilities.

Building on these insights, I develop methods for model compression, quantization, robustness, and parameter-efficient adaptation, especially for multimodal systems. I am interested in making large models practical under real-world constraints such as limited memory, limited computation, distribution shifts, and deployment on edge or robotic platforms.

Broadly, my goal is to bridge model understanding, algorithm design, and efficient deployment, enabling AI systems that are not only powerful, but also reliable, economical, and usable in real-world scientific and robotic applications.

## Publications

<div class="pub-list">

<div class="pub">
  <a class="pub-thumb" href="/images/publications/activ.png" target="_blank" rel="noopener">
    <img src="/images/publications/activ.png" alt="ACTIV overview: video language models can get wrong where objects are and when events happen. Other methods re-encode weakened copies of the video, while ACTIV encodes the video once and weakens the where and when information in its tokens before contrastive decoding." loading="lazy">
  </a>
  <div class="pub-body">
    <div class="pub-title">ACTIV: Reducing Spatiotemporal Hallucinations in Video Language Models through Token Interventions</div>
    <div class="pub-authors">H. Yaghoubi, <strong>P. Pilevar</strong>, R. Gupta, M. Lin</div>
    <div class="pub-meta">
      <span class="pub-venue">ICLR 2027</span>
      <a class="pub-link" href="https://openreview.net/forum?id=F2gOqJNszb">OpenReview</a>
    </div>
    <div class="pub-desc">A training-free contrastive decoding framework that builds spatial and temporal negatives directly from already-computed visual tokens, reducing spatiotemporal hallucinations in video language models with lower latency than re-encoding-based methods.</div>
  </div>
</div>

<div class="pub">
  <a class="pub-thumb" href="/images/publications/recti-q.png" target="_blank" rel="noopener">
    <img src="/images/publications/recti-q.png" alt="Recti-Q overview: a corrupted STOP sign is classified correctly by the full-precision model, misread by the quantized model, and classified correctly again by the quantized model with the Recti-Q adapter." loading="lazy">
  </a>
  <div class="pub-body">
    <div class="pub-title">Recti-Q: Feature-Space Rectification for OOD-Robust Quantized Perception in Edge Robotics</div>
    <div class="pub-authors">H. Yaghoubi*, <strong>P. Pilevar*</strong>, M. Lin</div>
    <div class="pub-meta">
      <span class="pub-venue">IROS 2026</span>
      <a class="pub-link" href="https://arxiv.org/pdf/2607.18540v1">Paper</a>
    </div>
    <div class="pub-desc">Identifies and quantifies the OOD robustness gap introduced by 4-bit PTQ in large vision backbones on resource-constrained robotic platforms, and proposes a frozen-backbone LoRA adapter trained on source data only that preserves PTQ memory savings while closing most of the robustness gap.</div>
  </div>
</div>

<div class="pub">
  <a class="pub-thumb" href="/images/publications/breaking-the-even-split.png" target="_blank" rel="noopener">
    <img src="/images/publications/breaking-the-even-split.png" alt="Histogram of post-GELU activations: most values sit in a narrow negative lobe, while the positive side spans a much wider range." loading="lazy">
  </a>
  <div class="pub-body">
    <div class="pub-title">Breaking the Even Split: Code Allocation for Post-GELU Quantization in Transformers</div>
    <div class="pub-authors">H. Yaghoubi, <strong>P. Pilevar</strong>, Y. Chen, A. Bali, A. Bawa, M. Lin</div>
    <div class="pub-meta">
      <span class="pub-venue pub-venue--review">Submitted to CVPR 2027</span>
    </div>
    <div class="pub-desc">Computes how to split the few quantization levels between the dense and long-tail parts of post-GELU activations from a handful of unlabeled images, improving 3-bit post-training quantization of transformers without retraining.</div>
  </div>
</div>

</div>

<p class="pub-note">* Equal contribution</p>
