# pDME-experiments

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17686519.svg)](https://doi.org/10.5281/zenodo.17686519)

Experimental validation for **Probabilistic Descriptive Medium Eta (p-DME)**.

**Paper**: "Probabilistic Descriptive Medium Eta: Extending Categorical Semantics to Stochastic Transport and Update Operations"  
**DOI**: [10.5281/zenodo.17686519](https://doi.org/10.5281/zenodo.17686519)

---

## Key Finding: Transport Dominance

Experiments revealed unexpected constant JSD behavior (~0.15 bits) regardless of semantic distance Δ, contrary to Theorem 3's linear scaling prediction. This "Transport Dominance" occurs when deterministic transport dominates stochastic updates.

---

## Repository Structure

```
pDME-experiments/
├── config/
│   └── experiment_config.yaml   # All experimental parameters
├── notebooks/
│   ├── experiment_1_1.ipynb     # Linear scaling test
│   ├── experiment_diagnostic.ipynb  # Operations validation
│   └── experiment_point_mass.ipynb  # Robustness check
├── data/                         # Raw results (JSON/CSV)
│   ├── exp_1_1_results.json
│   ├── exp_1_1_data.csv
│   ├── diagnostic_results.json
│   ├── exp_point_mass_results.json
│   ├── fig_b4_comparison_data.json
│   └── table6_2_variance_analysis.csv
├── figures/                      # Publication figures (PNG/PDF)
│   ├── fig6_2_jsd_vs_delta.png
│   ├── fig6_3_operations_test.pdf
│   ├── fig6_4_path_convergence.pdf
│   └── fig_b4_point_mass_comparison.pdf
├── requirements.txt              # Python dependencies
├── LICENSE                       # MIT License
└── README.md                     # This file
```

---

## Quick Start

### Installation

```bash
# Clone repository
git clone https://github.com/motohasi/pDME-experiments.git
cd pDME-experiments

# Create virtual environment (recommended)
python3.10 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running Experiments

**Option 1: Interactive (Jupyter)**
```bash
jupyter notebook notebooks/experiment_1_1.ipynb
```

**Option 2: Command-line (non-interactive)**
```bash
python -m jupyter nbconvert --to notebook --execute notebooks/experiment_1_1.ipynb
```

**Expected outputs**:
- Results: `data/exp_1_1_results.json`
- Figures: `figures/fig6_2_jsd_vs_delta.png`

**Expected runtime**: ~45 minutes per experiment (8-core CPU, 16GB RAM)

---

## Experiments

### 1. Linear Scaling Test (`experiment_1_1.ipynb`)
Tests Theorem 3.1's prediction that JSD scales linearly with semantic distance Δ.

**Result**: No linear scaling observed (slope ≈ 0, R² = 0.28)  
**Conclusion**: Transport Dominance regime detected

**Configuration**:
- Sample size: 10,000 per distribution
- Runs: 100 independent trials
- Δ range: [0.1, 2.0] (10 points)
- Random seed: 42

### 2. Diagnostic Analysis (`experiment_diagnostic.ipynb`)
Validates that transport and update operations function correctly in isolation.

**Tests**:
- Transport operation: Mean shift verification
- Update operation: Variance contraction verification

**Result**: Both operations perform as expected. Both paths converge to same mean location.

### 3. Robustness Check (`experiment_point_mass.ipynb`)
Tests whether Transport Dominance depends on initial distribution choice.

**Method**: Point mass initialization (all samples start at identical location)  
**Result**: Even stronger independence (R² = 0.00), confirming initialization-independent phenomenon

---

## Configuration

All experimental parameters are specified in `config/experiment_config.yaml`:

```yaml
# Core parameters
gamma: 0.5                  # Tolerance
t_converge: 50             # Langevin convergence time
n_samples: 10000           # Samples per distribution
n_runs: 100                # Independent trials

# Transport parameters
sigma_transport: 0.3       # Gaussian noise std dev

# Update parameters (Langevin dynamics)
alpha: 0.1                 # Diffusion coefficient
dt: 0.01                   # Time step
n_steps: 50                # Number of iterations

# Divergence measure
divergence:
  measure: jensen_shannon
  base: 2                  # Bits
  kde_bandwidth: 0.05      # Silverman's rule
```

**Random seed**: 42 (for full reproducibility)

---

## Data Format

### Experiment Results (JSON)

**File**: `data/exp_1_1_results.json`

```json
{
  "experiment_id": "exp_1_1_linear_scaling",
  "configuration": {
    "gamma": 0.5,
    "t_converge": 50,
    "n_samples": 10000,
    "n_runs": 100
  },
  "results": {
    "delta_values": [0.1, 0.2, ..., 2.0],
    "jsd_means": [...],
    "jsd_ci_lower": [...],
    "jsd_ci_upper": [...],
    "regression": {
      "slope": -0.000326,
      "intercept": 0.1549,
      "r_squared": 0.2787,
      "p_value": 0.1168
    }
  }
}
```

### Raw Data (CSV)

**File**: `data/exp_1_1_data.csv`

| delta | run | jsd   | mean_ut_x | mean_tu_x | var_ut | var_tu |
| ----- | --- | ----- | --------- | --------- | ------ | ------ |
| 0.1   | 1   | 0.152 | 0.601     | 0.598     | 0.082  | 0.051  |
| ...   | ... | ...   | ...       | ...       | ...    | ...    |

---

## Verification

Verify that your results match the published values:

```bash
# Check configuration integrity
python -c "import yaml; print(yaml.safe_load(open('config/experiment_config.yaml')))"

# Verify random seed initialization
python -c "import numpy as np; np.random.seed(42); print(np.random.rand(5))"
# Expected: [0.374540, 0.950714, 0.731994, 0.598658, 0.156019]

# Check data integrity (if checksums file exists)
# sha256sum -c data/checksums.txt
```

**Expected results** (Experiment 1.1):
- Mean JSD: 0.155 bits (±0.002)
- Slope: -0.000326 (95% CI: [-0.001, 0.0005])
- R²: 0.2787
- p-value: 0.1168 (not significant)

---

## Troubleshooting

### Issue 1: Inconsistent Results

**Symptom**: JSD values differ significantly from published values (>10% deviation)

**Possible causes**:
- Random seed not set correctly
- Different NumPy version
- Insufficient convergence time

**Solutions**:
```bash
# Verify NumPy version
pip show numpy
# Should be: 1.24.0

# Check random seed in config
grep "random_seed" config/experiment_config.yaml
# Should be: random_seed: 42

# Re-run with verbose output
jupyter notebook notebooks/experiment_1_1.ipynb
# Check convergence diagnostics in output
```

### Issue 2: Out of Memory

**Symptom**: Kernel dies during experiment execution

**Cause**: Insufficient RAM (requires ~8 GB for `n_samples=10000`)

**Solutions**:
```yaml
# Option 1: Reduce sample size (in config/experiment_config.yaml)
n_samples: 5000  # Instead of 10000

# Option 2: Run in batches
n_runs: 10  # Run 10 times instead of 100 at once
```

Note: Reducing `n_samples` increases variance but preserves qualitative results.

### Issue 3: KDE Bandwidth Warning

**Symptom**: Warning message: "Bandwidth selection may be suboptimal for high-dimensional data"

**Cause**: Silverman's rule sensitivity to sample size

**Solutions**:
```yaml
# Option 1: Increase sample size (if memory permits)
n_samples: 20000

# Option 2: Use Scott's rule (modify config)
divergence:
  kde_bandwidth: "scott"  # Instead of 0.05
```

### Issue 4: Jupyter Kernel Not Found

**Symptom**: "Kernel not found" error when opening notebooks

**Solution**:
```bash
# Install Jupyter kernel in virtual environment
python -m ipykernel install --user --name=pDME-venv --display-name="Python (pDME)"

# Select kernel in Jupyter: Kernel > Change Kernel > Python (pDME)
```

---

## Dependencies

**Python**: 3.10+

**Core libraries** (see `requirements.txt` for exact versions):
- **numpy** (1.24.0): Array operations, random number generation
- **scipy** (1.10.0): Statistical functions, KDE
- **matplotlib** (3.7.0): Visualization
- **pandas** (2.0.0): Data manipulation
- **scikit-learn** (1.2.0): Linear regression, bootstrap
- **jupyter** (1.0.0): Interactive notebooks

**Installation**:
```bash
pip install -r requirements.txt
```

**Optional** (for containerization):
- Docker 20.10+
- See `docker/Dockerfile` (if provided)

---

## Citation

If you use this code or data, please cite:

```bibtex
@misc{motohasi2025pdme,
  author = {Motohasi, Masanari},
  title = {Probabilistic Descriptive Medium Eta: Extending Categorical 
           Semantics to Stochastic Transport and Update Operations},
  year = {2025},
  doi = {10.5281/zenodo.17686519},
  url = {https://doi.org/10.5281/zenodo.17686519}
}
```

---

## License

**Code**: MIT License  
**Data and Documentation**: CC-BY 4.0

See `LICENSE` file for full details.

**Summary**:
- ✅ Free to use, modify, and distribute
- ✅ Commercial use allowed
- ✅ Attribution required
- ❌ No warranty provided

---

## Related Work

- **Deterministic DME**: [Descriptive Medium Eta (DME): A Recursive Grothendieck-style Medium for Meaning Mediation with γ-Hierarchy](https://doi.org/10.5281/zenodo.17406190)
- **YURUism Philosophy**: [YURUism: Redefining 55+ Concepts for Harmony, Unlocking Potential, and Shaping a World of Ease](https://www.worldcat.org/isbn/9798386987961) (ISBN: 979-8386987961)

---

## Contact

**Author**: Masanari Motohasi  
**Repository**: https://github.com/motohasi/pDME-experiments  
**Issues**: Please use GitHub Issues for bug reports and questions

---

## Acknowledgments

This research was conducted independently without institutional affiliation. The author thanks the Applied Category Theory and probability theory communities for foundational work that made this research possible.

---

**Version**: 1.1  
**Last Updated**: 2025-11-23  
**Status**: Publication-ready
