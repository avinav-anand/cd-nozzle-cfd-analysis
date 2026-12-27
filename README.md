# 2D Compressible Flow Analysis: Converging-Diverging Nozzle

Numerical simulation of compressible air flow through a 2D planar converging-diverging (C-D) duct using **ANSYS Fluent 2024 R2**. This repository covers a baseline inviscid subsonic verification (Phase 1) and will extend to supersonic flow with normal shock capturing (Phase 2).

## Project Structure
- `geometry/` — 2D planar half-domain CAD model
- `mesh/` — Mesh overview and quality metrics
- `01_subsonic_inviscid/` — Phase 1 contours, centerline XY plots, and exported data
- `02_supersonic/` — Phase 2 supersonic flow & normal shock *(in progress)*
- `scripts/` — Python post-processing & 1D analytical validation scripts

---

## Phase 1: Subsonic Inviscid Baseline

### Geometry & Mesh
- **Domain:** 2D planar half-domain with a `symmetry` centerline boundary ($L = 0.85\text{ m}$, throat at $x \approx 0.38\text{ m}$).
- **Elements:** 7,714 predominantly `Quad4` elements.
- **Orthogonal Quality:** Min $0.7568$, Average $0.99707$ (Std. Dev. $0.0109$).

### Key Centerline & Wall Results
- **Mach Number (centerline):** Accelerates from $M \approx 0.44$ (inlet) to $M \approx 0.59$ (throat), then diffuses to $M \approx 0.35$ (outlet).
- **Static Pressure (gauge, centerline):** $2.21 \times 10^5\text{ Pa}$ (inlet) $\rightarrow$ $1.89 \times 10^5\text{ Pa}$ (throat) $\rightarrow$ $2.37 \times 10^5\text{ Pa}$ (outlet).
- **Stagnation Properties:** Nearly constant along the centerline ($T_0 \approx 293.0\text{ K}$, $P_{0,\text{abs}} \approx 368.2\text{ kPa}$ assuming $P_{\text{op}} = 101{,}325\text{ Pa}$).
- **2D Throat Curvature Effect:** Wall curvature drives stronger local acceleration at the throat wall ($M_{\text{wall}} = 0.747$, $P_{\text{wall,gauge}} = 1.53 \times 10^5\text{ Pa}$) compared to the centerline ($M_{\text{axis}} = 0.59$), demonstrating radial pressure gradients not captured by 1D isentropic theory.

---

## Phase 2: Supersonic Flow & Normal Shock *(In Progress)*
- Mapped structured quad mesh refinement (`Face Meshing`) to eliminate the mid-domain seam
- Grid Independence Study (3 mesh levels + GCI)
- Normal shock capturing across multiple back-pressure ratios ($P_b/P_0$)
- Validation against 1D analytical isentropic and normal-shock relations in Python