# Does Scaling Change Customer Groups?
### Comparing No Scaling, StandardScaler, and RobustScaler in K-Means Clustering

**Author:** Mohammad Hassaan (`26I-8000`) — Solo Project  
**Course:** Mathematical and Statistical Foundations (`DS5003`) · FAST-NUCES Islamabad  
**Instructor:** Mohsin Raza · Fall 2026  

---

## Project Overview

This project investigates how feature scaling affects **K-Means clustering** on the **UCI Wholesale Customers Dataset** (`440` clients, `6` continuous annual spending features). We compare three preprocessing setups under identical controlled parameters ($K = 4$, `k-means++`, `n_init = 20`) across **10 random seeds (`0–9`, 30 total runs)**:

1. **Baseline (No Scaling)**: Raw spending values in monetary units (`m.u.`).
2. **StandardScaler**: Zero mean and unit variance ($z = \frac{x - \mu}{\sigma}$).
3. **RobustScaler**: Centered at median and scaled by interquartile range ($z = \frac{x - Q_2}{\text{IQR}}$).

Discrete attributes (`Channel`: Horeca vs. Retail; `Region`: Lisbon, Oporto, Other) are withheld during training and used strictly for post-clustering interpretation.

---

## Key Results (30 Runs, Seeds 0–9)

Rather than ranking setups by Silhouette or Davies–Bouldin scores alone, we compare them using **pairwise Adjusted Rand Index (ARI) stability**, **cluster sizes**, and **median spending profiles in original values**:

| Configuration | Pairwise ARI Stability (Mean ± Std) | Cluster Sizes (Seed 0) | Silhouette (Std Space) | Davies–Bouldin (Std Space) | Key Takeaway |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **StandardScaler** | **0.9955 ± 0.0045** | `316, 110, 10, 4` | 0.3459 ± 0.0016 | 1.1048 ± 0.0466 | **Most Reliable Overall**: Highest seed-to-seed stability; separates Horeca (`316`) from Retail (`110`), plus two small heavy-spender groups (`10`, `4`). |
| **RobustScaler** | 0.9704 ± 0.0366 | `374, 33, 32, 1` | 0.4885 ± 0.0039 | 0.9208 ± 0.0098 | **Singleton Outlier Artifact**: Higher Silhouette/DB scores are inflated by isolating **Customer #183** into a 1-person cluster while merging 85% (`374`) into one group. |
| **Baseline (No Scaling)** | 0.9744 ± 0.0511 | `276, 95, 58, 11` | 0.3616 ± 0.0086 | 1.1404 ± 0.0167 | **Scale Dominated**: Balanced sizes, but clusters are driven by `Fresh` (`44.56%` variance) and `Grocery` (`25.16%` variance). |

### Inspection of the One-Customer Group (`RobustScaler` Cluster 2)
- **Customer #183** (`Horeca`, `Other Region`) spends **`47,943`** on `Delicassen` (**dataset maximum**, **49.66×** the dataset median of `965.5`), **`36,534`** on `Frozen` (**23.94×** median), and **`43,950`** on `Milk` (**12.12×** median), but only **`239`** on `Detergents_Paper` (`0.29×` median).
- Because `Delicassen` has a narrow IQR (`1,412.0`), `RobustScaler` maps Customer #183 to `+33.27 IQRs` above the median, isolating it into a 1-customer cluster.

### Limitation
- **$K = 4$ was fixed in advance** by the experimental specification rather than selected using an elbow curve or silhouette sweep over $K$.

---

## Repository Structure

```text
wholesale_customers_clustering/
├── data/
│   └── raw/
│       └── Wholesale_customers_data.csv      # UCI dataset (440 rows, 8 columns)
├── notebooks/
│   └── wholesale_customers_clustering.ipynb  # Executed end-to-end notebook
├── src/
│   ├── data_loader.py                        # Dataset loading, schema checks & EDA
│   ├── clustering.py                         # KMeans trainer, metrics & pairwise ARI
│   ├── experiments.py                        # 30-run experiment runner & median profiles
│   └── visualization.py                      # EDA, ARI, PCA & profile plots
├── models/                                   # Saved .joblib KMeans models & scalers
├── outputs/
│   ├── figures/                              # High-resolution PNG charts
│   └── tables/                               # Exported CSV results & summary tables
├── reports/
│   ├── 26I-8000_Paper.pdf                    # Final academic paper (PDF)
│   ├── Wholesale_Customers_Presentation.pptx # 8-slide PowerPoint presentation
│   ├── Wholesale_Customers_Presentation.pdf  # 8-slide PDF presentation
│   ├── Presentation_Script_English.docx      # 5–6 min recording script (English)
│   └── Presentation_Script_Roman_Urdu.docx   # 5–6 min recording script (Roman Urdu)
├── run_experiments.py                        # Run full 30-model pipeline
├── requirements.txt                          # Python dependencies
└── README.md
```

---

## How to Reproduce

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/wholesale_customers_clustering.git
cd wholesale_customers_clustering

# 2. Create a virtual environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. Run the complete 30-model experiment pipeline
python run_experiments.py
```

---

## References
1. Cardoso, M. (2014). *Wholesale customers* [Dataset]. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/292/wholesale+customers
2. Pedregosa, F., et al. (2011). *Scikit-learn: Machine Learning in Python*. JMLR, 12, 2825–2830.
3. Rousseeuw, P. J. (1987). *Silhouettes: A graphical aid to the interpretation and validation of cluster analysis*. J. Comput. Appl. Math., 20, 53–65.
4. Hubert, L., & Arabie, P. (1985). *Comparing partitions*. Journal of Classification, 2(1), 193–218.
5. Davies, D. L., & Bouldin, D. W. (1979). *A cluster separation measure*. IEEE TPAMI, 1(2), 224–227.
