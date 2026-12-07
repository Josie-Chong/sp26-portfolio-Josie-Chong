
---
layout: project
title: "Pitch Perfect: Keeping an Aircraft in Control"
image: /assets/images/Gears.png
imagealt: "Aircraft pitch dynamics and control system diagram"
technologies:[System Analysis, System Modeling]
---

## Project Overview

**Course:** MAE 3260 – System Dynamics  
**Project Type:** Team Engineering Project  
**Topic:** Aircraft Pitch Dynamics and Control

This project investigated aircraft pitch dynamics and how feedback control can be used to regulate aircraft motion. Working with a simplified second-order linear model, our team derived the governing differential equations, state-space representation, and transfer function of an aircraft's longitudinal pitch dynamics.

We analyzed the system's open-loop stability, transient response, and frequency response before examining how proportional (P) and proportional-derivative (PD) controllers affect system performance. We also investigated the ability of feedback control to reject external disturbances and maintain a desired pitch angle.

The project applied system dynamics and control theory to an aerospace engineering application, demonstrating how mathematical models can be used to predict and regulate aircraft behavior.

## My Contributions: Open-Loop Analysis

My primary responsibility was the **open-loop analysis** of the aircraft pitch model. Using the governing equations developed in the system modeling section, I derived the open-loop transfer function relating elevator deflection to aircraft pitch angle.

I examined the system's stability and dynamic behavior using characteristic equations and pole analysis, evaluating how aircraft parameters influence its response.

Key areas of my work included:

- **Transfer Function Derivation:** Converted the governing differential equations into the Laplace domain to obtain the open-loop transfer function.
- **Stability Analysis:** Evaluated the characteristic polynomial and system poles to determine open-loop stability under the assumed aircraft parameter conditions.
- **Transient Response:** Investigated rise time, settling time, and maximum overshoot, relating these performance characteristics to natural frequency and damping ratio.
- **Frequency Response:** Examined the system's behavior across different input frequencies, including its response near the natural frequency.
- **Steady-State Analysis:** Determined the steady-state pitch angle resulting from a step elevator input and evaluated the system's DC gain.

## System Modeling

The aircraft was modeled as a rigid body undergoing longitudinal motion near a steady, trimmed flight condition. Roll and yaw were neglected, and small perturbations allowed the nonlinear aircraft dynamics to be approximated as a linear system.

The system used:

- **Input:** Elevator deflection angle, $\delta_e(t)$
- **Output:** Aircraft pitch angle, $\theta(t)$
- **State Variables:** Pitch angle, $\theta$, and pitch angular velocity, $q$

Using rotational Newton's second law and a linearized pitching moment equation, we established the governing dynamics:

$$
\dot{\theta}=q
$$

$$
\dot{q}=
\frac{M_\alpha}{I_{yy}}\theta+
\frac{M_q}{I_{yy}}q+
\frac{M_{\delta_e}}{I_{yy}}\delta_e
$$

These equations provided the foundation for the state-space representation and subsequent open-loop and closed-loop analyses.

## Open-Loop Dynamics

The open-loop transfer function was derived to describe the relationship between elevator deflection and aircraft pitch angle:

$$
P(s)=\frac{\Theta(s)}{\Delta_e(s)}
$$

$$
P(s)=
\frac{M_{\delta_e}/I_{yy}}
{s^2-(M_q/I_{yy})s-(M_\alpha/I_{yy})}
$$

For a conventionally statically stable aircraft, the assumed parameter conditions were:

- $I_{yy}>0$: Positive pitch moment of inertia.
- $M_\alpha<0$: Restoring pitching moment associated with angle of attack.
- $M_q<0$: Pitch damping that opposes angular velocity.

Under these conditions, both characteristic polynomial coefficients are positive, placing the system poles in the left half of the complex plane. Therefore, the simplified open-loop system is asymptotically stable.

## Dynamic Response

I examined how the aircraft responds to a step elevator input and how its dynamic characteristics depend on the physical parameters of the system.

The analysis focused on three primary transient response metrics:

- **Rise Time:** How quickly the aircraft initially responds to an elevator input.
- **Settling Time:** How long the aircraft takes to settle near its steady-state pitch angle.
- **Maximum Overshoot:** How far the pitch response exceeds its final value during the transient.

I also examined the frequency response, particularly the behavior near the system's natural frequency, where lightly damped systems can exhibit a resonant peak.

This analysis demonstrated the relationship between aircraft inertia, pitching moment derivatives, damping ratio, and overall dynamic performance.

## Engineering Concepts Applied

This project brought together several core concepts from MAE 3260:

- Ordinary Differential Equations
- System Modeling and Linearization
- State-Space Representation
- Laplace Transforms
- Transfer Functions
- Characteristic Equations and Pole Analysis
- Second-Order System Dynamics
- Open-Loop and Closed-Loop Stability
- Transient and Frequency Response
- Natural Frequency and Damping Ratio
- Proportional and Proportional-Derivative Control
- Steady-State Error and Disturbance Rejection

## Project Takeaways

This project strengthened my understanding of how mathematical models can be used to analyze real engineering systems, particularly in aerospace applications. I gained experience translating physical dynamics into differential equations and transfer functions, then using pole analysis and response characteristics to evaluate system behavior.

Most importantly, the project demonstrated how open-loop system analysis provides the foundation for designing feedback controllers that improve aircraft tracking, damping, and disturbance rejection.

