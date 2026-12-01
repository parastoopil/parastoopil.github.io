---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I'm a second year Ph.D. student in Electrical and Computer Engineering at the University of Maryland, College Park, working under the supervision of Professor [Ang Li](https://www.ang-li.com/) in the [CASE Lab](https://www.ang-li.com/lab/). Previously, I got my B.S. in Electrical Engineering from Sharif University of Technology.

My research focuses on efficient and robust foundation models. I study how architecture, data, modalities, and computational constraints shape the behavior of large models, with the goal of understanding how they can be compressed, adapted, and deployed without sacrificing their core capabilities.

Building on these insights, I develop methods for model compression, quantization, robustness, and parameter-efficient adaptation, especially for multimodal systems. I am interested in making large models practical under real-world constraints such as limited memory, limited computation, distribution shifts, and deployment on edge or robotic platforms.

Broadly, my goal is to bridge model understanding, algorithm design, and efficient deployment, enabling AI systems that are not only powerful, but also reliable, economical, and usable in real-world scientific and robotic applications.

## Publications

<div class="pub-list">

<div class="pub">
  <div class="pub-title">Recti-Q: Feature-Space Rectification for OOD-Robust Quantized Perception in Edge Robotics</div>
  <div class="pub-authors">H. Yaghoubi*, <strong>P. Pilevar*</strong>, M. Lin</div>
  <div class="pub-meta">
    <span class="pub-venue">IROS 2026</span>
    <a class="pub-link" href="https://arxiv.org/pdf/2607.18540v1">Paper</a>
  </div>
  <div class="pub-desc">Identifies and quantifies the OOD robustness gap introduced by 4-bit PTQ in large vision backbones on resource-constrained robotic platforms, and proposes a frozen-backbone LoRA adapter trained on source data only that preserves PTQ memory savings while closing most of the robustness gap.</div>
</div>

<div class="pub">
  <div class="pub-title">ACTIV: Reducing Spatiotemporal Hallucinations in Video Language Models through Token Interventions</div>
  <div class="pub-authors">H. Yaghoubi, <strong>P. Pilevar</strong>, R. Gupta, M. Lin</div>
  <div class="pub-meta">
    <span class="pub-venue pub-venue--review">Submitted to ICLR 2027</span>
  </div>
  <div class="pub-desc">A training-free contrastive decoding framework that builds spatial and temporal negatives directly from already-computed visual tokens, reducing spatiotemporal hallucinations in video language models with lower latency than re-encoding-based methods.</div>
</div>

<div class="pub">
  <div class="pub-title">ShareSpan: Data-Driven Level Allocation for Low-Bit Post-GELU Quantization in Transformers</div>
  <div class="pub-authors">H. Yaghoubi, <strong>P. Pilevar</strong>, Y. Chen, A. Bali, A. Bawa, M. Lin</div>
  <div class="pub-meta">
    <span class="pub-venue pub-venue--review">Submitted to CVPR 2027</span>
  </div>
  <div class="pub-desc">Computes how to split the few quantization levels between the dense and long-tail parts of post-GELU activations from a handful of unlabeled images, improving 3-bit post-training quantization of transformers without retraining.</div>
</div>

</div>

<p class="pub-note">* Equal contribution</p>
