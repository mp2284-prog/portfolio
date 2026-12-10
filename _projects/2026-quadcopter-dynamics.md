---
layout: project
title: Linearized Quadcopter Dynamics
description: State space model, transfer functions, and PD position control of a quadcopter at hover (MAE 3260 final group work)
technologies:
  - MAE 3260
  - MATLAB
  - Python
featured: true
image: /assets/images/quad-flight.png
imagealt: Three-dimensional plot of a simulated quadcopter flying a square path between waypoints at a height of 1 m
---

A quadcopter cannot hover on its own. It has four inputs and six degrees of freedom, and nothing in its dynamics pulls it back to level. This makes it a good system for the tools of MAE 3260: we wrote the nonlinear equations of motion, linearized them about hover, found the state space model and the transfer functions, and added feedback control in MATLAB.

| Item | Detail |
|---|---|
| Course | MAE 3260, System Dynamics, Fall 2026 (final group work) |
| System | Quadcopter as a rigid body, linearized about hover |
| Methods | Nonlinear equations of motion, linearization, state space, transfer functions, PD feedback |
| Tools | MATLAB for the report, Python for the further simulation |
{: .summary}

## Model

The quadcopter is a rigid body with 6 degrees of freedom. Each degree of freedom has a position state and a rate state, thus the model has 12 states:

$$\mathbf{x} = [\,x \;\; y \;\; z \;\; \dot{x} \;\; \dot{y} \;\; \dot{z} \;\; \theta \;\; \phi \;\; \psi \;\; p \;\; q \;\; r\,]^T$$

The pitch angle $$\theta$$ is about the $$y$$ axis, the roll angle $$\phi$$ is about the $$x$$ axis, and the yaw angle $$\psi$$ is about the $$z$$ axis. The four rotor thrusts are combined into four inputs, the total thrust and three torques:

$$\mathbf{u} = [\,T \;\; \tau_x \;\; \tau_y \;\; \tau_z\,]^T$$

Assumptions: the body is rigid, the body axes are principal axes, there is no air drag, and the motors respond immediately.

### Nonlinear equations of motion

Newton's second law gives the translation. Gravity acts along the world $$z$$ axis and the thrust acts along the body $$z$$ axis, thus the thrust is rotated into the world frame:

$$\ddot{x} = \frac{T}{m}(\cos\psi \sin\theta \cos\phi + \sin\psi \sin\phi)$$

$$\ddot{y} = \frac{T}{m}(\sin\psi \sin\theta \cos\phi - \cos\psi \sin\phi)$$

$$\ddot{z} = \frac{T}{m}\cos\theta \cos\phi - g$$

Euler's equation gives the rotation, with $$\boldsymbol{\omega} = [\,p \;\; q \;\; r\,]^T$$:

$$J \dot{\boldsymbol{\omega}} = \boldsymbol{\tau} - \boldsymbol{\omega} \times J \boldsymbol{\omega}$$

### Linearization about hover

At hover all 12 states are zero, the thrust is equal to the weight, and the torques are zero. With $$T = mg + \Delta T$$, small angles, and products of small terms removed, the model divides into four independent subsystems:

| Subsystem | States | Input | Linear equations |
|---|---|---|---|
| Altitude | $$z, \dot{z}$$ | $$\Delta T$$ | $$m\ddot{z} = \Delta T$$ |
| Pitch and forward motion | $$x, \dot{x}, \theta, q$$ | $$\tau_y$$ | $$J_y\ddot{\theta} = \tau_y$$ and $$\ddot{x} = g\theta$$ |
| Roll and side motion | $$y, \dot{y}, \phi, p$$ | $$\tau_x$$ | $$J_x\ddot{\phi} = \tau_x$$ and $$\ddot{y} = -g\phi$$ |
| Yaw | $$\psi, r$$ | $$\tau_z$$ | $$J_z\ddot{\psi} = \tau_z$$ |

In the form $$\dot{\mathbf{x}} = A\mathbf{x} + B\mathbf{u}$$, the matrix $$A$$ is 12 by 12 and has only 8 entries that are not zero. Six entries are 1 (the rate of a position is a velocity, and the rate of an angle is an angular rate). The entries $$g$$ and $$-g$$ say that tilt causes horizontal acceleration. The matrix $$B$$ is 12 by 4 with the entries $$1/m$$, $$1/J_x$$, $$1/J_y$$ and $$1/J_z$$. The output is all 12 states, thus $$C = I$$ and $$D = 0$$.

### Transfer functions

The formula $$G(s) = C(sI - A)^{-1}B$$ gives the transfer functions:

$$\frac{Z(s)}{\Delta T(s)} = \frac{1}{m s^2} \qquad \frac{\Theta(s)}{\tau_y(s)} = \frac{1}{J_y s^2} \qquad \frac{\Psi(s)}{\tau_z(s)} = \frac{1}{J_z s^2}$$

$$\frac{X(s)}{\tau_y(s)} = \frac{g}{J_y s^4} \qquad \frac{Y(s)}{\tau_x(s)} = \frac{-g}{J_x s^4}$$

All 12 poles are at $$s = 0$$. The model has no spring term and no damper term, thus the quadcopter does not return to hover after a disturbance. From torque to horizontal position there are four integrators in series. The controllability matrix has rank 12, thus the four inputs can control all 12 states.

| Parameter | Symbol | Value |
|---|---|---|
| Mass | $$m$$ | 0.5 kg |
| Roll and pitch inertia | $$J_x, J_y$$ | 0.0032 kg m$$^2$$ |
| Yaw inertia | $$J_z$$ | 0.0055 kg m$$^2$$ |

These are example values for a small quadcopter. They were not measured.

## Feedback control

We added PD feedback of the full state, $$\mathbf{u} = K(\mathbf{x}_{ref} - \mathbf{x})$$. Each loop was designed alone as $$s^2 + 2\zeta\omega_n s + \omega_n^2$$ with $$\zeta = 1$$. The angle loop is 10 times faster than the position loop, because a horizontal position can only change after the quadcopter tilts.

| Loop | Feedback | $$\omega_n$$ |
|---|---|---|
| Altitude | $$\Delta T$$ from $$z, \dot{z}$$ | 2 rad/s |
| Horizontal position (outer) | Tilt command from $$x, \dot{x}$$ and $$y, \dot{y}$$ | 1 rad/s |
| Angle (inner) | Torque from $$\theta, q$$, from $$\phi, p$$, and from $$\psi, r$$ | 10 rad/s |

```matlab
% PD feedback u = K*(x_ref - x)
kz = 4;    kzd = 4;     % altitude loop:  wn = 2 rad/s
kp = 1;    kd = 2;      % position loop:  wn = 1 rad/s  (slow outer loop)
ka = 100;  kr = 20;     % angle loop:     wn = 10 rad/s (fast inner loop)

K = zeros(4,12);
K(1,[3 6])      = m*[kz kzd];                        % dT    from z, zdot
K(3,[1 4 7 11]) = Iy*[ ka*kp/g  ka*kd/g  ka  kr];    % tau_y from x, xdot, theta, q
K(2,[2 5 8 10]) = Ix*[-ka*kp/g -ka*kd/g  ka  kr];    % tau_x from y, ydot, phi, p
K(4,[9 12])     = Iz*[ka kr];                        % tau_z from psi, r

Acl = A - B*K;
```

With feedback, all 12 poles of $$A - BK$$ are in the left half plane. The slowest pole is at $$s = -0.73$$, in the two horizontal position loops.

![Pole map with the 12 open-loop poles at the origin and the closed-loop poles in the left half plane]({{ '/assets/images/quad-poles.png' | relative_url }})

Figure 1. Poles of the linear model in open loop and with PD feedback.
{: .caption}

## Simulation of the linear model

The simulation in the report was in MATLAB. Figures 1 to 3 show the same model and gains, plotted again in Python.

A pitch torque of 1 mN m for 0.2 s shows the difference between the two cases. In open loop the pitch angle increases at a constant 3.6 deg/s after the pulse and the position increases without limit. At 5 s the quadcopter is at 17.5 degrees and has moved 12 m. With feedback, the largest pitch angle is 0.11 degrees and the largest position change is 3 mm.

![Three plots against time: the torque pulse, the pitch angle, and the x position, each for open loop and closed loop]({{ '/assets/images/quad-pulse.png' | relative_url }})

Figure 2. Response of the linear model to a pitch-torque pulse, in open loop and in closed loop.
{: .caption}

Figure 3 shows the response to a position command of $$x$$ = 1 m, $$y$$ = 0.5 m and $$z$$ = 1 m. Each position goes to its command with no overshoot. The altitude settles in 2.9 s and the horizontal positions settle in 6.0 s (2 % criterion). The largest tilt angle is 4.4 degrees, and the largest thrust change is 2.0 N on a hover thrust of 4.9 N.

![Three plots against time: the x, y and z positions, the pitch and roll angles, and the thrust change]({{ '/assets/images/quad-step.png' | relative_url }})

Figure 3. Closed-loop response of the linear model to a position command.
{: .caption}

## Further simulation

The report used the linear model only. After the report, the same controller was applied to the nonlinear equations of motion in Python, to find where the linear model stops being accurate and what the controller does with a disturbance. A numerical Jacobian of the nonlinear model at hover agrees with the $$A$$ and $$B$$ matrices to within $$10^{-9}$$.

### Linear model and nonlinear model

The same command was given to both models at three sizes. For a 1 m command the two models agree to within 1 mm. For a 10 m command the tilt angle is 44 degrees, and the nonlinear model loses 0.25 m of altitude, because a tilted thrust vector has a smaller vertical part. The linear model has no such effect: its altitude subsystem is independent of the tilt.

| Command | Largest tilt | Largest difference in $$x$$ | Altitude loss (nonlinear) |
|---|---|---|---|
| 1 m | 4.4 deg | less than 1 mm | 2 mm |
| 5 m | 22 deg | 2 cm | 6 cm |
| 10 m | 44 deg | 17 cm | 25 cm |

![Three plots against time for commands of 1, 5 and 10 m: normalized x position, pitch angle, and altitude change, for the linear and nonlinear models]({{ '/assets/images/quad-linear-vs-nonlinear.png' | relative_url }})

Figure 4. The same controller on the linear model (dashed lines) and the nonlinear model (solid lines).
{: .caption}

### Constant wind

A constant wind force of 0.5 N starts at 1 s. To stay in position the quadcopter must tilt into the wind by $$\tan^{-1}(F/mg)$$ = 5.8 degrees. With PD feedback, only a position error can command that tilt, thus the quadcopter stops at an offset:

$$e_{ss} = \frac{F}{m k_p} = \frac{0.5}{(0.5)(1)} = 1.0 \text{ m}$$

The nonlinear simulation gives 0.997 m. An integral term on the position error ($$k_i$$ = 0.3) supplies the tilt in place of the error, and the offset goes back to zero. This is the same result as in the course: integral control removes the steady-state error from a constant disturbance.

![Two plots against time: x position and pitch angle in a constant wind, for PD feedback and for PD feedback with an integral term]({{ '/assets/images/quad-wind.png' | relative_url }})

Figure 5. Response of the nonlinear model to a constant 0.5 N wind force.
{: .caption}

### Waypoint flight

The nonlinear model with the PD controller of the report takes off to 1 m and flies a 1.5 m square, with a new waypoint each 6 s. The largest tilt angle is 6.6 degrees, and the position error is 3 cm when each new waypoint is given.

<video controls muted loop playsinline preload="metadata" poster="{{ '/assets/images/quad-flight-poster.jpg' | relative_url }}" style="width: 100%; border-radius: 4px;">
  <source src="{{ '/assets/images/quad-flight.mp4' | relative_url }}" type="video/mp4">
</video>

Simulated waypoint flight of the nonlinear model, shown at 2 times speed. The red rotor is the front rotor.
{: .caption}

## Limits of the model

- The linear model is accurate only for small tilt angles.
- There is no air drag, no motor dynamics, and no limit on the rotor thrust.
- The controller uses the true values of all 12 states. A real quadcopter must estimate them from sensors with noise.
- The parameter values are examples and were not measured.

## Team

This was a group project by Max Purcea, James Larrabee, Joshua Tchou, and Peter Nguyen. Max Purcea worked on the linearization about hover, the linear state space model, and the MATLAB simulation.

## References

1. [Modelling and control of quadcopter (Aalto University)](https://sal.aalto.fi/publications/pdf-files/eluu11_public.pdf)
2. [ETH Zurich research collection, eth-8146-01](https://www.research-collection.ethz.ch/bitstream/20.500.11850/82526/1/eth-8146-01.pdf)
3. [Quadrotor control: modeling, nonlinear control design, and simulation (KTH)](https://kth.se/polopoly_fs/1.588039.1550155544!/Thesis%20KTH%20-%20Francesco%20Sabatino.pdf)
4. [arXiv:2105.14231](https://arxiv.org/pdf/2105.14231)
5. W. J. Palm, *System Dynamics* (course textbook)

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
