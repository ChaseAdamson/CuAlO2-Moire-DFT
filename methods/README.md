# CuAlO₂, moiré interfaces & methods

## CuAlO₂ geometry

<img src="figures/bulk-cualo2-structure.png" alt="Bulk CuAlO2 delafossite structure" width="300">

Atom colors: **light blue** = Al, **red** = O, **dark blue** = Cu.

- Aluminum at the corners
- Oxygen tightly bonded with aluminum
- Copper separating the layers
- Tiles 3D space in the bulk crystal
- Hexagonal symmetry

## Crystals and translational symmetry

<img src="figures/lattice-vectors.png" alt="2D hexagonal lattice with lattice vectors a and b" width="400">

Because crystals have translational symmetry, shifting a crystal by a lattice vector (any whole-number combination of **a** and **b**) leaves its geometry unchanged.

## Moiré lattices

<img src="figures/moire-lattice.png" alt="Moiré pattern formed by two twisted lattices" width="600">

A moiré lattice forms when two crystal layers are twisted relative to each other. Wherever the local shift between the layers happens to be a lattice vector, nothing has changed, so that spot looks just like the origin. This is what makes the moiré pattern repeat.

## Problem

One difficulty in engineering moiré interfaces is the energy variation across the moiré cell. A large energy variation makes a moiré interface very hard to synthesize.

## Method

Within small regions of the moiré cell, the local displacement between the two layers is roughly constant. The cell can therefore be coarsely divided into a grid of **registries**. Each registry is one fixed sideways shift of the top layer relative to the bottom layer, given in fractions of **a** and **b**.

For each interface termination:

1. The energy at each registry is calculated at several interlayer separations, producing a 3D energy scan (shift in *a* × shift in *b* × separation).
2. A stationary point in separation is found at each registry.
3. This gives a **registry-dependent energy** and a **registry-dependent equilibrium interlayer separation** for that termination.

Calculations were done with density functional theory in Quantum ESPRESSO [5, 6] on TACC's Lonestar6 cluster.

Final generation: 12×12 grids reduced by symmetry, three or more separations per registry, quadratic fit for the optimum. Full settings and results are in the [main README](../README.md). The October 4×4 results are in [`../archive/october-2026-poster/`](../archive/october-2026-poster/).
