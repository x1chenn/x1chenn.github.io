---
layout: about
title: about
permalink: /
subtitle: Incoming Ph.D. Student in ECE @ <a href='https://www.jhu.edu/'>Johns Hopkins University</a> | Robust RL · Generative Models · Multi-Agent Coordination · Robot Learning

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Department of Electrical and Computer Engineering</p>
    <p>Johns Hopkins University</p>
    <p>Baltimore, MD, USA</p>
    <div style="display: flex; justify-content: center; gap: 1.6em; margin-top: 0.6em; font-size: 1.3em;">
      <a href="mailto:xchen336@jh.edu" title="Email"><i class="fa-solid fa-envelope"></i></a>
      <a href="/assets/pdf/XiChen_CV.pdf" title="CV" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-file-lines"></i></a>
      <a href="https://scholar.google.com/citations?user=0hR-BaAAAAAJ&hl=en" title="Google Scholar" target="_blank" rel="noopener noreferrer"><i class="ai ai-google-scholar"></i></a>
      <a href="https://github.com/x1chenn" title="GitHub" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-github"></i></a>
      <a href="https://www.linkedin.com/in/xi-chen-jhucs" title="LinkedIn" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-linkedin"></i></a>
      <a href="https://x.com/x1chenn" title="X" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-x-twitter"></i></a>
    </div>

selected_papers: true # ICLR 2027 papers are marked selected in _bibliography/papers.bib
social: false # contact icons sit under the profile photo instead

announcements:
  enabled: false # rendered manually in the body, above the research projects
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

Hi! I'm **Xi Chen (陈希)**, an incoming **Ph.D. student in Electrical and Computer Engineering** at **Johns Hopkins University** (starting Spring 2027), where I am fortunate to be advised by [Prof. Laixi Shi](https://laixishi.github.io/index.html) in the Uni Group. I received my M.S.E. in Computer Science from Johns Hopkins University and my B.Eng. in Computer Science from **Nankai University**.

My research aims to build agents that make **reliable decisions in real-world tasks**. I work along two lines:

1. **Robust Optimization** — Robust reinforcement learning and generative modeling for reliable decision-making under uncertainty and distribution shifts.
2. **Multi-Agent Coordination and Robot Learning** — Agents that coordinate on behalf of people in everyday tasks, and robot policies that transfer from simulation to the real world.

I'm always happy to connect about research or collaborations.

---

## news

{% include news.liquid limit=true %}

## selected publications

{% include selected_papers.liquid %}

## selected research projects

**Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline Reinforcement Learning** &nbsp; <span style="color: var(--global-text-color-light)">· Apr 2026 – Present</span><br>
_Johns Hopkins University — with Prof. Laixi Shi, Prof. Jianyi Yang and Jiaqi Wen_ · <span style="color: var(--global-text-color-light)">ICLR 2027 (co-first author)</span>

- A non-rectangular, trajectory-level **uncertainty set built from a conditional flow model**, with the flow-matching loss as a tractable discrepancy that implies a Wasserstein bound.
- Implemented **adversarial fine-tuning of the flow world model** within this set; its adverse multi-step trajectories augment conservative offline value learning on IQL, CQL and BCQ.
- Best OOD score on six MuJoCo task–dataset settings (**+6.7** normalized points over the strongest baseline), with gains on an EPANET water-network case study.

**Track-Any-Point Foundation Model for Endoscopic Scenes** &nbsp; <span style="color: var(--global-text-color-light)">· Feb 2026 – Present</span><br>
_ARCADE Lab, Johns Hopkins University — with Dr. Lalithkumar Seenivasan_ · <span style="color: var(--global-text-color-light)">Manuscript in preparation</span>

- Extended AllTracker with **dual correlation** (long-range anchors plus flow-aligned adjacent frames) for bronchoscopy, reaching **91.9% δ<sub>avg</sub>**, above the anchor-only baseline.
- Added a cosine-gated **feature memory** that cuts invisible-point loss by ~9%, and sliding-window inference with feature reuse at ~120–156 fps.

**Backdoor Attacks on Multivariate Time Series Forecasting with Missing Values** &nbsp; <span style="color: var(--global-text-color-light)">· Dec 2024 – May 2025</span><br>
_Undergraduate thesis, DBIS Lab, Nankai University — with Dr. Xiangrui Cai_

- A backdoor attack for forecasting under missing values, where prior attacks assume complete inputs and struggle to be both effective and stealthy.
- Critical-time-step-guided imputation and dynamic trigger placement give **17–43%** relative improvement over baseline attacks on PeMS traffic data.
