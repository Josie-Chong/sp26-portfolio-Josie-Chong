---
layout: project
title: "Pitch Perfect: Keeping an Aircraft in Control"
description: Project Overlook
technologies: [System Analysis, System Modeling]
image: /assets/images/Gears.png
---

# Pitch Perfect: Keeping an Aircraft in Control

**Topic of Interest:** Aircraft Pitch Dynamics and Control

## Abstract

This project investigates aircraft pitch dynamics and the effects of feedback control on system performance. Using a simplified second-order linear model, we derive the governing differential equations, state-space representation, and transfer function. We analyze open-loop stability, transient response, and frequency response before examining proportional and proportional-derivative control strategies. We also investigate how feedback control improves disturbance rejection. This project demonstrates how system dynamics and control theory can predict and regulate aircraft pitch motion.

## Project Team and Individual Contributions

| Student | Task / Role |
|---|---|
| Constance Argenson | Feedback Control |
| Josie Chong | Open Loop Analysis |
| Lisa Iizuka | System Modeling Section |
| Olivia Polsky | Disturbance Rejection |

My primary responsibility was the **open-loop analysis**, including transfer function derivation, stability analysis, transient response, frequency response, and steady-state behavior. The remaining sections were completed collaboratively by the project team.

## MAE 3260 Concepts and Skills Applied

- Ordinary Differential Equations (ODEs)
- System Modeling and Linearization
- State-Space Representation
- Laplace Transforms
- Transfer Functions
- Characteristic Equations and Pole Analysis
- Second-Order System Dynamics
- Open-Loop and Closed-Loop Stability
- Transient Response Analysis (Rise Time, Settling Time, and Overshoot)
- Natural Frequency and Damping Ratio
- Frequency Response
- Block Diagrams
- Proportional (P) Control
- Proportional-Derivative (PD) Control
- Steady-State Response and Tracking Error
- Disturbance Rejection

---

## Table of Contents:
- [System Modeling](#system-modeling)
- [Open Loop Analysis](#open-loop-analysis)
- [Feedback Control](#feedback-control)
- [Disturbance Rejection](#disturbance-rejection)

--- 

# System Modeling

<img src="../../assets/images/Aircraft.png" alt="Aircraft Diagram" width="500">

## Aircraft Pitch Dynamics

Aircraft pitch dynamics describe the rotational motion of an aircraft about its lateral axis. Pitch angle, pitch angular velocity, and elevator deflection are the primary variables used to model this motion.

The aircraft is modeled using rotational Newton's second law, relating the net pitching moment about the center of gravity to the aircraft's angular acceleration.

## System Variables and Parameters

Unless otherwise specified, the dynamic variables represent small perturbations from the steady, trimmed flight condition.

| Variable | Description | Units |
|---|---|---|
| $\theta$ | Aircraft pitch angle | rad |
| $\delta_e$ | Elevator deflection angle | rad |
| $q$ | Pitch angular velocity | rad/s |
| $\alpha$ | Angle of attack | rad |
| $I_{yy}$ | Mass moment of inertia about the pitch axis | kg·m² |
| $M$ | Net pitching moment about the CG | N·m |

### Pitching Moment Derivatives

| Parameter | Description | Units |
|---|---|---|
| $M_\alpha$ | Pitching moment derivative with respect to angle of attack | N·m/rad |
| $M_q$ | Pitching moment derivative with respect to pitch rate | N·m·s/rad |
| $M_{\delta_e}$ | Pitching moment derivative with respect to elevator deflection | N·m/rad |

## System Input and Output

**Input:** Elevator deflection angle

$$
u(t)=\delta_e(t)
$$

**Output:** Aircraft pitch angle

$$
y(t)=\theta(t)
$$

## Modeling Assumptions

The following assumptions simplify the aircraft dynamics into a second-order linear system:

- The aircraft is modeled as a rigid body.
- Only longitudinal motion is considered; roll and yaw are neglected.
- The aircraft operates near a steady, trimmed flight condition.
- Small perturbations allow linearization of the equations.
- Aircraft mass and moment of inertia remain constant.
- Forward airspeed is approximately constant.
- Elevator actuator dynamics are neglected.
- The flight-path angle is assumed to remain approximately constant during small perturbations about trimmed flight, allowing the angle-of-attack perturbation to be approximated by the pitch angle perturbation:

$$
\alpha \approx \theta
$$

## Governing Differential Equations

Starting with Newton's second law for rotational motion:

$$
\sum M_{CG}=I_{yy}\ddot{\theta}
$$

The pitch angular velocity is defined as:

$$
q=\dot{\theta}
$$

Differentiating with respect to time:

$$
\dot{q}=\ddot{\theta}
$$

Substituting into the rotational equation gives:

$$
I_{yy}\dot{q}=M
$$

The linearized pitching moment is expressed as:

$$
M=M_\alpha\alpha+M_qq+M_{\delta_e}\delta_e
$$

Substituting the pitching moment into the rotational equation:

$$
I_{yy}\dot{q}
=
M_\alpha\alpha+M_qq+M_{\delta_e}\delta_e
$$

Rearranging for pitch angular acceleration:

$$
\dot{q}
=
\frac{M_\alpha}{I_{yy}}\alpha
+
\frac{M_q}{I_{yy}}q
+
\frac{M_{\delta_e}}{I_{yy}}\delta_e
$$

Applying the constant flight-path angle approximation:

$$
\alpha\approx\theta
$$

The governing differential equations simplify to:

$$
\boxed{\dot{\theta}=q}
$$

$$
\boxed{
\dot{q}
=
\frac{M_\alpha}{I_{yy}}\theta
+
\frac{M_q}{I_{yy}}q
+
\frac{M_{\delta_e}}{I_{yy}}\delta_e
}
$$

## State-Space Representation

The state vector consists of pitch angle and pitch angular velocity:

$$
x=
\begin{bmatrix}
\theta\\
q
\end{bmatrix}
$$

The standard state-space equations are:

$$
\dot{x}=Ax+Bu
$$

$$
y=Cx+Du
$$

Using the governing differential equations, the state matrices are:

**State matrix A:**

$$
A=
\begin{bmatrix}
0 & 1\\
\frac{M_\alpha}{I_{yy}} &
\frac{M_q}{I_{yy}}
\end{bmatrix}
$$

**Input matrix B:**

$$
B=
\begin{bmatrix}
0\\
\frac{M_{\delta_e}}{I_{yy}}
\end{bmatrix}
$$

**Output matrix C:**

$$
C=
\begin{bmatrix}
1 & 0
\end{bmatrix}
$$

**Feedthrough matrix D:**

$$
D=0
$$

The output matrix C selects the pitch angle from the state vector, while D is zero because elevator deflection does not instantaneously change the aircraft's pitch angle.

## Transfer Function

The transfer function is obtained from the state-space representation using the following relationship:

$$
P(s)=\frac{\Theta(s)}{\Delta_e(s)}
$$

$$
P(s)=C(sI-A)^{-1}B+D
$$

This transfer function describes the relationship between elevator deflection and the resulting aircraft pitch angle in the Laplace domain.

## Model Interpretation

The resulting model represents aircraft pitch dynamics as a second-order linear system with two state variables: pitch angle ($\theta$) and pitch angular velocity ($q$).

The elevator deflection ($\delta_e$) serves as the control input, while the pitch angle ($\theta$) is the system output.

Assuming a constant flight-path angle simplifies the aircraft dynamics while capturing the relationship between elevator deflection and pitch motion. This model provides the foundation for subsequent open-loop analysis, feedback control design, and disturbance-rejection analysis.

---

# Open-Loop Analysis

## Open-Loop Transfer Function Derivation

Starting with the governing equation:

$$
\dot{q}
=
\frac{M_\alpha}{I_{yy}}\alpha
+
\frac{M_q}{I_{yy}}q
+
\frac{M_{\delta_e}}{I_{yy}}\delta_e
$$

To express the open-loop system only in terms of the input elevator deflection $\delta_e(t)$ and output pitch angle $\theta(t)$, we assume a constant flight-path angle during short-period perturbations:

$$
\Delta\gamma\approx0
$$

This relates the angle of attack to the pitch angle:

$$
\alpha\approx\theta
$$

Substituting this relationship and the definition of pitch angular velocity:

$$
q=\dot{\theta}
$$

We obtain a second-order linear differential equation:

$$
\ddot{\theta}
=
\frac{M_\alpha}{I_{yy}}\theta
+
\frac{M_q}{I_{yy}}\dot{\theta}
+
\frac{M_{\delta_e}}{I_{yy}}\delta_e
$$

Taking the Laplace transform of the equation with zero initial conditions:

$$
s^2\Theta(s)
=
\frac{M_\alpha}{I_{yy}}\Theta(s)
+
\frac{M_q}{I_{yy}}s\Theta(s)
+
\frac{M_{\delta_e}}{I_{yy}}\Delta_e(s)
$$

Rearranging:

$$
\left[
s^2-\frac{M_q}{I_{yy}}s-\frac{M_\alpha}{I_{yy}}
\right]\Theta(s)
=
\frac{M_{\delta_e}}{I_{yy}}\Delta_e(s)
$$

Therefore, the open-loop transfer function is:

$$
\boxed{
P(s)=
\frac{\Theta(s)}{\Delta_e(s)}
=
\frac{M_{\delta_e}/I_{yy}}
{s^2-(M_q/I_{yy})s-(M_\alpha/I_{yy})}
}
$$

## Natural Frequency, Damping Ratio, and DC Gain

Comparing the denominator to the standard second-order characteristic equation:

$$
s^2+2\zeta\omega_n s+\omega_n^2
$$

The natural frequency, damping ratio, and DC gain are:

**Natural frequency:**

$$
\boxed{
\omega_n=\sqrt{-\frac{M_\alpha}{I_{yy}}}
}
$$

**Damping ratio:**

$$
\boxed{
\zeta=
\frac{-M_q}{2\sqrt{-I_{yy}M_\alpha}}
}
$$

**DC gain:**

$$
\boxed{
K=-\frac{M_{\delta_e}}{M_\alpha}
}
$$

These parameters describe the aircraft's natural oscillation frequency, damping characteristics, and steady-state response to a constant elevator input.

## Parameter Characterization and Sign Convention

For a conventional, statically stable fixed-wing aircraft in steady cruise:

- **$I_{yy}>0$:** The moment of inertia resists angular acceleration. Increasing pitch moment of inertia slows down the aircraft's pitch response.
- **$M_\alpha<0$:** Represents longitudinal stability. A negative value produces a restoring pitching moment in response to a positive angle-of-attack perturbation.
- **$M_q<0$:** Opposes angular velocity and represents pitch damping.
- **$M_{\delta_e}<0$:** Under the selected elevator deflection convention, a positive elevator deflection produces a negative pitching moment.

These sign conventions determine the coefficients of the characteristic equation and influence the resulting aircraft response.

## Open-Loop Stability Analysis

The poles of the open-loop system are the roots of the characteristic polynomial:

$$
s^2-\left(\frac{M_q}{I_{yy}}\right)s
-\left(\frac{M_\alpha}{I_{yy}}\right)=0
$$

Using the quadratic formula:

$$
s=
\frac{M_q}{2I_{yy}}
\pm
\sqrt{
\left(\frac{M_q}{2I_{yy}}\right)^2
+
\frac{M_\alpha}{I_{yy}}
}
$$

Since:

$$
I_{yy}>0,\qquad M_q<0,\qquad M_\alpha<0
$$

Both coefficients of the characteristic polynomial are positive:

$$
-\frac{M_q}{I_{yy}}>0
$$

$$
-\frac{M_\alpha}{I_{yy}}>0
$$

Therefore, all poles lie on the open left half of the complex plane, and the system is **asymptotically stable**.

## Step and Frequency Response

For a step elevator input:

$$
\delta_e(t)=\delta_{e,0}u(t)
$$

In the typical underdamped regime:

$$
0<\zeta<1
$$

The pitch angle exhibits a damped sinusoidal oscillation:

$$
\theta(t)=
K\delta_{e,0}
\left[
1-
\frac{1}{\sqrt{1-\zeta^2}}
e^{-\zeta\omega_n t}
\sin(\omega_d t+\arccos\zeta)
\right]
$$

Where the damped natural frequency is:

$$
\omega_d=\omega_n\sqrt{1-\zeta^2}
$$

Or, in terms of the aircraft parameters:

$$
\omega_d=
\sqrt{
-\frac{M_\alpha}{I_{yy}}
-
\left(\frac{M_q}{2I_{yy}}\right)^2
}
$$

Evaluating the frequency response $P(j\omega)$ shows a low-frequency magnitude that approaches the magnitude of the DC gain:

$$
|P(0)|=|K|
$$

Under the selected sign convention, the low-frequency phase is approximately $-180^\circ$.

Near the natural frequency:

$$
\omega_n=\sqrt{-\frac{M_\alpha}{I_{yy}}}
$$

A lightly damped aircraft with a damping ratio below approximately 0.1 can exhibit a resonant peak.

This demonstrates how damping ratio affects the aircraft's response to oscillatory inputs and how lightly damped systems can amplify inputs near their natural frequency.

## Transient Response

For an underdamped second-order system, the transient response can be characterized using rise time, settling time, and maximum overshoot.

### Rise Time

The approximate rise time is:

$$
\boxed{
t_r\approx\frac{1.8}{\omega_n}
}
$$

Substituting the natural frequency:

$$
t_r\approx
1.8\sqrt{\frac{I_{yy}}{-M_\alpha}}
$$

A higher magnitude of $M_\alpha$ or lower pitch inertia yields a faster initial pitch response.

### Settling Time

Using the 2% settling-time approximation:

$$
t_s\approx\frac{5}{\zeta\omega_n}
$$

Substituting the expressions for damping ratio and natural frequency:

$$
\boxed{
t_s\approx-\frac{10I_{yy}}{M_q}
}
$$

Settling time depends on pitch damping, $M_q$, and pitch inertia. It is independent of $M_\alpha$ under this approximation.

### Maximum Overshoot

The maximum overshoot for an underdamped second-order system is:

$$
\boxed{
M_p=
e^{-\frac{\zeta\pi}{\sqrt{1-\zeta^2}}}
}
$$

Increasing the magnitude of the negative pitch damping derivative reduces overshoot. Increasing the magnitude of $M_\alpha$ without a corresponding increase in damping ratio can increase overshoot.

## Steady-State Response

For a step elevator input:

$$
\Delta_e(s)=\frac{\delta_{e,0}}{s}
$$

The steady-state pitch angle is found using the Final Value Theorem:

$$
\theta_{ss}
=
\lim_{s\to0}
sP(s)\frac{\delta_{e,0}}{s}
$$

Therefore:

$$
\theta_{ss}=K\delta_{e,0}
$$

Substituting the DC gain:

$$
\boxed{
\theta_{ss}
=
-\frac{M_{\delta_e}}{M_\alpha}\delta_{e,0}
}
$$

The step input produces a finite steady-state gain $K$.

---

# Feedback Control

A PD controller uses pitch angle and pitch rate feedback to regulate the aircraft's pitch response.

Although the open-loop system is stable, feedback control can improve reference tracking, transient response, and disturbance rejection.

## Block Diagram
<img src="../../assets/images/Block.png" alt="Block Diagram" width="500">

The feedback control system consists of an outer pitch-angle loop and an inner pitch-rate feedback loop.

- **Outer loop:** Compares the measured pitch angle $\theta$ to the reference pitch angle $\theta_{ref}$.
- **Inner loop:** Measures the pitch angular velocity $q$ to provide damping.

The controller also accounts for an external disturbance $d$ added at the control input.

### Error

The pitch-angle tracking error is:

$$
e=\theta_{ref}-\theta
$$

### Control Law

The proportional-derivative control law is:

$$
\boxed{
\delta_e=
K_p(\theta_{ref}-\theta)-K_dq
}
$$

Where:

- $K_p$ is the proportional gain.
- $K_d$ is the derivative gain.
- $\theta_{ref}$ is the desired pitch angle.
- $\theta$ is the measured pitch angle.
- $q$ is the pitch angular velocity.

The proportional term adjusts the aircraft's response to pitch-angle error, while the derivative term provides additional damping through pitch-rate feedback.

## Closed-Loop Transfer Function

The aircraft transfer function can be written in the standard second-order form:

$$
P(s)=\frac{b}{s^2+a_1s+a_0}
$$

Where:

$$
a_0=-\frac{M_\alpha}{I_{yy}}
$$

$$
a_1=-\frac{M_q}{I_{yy}}
$$

$$
b=\frac{M_{\delta_e}}{I_{yy}}
$$

The closed-loop transfer function is:

$$
T(s)=
\frac{\Theta(s)}{\Theta_{ref}(s)}
$$

Substituting the PD control law gives:

$$
\boxed{
T(s)=
\frac{bK_p}
{s^2+(a_1+bK_d)s+(a_0+bK_p)}
}
$$

Since $b$ is negative under the chosen elevator deflection convention, negative controller gains are selected to increase effective stiffness and damping.

## Steady-State Error

For a constant reference input and no disturbance, assuming closed-loop stability, the steady-state closed-loop gain is:

$$
T(0)=\frac{bK_p}{a_0+bK_p}
$$

The steady-state tracking error is:

$$
e_{ss}=1-T(0)
$$

Therefore:

$$
e_{ss}
=
1-\frac{bK_p}{a_0+bK_p}
$$

Simplifying:

$$
\boxed{
e_{ss}=
\frac{a_0}{a_0+bK_p}
}
$$

Alternatively:

$$
e_{ss}=
\frac{1}{1+\frac{bK_p}{a_0}}
$$

Increasing $bK_p$ reduces steady-state tracking error, but PD control cannot eliminate it completely.

## Proportional Control ($K_d=0$)

When derivative gain is zero, the controller becomes a proportional-only controller.

The characteristic equation is:

$$
\boxed{
s^2+a_1s+(a_0+bK_p)=0
}
$$

The natural frequency is:

$$
\boxed{
\omega_n=\sqrt{a_0+bK_p}
}
$$

The damping ratio is:

$$
\boxed{
\zeta=
\frac{a_1}{2\sqrt{a_0+bK_p}}
}
$$

### Stability Conditions

For the second-order system to remain stable:

$$
a_1>0
$$

$$
a_0+bK_p>0
$$

Proportional control increases effective pitch stiffness and reduces steady-state tracking error when $bK_p$ increases.

However, it does not directly increase damping, so greater proportional action may increase overshoot.

## Proportional-Derivative (PD) Control

Adding derivative control provides another way to adjust the system's transient response.

The characteristic equation becomes:

$$
\boxed{
s^2+(a_1+bK_d)s+(a_0+bK_p)=0
}
$$

The natural frequency is:

$$
\boxed{
\omega_n=\sqrt{a_0+bK_p}
}
$$

The damping ratio is:

$$
\boxed{
\zeta=
\frac{a_1+bK_d}
{2\sqrt{a_0+bK_p}}
}
$$

### Stability Conditions

The system remains stable when:

$$
a_1+bK_d>0
$$

$$
a_0+bK_p>0
$$

Unlike proportional control alone, PD control allows both effective stiffness and damping to be adjusted.

Appropriate gain selection can reduce overshoot, improve settling time, and reduce steady-state tracking error through proportional action.

The derivative term provides additional damping, allowing the system's transient response to be regulated more effectively.

---

# Disturbance Rejection

This section investigates how well the aircraft maintains its pitch angle when an external disturbance pushes it away from its desired position.

An open-loop aircraft cannot correct for disturbances because there is no feedback mechanism to respond to changes in pitch angle.

The disturbance $d$ is modeled as a constant extra elevator deflection that adds to the controller output at the controller input.

We use:

$$
d=0.02\text{ rad}
$$

The disturbance is modeled as a step input that switches on at $t=0$, with the reference pitch angle held at zero so that any pitch motion is caused by the disturbance alone.

## Disturbance Response

The PD controller uses pitch angle and pitch rate feedback to regulate the aircraft's pitch response.

Although the open-loop system is stable, feedback control can improve reference tracking, transient response, and disturbance rejection.

With the reference held at zero, the closed-loop differential equation becomes:

$$
\boxed{
\ddot{\theta}
+
(a_1+bK_d)\dot{\theta}
+
(a_0+bK_p)\theta
=
bd
}
$$

At steady state, the derivatives become zero:

$$
(a_0+bK_p)\theta_{ss}=bd
$$

Therefore:

$$
\boxed{
\theta_{ss}=
\frac{bd}{a_0+bK_p}
}
$$

## Effect of Controller Gains

Feedback reduces the steady-state pitch offset caused by an external disturbance.

The proportional gain reduces the disturbance-induced offset by a factor of:

$$
\frac{1}{1+\frac{bK_p}{a_0}}
$$

A larger $K_p$ produces a smaller steady-state pitch offset.

The derivative gain $K_d$ does not change the steady-state offset because the derivative term goes to zero at steady state.

Therefore, a PD controller can reduce the steady-state effects of an external disturbance, but it cannot completely eliminate the offset.

---

# Conclusion

Through this project, we modeled aircraft pitch dynamics as a second-order linear system and investigated its response under different control strategies.

The open-loop analysis demonstrated that the simplified system is stable under the assumed parameter conditions. Proportional control improves reference tracking, while proportional-derivative control provides additional flexibility in adjusting damping and transient response.

Feedback control also reduces the steady-state effects of external disturbances.

Although the model neglects more complex aircraft dynamics, it shows how system dynamics and feedback control apply to aircraft motion.

The project demonstrated how mathematical modeling, differential equations, transfer functions, and control theory can be used to understand and regulate the behavior of an engineering system.

---

# References

1. Cornell University, MAE 5070. [Dynamic Stability](https://courses.cit.cornell.edu/mae5070/DynamicStability.pdf)

2. Cornell University, MAE 5070. [Lecture Notes](https://courses.cit.cornell.edu/mae5070/mae5070lecture.html)

3. University of Michigan, Control Tutorials for MATLAB and Simulink. [Aircraft Pitch: System Modeling](https://ctms.engin.umich.edu/CTMS/?example=AircraftPitch&section=SystemModeling)

4. University of Michigan, Control Tutorials for MATLAB and Simulink. [Aircraft Pitch: Control](https://ctms.engin.umich.edu/CTMS/?example=AircraftPitch&section=ControlPID)

5. Cornell University, MAE 3260 lecture notes.
