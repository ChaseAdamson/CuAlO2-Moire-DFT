# Data

`registry_scan_12x12.csv`: one row per calculated registry.

| Column | Meaning |
|---|---|
| polytype | 2H or 3R |
| termination | Cu-O (standard), O-O or Cu-Cu |
| fa, fb | sideways shift of the top film, as fractions of lattice vectors a and b |
| sep_opt_A | optimal interlayer separation at the interface (Å), from a quadratic fit |
| dE_meV | energy at that separation, relative to the lowest registry of the same cell (meV) |
| source | "12x12 symmetry-unique registry" or "refined reference registry" (high-symmetry and reference points refined separately) |

Registries not listed have the same values as their symmetry partner (see `results/registry-symmetry-grid.png`).
