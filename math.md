# Mathematics of Chaotic Audio-Adaptive Fabric

The matched comparison sends one set of smoothed audio-band values to two places. The cloth shader uses the values to alter pigment. The Hopf gallery uses them to set the bead’s phase. The driven and captured reference rows share the camera, material clock, and unforced numerical attractor. The reference has zero uploaded-song drive. Temperature, relative humidity, and light are manual inputs to a procedural visual model. Comparison code · Renderer and mappings

## From local audio to band drive

The browser passes decoded playback through the volume gain, then through a Web Audio analyser with FFT size $N=2048$ and analyser smoothing coefficient $0.2$. The analyser uses a Blackman window for the spectrum. The bin frequency is $f_k = k f_s / N$, where $f_s$ is the audio context sample rate in hertz. Web Audio analyser specification · Playback and spectrum code

The time-domain amplitude $A$ is the root mean square of finite PCM samples clipped to $[-1,1]$. For each finite FFT-bin reading $D_k$ in dB, the app derives relative digital power $q_k = 10^{\min(D_k,0)/10}$. It omits the DC bin and suppresses the spectrum when $A \le 10^{-6}$. The three bands are bass $(0,250]$ Hz, midrange $(250,2000]$ Hz, and treble above $2000$ Hz. For a band $b$, its fraction $p_b$ and effective drive $P_b$ are

$$
p_b = \frac{\sum_{k \in b} q_k}{\sum_{k > 0} q_k}, \qquad P_b = A^2 p_b.
$$

If the denominator is zero, the fractions and power-weighted centroid are zero. Otherwise the centroid is $\sum_{k > 0} f_k q_k / \sum_{k > 0} q_k$ in Hz. At steady nonzero gain, an amplitude multiplier $v$ scales $P_b$ approximately by $v^2$ while leaving $p_b$ approximately constant. The resulting quantities represent digital signal levels and carry no acoustic pressure calibration. RMS and other feature code · Power calculations

With Song response strength $g$ (default $1.60$), the target and per-frame update are

$$
u_b = 1 - e^{-45 g P_b}, \qquad x_b(t + \Delta t) = x_b(t) + (u_b - x_b(t))\bigl(1 - e^{-\Delta t / \tau_b}\bigr).
$$

| Time constant in seconds | Bass | Midrange | Treble |
| :--- | :---: | :---: | :---: |
| Attack when $u_b > x_b$ | 0.34 | 0.24 | 0.16 |
| Release otherwise | 0.63 | 0.50 | 0.39 |

For a fixed target this is the exact exponential update of $\dot{x}_b = (u_b - x_b)/\tau_b$. The blend coefficient lies between zero and one for any nonnegative $\Delta t$, so an update cannot overshoot a fixed target. Each state starts at zero. A decaying state below $10^{-6}$ snaps to zero when its target is zero. The response holds its state while visual motion is paused. Comparison filter

## What defines a Hopf fiber

View the unit three-sphere as $S^3 = \{(z_1,z_2) \in \mathbb{C}^2 : |z_1|^2 + |z_2|^2 = 1\}$. The gallery parameterizes a fiber by a polar angle $\theta$, azimuth $\phi$, and bead angle $\psi$. All three angles are in radians.

$$
(z_1,z_2) = \bigl(\cos(\theta/2)e^{i\psi},\ \sin(\theta/2)e^{i(\psi+\phi)}\bigr).
$$

The corresponding convention for the Hopf map $h : S^3 \to S^2$ is

$$
h(z_1,z_2) = \bigl(2\,\mathrm{Re}(\bar{z}_1 z_2),\ 2\,\mathrm{Im}(\bar{z}_1 z_2),\ |z_1|^2 - |z_2|^2\bigr)
= \bigl(\sin\theta\cos\phi,\ \sin\theta\sin\phi,\ \cos\theta\bigr).
$$

The common factor $e^{i\psi}$ cancels from $\bar{z}_1 z_2$. Varying $\psi$ traces the entire fiber over the same $S^2$ point for fixed $(\theta,\phi)$. To draw the fiber in three dimensions, the code stereographically projects the four coordinates $(\mathrm{Re}\,z_1,\ \mathrm{Im}\,z_1,\ \mathrm{Re}\,z_2,\ \mathrm{Im}\,z_2)$ from $(0,0,0,1)$. With $a = \cos(\theta/2)$ and $b = \sin(\theta/2)$, that projection is

$$
r(\psi) = \frac{(a\cos\psi,\ a\sin\psi,\ b\cos(\psi+\phi))}{1 - b\sin(\psi+\phi)}.
$$

The app then applies its camera projection to the curve and bead. The display samples seven fibers and lets $(\theta_i,\phi_i)$ evolve with the shared material cycle. A temperature or humidity edit can also change $\theta_i$ because of the climate offset below. At a fixed shared cycle phase and fixed environmental settings in the matched comparison, the explicit song offset changes only $\psi$. Fiber sampling and projection

## Bead phase, climate, and light

For shared material cycle phase $u \in [0,1)$ and zero-based fiber index $i$, the marker position in laps is

$$
v_i = \mathrm{frac}\left(2u + \frac{0.81i}{2\pi} + p_{\mathrm{climate}} + p_{\mathrm{song}}\right), \qquad \psi_i = 2\pi v_i.
$$

The leading term gives two laps per material cycle. The glow cue follows the bead and peaks at $v_i = 0.5$. A steady offset shifts the bead’s position, and a changing offset contributes $2\pi \dot{p}_{\mathrm{song}}$ rad/s to the along-fiber angular rate. The matched comparison uses the captured reference climate to set the common clock. In single-row mode, audio can influence the general material clock and the optional Hopf oscillator can add a small tilt to the displayed fiber family. Gallery code · Clock and view modes

Temperature $T$ is in °C and relative humidity $\mathrm{RH}$ is on the 0–100 scale. The normalized deviations and base offsets are

$$
\begin{aligned}
u_T &= \mathrm{clip}((T-24)/36,-1,1), & u_H &= \mathrm{clip}((\mathrm{RH}-48)/52,-1,1),\\
p &= 0.105u_T - 0.075u_H, & \ell &= 0.14u_T + 0.085u_H.
\end{aligned}
$$

Here $p$ is in bead laps and $\ell$ is an offset in the polar angle $\theta$, in radians. The reference uses its captured offsets $p_0$ and $\ell_0$. In the driven row, Hopf sensitivity $G$ (default $1.8$) gives

$$
\begin{aligned}
p_{\mathrm{climate}} &= p_0 + 0.39\tanh\left(\frac{G(p - p_0)}{0.39}\right), \\
\ell_{\mathrm{driven}} &= \ell_0 + 0.35\tanh\left(\frac{G(\ell - \ell_0)}{0.35}\right), \\
p_{\mathrm{song}} &= 0.10\tanh\left(\frac{G(0.080 x_{\mathrm{bass}} + 0.036 x_{\mathrm{mid}} - 0.069 x_{\mathrm{treble}})}{0.10}\right).
\end{aligned}
$$

Bass and midrange contribute a lead. Treble contributes a lag. Their weighted combination sets the net direction, and its magnitude is bounded by $0.10$ laps. The reference always has $p_{\mathrm{song}} = 0$. The environment and sensitivity each ease with a $0.32$ s time constant. Input and sensitivity mappings · Reference smoothing

For fabric lighting, if $a$ is the light azimuth and $E$ is the elevation control, the internal elevation is $e = \arctan(0.5) + (E - 27^\circ)$ after converting the difference to radians. The source direction is $\hat{\ell} = (\sin a\cos e,\ \sin e,\ \cos a\cos e)$. For a surface normal $\hat{n}$ and relative intensity $I$, the cloth exposure multiplies by $Q / Q_0$, where $Q = 0.30 + 0.70 I \max(0, \hat{n} \cdot \hat{\ell})$ and $Q_0$ uses the default light on the same normal. For trace brightness the gallery uses the front-facing normal and clips $(Q / Q_0)^{0.75}$ to $[0.45,1.65]$. The color-phase control separately rotates the trace palette. Surface and trace lighting

## What the cloth does with the same bands

For the driven cloth, $S = \sum_b x_b$, the response amplitude is $R = \tanh(1.55 S)$, and normalized band weights are $w_b = x_b / \max(10^{-5}, S)$. The pigment pattern has a separate, wrapped phase $\delta$ with per-frame update $\delta \leftarrow \bigl(\delta + \Delta t(0.54 x_{\mathrm{bass}} + 0.36 x_{\mathrm{mid}} + 0.23 x_{\mathrm{treble}})\bigr) \bmod 2\pi$. The shader uses the weighted frequency factor $w_{\mathrm{bass}} + 1.45 w_{\mathrm{mid}} + 2.4 w_{\mathrm{treble}}$ to change the spatial frequency of a moving band. If $V$ is the resulting local pattern weight, the RGB chroma rotates about the gray axis by

$$
\alpha = R(1.26 - 0.26 R)(1.8 w_{\mathrm{bass}} + 0.72 w_{\mathrm{mid}} - 1.65 w_{\mathrm{treble}})(0.46 + 0.89 V).
$$

The shader adds a band-weighted iridescent accent, then applies the climate color transfer, directional exposure, and tone mapping. Each visual style supplies its own base color and texture. The pigment formula is procedural, with no mass-conservation equation or measured textile parameters. The reference receives $R = 0$ and bypasses the song-driven pigment transformation. Pigment phase and response · Pigment shader

## Optional numerical dynamics

The Hopf / limit cycle option integrates a planar oscillator with a decaying third coordinate. In simulation time, letting $r^2 = x^2 + y^2$, $\omega = 2\pi$, and $F$ denote the audio forcing vector, the model is

$$
(\dot{x},\dot{y},\dot{z}) = \bigl((1 - r^2)x - \omega y,\ \omega x + (1 - r^2)y,\ -z\bigr) + F.
$$

With $F = 0$ and $r > 0$, $\dot{r} = r(1 - r^2)$, so the seed approaches the stable unit circle. The Lorenz option uses $(\dot{x},\dot{y},\dot{z}) = \bigl(10(y - x),\ x(28 - z) - y,\ xy - \frac{8}{3}z\bigr) + F$. In single-row mode the app can feed bounded audio features into $F$, with digital RMS gating the full vector. In comparison mode both rows receive the output of the same unforced model. The limit-cycle oscillator and the $S^3 \to S^2$ geometric construction are separate. ODEs and state mapping · Unforced comparison

The solver seeds its initial state deterministically and advances by fixed-step fourth-order Runge–Kutta with $\Delta t_{\mathrm{sim}} = 1/240$ s. Its diagnostics track guard resets, dropped steps, and invalid features. Up to $120$ substeps are processed per tick. A nonfinite component or a state component with magnitude above $1000$ triggers a reset. The ODE has no spatial grid or boundary conditions. These settings define a bounded numerical procedure. They give no global stability guarantee or evidence of chaos in a particular song-driven run. Integrator and guards

## Reproduce a check

1. Turn on the driven and reference rows. Open Trajectory plots, find Hopf fibration, and pause visual motion. With no track playing, capture a reference at 24 °C and 48% RH. Use $1.8\times$ Hopf sensitivity.
2. Change only the driven temperature to 34 °C. Once the controls settle, the formula gives a lead of $0.05219$ laps and a polar-angle offset of $0.06908$ rad, or $3.96^\circ$, relative to the reference at the same shared phase.
3. Return to the captured settings, resume visual motion, and play a local track. Compare the reference and driven beads on their matching curves. As an arithmetic check, a steady, ideal bass-only input at digital RMS $0.10$ gives $x_{\mathrm{bass}} \approx 0.51325$ and a bead lead of $0.06286$ laps at the default gains. Real decoded tracks can have energy in several bands. Pausing audio lets the phase offset decay while the shared cycle continues.


Literature Citations:

1.) Čindrak, S., Donvil, B., Lüdge, K., & Jaurigue, L. (2024). Enhancing the performance of quantum reservoir computing and solving the time-complexity problem by artificial memory restriction. Physical Review Research, 6. https://doi.org/10.1103/physrevresearch.6.013051

Cited by: 42

2.) Grigorenko, I., & Grigorenko, E. (2003). Chaotic Dynamics of the Fractional Lorenz System. Physical Review Letters, 91. https://doi.org/10.1103/physrevlett.91.034101

Cited by: 1015

3.) Harris, F. J. (1978). On the use of windows for harmonic analysis with the discrete Fourier transform. Proceedings of the IEEE, 66, 51–83. https://doi.org/10.1109/proc.1978.10837

 Cited by: 11846

4.) Hopf, H. (1964). Über die Abbildungen der dreidimensionalen Sphäre auf die Kugelfläche. Selecta Heinz Hopf, 38–63. https://doi.org/10.1007/978-3-662-25046-4_4

Cited by: 745

5.) Li, B., & Furukawa, T. (2022). DRM-Based Colour Photometric Stereo Using Diffuse-Specular Separation for Non-Lambertian Surfaces. Journal of Imaging, 8, 40. https://doi.org/10.3390/jimaging8020040

Cited by: 6

6.) Lyons, D. W. (2003). An Elementary Introduction to the Hopf Fibration. Mathematics Magazine, 76, 87–98. https://doi.org/10.1080/0025570x.2003.11953158

Cited by: 5

7.) Peeters, G., Giordano, B. L., Susini, P., Misdariis, N., & McAdams, S. (2011). The Timbre Toolbox: Extracting audio descriptors from musical signals. The Journal of the Acoustical Society of America, 130, 2902–2916. https://doi.org/10.1121/1.3642604

Cited by: 715

8.) Stuart, J. T. (1958). On the non-linear mechanics of hydrodynamic stability. Journal of Fluid Mechanics, 4, 1–21. https://doi.org/10.1017/s0022112058000276

Cited by: 827

9.) Välimäki, V., & Reiss, J. (2016). All About Audio Equalization: Solutions and Frontiers. Applied Sciences, 6, 129. https://doi.org/10.3390/app605012

Cited by: 259
