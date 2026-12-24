# DFT Study of Moiré Interfaces in Delafossite CuAlO₂

**Chase Adamson** · Faculty advisor: **Dr. Guru Khalsa** · Department of Physics, University of North Texas · Senior capstone, January–December 2026

CuAlO₂ is a p-type transparent conducting oxide. This project used density functional theory (Quantum ESPRESSO, PBEsol) on TACC's Lonestar6 supercomputer to find which interface between two CuAlO₂ films is best suited for twisted (moiré) bilayers. Three interface terminations were tested in both crystal polytypes (2H and 3R). The aim was to find which interfaces are easiest to make and how the interface changes the electronic structure.

**Main result:** the **O–O** interface has the smallest energy variation across the moiré pattern, followed by Cu–Cu and then the standard Cu–O interface. That order is the same in both polytypes.

## Key numbers

| | |
|---|---|
| Interface cells studied | 6 (3 terminations × 2 polytypes) |
| Registry grid per cell | 12 × 12 = 144 stackings, reduced by symmetry to **19** (2H O–O, Cu–Cu) or **31** (others) unique calculations |
| Registry scan jobs (final generation) | **633**, finished in about 2 days 20 hours |
| Slurm jobs run on Lonestar6 over the project | **5,200+** |
| Agreement between symmetry-equivalent registries | within **0.14 meV** |
| Speedup per registry job from k-point pools | 9 min → 3.5 min (**2.6×**) |
| Speedup per moiré SCF iteration (local Thomas–Fermi mixing, 4 nodes) | 160 s → 49 s (**3.3×**) |
| Largest moiré cell | 666 atoms (9.43° twist, 37 primitive cells per layer) |

## 1. Energy landscape across the moiré cell

In a small-angle moiré bilayer, each region of the pattern looks locally like the two films shifted sideways by some amount (a *registry*). Calculating the energy at every registry maps out the energy landscape of the whole moiré cell without simulating thousands of atoms at once.

![12×12 energy landscapes](results/12x12-energy.png)

*Minimum energy at each registry, relative to the lowest registry of the same cell. Top row: 2H; bottom row: 3R.*

**Energy spread across the cell (max − min):**

| Termination | 2H (meV) | 3R (meV) | Lowest-energy registry |
|---|---|---|---|
| **O–O** | **248** | **273** | (0, 0) |
| Cu–Cu | 448 | 474 | (1/3, 2/3) |
| Cu–O (standard) | 779 | 793 | (0, 0) |

- A smaller spread means the interface is easier to make with a uniform moiré pattern. **O–O is about 3× flatter than the standard Cu–O interface.**
- **2H and 3R agree:** the same order, the same lowest-energy registry for each termination, spreads within 10% of each other and optimal separations within 0.03 Å. Results for one polytype largely carry over to the other.
- The Cu–Cu minimum sits exactly at the high-symmetry stacking (1/3, 2/3). Coarser 4×4 and 5×5 grids miss that point, so the grid size was chosen as a multiple of 3.
- The 12×12 scans reproduce the October 4×4 scans at the 16 registries they share: separations within 0.04–0.06 Å, with the same pattern and order ([comparison](results/4x4-october-scans.png)).

![12×12 optimal separations](results/12x12-separation.png)

*Optimal interlayer separation at each registry.*

Optimal interface separations range from 1.68–1.86 Å (Cu–O), 2.02–2.16 Å (O–O) and 1.82–2.28 Å (Cu–Cu).

## 2. Symmetry reduction

![Registry symmetry classes](results/registry-symmetry-grid.png)

*Filled circles: registries that were calculated, one per symmetry class. Open circles: registries with the same energy as a filled one. Stars: the three high-symmetry stackings.*

Every cell keeps the threefold axis and mirror planes of delafossite (point group C₃ᵥ, 6 operations). The 2H O–O and Cu–Cu interfaces look the same from above and below, which adds a layer-swap symmetry (12 operations). Sorting the 144 registries into classes cuts each scan to 19 or 31 calculations, **a 4.6–7.6× reduction**. The calculated energies confirm the classes: registries in the same class agree to within 0.14 meV.

## 3. Electronic structure: when do the films start to interact?

![DOS vs separation](results/dos-vs-separation.png)

*Density of states (2H) at the optimal separation and at +1, +4 and +10 Å.*

| DOS at the Fermi level (states/eV/cell) | Optimal | +1 Å | +4 Å | +10 Å |
|---|---|---|---|---|
| Cu–O, (0, 0) | 7.6 | 9.9 | 15.2 | 15.3 |
| O–O, (0, 0) | 21.4 | 23.9 | 25.4 | 25.5 |
| Cu–Cu, (0, 0) | 4.0 | 2.2 | 3.3 | 3.4 |
| Cu–Cu, (1/3, 2/3) | 3.0 | 2.2 | 3.1 | 3.4 |
| **O–O band gap (eV)** | **2.55** | 2.67 | 2.69 | 2.69 |

- **The films decouple beyond about 4 Å:** the +4 Å and +10 Å curves are the same.
- Bringing the films together lowers the DOS at the Fermi level in every case except Cu–Cu at (0, 0). In the O–O cell, it also narrows the band gap by 0.14 eV.
- PBEsol underestimates the band gap of CuAlO₂, so the trends matter more than the absolute gap.

## 4. Full moiré supercells (9.43° twist)

Moiré supercells with 518–666 atoms (37 primitive cells per layer) were run as a direct check on the registry picture.

| Cell | Atoms | Relaxation energy | Status |
|---|---|---|---|
| **O–O** | 518 | **−37.8 eV (−73 meV/atom)** over 31 BFGS steps | converged |
| Cu–O (standard) | 592 | −19.6 eV (−33 meV/atom) after 8 steps | in progress |
| Cu–Cu | 666 | −8.1 eV (−12 meV/atom) after 7 steps | in progress |

- The relaxed O–O supercell has a **nearly uniform interface separation of 2.49–2.50 Å**, compared with the 2.05–2.16 Å the registry scans predict. It shows almost no moiré modulation in its separation.
- Most of the relaxation energy comes from the layers themselves. In every AlO₂ layer, the two O–Al spacings changed from 0.97/0.97 Å to about 0.78/1.13 Å, and the Cu–O bonds shortened from 1.85 to 1.78 Å.
- **What this means:** the registry scans kept each film nearly rigid and moved only the separation. To predict the separation of a relaxed moiré cell, a registry scan needs a full relaxation at each registry. Small moiré supercells are a practical way to check registry-scan predictions.

## Methods (short version)

- **Code and functional:** Quantum ESPRESSO, PBEsol, PAW pseudopotentials (pslibrary 1.0.0), no symmetry, conv_thr 10⁻⁹ Ry.
- **Convergence:** ecutwfc scanned from 70 to 112 Ry across 12 k-point meshes (tolerance 5 × 10⁻⁴ Ry). Converged at ecutwfc **91 Ry**, ecutrho **1092 Ry**, **8×8×1** k-points, for both polytypes.
- **Cells:** two-film slabs with one sliding interface and about 16–17 Å of vacuum on the other side ([cells](results/cells.png)).
- **Registry scan:** at each registry, three or more interlayer separations, with a quadratic fit for the optimal separation and energy. The maps are interpolated on a torus, since the registry space wraps around.
- **DOS:** nscf on 3× the scf k-density (23×23×2 for 2H), tetrahedron method.
- **Moiré:** 9.43° supercells, 80 Ry, Γ point, BFGS relax to forces below 10⁻³ Ry/Bohr.
- **Workflow:** Python (input generation, bookkeeping, pandas analysis, plotting), ASE and Bash/Slurm. The code was written largely by hand in the first months and later with Claude and Claude Code. Jobs ran on 1 node (registry) or 4 nodes (moiré), with 128 MPI ranks in 8 k-point pools.

More detail: [`methods/`](methods/).

## Data

[`data/registry_scan_12x12.csv`](data/registry_scan_12x12.csv) holds the optimal separation (Å) and energy relative to the cell minimum (meV) at every calculated registry, for all six cells. These are the values behind the energy-spread table above.

## Repository layout

```
README.md            results and key numbers (this page)
results/             figures from the final report (December 2026)
data/                12×12 registry-scan results (CSV)
methods/             structure, moiré geometry and registry-scan method
archive/             October 2026 poster results (4×4 scans), kept for reference
```

## References

1. H. Kawazoe et al., *Nature* **389**, 939 (1997).
2. R. Bistritzer & A. H. MacDonald, *PNAS* **108**, 12233 (2011).
3. Y. Cao et al., *Nature* **556**, 80 (2018); *Nature* **556**, 43 (2018).
4. P. Giannozzi et al., *J. Phys.: Condens. Matter* **21**, 395502 (2009); **29**, 465901 (2017).
5. J. P. Perdew et al., *Phys. Rev. Lett.* **100**, 136406 (2008).
6. A. Dal Corso, *Comput. Mater. Sci.* **95**, 337 (2014).
7. R. Gillen & J. Robertson, *Phys. Rev. B* **84**, 035125 (2011).

## Acknowledgments

Computing resources were provided by the Texas Advanced Computing Center (TACC) at The University of Texas at Austin.
