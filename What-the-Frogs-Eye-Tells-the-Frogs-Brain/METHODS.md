# Methods and interpretive notes

## Original article versus this computational demonstration

Lettvin, Maturana, McCulloch and Pitts (1959) measured responses from optic-nerve fibers in frogs and grouped them into four operational classes: sustained contrast, net convexity, moving edge and net dimming. They also discussed their organized projections in the optic tectum. **They did not propose the equations below.** The notebook implements a modern, engineered visual pipeline intended to illustrate how local visual signals can support action.

## Input and synthetic scenes

- Image: `H=128`, `W=192` grayscale pixels in the interval [0,1].
- Sampling: `FPS=40`, `N=96`, duration 2.4 s, `DT=0.025 s`.
- Scenes: `fly`, `shadow`, `moving_edge`; all are generated locally with random seed 19.
- Virtual camera: `f=170 px`, assumed prey radius `R=0.0065 m`.
- The approaching fly moves from `Z=0.46 m` to `0.063 m`, with projected radius `r≈fR/Z`; this is only the generator's hidden truth until evaluation.

Set `J_t(x,y)=log(max(I_t(x,y),0.01))` and `ΔJ_t=J_t-J_(t-1)`. Let `G_σ` denote Gaussian blur in the spatial axes.

## F1: sustained contrast

```text
F1_t = || grad( G_1.0 * J_t ) ||_2
```

This responds to sharp boundaries even when the object is static. It does not exactly implement sustained firing or retinal adaptation.

## F2: net convexity / dark blob proxy

For each spatial scale `σ ∈ {1.5,2.2,3.2,4.6,6.5,9.2,13.0}`, compute the Hessian of `G_σ*J`. If `λ_min` is the smaller eigenvalue:

```text
F2_t(x,y) = max_σ max(0, σ² λ_min(Hessian(G_σ * J_t))(x,y))
σ_best(x,y) = argmax_σ ...
r_initial ≈ sqrt(2) σ_best
```

The positive eigenvalue test emphasizes concave-up **dark blob centers** in log intensity, not the exact outline curvature or cellular physiology described in the paper. The blob centroid and body area refine apparent target radius.

## F3: moving edges

```text
F3_t = G_1.2 * abs( ΔJ_t - median_xy(ΔJ_t) )
```

Subtracting the per-frame global median suppresses uniform illumination changes while leaving local temporal variation.

## F4: net dimming

```text
D_t = max(0, -(G_4.0 * ΔJ_t))
F4_t = 0.86 F4_(t-1) + D_t
```

The global spatial median of F4 is used to inhibit firing under substantial field-wide darkening. F4 is **not** by itself a predator detector.

## Tracking, depth and decision

The candidate detector extracts the strongest F2 response inside a margin of 18 px, then calculates local darkness, an area-based radius and a connected-component centroid. It uses tuned thresholds for F1, F2, F3, contrast, component area and global F4. A brief positional memory is supported while the track remains coherent.

Monocular size-to-distance approximation (only valid under an assumed physical prey radius):

```text
Z_hat = (f * R) / r_hat
v_Z = slope(least_squares_fit(t, Z_hat), recent up to 10 observations)
Z_contact = Z_hat + v_Z * Δt_tongue
x_contact = x_hat + v_x * Δt_tongue
y_contact = y_hat + v_y * Δt_tongue
TTC ≈ -Z_hat / v_Z       when v_Z < 0
```

A virtual tongue launches on a persistent track (at least five observations) if closing speed is less than -0.025 m/s, `0 < Z_contact <= 0.105 m`, and predicted target angle is at most 14 degrees. The contact is evaluated after a nominal 0.10 s delay (four frames). Aim-point tolerance is 13 px. The evaluator alone accesses synthetic ground truth.

## Three checks

- **Fly:** successful strike is possible when depth and aim constraints are met.
- **Shadow:** no prey; evaluates whether global dimming leads to false strikes.
- **Moving edge:** no prey; tests the preference for compact dark objects over a large moving boundary.

The notebook prints the actual results after execution; do not assume a successful capture without running it. The user-supplied static GIF preview has `SEARCH`, `Estimated Z: nan`, and thus represents only an early frame, not proof of capture.

## Limitations and future work

This is synthetic and parameter-tuned for its scenario, with no calibration across real prey species, camera optics, retinal physiology, or biomechanics. The CPU fallback is a reference implementation, not a GB10 performance measurement. Investigate sensitivity to camera focal length and prey size; run channel-ablation experiments; add real recordings and occlusions; implement closed-loop control; measure separate precision/recall, capture success, false launches and GPU throughput.

## Citation

J. Y. Lettvin, H. R. Maturana, W. S. McCulloch and W. H. Pitts, *What the Frog's Eye Tells the Frog's Brain*, Proceedings of the IRE, 47(11), 1940–1951 (1959). DOI: https://doi.org/10.1109/JRPROC.1959.287207
