# 2D Compressible Flow Analysis: Converging-Diverging Nozzle

Numerical simulation of compressible air flow through a 2D planar converging-diverging (C-D) duct using **ANSYS Fluent 2024 R2**. This project analyzes both a **subsonic inviscid baseline (Phase 1)** and a **choked supersonic expansion regime (Phase 2)**, verifying mass conservation, residual convergence, stagnation property preservation, and 2D wall-curvature effects.

---

## Project Structure

```text
cd-nozzle-cfd-analysis/
├── .gitignore
├── README.md
├── geometry/                # 2D planar half-domain geometry snapshot
├── mesh/                    # Mesh overview and orthogonal quality metrics
├── 01_subsonic_inviscid/    # Phase 1 contours, centerline XY plots, and verification data
│   ├── Contours/
│   ├── Plots/
│   └── Data/
└── 02_supersonic_inviscid/           # Phase 2 contours, scaled residuals, and mass flux report
    ├── contours/
    └── plots/