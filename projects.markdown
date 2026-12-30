---
layout: page
title: Projects
permalink: /projects/
---

<script>
  window.MathJax = { tex: { inlineMath: [['$', '$'], ['\\(', '\\)']] } };
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

## Hermite–Laguerre quasilinear theory of parallel ion instabilities

Quasilinear evolution of the proton cyclotron and parallel firehose instabilities in which the whole shape of the proton distribution evolves, expanded in Hermite functions along the field and Laguerre functions across it, instead of being kept bi-Maxwellian. Includes phase mixing of the background, collisions and free-energy diagnostics, and is benchmarked against [Astfalk and Jenko (2018)](https://doi.org/10.1029/2017JA025143).

![The parallel proton firehose compared with Astfalk and Jenko (2018)]({{ '/assets/images/hermite_laguerre_quasilinear.png' | relative_url }})

[Documentation](https://jessecob13.github.io/hermite-laguerre-quasilinear/) · [Code on GitHub](https://github.com/jessecob13/hermite-laguerre-quasilinear)

## Spectral transforms of velocity distribution functions

Python scripts that expand plasma velocity distribution functions in orthogonal functions (Hermite, Hermite–Laguerre, Hermite–Hermite–Hermite and Laguerre–Legendre), so that beams, anisotropies and other departures from a Maxwellian are described by a small set of coefficients, with smooth derivatives for quasilinear theory.

![One-dimensional Hermite transform of a noisy model distribution with a beam]({{ '/assets/images/spectral_transforms_hermite.png' | relative_url }})

[Documentation](https://jessecob13.github.io/spectral-transforms/) · [Code on GitHub](https://github.com/jessecob13/spectral-transforms)

## Electron heat flux: a Hermite–Laguerre quasilinear model

The electron version of the quasilinear model: a temperature gradient drives the heat flux, collisions relax it, and parallel whistler waves scatter the electrons. It reproduces the [Spitzer–Härm](https://doi.org/10.1103/PhysRev.89.977) heat flux in the collisional limit and is built to find where, and why, the solar wind heat flux departs from it.

![The collisional heat flux compared with Spitzer and Härm]({{ '/assets/images/electron_heat_flux.png' | relative_url }})

[Documentation](https://jessecob13.github.io/electron-heat-flux-quasilinear/) · [Code on GitHub](https://github.com/jessecob13/electron-heat-flux-quasilinear)

## Kinetic magnetohydrodynamics with Bhatnagar–Gross–Krook collisions

Linear normal modes of kinetic magnetohydrodynamics with a Bhatnagar–Gross–Krook collision operator, which take the solar wind's compressive fluctuations continuously from the collisionless to the collisional limit through an effective mean free path. Written during my doctorate, with derivation notes.

![Slow-mode damping and frequency against proton beta]({{ '/assets/images/kmhd_bgk.png' | relative_url }})

[Documentation](https://jessecob13.github.io/kmhd-bgk/) · [Code on GitHub](https://github.com/jessecob13/kmhd-bgk)

## Collisionless isotropisation of the solar wind

Analysis of pressure and magnetic-field correlations in Parker Solar Probe, Solar Orbiter and Wind data, compared with effectively collisional kinetic magnetohydrodynamics, to ask how the nearly collisionless solar wind keeps its pressure close to isotropic. Includes the modulation instability.

![Model correlation and amplitude ratio against proton beta]({{ '/assets/images/collisionless_isotropisation.png' | relative_url }})

[Documentation](https://jessecob13.github.io/collisionless-isotropisation/) · [Code on GitHub](https://github.com/jessecob13/collisionless-isotropisation)

## Heavy ions and the parametric decay instability

A large-amplitude Alfvén wave in the solar wind can decay into a forward acoustic wave and a backward Alfvén wave. Helium ions, about 4% of the solar wind by number, drift relative to the protons and change which modes take part and how fast they grow. This solver finds the growth rates of the parametric decay instability for a proton–helium–electron plasma by locating the roots of the dispersion relation in the complex plane. It was built by the team I led at the Solar Orbiter Hackathon (November 2025) and is part of the collisionless isotropisation code.

![Growth rate and normal modes of the parametric decay instability with helium]({{ '/assets/images/parametric_decay_helium.png' | relative_url }})

*Top: the growth rate of the parametric decay instability, $\gamma^{\mathrm{PDI}}/\omega_{c,p}$, against wavenumber $k v_{A,p}/\omega_{c,p}$. Bottom: the real frequencies $\omega/\omega_{c,p}$ of the normal modes. The parameters are in the box, with $\eta$ the helium-to-proton density ratio and $\beta_p$, $\beta_a$ and $\beta_e$ the proton, helium and electron plasma betas.*

![Fastest-growing oblique modes of the parametric decay instability with helium]({{ '/assets/images/parametric_decay_oblique.png' | relative_url }})

*The parametric decay instability for oblique wavevectors, in $(k_\parallel/k_0, k_\perp/k_0)$, for helium with $m_i/m_p = 4$, $Z_i = 2$, $\eta = n_i/n_p = 0.04$, drift $U = V_i/v_{Ap} = 0.9$, pump amplitude $A = (\delta B_0/B_0)^2 = 0.3$ and pump frequency $\omega_0/\Omega_p = 0.0975$. Left: the growth rate of the fastest-growing mode, $\gamma/\omega_0$, with the maximum marked by the cross. Middle: its real frequency $\mathrm{Re}(\omega)/\omega_0$. Right: its compressibility, $\delta B_\parallel/\delta B$.*

[Code on GitHub](https://github.com/jessecob13/collisionless-isotropisation)

## Notes

### An alternative contour for the Landau problem

A mathematical note with Francesco Valentini on the inverse Laplace transform of the potential in the linearised Vlasov–Poisson system: closing the Bromwich contour with a half circle and applying Jordan's lemma shows that the solutions are initial-time rather than time-asymptotic.

![The alternative integration contour in the complex plane]({{ '/assets/images/landau_contour.png' | relative_url }})

[Read the note (PDF)]({{ '/assets/notes/alternative_contour_vlasov_poisson.pdf' | relative_url }})
