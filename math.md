# Mathematics of Chaotic Audio-Adaptive Fabric

The matched comparison sends one set of smoothed audio-band values to two places. The cloth shader uses the values to alter pigment. The Hopf gallery uses them to set the bead’s phase. The driven and captured reference rows share the camera, material clock, and unforced numerical attractor. The reference has zero uploaded-song drive. Temperature, relative humidity, and light are manual inputs to a procedural visual model. [Comparison code](docs/compare.js) · [Renderer and mappings](docs/fabric.js)

## From local audio to band drive

The browser passes decoded playback through the volume gain, then through a Web Audio analyser with FFT size $N=2048$ and analyser smoothing coefficient $0.2$. The analyser uses a Blackman window for the spectrum. The bin frequency is $f_k=kf_s/N$, where $f_s$ is the audio context sample rate in hertz. [Web Audio analyser specification](https://www.w3.org/TR/webaudio/#fft-windowing-and-smoothing-over-time) · [Playback and spectrum code](docs/sound.js)

The time-domain amplitude $A$ is the root mean square of finite PCM samples clipped to $[-1,1]$. For each finite FFT-bin reading $D_k$ in dB, the app derives relative digital power $q_k=10^{\min(D_k,0)/10}$. It omits the DC bin and suppresses the spectrum when $A\le10^{-6}$. The three bands are bass $(0,250]$ Hz, midrange $(250,2000]$ Hz, and treble above $2000$ Hz. For a band $b$, its fraction $p_b$ and effective drive $P_b$ are

$$
p_b=\frac{\sum_{k\in b}q_k}{\sum_{k>0}q_k},\qquad P_b=A^2p_b.
$$

If the denominator is zero, the fractions and power-weighted centroid are zero. Otherwise the centroid is $\sum_{k>0}f_kq_k/\sum_{k>0}q_k$ in Hz. At steady nonzero gain, an amplitude multiplier $v$ scales $P_b$ approximately by $v^2$ while leaving $p_b$ approximately constant. The resulting quantities represent digital signal levels and carry no acoustic pressure calibration. [RMS and other feature code](docs/audio_policy.js) · [Power calculations](docs/sound.js)

With **Song response strength** $g$ (default $1.60$), the target and per-frame update are

$$
u_b=1-e^{-45gP_b},\qquad
x_b(t+\Delta t)=x_b(t)+(u_b-x_b(t))(1-e^{-\Delta t/\tau_b}).
$$

| Time constant in seconds | Bass | Midrange | Treble |
| --- | ---: | ---: | ---: |
| Attack when $u_b>x_b$ | 0.34 | 0.24 | 0.16 |
| Release otherwise | 0.63 | 0.50 | 0.39 |

For a fixed target this is the exact exponential update of $\dot x_b=(u_b-x_b)/\tau_b$. The blend coefficient lies between zero and one for any nonnegative $\Delta t$, so an update cannot overshoot a fixed target. Each state starts at zero. A decaying state below $10^{-6}$ snaps to zero when its target is zero. The response holds its state while visual motion is paused. [Comparison filter](docs/compare.js)

## What defines a Hopf fiber

View the unit three-sphere as $S^3=\{(z_1,z_2)\in\mathbb C^2: |z_1|^2+|z_2|^2=1\}$. The gallery parameterizes a fiber by a polar angle $\theta$, azimuth $\phi$, and bead angle $\psi$. All three angles are in radians.

$$
(z_1,z_2)=\bigl(\cos(\theta/2)e^{i\psi},\ \sin(\theta/2)e^{i(\psi+\phi)}\bigr).
$$

The corresponding convention for the Hopf map $h\colon S^3\to S^2$ is

$$
h(z_1,z_2)=\bigl(2\operatorname{Re}(\bar z_1z_2),\ 2\operatorname{Im}(\bar z_1z_2),\ |z_1|^2-|z_2|^2\bigr)
=\bigl(\sin\theta\cos\phi,\ \sin\theta\sin\phi,\ \cos\theta\bigr).
$$

The common factor $e^{i\psi}$ cancels from $\bar z_1z_2$. Varying $\psi$ traces the entire fiber over the same $S^2$ point for fixed $(\theta,\phi)$. To draw the fiber in three dimensions, the code stereographically projects the four coordinates $(\operatorname{Re}z_1,\operatorname{Im}z_1,\operatorname{Re}z_2,\operatorname{Im}z_2)$ from $(0,0,0,1)$. With $a=\cos(\theta/2)$ and $b=\sin(\theta/2)$, that projection is

$$
\mathbf r(\psi)=\frac{(a\cos\psi,\ a\sin\psi,\ b\cos(\psi+\phi))}{1-b\sin(\psi+\phi)}.
$$

The app then applies its camera projection to the curve and bead. The display samples seven fibers and lets $(\theta_i,\phi_i)$ evolve with the shared material cycle. A temperature or humidity edit can also change $\theta_i$ because of the climate offset below. At a fixed shared cycle phase and fixed environmental settings in the matched comparison, the explicit song offset changes only $\psi$. [Fiber sampling and projection](docs/trajectory_plots.js)

## Bead phase, climate, and light

For shared material cycle phase $u\in[0,1)$ and zero-based fiber index $i$, the marker position in laps is

$$
v_i=\operatorname{frac}\left(2u+\frac{0.81i}{2\pi}+p_{\rm climate}+p_{\rm song}\right),\qquad \psi_i=2\pi v_i.
$$

The leading term gives two laps per material cycle. The glow cue follows the bead and peaks at $v_i=0.5$. A steady offset shifts the bead’s position, and a changing offset contributes $2\pi\dot p_{\rm song}$ rad/s to the along-fiber angular rate. The matched comparison uses the captured reference climate to set the common clock. In single-row mode, audio can influence the general material clock and the optional Hopf oscillator can add a small tilt to the displayed fiber family. [Gallery code](docs/trajectory_plots.js) · [Clock and view modes](docs/fabric.js)

Temperature $T$ is in °C and relative humidity $\mathrm{RH}$ is on the 0–100 scale. The normalized deviations and base offsets are

$$
\begin{aligned}
u_T&=\operatorname{clip}((T-24)/36,-1,1), & u_H&=\operatorname{clip}((\mathrm{RH}-48)/52,-1,1),\\
p&=0.105u_T-0.075u_H, & \ell&=0.14u_T+0.085u_H.
\end{aligned}
$$

Here $p$ is in bead laps and $\ell$ is an offset in the polar angle $\theta$, in radians. The reference uses its captured offsets $p_0$ and $\ell_0$. In the driven row, **Hopf sensitivity** $G$ (default $1.8$) gives

$$
\begin{aligned}
p_{\rm climate}&=p_0+0.39\tanh\left(\frac{G(p-p_0)}{0.39}\right),\\
\ell_{\rm driven}&=\ell_0+0.35\tanh\left(\frac{G(\ell-\ell_0)}{0.35}\right),\\
p_{\rm song}&=0.10\tanh\left(\frac{G(0.080x_{\rm bass}+0.036x_{\rm mid}-0.069x_{\rm treble})}{0.10}\right).
\end{aligned}
$$

Bass and midrange contribute a lead. Treble contributes a lag. Their weighted combination sets the net direction, and its magnitude is bounded by $0.10$ laps. The reference always has $p_{\rm song}=0$. The environment and sensitivity each ease with a $0.32$ s time constant. [Input and sensitivity mappings](docs/fabric.js) · [Reference smoothing](docs/compare.js)

For fabric lighting, if $a$ is the light azimuth and $E$ is the elevation control, the internal elevation is $e=\arctan(0.5)+(E-27^\circ)$ after converting the difference to radians. The source direction is $\hat\ell=(\sin a\cos e,\sin e,\cos a\cos e)$. For a surface normal $\hat n$ and relative intensity $I$, the cloth exposure multiplies by $Q/Q_0$, where $Q=0.30+0.70I\max(0,\hat n\mathbin{\cdot}\hat\ell)$ and $Q_0$ uses the default light on the same normal. For trace brightness the gallery uses the front-facing normal and clips $(Q/Q_0)^{0.75}$ to $[0.45,1.65]$. The color-phase control separately rotates the trace palette. [Surface and trace lighting](docs/fabric.js)

## What the cloth does with the same bands

For the driven cloth, $S=\sum_bx_b$, the response amplitude is $R=\tanh(1.55S)$, and normalized band weights are $w_b=x_b/\max(10^{-5},S)$. The pigment pattern has a separate, wrapped phase $\delta$ with per-frame update $\delta\gets(\delta+\Delta t(0.54x_{\rm bass}+0.36x_{\rm mid}+0.23x_{\rm treble}))\bmod 2\pi$. The shader uses the weighted frequency factor $w_{\rm bass}+1.45w_{\rm mid}+2.4w_{\rm treble}$ to change the spatial frequency of a moving band. If $V$ is the resulting local pattern weight, the RGB chroma rotates about the gray axis by

$$
\alpha=R(1.26-0.26R)(1.8w_{\rm bass}+0.72w_{\rm mid}-1.65w_{\rm treble})(0.46+0.89V).
$$

The shader adds a band-weighted iridescent accent, then applies the climate color transfer, directional exposure, and tone mapping. Each visual style supplies its own base color and texture. The pigment formula is procedural, with no mass-conservation equation or measured textile parameters. The reference receives $R=0$ and bypasses the song-driven pigment transformation. [Pigment phase and response](docs/compare.js) · [Pigment shader](docs/fabric.js)

## Optional numerical dynamics

The **Hopf / limit cycle** option integrates a planar oscillator with a decaying third coordinate. In simulation time, letting $r^2=x^2+y^2$, $\omega=2\pi$, and $\mathbf F$ denote the audio forcing vector, the model is

$$
(\dot x,\dot y,\dot z)=\bigl((1-r^2)x-\omega y,\ \omega x+(1-r^2)y,\ -z\bigr)+\mathbf F.
$$

With $\mathbf F=0$ and $r>0$, $\dot r=r(1-r^2)$, so the seed approaches the stable unit circle. The **Lorenz** option uses $(\dot x,\dot y,\dot z)=(10(y-x),\ x(28-z)-y,\ xy-\tfrac83z)+\mathbf F$. In single-row mode the app can feed bounded audio features into $\mathbf F$, with digital RMS gating the full vector. In comparison mode both rows receive the output of the same unforced model. The limit-cycle oscillator and the $S^3\to S^2$ geometric construction are separate. [ODEs and state mapping](docs/dynamics.js) · [Unforced comparison](docs/compare.js)

The solver seeds its initial state deterministically and advances by fixed-step fourth-order Runge–Kutta with $\Delta t_{\rm sim}=1/240$ s. Its diagnostics track guard resets, dropped steps, and invalid features. Up to 120 substeps are processed per tick. A nonfinite component or a state component with magnitude above 1000 triggers a reset. The ODE has no spatial grid or boundary conditions. These settings define a bounded numerical procedure. They give no global stability guarantee or evidence of chaos in a particular song-driven run. [Integrator and guards](docs/dynamics.js)

## Reproduce a check

1. Turn on the driven and reference rows. Open **Trajectory plots**, find **Hopf fibration**, and pause visual motion. With no track playing, capture a reference at **24 °C** and **48% RH**. Use **1.8×** Hopf sensitivity.
2. Change only the driven temperature to **34 °C**. Once the controls settle, the formula gives a lead of **0.05219 laps** and a polar-angle offset of **0.06908 rad**, or **3.96°**, relative to the reference at the same shared phase.
3. Return to the captured settings, resume visual motion, and play a local track. Compare the reference and driven beads on their matching curves. As an arithmetic check, a steady, ideal bass-only input at digital RMS 0.10 gives $x_{\rm bass}\approx0.51325$ and a bead lead of $0.06286$ laps at the default gains. Real decoded tracks can have energy in several bands. Pausing audio lets the phase offset decay while the shared cycle continues.
