# ForCrowd

**Forecast-Guided Interaction Forces for Crowd Simulation**

Tengfeng Lin, Donghyun Kwon, Chuanbo Hua, Yegi Yoo, Majid Sarvi, and Inhi Kim  
**AAAI-27** · [Read the paper on arXiv](https://arxiv.org/abs/2612.14383)

## Anticipating a crossing

Two pedestrians on crossing paths can start adjusting their steps while they are still several strides apart. ForCrowd models that anticipation. At each simulation step, it forecasts each neighbor’s path from their recent motion and estimates when the two pedestrians would first make contact if the pedestrian being simulated kept moving at their current velocity.

An earlier predicted contact carries a higher risk. The simulator uses the gradient of that risk to compute an avoidance force, combines it with the forces from the pedestrian’s destination and nearby people, and advances the crowd by one step.

[![ForCrowd diagram showing a neighbor’s forecast path, the predicted time of first contact, and the resulting avoidance force.](https://arxiv.org/html/2612.14383v1/fig1_framework.png)](https://arxiv.org/html/2612.14383v1#S1.F1)

*Figure 1 from the paper. The lower row follows one encounter from a neighbor’s forecast to the force that changes the pedestrian’s next step.*

## What the experiments show

On UCY, Grand Central, and HOTEL, ForCrowd had the lowest mean absolute position error among the methods tested. On ETH, it tied with STDDN at the reported precision. Its simulated collision counts also came closest to the counts in the recorded crowds.

## Project timeline

- **2026-12-12** · Public project page launched.
- **2026-12-09** · First version of the paper submitted to arXiv.

---

code will release soon
