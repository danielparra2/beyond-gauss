# Beyond Gauss: the electric field of real, finite shapes

### What the textbook infinite idealizations miss

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Plotly](https://img.shields.io/badge/Plotly-interactive-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Textbooks solve the symmetric **infinite** cases in one line with Gauss's law, so the field looks
trivial and uniform. Real objects are **finite** — wires have ends, disks and plates have edges,
cylinders have caps — so the symmetry breaks and the shortcut no longer applies. This repository
integrates Coulomb's law directly for six finite shapes and puts each result beside the infinite
prediction.

```math
\vec E(\vec r) = \frac{1}{4\pi\varepsilon_0}\int \frac{(\vec r-\vec r\,')\,dq'}{|\vec r-\vec r\,'|^{3}}
```

| Infinite geometry | Gauss field |
|---|---|
| Infinite wire | $E_\rho = 2k\lambda/\rho$ |
| Infinite plane | $E_z = \sigma/2\varepsilon_0$ (uniform, perpendicular) |
| Infinite cylinder | $E_\rho = 2k\lambda_{\text{eff}}/\rho$ |

---

## How much does it change?

<p align="center">
  <img src="figures/comparison.png" alt="Infinite plane vs finite disk: uniform arrows vs fringe field at the edge" width="100%">
</p>

**Left, infinite plane (Gauss):** every arrow is perpendicular and identical — zero lateral field.
**Right, finite disk (Coulomb):** the centre looks the same, but at the edge the arrows bend
outward. That lateral component is the **fringe field**, which the infinite model predicts as
exactly zero.

---

## The six shapes

<p align="center">
  <img src="figures/wire.png" alt="Finite charged wire" width="45%">
  &nbsp;
  <img src="figures/cylinder.png" alt="Finite solid cylinder" width="45%">
</p>

- **Finite wire** (length $L$): the ends produce a non-zero axial component $E_z$ that the infinite
  wire does not have.
- **Finite solid cylinder** (radius $R$, length $L$): caps break the translational symmetry; far
  from the caps it recovers the infinite-cylinder field.

<p align="center">
  <img src="figures/ring.png" alt="Charged ring" width="45%">
  &nbsp;
  <img src="figures/disk.png" alt="Uniform disk" width="45%">
</p>

- **Thin ring** (radius $R$): on the plane the field points inward for $r<R$ and outward for $r>R$,
  vanishing at the centre.
- **Uniform disk** (radius $R$): close to the surface it reproduces the infinite-sheet value; far
  away it becomes a point charge.

<p align="center">
  <img src="figures/plate.png" alt="Finite square plate" width="45%">
  &nbsp;
  <img src="figures/sphere.png" alt="Uniform solid sphere" width="45%">
</p>

- **Finite square plate** (side $a$): the corners and edges bend the field outward, the clearest
  fringe-field case.
- **Uniform solid sphere** (radius $R$): the exception — finite yet fully symmetric, so Gauss still
  works outside.

<details>
<summary><b>Closed forms and limits</b> (click)</summary>

With $k = 1/(4\pi\varepsilon_0)$, the code sets $k = 1$. On the axis:

```math
\mathrm{wire:}\quad E_\rho = \frac{k\lambda}{\rho}\left(\frac{a}{\sqrt{\rho^2+a^2}}-\frac{b}{\sqrt{\rho^2+b^2}}\right),
```

```math
\mathrm{disk:}\quad E_z(z) = 2\pi k\sigma\,\mathrm{sgn}(z)\left[1-\frac{|z|}{\sqrt{z^2+R^2}}\right],
```

```math
\mathrm{plate:}\quad E_z(z) = 4k\sigma\,\arctan\!\left(\frac{a^2}{2z\sqrt{4z^2+2a^2}}\right),
```

```math
\mathrm{ring:}\quad E_z(z) = \frac{kQz}{(z^2+R^2)^{3/2}},
\qquad
\mathrm{sphere:}\quad E = \frac{kQ}{r^2}\ (r>R).
```

Each limit $z\to0$, $L\to\infty$ or $r\to\infty$ recovers the corresponding infinite or point-charge
result.

</details>

---

## Method and verification

Each shape becomes a cloud of point charges with Gauss–Legendre weights, and the field is the direct
sum

```math
\vec E(\vec r) \approx k\sum_i w_i\,\frac{\vec r-\vec r_i}{|\vec r-\vec r_i|^{3}}.
```

The numeric field is checked against the closed forms:

```
wire 1.6e-14 · ring 1.7e-14 · disk 4.4e-14 · cylinder 1.6e-13 · plate 4.0e-15 · sphere 2.8e-13
```

Points outside the charge reach machine precision. Inside a solid the $1/r^2$ singularity needs a
finer grid, so the figures show exterior points only for the cylinder and the sphere.

---

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python campo.py
```

Writes `figures/<shape>.html` (interactive, rotate and hover) and `<shape>.png` (static, needs
`kaleido` + Chrome). Arrow colour is $\log_{10}|\vec E|$: teal = weak, mustard = medium,
terracotta = strong.

---

## The cat field

<p align="center">
  <img src="figures/cat.png" alt="Electric field of a cat-shaped charge distribution" width="80%">
</p>

Positive charge on a cat silhouette (head + two ears) and two negative charges at the eyes, all in
the plane $z=0$ — same Coulomb integral, no special treatment.

*Code: MIT. Written by Daniel Parra Parra, 2026.*
