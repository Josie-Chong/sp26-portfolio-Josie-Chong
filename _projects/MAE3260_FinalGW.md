---
layout: project
title: "Pitch Perfect: Keeping an Aircraft in Control"
description: Project Overlook
technologies: [System Analysis, System Modeling]
image: /assets/images/Gears.png
mathjax: true
---

# Pitch Perfect: Keeping an Aircraft in Control ⭐

**Topic of Interest:** Aircraft Pitch Dynamics and Control  
**Course:** MAE 3260 — System Dynamics and Control (Cornell University)  

| Student | Task / Role |
| :--- | :--- |
| **Constance Argenson** | Feedback Control |
| **Josie Chong** | Open-Loop Analysis |
| **Lisa Iizuka** | System Modeling |
| **Olivia Polsky** | Disturbance Rejection |

---

## Abstract
This project investigates aircraft pitch dynamics and the effects of feedback control on system performance. Using a simplified second-order linear model, we derive the governing differential equations, state-space representation, and transfer function. We analyze open-loop stability, transient response, and frequency response before examining proportional and proportional-derivative control strategies. We also investigate how feedback control improves disturbance rejection, demonstrating how system dynamics and control theory predict and regulate aircraft pitch motion.

---

## Table of Contents
1. [Concepts and Skills Applied](#concepts-and-skills-applied)
2. [System Modeling](#system-modeling)
3. [Open-Loop Analysis](#open-loop-analysis)
4. [Feedback Control Design](#feedback-control-design)
5. [Disturbance Rejection](#disturbance-rejection)
6. [Conclusion](#conclusion)
7. [References](#references)

---

## Concepts and Skills Applied
* Ordinary Differential Equations (ODEs) & System Linearization
* State-Space Representation & Transfer Functions
* Characteristic Equations & Pole Stability Analysis
* Second-Order Transient Response (Rise Time, Settling Time, Overshoot)
* Natural Frequency, Damping Ratio, & Frequency Response
* Block Diagrams, Proportional (P) Control, & Proportional-Derivative (PD) Control
* Steady-State Response, Tracking Error, & Disturbance Rejection

---

## System Modeling

### System Variables and Parameters
Unless otherwise specified, dynamic variables represent small perturbations from the steady, trimmed flight condition.

| Variable / Parameter | Description | Units |
| :--- | :--- | :--- |
| θ | Aircraft pitch angle | rad |
| δ<sub>e</sub> | Elevator deflection angle (**Input**, *u(t)*) | rad |
| *q* | Pitch angular velocity (θ̇) | rad/s |
| α | Angle of attack | rad |
| *I*<sub>yy</sub> | Mass moment of inertia about the pitch axis | kg·m² |
| *M* | Net pitching moment about the center of gravity (CG) | N·m |
| *M*<sub>α</sub> | Pitching moment derivative with respect to angle of attack | N·m/rad |
| *M*<sub>q</sub> | Pitching moment derivative with respect to pitch rate | N·m·s/rad |
| *M*<sub>δe</sub> | Pitching moment derivative with respect to elevator deflection | N·m/rad |

* **System Input:** Elevator deflection angle → *u(t)* = δ<sub>e</sub>*(t)*
* **System Output:** Aircraft pitch angle → *y(t)* = θ*(t)*

### Modeling Assumptions
* The aircraft is modeled as a rigid body with constant mass and moment of inertia.
* Only longitudinal motion is considered; roll and yaw are neglected.
* The aircraft operates near a steady, trimmed flight condition with approximately constant forward airspeed, allowing small-perturbation linearization.
* Elevator actuator dynamics are neglected.
* Flight-path angle perturbation is negligible (Δγ ≈ 0), allowing angle-of-attack perturbation to be approximated by pitch angle perturbation (α ≈ θ).

### Governing Differential Equations
Starting from Newton's second law for rotational motion about the CG:

> **∑ *M*<sub>CG</sub> = *I*<sub>yy</sub> θ̈**

Substituting pitch angular velocity *q* = θ̇ and the linearized aerodynamic pitching moment *M* = *M*<sub>α</sub> α + *M*<sub>q</sub> *q* + *M*<sub>δe</sub> δ<sub>e</sub>:

> ***I*<sub>yy</sub> *q̇* = *M*<sub>α</sub> α + *M*<sub>q</sub> *q* + *M*<sub>δe</sub> δ<sub>e</sub>**

Applying the constant flight-path angle approximation (α ≈ θ) yields the simplified first-order coupled equations:

> **θ̇ = *q***  
> ***q̇* = (*M*<sub>α</sub> / *I*<sub>yy</sub>) θ + (*M*<sub>q</sub> / *I*<sub>yy</sub>) *q* + (*M*<sub>δe</sub> / *I*<sub>yy</sub>) δ<sub>e</sub>**

### State-Space Representation
Defining the state vector as **x** = [θ, *q*]<sup>T</sup>, the standard linear state-space equations **ẋ** = *A***x** + *Bu* and *y* = *C***x** + *Du* are given by:

```text
    [   0          1    ]          [     0     ]
A = [                   ]      B = [           ]
    [ M_α/I_yy  M_q/I_yy]          [ M_δe/I_yy ]

C = [ 1   0 ]                  D = 0
```

* *C* extracts the pitch angle θ from the state vector.
* *D* = 0 because an elevator deflection produces a pitching moment (angular acceleration) rather than an instantaneous change in pitch angle.

---

## Open-Loop Analysis

### Open-Loop Transfer Function
Taking the Laplace transform of the governing second-order ODE with zero initial conditions (or evaluating *P(s)* = *C*(*sI* − *A*)<sup>−1</sup>*B* + *D*) gives the open-loop plant transfer function:

> ***P(s)* = Θ*(s)* / Δ<sub>e</sub>*(s)* = (*M*<sub>δe</sub> / *I*<sub>yy</sub>) / [ *s*² − (*M*<sub>q</sub> / *I*<sub>yy</sub>)*s* − (*M*<sub>α</sub> / *I*<sub>yy</sub>) ]**

Comparing this to the canonical second-order form *K*ω<sub>n</sub>² / (*s*² + 2ζω<sub>n</sub>*s* + ω<sub>n</sub>²) yields the characteristic system parameters:

* **Natural Frequency:** ω<sub>n</sub> = √(−*M*<sub>α</sub> / *I*<sub>yy</sub>)
* **Damping Ratio:** ζ = −*M*<sub>q</sub> / [ 2√(−*I*<sub>yy</sub> *M*<sub>α</sub>) ]
* **DC Gain:** *K* = −*M*<sub>δe</sub> / *M*<sub>α</sub>

### Parameter Characterization & Sign Convention
For a conventional, statically stable fixed-wing aircraft in steady cruise:
* ***I*<sub>yy</sub> > 0:** Resists angular acceleration; higher pitch inertia slows down the pitch response.
* ***M*<sub>α</sub> < 0:** Ensures static longitudinal stability; a nose-up angle-of-attack perturbation generates a restoring nose-down pitching moment.
* ***M*<sub>q</sub> < 0:** Provides aerodynamic pitch damping by opposing pitch angular velocity.
* ***M*<sub>δe</sub> < 0:** Under standard aerospace convention, a positive (trailing-edge down) elevator deflection generates a negative (nose-down) pitching moment.

### Open-Loop Stability Analysis
The open-loop poles are the roots of the characteristic polynomial *s*² − (*M*<sub>q</sub> / *I*<sub>yy</sub>)*s* − (*M*<sub>α</sub> / *I*<sub>yy</sub>) = 0:

> ***s* = (*M*<sub>q</sub> / 2*I*<sub>yy</sub>) ± √[ (*M*<sub>q</sub> / 2*I*<sub>yy</sub>)² + (*M*<sub>α</sub> / *I*<sub>yy</sub>) ]**

Because *I*<sub>yy</sub> > 0, *M*<sub>q</sub> < 0, and *M*<sub>α</sub> < 0, both polynomial coefficients −*M*<sub>q</sub> / *I*<sub>yy</sub> and −*M*<sub>α</sub> / *I*<sub>yy</sub> are strictly positive. Therefore, all poles lie in the open left-half complex plane (LHP), and the open-loop system is **asymptotically stable**.

### Step, Transient, & Frequency Response
For a step elevator input δ<sub>e</sub>*(t)* = δ<sub>e,0</sub> *u(t)* in the underdamped regime (0 < ζ < 1), the time-domain pitch response is a damped sinusoid:

> **θ*(t)* = *K* δ<sub>e,0</sub> [ 1 − (1 / √(1 − ζ²)) *e*<sup>−ζω<sub>n</sub>*t*</sup> sin(ω<sub>d</sub>*t* + arccos ζ) ]**  
> where **ω<sub>d</sub> = √[ −(*M*<sub>α</sub> / *I*<sub>yy</sub>) − (*M*<sub>q</sub> / 2*I*<sub>yy</sub>)² ]**

* **Steady-State Response:** Applying the Final Value Theorem to Θ*(s)* = *P(s)*(δ<sub>e,0</sub> / *s*) produces a finite steady-state pitch angle proportional to the DC gain:
  > **Θ<sub>ss</sub> = lim<sub>*s*→0</sub> *s* · *P(s)*(δ<sub>e,0</sub> / *s*) = *K* δ<sub>e,0</sub> = (−*M*<sub>δe</sub> / *M*<sub>α</sub>) δ<sub>e,0</sub>**
* **Frequency Response (*P(jω)*):** Exhibits a flat low-frequency magnitude of |*M*<sub>δe</sub> / *M*<sub>α</sub>| with a −180° phase shift (due to *M*<sub>δe</sub> < 0), and displays a resonant peak near ω<sub>n</sub> when lightly damped (ζ ≲ 0.1).

#### Transient Performance Metrics (Underdamped Regime)
* **Rise Time (*t*<sub>r</sub>):** *t*<sub>r</sub> ≈ 1.8 / ω<sub>n</sub> = 1.8√(−*I*<sub>yy</sub> / *M*<sub>α</sub>)  
  *Higher pitch stiffness |*M*<sub>α</sub>| or lower inertia *I*<sub>yy</sub> yields a faster initial response.*
* **Settling Time (*t*<sub>s</sub>):** *t*<sub>s</sub> ≈ 5 / (ζω<sub>n</sub>) = −10*I*<sub>yy</sub> / *M*<sub>q</sub>  
  *Depends exclusively on pitch damping *M*<sub>q</sub> and inertia *I*<sub>yy</sub>, independent of *M*<sub>α</sub>.*
* **Maximum Overshoot (*M*<sub>p</sub>):** *M*<sub>p</sub> = *e*<sup>−πζ / √(1 − ζ²)</sup> = exp[ π*M*<sub>q</sub> / √(−4*I*<sub>yy</sub>*M*<sub>α</sub> − *M*<sub>q</sub>²) ]  
  *Increasing damping |*M*<sub>q</sub>| reduces overshoot, whereas increasing stiffness |*M*<sub>α</sub>| without increasing ζ increases overshoot.*

---

## Feedback Control Design

To improve reference tracking, transient performance, and disturbance rejection, we implement a **Proportional-Derivative (PD)** control architecture:
* **Outer Loop:** Compares measured pitch angle θ against the reference θ<sub>ref</sub> (*e* = θ<sub>ref</sub> − θ).
* **Inner Loop:** Feeds back pitch angular velocity *q* (via rate gyro) to provide synthetic damping.

### Control Law & Closed-Loop Transfer Function
> **δ<sub>e</sub> = *K*<sub>p</sub>(θ<sub>ref</sub> − θ) − *K*<sub>d</sub> *q***

Rewriting the open-loop plant as *P(s)* = *b* / (*s*² + *a*<sub>1</sub>*s* + *a*<sub>0</sub>), where *a*<sub>0</sub> = −*M*<sub>α</sub> / *I*<sub>yy</sub>, *a*<sub>1</sub> = −*M*<sub>q</sub> / *I*<sub>yy</sub>, and *b* = *M*<sub>δe</sub> / *I*<sub>yy</sub>, the closed-loop transfer function is:

> ***T(s)* = Θ*(s)* / Θ<sub>ref</sub>*(s)* = *bK*<sub>p</sub> / [ *s*² + (*a*<sub>1</sub> + *bK*<sub>d</sub>)*s* + (*a*<sub>0</sub> + *bK*<sub>p</sub>) ]**

*(Note: Because *b* < 0 under the chosen elevator sign convention, negative controller gains *K*<sub>p</sub> < 0 and *K*<sub>d</sub> < 0 are selected so that *bK*<sub>p</sub> > 0 and *bK*<sub>d</sub> > 0, increasing effective stiffness and damping.)*

### Steady-State Tracking Error
For a constant reference input and zero disturbance, assuming closed-loop stability:

> ***T*(0) = *bK*<sub>p</sub> / (*a*<sub>0</sub> + *bK*<sub>p</sub>)**  
> ***e*<sub>ss</sub> = 1 − *T*(0) = *a*<sub>0</sub> / (*a*<sub>0</sub> + *bK*<sub>p</sub>) = 1 / [ 1 + (*bK*<sub>p</sub> / *a*<sub>0</sub>) ]**

Increasing *bK*<sub>p</sub> reduces steady-state tracking error, though PD control alone cannot eliminate it completely.

### Proportional Control (*K*<sub>d</sub> = 0)
* **Characteristic Equation:** *s*² + *a*<sub>1</sub>*s* + (*a*<sub>0</sub> + *bK*<sub>p</sub>) = 0
* **Natural Frequency:** ω<sub>n</sub> = √(*a*<sub>0</sub> + *bK*<sub>p</sub>)
* **Damping Ratio:** ζ = *a*<sub>1</sub> / [ 2√(*a*<sub>0</sub> + *bK*<sub>p</sub>) ]
* **Stability Conditions:** *a*<sub>1</sub> > 0  and  *a*<sub>0</sub> + *bK*<sub>p</sub> > 0

Proportional control increases effective pitch stiffness and reduces steady-state tracking error when *bK*<sub>p</sub> increases. However, it does not directly increase damping, so greater proportional action may increase overshoot.

### Proportional-Derivative (PD) Control
* **Characteristic Equation:** *s*² + (*a*<sub>1</sub> + *bK*<sub>d</sub>)*s* + (*a*<sub>0</sub> + *bK*<sub>p</sub>) = 0
* **Natural Frequency:** ω<sub>n</sub> = √(*a*<sub>0</sub> + *bK*<sub>p</sub>)
* **Damping Ratio:** ζ = (*a*<sub>1</sub> + *bK*<sub>d</sub>) / [ 2√(*a*<sub>0</sub> + *bK*<sub>p</sub>) ]
* **Stability Conditions:** *a*<sub>1</sub> + *bK*<sub>d</sub> > 0  and  *a*<sub>0</sub> + *bK*<sub>p</sub> > 0

Unlike proportional control alone, PD control allows independent adjustment of both effective stiffness and damping. Appropriate gain selection reduces overshoot, improves settling time, and decreases steady-state tracking error through proportional action.

---

## Disturbance Rejection

This section evaluates how well the aircraft maintains its trimmed pitch angle when subjected to an external gust, showing that an open-loop aircraft cannot reject steady disturbances. The disturbance *d* is modeled as a constant extra elevator deflection (*d* = 0.02 rad step switching on at *t* = 0) added at the plant input, with θ<sub>ref</sub> = 0 so that all pitch motion results purely from the disturbance.

### Closed-Loop Disturbance Dynamics
With a PD controller regulating pitch angle and pitch rate, the governing closed-loop differential equation under disturbance *d* is:

> **θ̈ + (*a*<sub>1</sub> + *bK*<sub>d</sub>)θ̇ + (*a*<sub>0</sub> + *bK*<sub>p</sub>)θ = *bd***

Applying the Final Value Theorem gives the steady-state pitch offset:

> **θ<sub>ss</sub> = *bd* / (*a*<sub>0</sub> + *bK*<sub>p</sub>)**

* **Effect of *K*<sub>p</sub>:** Feedback divides the steady-state offset by a factor of 1 + (*bK*<sub>p</sub> / *a*<sub>0</sub>), meaning a larger *bK*<sub>p</sub> produces a smaller pitch offset.
* **Effect of *K*<sub>d</sub>:** Derivative action shapes the transient recovery but does not alter θ<sub>ss</sub> because the derivative term (θ̇) goes to zero at steady state.
* **Limitation:** A PD controller reduces the disturbance-induced offset, but cannot eliminate it completely without integral action.

---

## Conclusion
Through this project, we modeled aircraft pitch dynamics as a second-order linear system and investigated its response under different control strategies. Open-loop analysis demonstrated that the simplified system is asymptotically stable under standard aerodynamic parameter conditions. Proportional control improves reference tracking, while proportional-derivative control provides additional flexibility in tuning damping and transient response. Feedback control also attenuates the steady-state effects of external disturbances. Although the linearized model neglects higher-order aircraft dynamics, it clearly demonstrates how system dynamics and feedback control apply to regulating aircraft motion.

---

## References
1. Cornell University MAE 5070 — [Dynamic Stability PDF](https://cornell.edu) & [Lecture Notes](https://cornell.edu)
2. University of Michigan Control Tutorials for MATLAB & Simulink (CTMS) — [Aircraft Pitch: System Modeling](https://umich.edu) & [Control PID](https://umich.edu)
3. Cornell University MAE 3260 Lecture Notes
