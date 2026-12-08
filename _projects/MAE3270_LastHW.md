---
layout: project
title: "Mechanics of Materials Design Project"
description: Project Overlook
technologies: [CAD, Ansys, FEM Analysis]
image: /assets/images/Gears.png
---

# Project Context
This assignment pulls together several topics such as materials selection, fracture, fatigue, stress analysis and finite element analysis. We had to design a non-ratcheting, 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf.

---

## Contents
- [The Baseline Design](#the-baseline-design)
- [My Design](#my-design)

---

# 1. The Baseline Design
## 1.1 Context
The baseline design is a uniform M42 tool-steel bar with length L = 16in, width h = 0.45in, and thickness b = 0.50in. The user applies a sideways torque $P=\frac{T}{L}$ at the load point shown below. 

<img src="../../assets/images/WrenchSketch.png" alt="Sketch of Wrench" width="500">

Figure 1. Sketch of torque wrench and applied torque from MAE 3270, Fall 2026, Last HW, Design Project.

## 1.2 Results
### 1.2.1 Hand Calculations
The baseline design was analyzed using a MATLAB script along with the analytical equations from Homeworks 11, 12, and 13. The wrench handle was modeled as a cantilever beam subjected to a lateral force of $P=\frac{600\text{in-lbf}}{16\text{in}}=37.5\text{lbf}$

**Baseline Design Parameters:**

| Parameter | Value |
| :--- | ---: |
| Material | M42 Steel |
| Rated torque | 600 in-lbf |
| Length, L | 16 in |
| Width, h | 0.45 in |
| Thickness, b | 0.50 in |
| Young's modulus | 32 Msi |
| Ultimate tensile strength | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength | 150 ksi |
| Assumed crack depth | 0.04 in |

| Student | Task / Role |
| :--- | :--- |
| **Constance Argenson** | Feedback Control |
| **Josie Chong** | Open-Loop Analysis |
| **Lisa Iizuka** | System Modeling |
| **Olivia Polsky** | Disturbance Rejection |

**Hand Calculation Results:**

| Metric | Hand Calculation | Design Requirement | Pass or Fail |
| :--- | :---: | :---: | ---:|
| **Maximum Normal Stress** | 35.56 ksi | N/A | N/A |
| **Load Point Deflection** | 0.421 in | $\ge 1.0\text{ in}$ | Fail |
| **Safety Factor - Strength** | 10.41 | $\ge 2.0$ | Pass |
| **Safety Factor - Fracture** | 1.02 | $\ge 2.0$ | Fail |
| **Safety Factor - Fatigue** | 4.22 | $\ge 1.5$ | Pass |
| **Weight** | 1.04 lb | N/A | N/A |
| **Cost** | $6.26 | N/A | N/A | 

**The baseline design fails two metrics**, it is too stiff and too brittle. 

### 1.2.2 FEM Analysis
Using baseline design CAD geometry and M42 Steel material properties, a static structural analysis was performed through ANSYS Mechanical. A fixed support was created at the wrench head and the force of 37.5lbf was applied to the free end of the wrench handle. The results for total deformation and normal stress in the z-direction at a node near the head were collected. 

**Total Deformation:**
<img src="../../assets/images/Deformation.png" alt="Total Deformation" width="500">

Figure 2. Total deformation distribution for the baseline design

**Normal Stress:**
<img src="../../assets/images/Normal-Stress-full.png" alt="Full Normal Stress" width="500">

Figure 3. Normal stress in the z-direction for the baseline design

<img src="../../assets/images/Normal-Stress.png" alt="Zoomed in Normal Stress" width="500">

Figure 4. Zoomed in capture of the normal stress in the z-direction for the baseline design

The results are as follows:


## Questions
**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

--- 

# My Design

## Results
lorem ipsum dolor

## Reflection
lorem ipsum dolor

