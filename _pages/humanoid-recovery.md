---
permalink: /humanoid-recovery/
title: "Humanoid Recovery"
---

<p><a href="/">← Nehar Poddar</a></p>

<h1 class="center">Embedding Classical Balance Control Principles in Reinforcement Learning for Humanoid Recovery</h1>

<p class="center">Nehar Poddar, Stephen McCrory, Luigi Penco, Geoffrey Clark, Hakki Erhan Sevil, Robert Griffin<br><span class="muted">IHMC &amp; University of West Florida · IEEE-RAS Humanoids 2026</span></p>

<div class="pub-links center"><a href="https://arxiv.org/abs/2603.08619">Paper</a><a href="#video">Video</a><a href="#poster">Poster</a></div>

## Video

<video class="wide" id="video" controls preload="none" poster="/images/recovery-hardware.jpg">
  <source src="/files/iros2026-video.mp4" type="video/mp4">
</video>

## Overview

One policy covers ankle and hip balancing, corrective stepping and multi-contact stand-up. Capture point, center of mass and centroidal momentum shape the rewards and a privileged critic. The robot itself uses only proprioception.

- **93.4%** recovery in 10,000 simulated trials
- **10/10** hardware stand-ups on the Unitree H1-2
- Without the curriculum, success drops to **5.3%**

## Poster

<a id="poster" href="/files/humanoids2026-poster.pdf"><img class="poster-img" src="/images/humanoids2026-poster.jpg" alt="Conference poster summarizing method, training setup and results"></a>

## BibTeX

```
@inproceedings{poddar2026balance,
  title     = {Embedding Classical Balance Control Principles in Reinforcement Learning for Humanoid Recovery},
  author    = {Poddar, Nehar and McCrory, Stephen and Penco, Luigi and Clark, Geoffrey and Sevil, Hakki Erhan and Griffin, Robert},
  booktitle = {IEEE-RAS International Conference on Humanoid Robots (Humanoids)},
  year      = {2026}
}
```
