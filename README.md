# 1D Viscous Burgers' Equation — Sparse PDE Discovery Demo

An educational, beginner-friendly demonstration of **data-driven governing PDE discovery** using **Sequential Thresholded Least Squares (STLSQ)**, inspired by sparse PDE discovery frameworks such as **SINDy / PDE-FIND** and **MAGE** (*Multimodal Agentic Governing Equation Discovery*).

---

## Objective

Recover the hidden governing partial differential equation from a small synthetic spatiotemporal dataset of the 1D viscous Burgers' equation:

$$u_t = -u \, u_x + \nu \, u_{xx}, \qquad \nu = 0.01$$

- **Spatial domain:** $x \in [-1, 1)$ with periodic boundary conditions ($N_x = 128$ points)
- **Initial condition:** $u(x, 0) = -\sin(\pi x)$
- **Time span:** $t \in [0, 0.5]$ with $N_t = 101$ equally spaced snapshots ($\Delta t = 0.005$)

---

## Project Files

| File | Description |
| :--- | :--- |
| `burgers_pde_discovery.ipynb` | Executed Jupyter notebook covering data generation, stability checks, blind STLSQ discovery, evaluation, and threshold sensitivity. |
| `burgers_dataset.csv` | Generated tidy CSV dataset (`12,928` rows) with columns `t`, `x`, and `u`. |
| `burgers_dataset.npz` | Generated NumPy archive containing arrays `x` `(128,)`, `t` `(101,)`, and `u` `(101, 128)`. |
| `figures/01_burgers_evolution.png` | Initial condition, later snapshots, and space-time contour plot with the 70/30 train/test split. |
| `figures/02_true_vs_predicted_ut.png` | Held-out test comparison of true vs. predicted $u_t$ (spatial profiles, parity scatter plot, absolute error map). |
| `figures/03_threshold_sensitivity.png` | Effect of varying the normalized STLSQ threshold $\lambda$ on active term count and test-set RMSE. |
| `README.md` | Project documentation and usage instructions. |

---

## How to Run

### 1. Prerequisites
Install Python 3.10+ and the required scientific Python packages:

```bash
pip install numpy scipy pandas matplotlib jupyter
```

### 2. Run the Notebook Interactively
Launch Jupyter Lab or Jupyter Notebook from the project folder and open `burgers_pde_discovery.ipynb`:

```bash
jupyter lab burgers_pde_discovery.ipynb
```

Or execute the entire notebook from the command line:

```bash
jupyter nbconvert --to notebook --execute --inplace burgers_pde_discovery.ipynb
```

Running the notebook regenerates `burgers_dataset.csv`, `burgers_dataset.npz`, and all presentation figures in `figures/`.

---

## Method & Key Results Summary

1. **Stable Numerical Solver:** Uses Fourier pseudo-spectral spatial differentiation on a periodic grid (`endpoint=False`) paired with SciPy's adaptive 5th-order Runge-Kutta (`RK45`) integrator (`rtol=1e-10`, `atol=1e-12`). Total $L_2$ energy decays monotonically (`1.000000 -> 0.759352`) and agrees with a fine $N_x = 512$ reference within `1.810e-04`.
2. **Chronological Split & Blind Discovery:** The saved CSV is split chronologically into **71 training snapshots** ($t \in [0, 0.35]$) and **30 test snapshots** ($t \in [0.355, 0.50]$), with derivatives estimated strictly inside each partition (spectral in $x$, cubic spline in $t$, 2 edge snapshots trimmed per partition).
3. **10-Term Candidate Library:** `1`, `u`, `u^2`, `u^3`, `u_x`, `u_xx`, `u_xxx`, `u*u_x`, `u^2*u_x`, `u*u_xx`.
4. **Recovered Equation (`threshold = 0.05`):**
   - **Discovered PDE:** `u_t = 0.010000*u_xx - 1.000000*u*u_x`
   - **Coefficient recovery:** `u*u_x = -0.99999999` (abs error `6.002e-09`), `u_xx = +0.01000000` (abs error `1.539e-09`), all 8 unnecessary terms exactly `0.0`.
   - **Overall RMS coefficient error:** `1.959e-09` (relative $L_2$ error `6.196e-09`).
   - **Test-set prediction:** `RMSE = 5.992e-07`, `NRMSE = 8.922e-07`, `R^2 = 1.0000000000`.
5. **Threshold Sensitivity:** Exact 2-term recovery holds across `lambda in [1e-6, 0.2]`; larger thresholds (`lambda >= 0.3`) drop the small diffusion term `u_xx`, breaking the shock balance and spiking test RMSE to `1.407`.
