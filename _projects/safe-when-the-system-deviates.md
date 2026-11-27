---
title: Safe when the system deviates
author: Shih-Jie Shih
summary: >-
  To ensure a system is safe, verification has to account for the ways it can
  deviate from its model. This is the question of robustness, and it is where
  my research lies.
contributors:
  - Jonghan Lim
  - Ilya Kovalenko
  - Rômulo Meira-Góes
thumbnail: /images/projects/safe-when-the-system-deviates/mobile-crane.svg
thumbnail_alt: Drawing of a wheeled mobile crane with a telescoping boom
topics:
  - Supervisory control
  - Robustness
  - Model uncertainty
updated: "2026-11"
---

**Why robustness**

## A safety certificate covers the model, not the machine

From power grids and autonomous vehicles to medical devices, safety-critical systems have become an inseparable part of our lives. When they fail, the consequences are severe and often irreversible, so safety is their top priority. To guarantee it, engineers verify systems formally before they are deployed. One such method is **supervisory control theory (SCT)**: from a model of the system and a specification of what must never happen, it synthesizes a controller that is correct by construction.

Even with safety certification, accidents still happened.

1985–1987

### Therac-25

A radiation therapy machine overdosed patients, some fatally, because of a software race condition triggered by the operator's input sequence ([Leveson and Turner](https://doi.org/10.1109/MC.1993.274940)).

Deviation

Human operator input

2018–2019

### Boeing 737 MAX

Two crashes killed 346 people after flight-control software acted on data from a faulty angle-of-attack sensor.

Deviation

Sensor fault

2018

### Uber test vehicle

A self-driving test car struck and killed a pedestrian in Tempe, Arizona, after its perception system failed to respond correctly.

Deviation

Perception error

These accidents point to something verification alone misses. A safety certificate is issued for the *model* that was verified. The real system can deviate from that model: hardware malfunctions, sensors are noisy, and the assumptions made while modeling do not always hold. The Therac-25 design, for example, assumed operators would follow a certain sequence of actions. Human actions are unpredictable, and sequences outside that assumption led to fatalities.

To ensure a system is safe, verification has to account for the ways it can deviate from its model. This is the question of **robustness**, and it is where my research lies.

**Robustness in supervisory control / Neurosymbolic robustness analysis**

## Which deviations a controller is robust against?

### Two cranes operating safely. Try to cause an accident.

Two cranes are at a construction site. Their task is to lift and place materials. The mobile crane can lift 5 tonnes. The tower crane can lift 18 tonnes. There are three types of material: bricks, steel beams and concrete slabs. Bricks weigh 2 tonnes and a beam weighs 5 tonnes. A concrete slab weighs 8 tonnes, which would tip the mobile crane over.

- Safety rule When a material is over the mobile crane's capacity, the tower crane is called in to lift it.

- Safety rule While the tower crane is operating, the mobile crane stands still, so that no collision can happen.

![Drawing of a wheeled mobile crane]({{ '/images/projects/safe-when-the-system-deviates/mobile-crane.svg' | relative_url }})

**Mobile crane**  
Wheeled, with a telescoping boom.  
max capacity: 5 t

![Drawing of the top of a tower crane]({{ '/images/projects/safe-when-the-system-deviates/tower-crane.svg' | relative_url }})

**Tower crane**  
Fixed mast, with a trolley that travels along the jib.  
max capacity: 18 t

- **Bricks** 2 t
- **Steel beam** 5 t
- **Concrete slab** 8 t

**Materials**

The site never runs out of any of them.

A safety controller enforces these rules:

- no materials are dropped from the sky,

- the cranes operate within their capacity,

- the cranes do not collide.

If everything goes by design, no accident is possible.

### Watch the nominal operation, then try adding glitches and see what happens

- **Slippery hooks** Materials could drop.
- **Wrong weight label** A beam could weigh 5.4 t, not 5.
- **Early all-clear** The tower crane could report done while still lifting.
- **Missed call** The tower crane might not hear that it was called.

### Have we seen all the possible accidents?

Each glitch can happen on its own, or it can happen together with other glitches. The crane example has **4** individual glitches. If we check each and every combination of glitches, that is 2<sup>4</sup> = 16 combinations to check. In the terms of this paper, that is 2<sup>4</sup> deviations.

In real life, some deviations are impossible. This paper uses a large language model to set aside the ones that are not physically feasible. We then check whether a deviation can cause an accident. The largest set, or sets, of deviations that cause no accident is the **robustness** of the controller with respect to this system. With our approach, every physically feasible deviation is checked for accidents. The analysis tells us how safe our system is with the controller.

### In this paper: a language model proposes, model checking decides

With Jonghan Lim, Ilya Kovalenko and Rômulo Meira-Góes · [WODES 2026](https://doi.org/10.1109/WODES69290.2026.11598211)

In this paper, I proposed a **neurosymbolic** framework. A large language model reads the system models, plain-language descriptions and rules of physics, and proposes the deviations that could really happen. Model checking then computes exactly which combinations of those deviations the controller survives. The language model only chooses what to check, so the robustness result keeps its formal guarantee.

The crane site above is an illustration I made for this page. The paper's own case studies are a manufacturing cell, the Therac-25 interface and a communication protocol, shown below.

### How the framework works

Figure 2

- **Engineer inputs** models, descriptions, rules of physics

- **Language model** proposes physically feasible deviations

- **Model checking** tests every combination of the proposed deviations

- **Robustness** the largest deviation sets that stay safe

The dashed box is the only learned step, and it only proposes.

### The language model shrinks the search by 67% to 99%

Figure 3

Deviation transitions considered in each case study, on a log scale: the full space, the transitions the model proposed, and how many of those a manual check found physically feasible.

#### GPT-5.2

| Case study | Full space | Proposed | Feasible | Reduction | Verification |
| --- | ---: | ---: | ---: | ---: | --- |
| Manufacturing cell | 108 | 18 | 16 | 83% | 1 maximal robust set |
| Therac-25 interface | 64 | 9 | 6 | 86% | 1 maximal robust set |
| Alternating Bit Protocol | 2048 | 16 | 10 | 99% | 2 maximal robust sets |

#### Claude Sonnet 4.5

| Case study | Full space | Proposed | Feasible | Reduction | Verification |
| --- | ---: | ---: | ---: | ---: | --- |
| Manufacturing cell | 108 | 26 | 14 | 76% | Verification timed out after 24 h |
| Therac-25 interface | 64 | 21 | 8 | 67% | 2 maximal robust sets |
| Alternating Bit Protocol | 2048 | 168 | 60 | 92% | Verification timed out after 24 h |

#### Proposed by both

| Case study | Full space | Proposed | Feasible | Reduction | Verification |
| --- | ---: | ---: | ---: | ---: | --- |
| Manufacturing cell | 108 | 14 | 13 | 87% | n/a |
| Therac-25 interface | 64 | 6 | 5 | 91% | n/a |
| Alternating Bit Protocol | 2048 | 5 | 5 | 100% | n/a |

### Manufacturing cell

Robust to 15 deviation transitions

Unloader sticks

A faulty load is harmless. A faulty unload leaves a part in the buffer, and the buffer then overflows.

### Therac-25 interface

Repeated key presses

Beam-mode re-selection

The analysis flags mode re-selection, the race condition behind the real accidents, and clears repeated presses of enter.

### Communication protocol

Loss, duplication, corruption

The Alternating Bit Protocol survives the message faults it was designed for, matching earlier robustness analyses.

**Data-driven supervisory control**

## When there is no model, only data

With Ilya Kovalenko and Rômulo Meira-Góes · in preparation

Building an accurate model of a real system is slow and labor-intensive, and sometimes it is not possible at all. What engineers often do have is data: logs of how the system has behaved. Many different models can explain the same logs, and the true system is only one of them.

I am working on synthesizing supervisors directly from such data. The goal is a supervisor that is safe for every system the data could describe, while staying as permissive as the data allow. Seen this way, learning from data becomes another robustness problem: the uncertainty is no longer a fault in a known model, but everything the data cannot rule out.

- Input **Recorded behavior** what the system did, and what it can never do

- Uncertainty **Every consistent model** all systems that could have produced the data

- Output **One supervisor** safe for all of them, and no more cautious than needed

**Hands-on robotics**

## Duckiebots and ROS

Alongside the theory, I work with physical robots. Duckiebots are small autonomous vehicles that run the Robot Operating System (ROS). I have used them for several projects.

Perception

### Lane detection

Color thresholding and line detection with OpenCV turn camera images into lane-position estimates.

Control

### PID versus LQR

In my master's paper, I compared PID and LQR controllers for lane following on Duckiebots, with theory and recorded experiment data.

Mapping

### 2D SLAM

I tried building a 2D SLAM using the camera and ToF sensor as input instead of a LiDAR. It was able to detect obstacles and create a map, but it was not a fully functional SLAM.

**Looking ahead**

## From theory to working demonstrations

My next step is to bring the theory and the hardware together: take supervisors synthesized with formal guarantees and run them on real and simulated robots, so that their robustness can be seen, tested and measured. In our lab, that means building on a range of tools.

Manipulation

### UFactory Lite 6 robot arm

A six-axis desktop arm for pick-and-place tasks, where supervisors decide which motions are allowed and when.

Simulation

### NVIDIA Isaac Sim

Digital twins to test supervisors and inject deviations safely before anything runs on hardware.

Fabrication

### H2D 3D printer

Customization for the testing environment.

- Demonstrate robust and data-driven supervisors on physical robots, not only in models.

- Use simulation to inject deviations and compare predicted robustness with observed behavior.

- Scale the methods toward full manufacturing systems that combine arms, mobile robots and cameras.

## Publications

- [NeuroSymbolic robustness analysis for discrete systems with respect to transition deviations](https://doi.org/10.1109/WODES69290.2026.11598211)  
  S.-J. Shih, J. Lim, I. Kovalenko and R. Meira-Góes  
  18th International Workshop on Discrete Event Systems (WODES), Eindhoven, 2026, pp. 151–156

- A paper on data-driven supervisory control  
  In preparation
