---
permalink: /
title: ""
redirect_from:
  - /about/
  - /about.html
  - /publications/
  - /cv/
---

<div class="intro">
  <img class="headshot" src="/images/headshot.jpg" alt="Nehar Poddar">
  <div class="name-block">
    <h1>Nehar Poddar</h1>
    <p class="tagline">I teach robots to hold their balance, move with purpose, and actually be useful 🤖</p>
  </div>
</div>

<p class="contact-line">
  <a href="mailto:poddar.nehar@gmail.com">Email</a><span class="sep">·</span><a href="https://linkedin.com/in/neharpoddar">LinkedIn</a><span class="sep">·</span><a href="https://scholar.google.com/citations?user=sEJbLWwAAAAJ&hl=en">Google Scholar</a><span class="sep">·</span><a href="https://github.com/NeharPoddar">GitHub</a><span class="sep">·</span><a href="https://robots.ihmc.us/">Lab</a><span class="sep">·</span><a href="/files/NeharPoddar_CV.pdf">CV (PDF)</a>
</p>

I am a PhD researcher at <a href="https://robots.ihmc.us/">IHMC</a> and the University of West Florida. I study how humanoids can use their balance state and surroundings to stay upright, recover and resume their task. Previously, I built 3D perception at <a href="https://www.dekaresearch.com/">DEKA</a>.

<p class="news"><strong>At Humanoids 2026:</strong> I'm presenting our work on humanoid recovery. <a href="/humanoid-recovery/">See the project →</a></p>

## Publications

<div class="pub-list">

<div class="pub">
  <img class="pub-thumb fit" src="/images/recovery-hardware.jpg" alt="">
  <div class="pub-body">
    <div class="pub-title">Embedding Classical Balance Control Principles in Reinforcement Learning for Humanoid Recovery</div>
    <div class="pub-authors"><strong>N. Poddar</strong>, S. McCrory, L. Penco, G. Clark, H. E. Sevil, R. Griffin</div>
    <div class="pub-venue"><span class="tag">Humanoids 2026</span>IEEE-RAS International Conference on Humanoid Robots</div>
    <p class="pub-desc">One proprioceptive policy for push recovery, stepping and stand-up. 93.4% recovery in 10,000 simulated trials; 10/10 hardware stand-ups.</p>
    <div class="pub-links"><a href="/humanoid-recovery/">Website</a><a href="https://arxiv.org/abs/2603.08619">Paper</a><a href="/humanoid-recovery/#video">Video</a><a href="/files/humanoids2026-poster.pdf">Poster</a></div>
    <video controls preload="none" poster="/images/recovery-hardware.jpg">
      <source src="/files/iros2026-video.mp4" type="video/mp4">
    </video>
  </div>
</div>

<div class="pub">
  <img class="pub-thumb fit" src="/images/alex-torso.webp" alt="">
  <div class="pub-body">
    <div class="pub-title">Bounce Back: Perception-Guided Recovery for Unmodified Humanoid Policies</div>
    <div class="pub-authors"><strong>N. Poddar</strong> et al.</div>
    <div class="pub-venue"><span class="tag">Under review</span>RSS 2027</div>
    <p class="pub-desc">A recovery layer that predicts falls, braces against nearby surfaces and hands control back to the task.</p>
  </div>
</div>

<div class="pub">
  <img class="pub-thumb" src="/images/thumb-handoff.jpg" alt="">
  <div class="pub-body">
    <div class="pub-title">HANDOFF: Humanoid Agentic Task-Space Whole-Body Control via Distilled Complementary Teachers</div>
    <div class="pub-authors">L. Yang, J. Li, <strong>N. Poddar</strong>, et al.</div>
    <div class="pub-venue"><span class="tag">Under review</span>ICRA 2027</div>
    <p class="pub-desc">Complementary teachers distilled into one whole-body controller.</p>
    <div class="pub-links"><a href="https://arxiv.org/abs/2606.06493">Paper</a></div>
  </div>
</div>

<div class="pub">
  <img class="pub-thumb" src="/images/thumb-pathplanning.jpg" alt="">
  <div class="pub-body">
    <div class="pub-title">Accelerating Classical Path Planning via Learned Search Space Reduction</div>
    <div class="pub-authors"><strong>N. Poddar</strong>, B. Mishra, G. Clark, H. E. Sevil, R. Griffin</div>
    <div class="pub-venue">AIAA SciTech 2026 · Best Student Paper Nominee</div>
    <p class="pub-desc">Learned search-space reduction for A* and RRT.</p>
    <div class="pub-links"><a href="https://arc.aiaa.org/doi/abs/10.2514/6.2026-1997">Paper</a></div>
  </div>
</div>

<div class="pub">
  <img class="pub-thumb fit" src="/images/thumb-footstep.jpg" alt="">
  <div class="pub-body">
    <div class="pub-title">Anticipatory and Adaptive Footstep Streaming for Teleoperated Bipedal Robots</div>
    <div class="pub-authors">L. Penco, B. Park, S. Fasano, <strong>N. Poddar</strong>, et al.</div>
    <div class="pub-venue">IEEE-RAS Humanoids 2025</div>
    <p class="pub-desc">Anticipates operator motion to stream footsteps over uneven terrain.</p>
    <div class="pub-links"><a href="https://arxiv.org/abs/2508.11802">Paper</a><a href="https://youtu.be/E_X6ol7BoyQ">Video</a></div>
  </div>
</div>

</div>

## Experience

<div class="entry">
  <img class="entry-thumb" src="/images/alex-kick.webp" alt="Alex humanoid robot">
  <div class="entry-body">
    <div class="entry-title">PhD Researcher</div>
    <div class="entry-org">IHMC / University of West Florida</div>
    <div class="entry-meta"><span class="mono">Jan 2024 – present</span></div>
    <ul>
      <li>Humanoid balance and recovery with RL, classical control and perception. Advisor: Prof. Robert Griffin.</li>
      <li>Built a single proprioceptive policy for push recovery, stepping and stand-up, run on the Unitree H1-2 without tuning.</li>
      <li>Developing recovery that uses 3D occupancy perception to find nearby walls and tables.</li>
    </ul>
  </div>
</div>

<div class="entry">
  <img class="entry-thumb" src="/images/roxo-trim.jpg" alt="FedEx ROXO robot">
  <div class="entry-body">
    <div class="entry-title">Research Engineer</div>
    <div class="entry-org">DEKA Research and Development</div>
    <div class="entry-meta"><span class="mono">Jan 2021 – Jan 2024</span></div>
    <ul>
      <li>Fused LiDAR, radar and cameras into occupancy and drivability maps for FedEx ROXO.</li>
      <li>Deployed semantic segmentation and scene-text recognition on a production platform.</li>
      <li>Cut sensor calibration time from 60 minutes to 3.</li>
      <li>Worked on insulin modeling and vision-based infusion monitoring for medical devices.</li>
    </ul>
  </div>
</div>

<div class="entry">
  <img class="entry-thumb" src="/images/brain-mri.jpg" alt="Brain MRI" title="MRI: Oliver Stollmann, CC BY, via Wikimedia Commons">
  <div class="entry-body">
    <div class="entry-title">ML Research Assistant</div>
    <div class="entry-org">Northeastern University</div>
    <div class="entry-meta"><span class="mono">Jan 2020 – May 2020</span></div>
    <ul>
      <li>Classified Alzheimer's disease from MRI with SVMs (83% cross-validated accuracy).</li>
      <li>Built a 3D U-Net for brain-region segmentation.</li>
    </ul>
  </div>
</div>

## Education

<div class="edu-row">
  <div><span class="edu-degree">PhD in Robotics</span><span class="edu-school">IHMC &amp; University of West Florida</span></div>
  <div class="edu-date mono">2024 – present</div>
</div>
<div class="edu-row">
  <div><span class="edu-degree">MSc, Applied Mathematics</span><span class="edu-school">Northeastern University</span></div>
  <div class="edu-date mono">2019 – 2021</div>
</div>
<div class="edu-row">
  <div><span class="edu-degree">BSc, Mechanical Engineering</span><span class="edu-school">NMIMS, Mumbai</span></div>
  <div class="edu-date mono">2015 – 2019</div>
</div>

## Robotic Platforms

<div class="gallery">
  <figure>
    <img src="/images/alex-arms.webp" alt="Alex, IHMC">
    <figcaption>Alex, IHMC</figcaption>
  </figure>
  <figure>
    <img src="/images/h1-2-new.jpg" alt="Unitree H1-2">
    <figcaption>Unitree H1-2</figcaption>
  </figure>
  <figure>
    <img src="/images/g1-new.jpg" alt="Unitree G1">
    <figcaption>Unitree G1</figcaption>
  </figure>
  <figure>
    <img src="/images/go2-profile.jpeg" alt="Unitree Go2">
    <figcaption>Unitree Go2</figcaption>
  </figure>
  <figure>
    <img src="/images/roxo-trim.jpg" alt="FedEx ROXO, DEKA">
    <figcaption>FedEx ROXO, DEKA</figcaption>
  </figure>
</div>

## Outside the Lab

Alto saxophone with <a href="https://www.pbcband.org/">PBC Band</a>, chess, running, hiking and photography.
