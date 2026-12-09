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
- [1. The Baseline Design](#1-the-baseline-design)
 - [1.1 Context](#11-context)
 - [1.2 Results](#12-results)
 - [1.3 Questions](#13-questions)
- [2. My Design](#2-my-design)
 - [2.1 Context](#21-context)
 - [2.2 Material Selection](#22-material-selection)
 - [2.3 CAD Model](#23-cad-model)
 - [2.4 Results](#24-results)
 - [2.5 Reflection](#25-reflection)

---

# 1. The Baseline Design
## 1.1 Context
The baseline design is a uniform M42 tool-steel bar with length L = 16in, width h = 0.45in, and thickness b = 0.50in. The user applies a sideways torque $P=\frac{T}{L}$ at the load point shown below. 

<img src="../../assets/images/WrenchSketch.png" alt="Sketch of Wrench" width="600">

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
<img src="../../assets/images/Deformation.png" alt="Total Deformation" width="600">

Figure 2. Total deformation distribution for the baseline design.

**Normal Stress:**
<img src="../../assets/images/Normal-Stress-full.png" alt="Full Normal Stress" width="600">

Figure 3. Normal stress in the z-direction for the baseline design.

<img src="../../assets/images/Normal-Stress.png" alt="Zoomed in Normal Stress" width="600">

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

The maximum normal stress anywhere in the ANSYS FEM model **2.7 times higher** than the hand-calculated maximum bending stress. However, slightly away from the square drive along the outer edge of the handle, the FEM normal stress is 35.51ksi, which matches the analytical beam equation within 0.14%. 

They differ at the maximum location because the 1D hand calculation assumes a uniform rectangular cross-section with an idealized rigid support and neglects local geometric discontinuities. In the 3D FEM model, the sharp $90^\circ$ re-entrant corner where the $3/8\text{ n}$ square drive meets the flat handle creates a severe geometric stress concentration, locally amplifying the axial normal stress.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

The FEM load-point deflection is approximately **10.9% higher** than the hand-calculated deflection. 

This difference occurs because the hand calculation models only pure Euler–Bernoulli bending of a cantilever clamped rigidly at the root of the handle. In the 3D ANSYS model, the boundary condition clamps only the upper $0.4\text{in}$ of the square drive (leaving a $0.1\text{in}$ un-clamped neck), allowing the drive itself to twist in torsion and bend/shear under the $600\text{in-lbf}$ torque. This added support compliance—combined with transverse shear deformation in the handle—produces the slightly larger tip deflection.

--- 

# 2. My Design
## 2.1 Context 
The baseline design was then modified to meet all the requirements. MATLAB was used to iterate the handle dimensions and Granta EduPack Level 3 was used to evaluate alternative materials.

The baseline design failed deflection requirement and fracture toughness requirement. Since the deflection can be written in terms of the stress:

$$
\delta=\frac{2\sigma L^{2}}{3Eh}
$$

We can modify the design to meet requirements in 4 different ways:

- **Find a material with a high strength-to-modulus ratio:** a lower Young's modulus lets the bar bend easily, while high yield and fatigue strengths prevent failure.
- **Find a material with a high fracture toughness:** a high $K_{IC}$ is required to handle operating bending stress
- **Taper the handle width along L:** bending moment drops linearly from 600in-lbf to 0 at the load point, thus there is more deflection and as a result there is also less weight and cost
- **Optimize the cross section aspect ratio:** (b>h) since with small h, deflection increases and with large b, bending stress comes down to a safe level

## 2.2 Material Selection
The material 17-4PH H1025 Stainless Steel was selected. The material's properties from Granta EduPack are shown below: 

| Parameter | Value |
| :--- | :---: |
| Material | 17-4PH H105 Stainless Steel |
| Young's modulus | 29.3 Msi |
| Poisson's ratio | 0.275 |
| Fracture toughness | 90.2 ksi√in |
| Fatigue strength | 65.7 ksi |
| Density | 0.283 lb/in^3 |
| Cost | 3.18 USD/lb |

17-4PH H1025 Stainless Steel provides over six times higher fracture toughness, high yield and fatigue strength, and inherent corrosion resistance without requiring external plating.

## 2.3 CAD Model
A CAD model of the redesigned torque wrench was created with the following new dimensions:

<img src="../../assets/images/WrenchCADDimensions.png" alt="CAD Model Dimensions" width="600">

Figure 5. Dimensions of the CAD model of the redesigned wrench.

**CAD Model:**
<img src="../../assets/images/WrenchCAD.png" alt="CAD Model" width="600">

Figure 6. CAD Model developed in Autodesk Fusion for redesigned torque wrench.

## 2.4 Results
### 2.4.1 Hand Calculations for Redesigned Model
The redesigned wrench was analyzed using a MATLAB script along with the analytical equations from Homeworks 11, 12, and 13. The wrench handle was modeled as a cantilever beam subjected to a lateral force of $P=\frac{600\text{in-lbf}}{24\text{in}}=25\text{lbf}$

**Redesign Parameters:**

| Parameter | Value |
| :--- | :---: |
| Material | 17-4PH Stainless Steel |
| Rated torque | 600 in-lbf |
| Length, L | 24 in |
| Width, h | 0.40 in |
| Thickness, b | 0.65 in |
| Young's modulus | 29.3 Msi |
| Poisson's ratio | 0.275 |
| Ultimate tensile strength | 143 ksi |
| Fracture toughness | 90.2 ksi√in |
| Fatigue strength | 65.7 ksi |
| Assumed crack depth | 0.04 in |

**Hand Calculation Results:**

| Metric | Hand Calculation | Design Requirement | Pass or Fail |
| :--- | :---: | :---: | :---:|
| **Maximum Normal Stress** | 34.62 ksi | N/A | N/A |
| **Load Point Deflection** | 1.134 in | $\ge 1.0\text{ in}$ | Pass |
| **Safety Factor - Strength** | 4.13 | $\ge 2.0$ | Pass |
| **Safety Factor - Fracture** | 6.21 | $\ge 2.0$ | Pass |
| **Safety Factor - Fatigue** | 1.90 | $\ge 1.5$ | Pass |
| **Weight** | 1.82 lb | N/A | N/A |
| **Cost** | $5.80 | N/A | N/A | 

### 2.4.2 FEM Analysis
Using the redesigned CAD geometry and M42 Steel material properties, a static structural analysis was performed through ANSYS Mechanical. A fixed support was created at the wrench head and the force of 37.5lbf was applied to the free end of the wrench handle. The results for total deformation and normal stress in the z-direction at a node near the head were collected. 

**Boundary Conditions and Loads Diagram:**
<img src="../../assets/images/WrenchBC.png" alt="Boundary Conditions and Loading" width="600">

Figure 7. Boundary Conditions and Loading where A is the support on the drive head and B is the 25lbf applied on the end of the wrench handle.

**Total Deformation:**
<img src="../../assets/images/WrenchDeformation.png" alt="Total Deformation" width="600">

Figure 8. Total deformation distribution for the redesign.

**Normal Stress:**
<img src="../../assets/images/WrenchNStress.png" alt="Full Normal Stress" width="600">

Figure 9. Normal stress in the z-direction for the redesign.

<img src="../../assets/images/WrenchNStressZoom.png" alt="Zoomed in Normal Stress" width="600">

Figure 10. Zoomed in capture of the normal stress in the z-direction for the redesign at a single node.

**The results are as follows:**

| Metric | ANSYS FEM Result | 
| :--- | :---: |
| **Maximum Normal Stress** | 75.70 ksi |
| **Nominal Bending Stress** | 35.17 ksi | 
| **Load Point Deflection** | 1.201 in | 

These results confirm that the baseline design pass all the requirements.

### 2.4.3 Weight, Cost, and Sustainability
Based on a total volume of 6.44$\text{ in}^3$ and a density of 0.283$\text{ lb/in}^3$, the redesigned wrench weighs 1.82$\text{ lb}$ and costs <span>$</span>5.80 in raw material which reduces material cost by 7.3% compared to the <span>$</span>6.26 M42 Steel baseline despite its longer lever arm.

**Summary of Sustainability:**

| Factor | Result |
| :--- | :---: |
| Total weight | 1.82 lb |
| Raw material cost | $5.80 | 
| Recyclability | Fully recyclable | 
| Machinability | Fair |
| Corrosion resistance | excellent in fresh water (no plating required) |


## 2.5 Reflection
**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

For commercial production, safety and ergonomics would require chamfering the sharp bar edges, adding an ergonomic non-slip grip at the load point, and including a calibrated deflection scale and socket detent ball so users can safely read applied torque. Environmentally and aesthetically, choosing stainless steel avoids toxic electroplating baths while requiring evaluation of heat-treatment energy, recyclable grip attachment, and a durable bead-blasted or brushed finish with laser-etched markings.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

Fully designing and manufacturing this wrench would require familiarity with governing torque-tool standards for calibration accuracy, overload proof-testing, and fatigue durability. On the engineering side, I would need skills in Geometric Dimensioning and Tolerancing for the 3/8-inch square drive, combined bending-torsion stress analysis, and surface-finish specification to prevent fatigue crack initiation. Finally, bringing the part to production requires Design for Manufacturability, CNC fixturing and toolpath planning for slender bars, heat-treatment distortion control, and activity-based cost modeling.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

If my job depended on it, I would start with primary technical authorities such as studying ASME/ISO standards, Machinery's Handbook for machining feeds and drive tolerances, and ASM Handbooks or MMPDS for verified 17-4 PH fatigue and heat-treatment data. I would also collaborate directly with CNC machinists, heat-treat vendors, and alloy suppliers to understand real-world manufacturing limits and warpage before finalizing tolerances. 

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Lifelong learning is essential because undergraduate coursework teaches fundamental physics on idealized problems, whereas materials, manufacturing processes, simulation tools, and industry standards evolve continuously throughout an engineer's career. Without ongoing learning, an engineer risks designing products that are uncompetitive, difficult to manufacture, or unsafe under real-world conditions. I envision approaching continuous learning through project-driven deep dives into primary standards, hands-on mentorship from senior engineers and machinists, and ongoing skill building through professional societies like ASME and targeted technical certifications.


