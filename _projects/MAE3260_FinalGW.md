---
layout: project
title: "Pitch Perfect: Keeping an Aircraft in Control"
description: Project Overlook
technologies: [System Analysis, System Modeling]
image: /assets/images/Gears.png
---
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']],
      displayMath: [['$$', '$$'], ['\\[', '\\]']]
    }
  };
</script>
<script id="MathJax-script" async src="https://jsdelivr.net"></script>

This sentence uses `$` delimiters to show math inline: $\sqrt{3x-1}+(1+x)^2$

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

<img src="../../assets/images/Aircraft.png" alt="Parts Diagram" width="500">

### System Variables and Parameters
Unless otherwise specified, dynamic variables represent small perturbations from the steady, trimmed flight condition.

| Variable / Parameter | Description | Units |
| :--- | :--- | :--- |
| $\theta$ | Aircraft pitch angle | $\text{rad}$ |
| $\delta_e$ | Elevator deflection angle (**Input**, $u(t)$) | $\text{rad}$ |
| $q$ | Pitch angular velocity ($\dot{\theta}$) | $\text{rad/s}$ |
| $\alpha$ | Angle of attack | $\text{rad}$ |
| $I_{yy}$ | Mass moment of inertia about the pitch axis | $\text{kg}\cdot\text{m}^2$ |
| $M$ | Net pitching moment about the center of gravity (CG) | $\text{N}\cdot\text{m}$ |
| $M_\alpha$ | Pitching moment derivative with respect to angle of attack | $\text{N}\cdot\text{m/rad}$ |
| $M_q$ | Pitching moment derivative with respect to pitch rate | $\text{N}\cdot\text{m}\cdot\text{s/rad}$ |
| $M_{\delta_e}$ | Pitching moment derivative with respect to elevator deflection | $\text{N}\cdot\text{m/rad}$ |

* **System Input:** Elevator deflection angle $\rightarrow u(t) = \delta_e(t)$
* **System Output:** Aircraft pitch angle $\rightarrow y(t) = \theta(t)$

### Modeling Assumptions
* The aircraft is modeled as a rigid body with constant mass and moment of inertia.
* Only longitudinal motion is considered; roll and yaw are neglected.
* The aircraft operates near a steady, trimmed flight condition with approximately constant forward airspeed, allowing small-perturbation linearization.
* Elevator actuator dynamics are neglected.
* Flight-path angle perturbation is negligible ($\Delta\gamma \approx 0$), allowing angle-of-attack perturbation to be approximated by pitch angle perturbation ($\alpha \approx \theta$).

### Governing Differential Equations
Starting from Newton's second law for rotational motion about the CG:

$$\sum M_{CG} = I_{yy}\ddot{\theta}$$

Substituting pitch angular velocity $q = \dot{\theta}$ and the linearized aerodynamic pitching moment $M = M_\alpha \alpha + M_q q + M_{\delta_e} \delta_e$:

$$I_{yy}\dot{q} = M_\alpha \alpha + M_q q + M_{\delta_e} \delta_e$$

Applying the constant flight-path angle approximation ($\alpha \approx \theta$) yields the simplified first-order coupled equations:

$$\dot{\theta} = q$$

$$\dot{q} = \frac{M_\alpha}{I_{yy}}\theta + \frac{M_q}{I_{yy}}q + \frac{M_{\delta_e}}{I_{yy}}\delta_e$$

### State-Space Representation
Defining the state vector as $\mathbf{x} = \begin{bmatrix} \theta \\ q \end{bmatrix}$, the standard linear state-space equations $\dot{\mathbf{x}} = A\mathbf{x} + Bu$ and $y = C\mathbf{x} + Du$ are given by:

$$A = \begin{bmatrix} 0 & 1 \\ \frac{M_\alpha}{I_{yy}} & \frac{M_q}{I_{yy}} \end{bmatrix}, \quad B = \begin{bmatrix} 0 \\ \frac{M_{\delta_e}}{I_{yy}} \end{bmatrix}, \quad C = \begin{bmatrix} 1 & 0 \end{bmatrix}, \quad D = 0$$

* $C$ extracts the pitch angle $\theta$ from the state vector.
* $D = 0$ because an elevator deflection produces a pitching moment (angular acceleration) rather than an instantaneous change in pitch angle.

---

## Open-Loop Analysis

### Open-Loop Transfer Function
Taking the Laplace transform of the governing second-order ODE $\ddot{\theta} = \frac{M_\alpha}{I_{yy}}\theta + \frac{M_q}{I_{yy}}\dot{\theta} + \frac{M_{\delta_e}}{I_{yy}}\delta_e$ with zero initial conditions (or evaluating $P(s) = C(sI - A)^{-1}B + D$) gives the open-loop plant transfer function:

$$P(s) = \frac{\Theta(s)}{\Delta_e(s)} = \frac{M_{\delta_e}/I_{yy}}{s^2 - \left(\frac{M_q}{I_{yy}}\right)s - \left(\frac{M_\alpha}{I_{yy}}\right)}$$

Comparing this to the canonical second-order form $\frac{K\omega_n^2}{s^2 + 2\zeta\omega_n s + \omega_n^2}$ yields the characteristic system parameters:

$$\omega_n = \sqrt{-\frac{M_\alpha}{I_{yy}}}, \qquad \zeta = \frac{-M_q}{2\sqrt{-I_{yy}M_\alpha}}, \qquad K = -\frac{M_{\delta_e}}{M_\alpha}$$

### Parameter Characterization & Sign Convention
For a conventional, statically stable fixed-wing aircraft in steady cruise:
* **$I_{yy} > 0$:** Resists angular acceleration; higher pitch inertia slows down the pitch response.
* **$M_\alpha < 0$:** Ensures static longitudinal stability; a nose-up angle-of-attack perturbation generates a restoring nose-down pitching moment.
* **$M_q < 0$:** Provides aerodynamic pitch damping by opposing pitch angular velocity.
* **$M_{\delta_e} < 0$:** Under standard aerospace convention, a positive (trailing-edge down) elevator deflection generates a negative (nose-down) pitching moment.

### Open-Loop Stability Analysis
The open-loop poles are the roots of the characteristic polynomial $s^2 - \left(\frac{M_q}{I_{yy}}\right)s - \left(\frac{M_\alpha}{I_{yy}}\right) = 0$:

$$s = \frac{M_q}{2I_{yy}} \pm \sqrt{\left(\frac{M_q}{2I_{yy}}\right)^2 + \frac{M_\alpha}{I_{yy}}}$$

Because $I_{yy} > 0$, $M_q < 0$, and $M_\alpha < 0$, both polynomial coefficients $-\frac{M_q}{I_{yy}}$ and $-\frac{M_\alpha}{I_{yy}}$ are strictly positive. Therefore, all poles lie in the open left-half complex plane (LHP), and the open-loop system is **asymptotically stable**.

### Step, Transient, & Frequency Response
For a step elevator input $\delta_e(t) = \delta_{e,0}u(t)$ in the underdamped regime ($0 < \zeta < 1$), the time-domain pitch response is a damped sinusoid:

$$\theta(t) = K\delta_{e,0}\left[1 - \frac{1}{\sqrt{1-\zeta^2}}e^{-\zeta\omega_n t}\sin(\omega_d t + \arccos\zeta)\right], \quad \text{where } \omega_d = \sqrt{-\frac{M_\alpha}{I_{yy}} - \left(\frac{M_q}{2I_{yy}}\right)^2}$$

* **Steady-State Response:** Applying the Final Value Theorem to $\Theta(s) = P(s)\frac{\delta_{e,0}}{s}$ produces a finite steady-state pitch angle proportional to the DC gain:
  $$\Theta_{ss} = \lim_{s \to 0} s \cdot P(s)\frac{\delta_{e,0}}{s} = K\delta_{e,0} = \left(-\frac{M_{\delta_e}}{M_\alpha}\right)\delta_{e,0}$$
* **Frequency Response ($P(j\omega)$):** Exhibits a flat low-frequency magnitude of $\left|\frac{M_{\delta_e}}{M_\alpha}\right|$ with a $-180^\circ$ phase shift (due to $M_{\delta_e} < 0$), and displays a resonant peak near $\omega_n$ when lightly damped ($\zeta \lesssim 0.1$).

#### Transient Performance Metrics (Underdamped Regime)
* **Rise Time ($t_r$):**
  $$t_r \approx \frac{1.8}{\omega_n} = 1.8\sqrt{-\frac{I_{yy}}{M_\alpha}}$$
  *Higher pitch stiffness $|M_\alpha|$ or lower inertia $I_{yy}$ yields a faster initial response.*
* **Settling Time ($t_s$):**
  $$t_s \approx \frac{5}{\zeta\omega_n} = -\frac{10I_{yy}}{M_q}$$
  *Depends exclusively on pitch damping $M_q$ and inertia $I_{yy}$, independent of $M_\alpha$.*
* **Maximum Overshoot ($M_p$):**
  $$M_p = e^{-\frac{\pi\zeta}{\sqrt{1-\zeta^2}}} = \exp\left(\frac{\pi M_q}{\sqrt{-4I_{yy}M_\alpha - M_q^2}}\right)$$
  *Increasing damping $|M_q|$ reduces overshoot, whereas increasing stiffness $|M_\alpha|$ without increasing $\zeta$ increases overshoot.*

---

## Feedback Control Design

To improve reference tracking, transient performance, and disturbance rejection, we implement a **Proportional-Derivative (PD)** control architecture:
* **Outer Loop:** Compares measured pitch angle $\theta$ against the reference $\theta_{\text{ref}}$ ($e = \theta_{\text{ref}} - \theta$).
* **Inner Loop:** Feeds back pitch angular velocity $q$ (via rate gyro) to provide synthetic damping.

### Control Law & Closed-Loop Transfer Function
$$\delta_e = K_p(\theta_{\text{ref}} - \theta) - K_d q$$

Rewriting the open-loop plant as $P(s) = \frac{b}{s^2 + a_1 s + a_0}$, where $a_0 = -\frac{M_\alpha}{I_{yy}}$, $a_1 = -\frac{M_q}{I_{yy}}$, and $b = \frac{M_{\delta_e}}{I_{yy}}$, the closed-loop transfer function is:

$$T(s) = \frac{\Theta(s)}{\Theta_{\text{ref}}(s)} = \frac{bK_p}{s^2 + (a_1 + bK_d)s + (a_0 + bK_p)}$$

### Steady-State Tracking Error
For a constant reference input and zero disturbance, assuming closed-loop stability:

$$T(0) = \frac{bK_p}{a_0 + bK_p}$$

$$e_{ss} = 1 - T(0) = \frac{a_0}{a_0 + bK_p} = \frac{1}{1 + \frac{bK_p}{a_0}}$$

Increasing $bK_p$ reduces steady-state tracking error, though PD control alone cannot eliminate it completely.

### Proportional Control ($K_d = 0$)
* **Characteristic Equation:**
  $$s^2 + a_1 s + (a_0 + bK_p) = 0$$
* **Natural Frequency and Damping Ratio:**
  $$\omega_n = \sqrt{a_0 + bK_p}, \qquad \zeta = \frac{a_1}{2\sqrt{a_0 + bK_p}}$$
* **Stability Conditions:**
  $$a_1 > 0, \qquad a_0 + bK_p > 0$$

Proportional control increases effective pitch stiffness and reduces steady-state tracking error when $bK_p$ increases. However, it does not directly increase damping, so greater proportional action may increase overshoot.

### Proportional-Derivative (PD) Control
* **Characteristic Equation:**
  $$s^2 + (a_1 + bK_d)s + (a_0 + bK_p) = 0$$
* **Natural Frequency and Damping Ratio:**
  $$\omega_n = \sqrt{a_0 + bK_p}, \qquad \zeta = \frac{a_1 + bK_d}{2\sqrt{a_0 + bK_p}}$$
* **Stability Conditions:**
  $$a_1 + bK_d > 0, \qquad a_0 + bK_p > 0$$

Unlike proportional control alone, PD control allows independent adjustment of both effective stiffness and damping. Appropriate gain selection reduces overshoot, improves settling time, and decreases steady-state tracking error through proportional action.

---

## Disturbance Rejection

This section evaluates how well the aircraft maintains its trimmed pitch angle when subjected to an external gust, showing that an open-loop aircraft cannot reject steady disturbances. The disturbance $d$ is modeled as a constant extra elevator deflection ($d = 0.02\text{ rad}$ step switching on at $t = 0$) added at the plant input, with $\theta_{\text{ref}} = 0$ so that all pitch motion results purely from the disturbance.

### Closed-Loop Disturbance Dynamics
With a PD controller regulating pitch angle and pitch rate, the governing closed-loop differential equation under disturbance $d$ is:

$$\ddot{\theta} + (a_1 + bK_d)\dot{\theta} + (a_0 + bK_p)\theta = bd$$

Applying the Final Value Theorem gives the steady-state pitch offset:

$$\theta_{ss} = \frac{bd}{a_0 + bK_p}$$

* **Effect of $K_p$:** Feedback divides the steady-state offset by a factor of $1 + \frac{bK_p}{a_0}$, meaning a larger $bK_p$ produces a smaller pitch offset.
* **Effect of $K_d$:** Derivative action shapes the transient recovery but does not alter $\theta_{ss}$ because the derivative term ($\dot{\theta}$) goes to zero at steady state.
* **Limitation:** A PD controller reduces the disturbance-induced offset, but cannot eliminate it completely without integral action.

---

## Conclusion
Through this project, we modeled aircraft pitch dynamics as a second-order linear system and investigated its response under different control strategies. Open-loop analysis demonstrated that the simplified system is asymptotically stable under standard aerodynamic parameter conditions. Proportional control improves reference tracking, while proportional-derivative control provides additional flexibility in tuning damping and transient response. Feedback control also attenuates the steady-state effects of external disturbances. Although the linearized model neglects higher-order aircraft dynamics, it clearly demonstrates how system dynamics and feedback control apply to regulating aircraft motion.

---

## References
1. Cornell University MAE 5070 — [Dynamic Stability PDF](https://cornell.edu) & [Lecture Notes](https://cornell.edu)
2. University of Michigan Control Tutorials for MATLAB & Simulink (CTMS) — [Aircraft Pitch: System Modeling](https://umich.edu) & [Control PID](https://umich.edu)
3. Cornell University MAE 3260 Lecture Notes
