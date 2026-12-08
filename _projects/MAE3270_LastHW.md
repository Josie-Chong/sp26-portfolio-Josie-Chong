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
| :--- | :---: |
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

**Hand Calculation Results:**

| Metric | Hand Calculation | Design Requirement | Pass or Fail |
| :--- | :---: | :---: | :---:|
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

Figure 3. Normal stress in the z-direction for the baseline design.

<img src="../../assets/images/Normal-Stress.png" alt="Zoomed in Normal Stress" width="500">

Figure 4. Zoomed in capture of the normal stress in the z-direction for the baseline design at a single node.

**The results are as follows:**

| Metric | ANSYS FEM Result | 
| :--- | :---: |
| **Maximum Normal Stress** | 96.156 ksi |
| **Nominal Bending Stress** | 35.511 ksi | 
| **Load Point Deflection** | 0.4667 in | 

These results corroborate the hand calculation results and confirm that the baseline design fails two requirements.

## 1.3 Questions
**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

| Metric | Hand Calculation | ANSYS FEM Result | Percent Difference |
| :--- | :---: | :---: | :---:|
| **Maximum Normal Stress** | 35.56 ksi | 96.156 ksi | +170% |
| **Nominal Bending Stress** | 35.56 ksi | 35.511 ksi | -0.14% |
| **Load Point Deflection** | 0.421 in | 0.4667 in | +10.9% |

The maximum normal stress anywhere in the ANSYS FEM model **$2.7$ times higher** than the hand-calculated maximum bending stress. However, slightly away from the square drive along the outer edge of the handle, the FEM normal stress is $35.51\text{ksi}$, which matches the analytical beam equation within $0.14\%$. 

They differ at the maximum location because the 1D hand calculation assumes a uniform rectangular cross-section with an idealized rigid support and neglects local geometric discontinuities. In the 3D FEM model, the sharp $90^\circ$ re-entrant corner where the $3/8\text{ n}$ square drive meets the flat handle creates a severe geometric stress concentration, locally amplifying the axial normal stress.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

The FEM load-point deflection ($0.467\text{ in}$) is approximately **$10.9\%$ ($0.046\text{ in}$) higher** than the hand-calculated deflection ($0.421\text{ in}$). 

This difference occurs because the hand calculation models only pure Euler–Bernoulli bending of a cantilever clamped rigidly at the root of the handle. In the 3D ANSYS model, the boundary condition clamps only the upper $0.4\text{in}$ of the square drive (leaving a $0.1\text{in}$ un-clamped neck), allowing the drive itself to twist in torsion and bend/shear under the $600\text{in-lbf}$ torque. This added support compliance—combined with transverse shear deformation in the handle—produces the slightly larger tip deflection.

--- 

# My Design

## Results
lorem ipsum dolor

## Reflection
lorem ipsum dolor

