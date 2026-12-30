---
layout: page
title: Research
permalink: /research/
---

<script>
  window.MathJax = { tex: { inlineMath: [['$', '$'], ['\\(', '\\)']] } };
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>


I study how ions and electrons carry energy through the solar wind and into planetary magnetospheres. Heavy ions, such as helium, oxygen and sodium, are my main tool: because their mass and charge differ from protons, their velocity distributions record where the plasma came from and how it was heated and accelerated.

## Where the solar wind comes from

Magnetic switchbacks are sudden reversals of the solar wind magnetic field. Where they form, in the corona or in the solar wind itself, has been debated since Parker Solar Probe found them in abundance close to the Sun. Heavy-ion charge states settle this kind of question: they are fixed low in the corona, so they act as a record of where the plasma left the Sun.

We joined solar remote sensing with Solar Orbiter's in situ heavy-ion measurements. A differential emission measure analysis of the source region gives the coronal electron temperature and density; from these, the charge states the plasma should carry can be predicted and compared with what Solar Orbiter measured. The result points to switchbacks forming in the solar wind while carrying plasma with closed-loop signatures, suggesting that both are needed.
*[Coburn et al., Nature Astronomy, 2026](https://doi.org/10.1038/s41550-026-02928-0).* Read the European Space Agency's press release: [Solar Orbiter tracks origin of mysterious magnetic switchbacks](https://www.esa.int/Science_Exploration/Space_Science/Solar_Orbiter_tracks_origin_of_mysterious_magnetic_switchbacks).

![Coronal electron temperature and density profiles and the charge-state ratios they predict, compared with Solar Orbiter]({{ '/assets/images/switchback_charge_states.png' | relative_url }})

*(a) Electron temperature and (b) electron density against height above the Sun, $R - 1$, for three cases matched to the differential emission measure at $R_{\mathrm{DEM}}$ (grey band: its range), compared with [Cranmer et al. (2007)](https://doi.org/10.1086/518001) and [Landi (2008)](https://ui.adsabs.harvard.edu/search/q=author%3A%22Landi%2C%20E%22%20year%3A2008%20bibstem%3AApJ). (c–e) The charge-state ratios $n_{\mathrm{C}^{6+}}/n_{\mathrm{C}^{4+}}$, $n_{\mathrm{C}^{6+}}/n_{\mathrm{C}^{5+}}$ and $n_{\mathrm{O}^{7+}}/n_{\mathrm{O}^{6+}}$ that each case produces as they freeze in, against Solar Orbiter measurements for average conditions (triangles) and at the peak of the reversal region (squares).*

## How magnetic reconnection heats heavy ions

Magnetic reconnection converts magnetic energy into particle energy, but heavier ions respond to it differently from protons. Solar Orbiter's Heavy Ion Sensor resolves more than a dozen heavy-ion species, from helium to iron, crossing a reconnecting switchback boundary, which turns one event into a test of how heating depends on mass and charge.

I compare the jump in temperature and speed of each species, from each inflow region into the exhaust, with what simple pick-up and Alfvénic predictions give, and test the picture with hybrid simulations built from the observed conditions. The working hypothesis is that heavy-ion pick-up depends on the interpenetrating proton beams in the exhaust.

![Heavy-ion temperature and speed jumps across a reconnection exhaust]({{ '/assets/images/heavy_ion_jumps.png' | relative_url }})

*Left: the temperature jump $\Delta T_i = T_{i,\mathrm{ex}} - T_{i,k}$ from each inflow region $k$ into the exhaust, against mass ratio $m_i/m_p$, for Region 1 (blue, inside the switchback) and Region 2 (green). Dashed lines: $\Delta T = m_i v_{A,L}^2/3$ for each region; black line: beam pick-up, $\Delta T = m_i \Delta V^2/3$ with $\Delta V = 88$ km/s; grey band: the 10th–90th percentiles of $\Delta V$. Right: the heavy-ion speed relative to the protons, $u_i - \lvert \mathbf{u}_p \rvert $, against mass per charge $A/Q$, in Region 1, Region 2 and the exhaust (red), with predictions for each.*

## Heavy ions in Mercury's magnetosphere

Mercury's thin exosphere releases sodium ions into a small, fast-responding magnetosphere. Because sodium is 23 times heavier than a proton, its gyroradius can be comparable to the thickness of the magnetotail current sheet, so sodium can change how that sheet behaves. I study what these heavy ions do, using:

- global hybrid simulations of Mercury with the LatHyS code, with and without planetary sodium ions, under realistic solar wind conditions;
- theory and local simulations of magnetotail current sheets (below);
- particle tracing of sodium ions through the simulated fields, to follow where planetary ions go.

<!-- Reminder: Jess to add a figure or video here. -->

## Current sheet instabilities with heavy ions

Thin current sheets, like those in Mercury's magnetotail, can kink or reconnect. Which happens, and how fast, depends on the ions carrying the current. I use local two-dimensional hybrid simulations of a double Harris current sheet with four ion populations, hot sheet and background protons and sodium ions, to see how sodium changes the kink instability and how energy moves between the field and each species. The aim is a linear theory of the kink with arbitrary charge-to-mass ratio for each species, tested against these runs.

![The kink instability of a double current sheet with protons and sodium ions]({{ '/assets/images/kink_sodium_snapshots.png' | relative_url }})

*A double Harris current sheet in the $y$–$z$ plane, from $t = 0$ to $400\,\Omega_p^{-1}$, lengths in $d_p$. Top row: $B_x/B_0$, with the black contour at $B_x = 0$. Lower rows: the density $n/n_h$ of each population: sheet protons, background protons, sheet sodium and background sodium.*

![Energy exchange between the field and each ion population during the kink]({{ '/assets/images/kink_sodium_energy.png' | relative_url }})

*Left: box-averaged changes in magnetic energy $W_B$ and in the bulk ($K$) and thermal ($U$) energy of each population, normalised to $W_B(0)$. Middle: the work done by the electric field on each population, $\int \mathbf{J} \cdot \mathbf{E}\, dt$; negative values mean the population feeds the field. Right: the energies of the $y$-dependent perturbations.*

## What limits the electron heat flux

Electrons carry most of the heat in the solar wind. In a collisional plasma the heat flux follows [Spitzer and Härm (1953)](https://doi.org/10.1103/PhysRev.89.977); in the weakly collisional solar wind it falls below that, and what limits it is still open. I test empirical heat-flux closures against more than a decade of Wind electron measurements: how the heat flux depends on the parallel Knudsen number, plasma beta and magnetic fluctuations, and where it departs from the collisional prediction. In parallel, a quasilinear model asks whether whistler waves can supply the missing limit.

This builds on our review, *Electron-Mediated Transport* ([Coburn et al., Space Science Reviews, 2026](https://doi.org/10.1007/s11214-026-01328-0)), which brings together electron transport in space, astrophysical and laboratory plasmas, and on earlier work on how wave–particle interactions regulate the heat flux, using Solar Orbiter electron measurements ([Coburn et al., The Astrophysical Journal, 2024](https://doi.org/10.3847/1538-4357/ad1329)).

![Whistler growth from the measured electron distribution and the observed wave spectrum]({{ '/assets/images/electron_heat_flux_fig4.png' | relative_url }})

*Top left: the pitch-angle gradient of the measured electron distribution, $\partial F_{\mathrm{trunc}}/\partial \alpha$, at the resonant velocity $v_\parallel = V_e(k_\parallel^{\mathrm{res}}, -1)$, against $v_\parallel/v_{\mathrm{th}}^e$ and $v_\perp/v_{\mathrm{th}}^e$. Top right: the resulting growth rate $\gamma(\mathbf{k})/|\Omega_e|$ against $k_\parallel$. Bottom left: the normalised electron velocity distribution. Bottom right: the measured magnetic power $|\tilde{B}/B_0|^2$ against $k_\parallel$ and spacecraft-frame frequency $f_{\mathrm{sc}}$, from two methods. The vertical lines mark the same wavenumbers in each panel. Figure 4 of [Coburn et al., The Astrophysical Journal, 2024](https://doi.org/10.3847/1538-4357/ad1329).*

## Turbulence and collisionality

The solar wind is turbulent, and its turbulence passes energy from large scales down to the scales where protons and electrons are heated. Which interactions act at each scale depends on how collisional the plasma is, and in the solar wind that is set less by binary collisions than by an effective mean free path.

My doctorate measured that effective mean free path for solar wind protons, from a newly calibrated 25-year Wind data set of the proton pressure tensor and a kinetic magnetohydrodynamic model with an effective collision operator ([Coburn, Chen and Squire, Journal of Plasma Physics, 2022](https://doi.org/10.1017/S0022377822000836)). Before that, I worked on the turbulent energy cascade and proton heating in the solar wind using third-order moment methods (Coburn et al., [2012](https://doi.org/10.1088/0004-637X/754/2/93), [2014](https://doi.org/10.1088/0004-637X/786/1/52), [2015](https://doi.org/10.1098/rsta.2014.0150)), and on the cascade in incompressible magnetohydrodynamics ([Coburn and Sorriso-Valvo, 2019](https://doi.org/10.3390/fluids4030163)).

![Regimes of interaction in turbulent wavenumber space]({{ '/assets/images/turbulence_regimes.png' | relative_url }})

*Left: regimes of interaction in $(k_\perp, k_\parallel)$, from fluid-like at large scales, through proton stochastic and resonant interactions, to kinetic protons with fluid electrons and electron interactions, bounded by the effective mean free paths $\lambda_{p,\mathrm{mfp}}^{\mathrm{eff}}$ and $\lambda_{e,\mathrm{mfp}}^{\mathrm{eff}}$, the resonant wavenumbers $k_{p,\mathrm{res}}$ and $k_{e,\mathrm{res}}$, and the gyroradii $\rho_p$ and $\rho_e$, with isotropic, [Goldreich–Sridhar (1995)](https://doi.org/10.1086/175121) and [Boldyrev (2006)](https://doi.org/10.1103/PhysRevLett.96.115002) anisotropy. Right: the same regimes on the magnetic power spectrum $\mathrm{Tr}\,\mathcal{P}(\mathbf{B})$, with local and non-local, forward and inverse transfer. From [Verscharen et al., "Transport of electrons in tangled magnetic fields", Space Science Reviews, 2026](https://arxiv.org/abs/2605.04293).*
