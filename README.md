# gamma-alumina-boron
DFT and GIPAW 11B NMR input files (Quantum ESPRESSO) for boron-doped gamma-alumina bulk, (001), and (110) surfaces.

Markdown
# Boron Incorporation in $\gamma$-Alumina: A DFT and $^{11}$B NMR Study of Bulk and Surface Coordination, Acidity, and Hydration Effects

This repository contains the Density Functional Theory (DFT) and Gauge-Including Projector Augmented-Wave (GIPAW) input files and optimized atomic structures supporting the manuscript:

> **Boron Incorporation in $\gamma$-Alumina: A DFT and $^{11}$B NMR Study of Bulk and Surface Coordination, Acidity, and Hydration Effects**  
> Inna M. Nangoi, Mateus J. F. Martins, Viviane S. Vaiss-Gouvêa, Sandra S. X. Chiaro, Luiz Silvino Chinelatto Jr, and Alexandre A. Leitão

---

## Repository Structure

- **`01_bulk/`**: Structural relaxation inputs for pristine bulk $\gamma$-Al$_2$O$_3$ (40-atom monoclinic cell), substitutional boron configurations (sites Al1–Al6), and GIPAW $^{11}$B NMR calculations (including the boric acid, H$_3$BO$_3$, reference).
- **`02_surface_001/`**: Inputs for the dehydroxylated $\gamma$-Al$_2$O$_3$(001) slab, substitutional boron sites (Al1–Al9), dissociated water adsorption at site B2, GIPAW NMR parameters, and CO probe adsorption configurations.
- **`03_surface_110/`**: Inputs for the hydroxylated $\gamma$-Al$_2$O$_3$(110) slab, substitutional boron sites (Al1–Al16), dissociated water adsorption at site B2, GIPAW NMR parameters, and CO and pyridine probe adsorption configurations.
- **`04_quadfit_simulations/`**: Parameters used for $^{11}$B MAS NMR spectral simulations in QUADFIT.

---

## Computational Details

- **Software:** [Quantum ESPRESSO](https://www.quantum-espresso.org/) (DFT and GIPAW modules), [QUADFIT](https://www.cccp.ac.uk/) (NMR spectral simulations), and [XCrySDen](http://www.xcrysden.org/) (visualization).
- **Functional & Dispersion:** PBE exchange–correlation functional with Grimme's D3 van der Waals correction (`PBE-D3`) and PAW pseudopotentials.
- **Plane-Wave Cutoff:** `60 Ry`.
- **Brillouin-Zone Sampling (Monkhorst–Pack):**
  - Bulk: $4 \times 2 \times 2$
  - (001) Surface: $4 \times 2 \times 1$
  - (110) Surface: $1 \times 2 \times 2$
- **Convergence Thresholds:** $10^{-4}\text{ Ry}$ for total energy and $10^{-3}\text{ Ry/Bohr}$ for atomic forces.
- **$^{11}$B NMR Reference:** Solid boric acid ($\text{H}_3\text{BO}_3$, $\delta_{\text{ref}} = 18.8\text{ ppm}$) and $^{11}$B nuclear quadrupole moment $Q = 4.049\text{ fm}^2$.

---

## Acknowledgments

This work was supported by CNPq (processes 311645/2023-2 and 2023/00314-7), FAPEMIG, Petrobras S/A – CENPES (process 2023/00488-5), CAPES, CENAPAD-SP, and LNCC/MCTI (Santos Dumont supercomputer).
