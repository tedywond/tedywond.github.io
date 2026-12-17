---
layout: cv
permalink: /cv/
title: cv
nav: true
nav_order: 5
cv_pdf: Tewodros_Ayalew_cv.pdf
toc:
  sidebar: left
---

# Tewodros Wondifraw Ayalew  
**Updated:** December 17, 2026  
**Email:** tewodrosayalew@uchicago.edu  
**Website:** [tedywond.github.io](https://tedywond.github.io/)  
**GitHub:** [tedywond](https://github.com/tedywond) · **Scholar:** [profile](https://scholar.google.com/citations?user=bWWi098AAAAJ)  

---

## Summary

I'm a PhD student in Computer Science at the University of Chicago, advised by Matthew Walter at the Robot Intelligence through Perception Laboratory (RIPL) at the Toyota Technological Institute at Chicago (TTIC).

I'm interested in how robots can learn about the physical world from video. My research focuses on world models, learning latent actions and dynamics from unlabeled videos, and learning reward signals from visual observations, with the goal of agents that learn from diverse real-world experience and transfer across tasks and embodiments.

Before my PhD, I received an M.Sc. in Computer Science from the University of Saskatchewan, where I worked with Ian Stavness on unsupervised domain adaptation.

---

## Education

**The University of Chicago**, Chicago, Illinois  
_PhD in Computer Science_ (Sept 2022 – Expected June 2028)  
Advisor: Dr. Matthew Walter (RIPL / TTIC)  
Focus: world models, latent actions, robot learning

**The University of Saskatchewan**, Saskatoon, Saskatchewan  
_M.S. in Computer Science_ (Sept 2018 – Nov 2020)  
Advisor: Dr. Ian Stavness  
Thesis: "Unsupervised Domain Adaptation for Object Counting"

**Addis Ababa University**, Addis Ababa, Ethiopia  
_BSc in Software Engineering_ (Sept 2011 – July 2016)

---

## Research Experience

**Graduate Research Assistant, RIPL, TTIC / UChicago** (Sept 2022 – Present)  
Advisor: Dr. Matthew Walter  
- **AVA (under review, ICRA 2027):** Co-developed a camera-invariant imitation learning method using adversarial view alignment, validated with 800 real-robot rollouts under unseen camera viewpoints.  
- **CLAW (ICLR 2027):** End-to-end latent action world model from action-free video (incl. Something-Something V2, 220,847 videos). Planning/imitation on sim and real UR5; e.g. 43% RoboDesk upright-block vs. 5% AdaWorld; 1.7/3.0 long-horizon UR5 vs. 1.5 AdaWorld.  
- **PROGRESSOR (ICCV 2025):** Self-supervised visual progress reward with online push-back; Meta-World RL and real-UR5 few-shot offline RL under noisy demos. [Code](https://github.com/ripl/progressor)  
- **Benchmark audit (CoRL 2026 Oral):** Co-authored diagnostics for shortcut solvability, significance, overfitting, and data-source dependence. [Code](https://github.com/ripl/ManipulationBenchmarkAudit)

**Machine Learning Engineer, Global Institute for Food Security** (Oct 2021 – Sept 2022)  
Computer vision for plant-root phenotyping from field imagery.

**Machine Learning Engineer, Honda R&D / University of Saskatchewan** (Jan 2021 – Sept 2021)  
Unsupervised domain adaptation for semantic segmentation under adverse weather.

---

## Publications

- **CLAW: Learning Continuous Latent Action World Models via Adversarial Latent Regularization**  
  *Tewodros W. Ayalew*, Matthew Jeung, Samuel Wheeler, Xiao Zhang, Andre de la Cruz Arce, Kaylene Stocking, Michael Maire, Matthew R. Walter  
  _ICLR 2027_ **[Accepted]**; also CoRL 2026 Workshop PhysWM, WM@Booth 2026 **[Lightning Talk]**, and MWRW 2026 **[Contributed Talk]**
  Takeaway: continuous latent actions + diffusion world model from action-free video; planning/imitation on real UR5.  
  [Project](https://ripl.github.io/claw/) · [arXiv](https://arxiv.org/abs/2606.04130) · [Video](https://tedywond.github.io/assets/video/claw_action_transfer.mp4)

- **AVA: Camera-Invariant Imitation Learning via Adversarial View Alignment**  
  *Tewodros W. Ayalew*, Xiangshan Tan, Tomás Quinteros, Matthew Walter  
  _Under review at ICRA 2027_

- **PROGRESSOR: A Perceptually Guided Reward Estimator with Self-Supervised Online Refinement**  
  *Tewodros W. Ayalew*, Xiao Zhang, Kevin Yuanbo Wu, Tianchong Jiang, Michael Maire, Matthew Walter  
  _ICCV 2025_  
  Takeaway: self-supervised progress reward with online push-back for robot RL without manual rewards.  
  [Project](https://ripl.github.io/progressor/) · [Code](https://github.com/ripl/progressor)

- **What Are We Actually Benchmarking in Robot Manipulation?**  
  Tianchong Jiang, Xiangshan Tan, Samuel Wheeler, Luzhe Sun, *Tewodros W. Ayalew*, Matthew Walter  
  _CoRL 2026_ **[Oral; Best Paper Award Finalist]**; IROS 2026 RGMCW Workshop **[Best Abstract Award]**  
  Takeaway: diagnostics showing popular manipulation benchmarks often fail as capability proxies.  
  [Project](https://ripl.github.io/manipulation_benchmark_audit) · [Code](https://github.com/ripl/ManipulationBenchmarkAudit) · [Video](https://tedywond.github.io/assets/video/manipulation_benchmark.mp4)

- **Enabling End Users to Program Robots Using Reinforcement Learning**  
  *Tewodros W. Ayalew*, Jennifer Wang, Michael L. Littman, Blase Ur, Sarah Sebo  
  _HRI 2025_

- Earlier computer vision work in plant phenotyping (ECCV-W CVPPP 2020 **[Best Paper]**, Plant Phenomics 2021, AutoCount).

---

## Talks

- CLAW — [WM@Booth 2026](https://wm-booth.org/) lightning talk  
- CLAW — [MWRW 2026](https://ttic.edu/mwrw/) contributed talk  
- End-user robot RL — HRI 2025

---

## Honors

- Best Paper Award Finalist, Conference on Robot Learning (CoRL 2026)  

- Best Abstract Award, IROS 2026 Workshop on Reproducible Benchmarking of Robotic Grasping and Manipulation (2026)  
- CIFAR Inclusive AI Scholarship (2025)  
- Crerar Fellowship, University of Chicago (2022)  
- Best Paper Award, ECCV CVPPP Workshop (2020)

*For the complete PDF CV, use the download link above.*
