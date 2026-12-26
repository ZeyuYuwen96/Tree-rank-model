# Tree-Rank Bayesian Vector Autoregression

Exploratory Python notebooks for tree-structured Bayesian vector autoregression (VAR), related to the collaborative research published as:

> Duan, Leo L., Zeyu Yuwen, George Michailidis, and Zhengwu Zhang (2023). “Low Tree-Rank Bayesian Vector Autoregression Models.” *Journal of Machine Learning Research* 24(286): 1–35. [Read the paper](https://jmlr.org/papers/v24/22-0360.html).

## Background

A high-dimensional VAR models temporal dependence among many time series. Its autoregressive coefficient matrices can be large, making regularization and interpretable dependence graphs important. The published work studies a Bayesian tree-rank prior for sparse, connected temporal dependence networks.

## Repository contents

- [`illustration.ipynb`](illustration.ipynb) explores weighted graphs and spanning-tree calculations. It uses PyTorch matrix operations and derivatives to calculate tree-related quantities, then visualizes graphs with NetworkX.
- [`tree rank hmc.ipynb`](tree%20rank%20hmc.ipynb) explores a tree-sparse Bayesian VAR in PyTorch. It constructs a posterior log density, uses MAP optimization for initialization, experiments with Hamiltonian Monte Carlo and NUTS through `hamiltorch`, and inspects posterior edge probabilities and model fit.
- [`time_series.pkl`](time_series.pkl) is loaded by the HMC notebook as input time-series data. Its original source, preprocessing, and permission to redistribute are not documented here; those details need confirmation before the file is reused or redistributed elsewhere.

## Relationship to the published implementation

[Leo Duan's Spanning-Tree-VAR repository](https://github.com/leoduan/Spanning-Tree-VAR) contains the R/C++ research implementation and simulation scripts associated with the paper. The notebooks here are separate Python explorations. They are not a complete reproduction of the published experiments or the primary implementation of the method.

## Software and status

The notebooks use Python with NumPy, PyTorch, Matplotlib, NetworkX, Pandas, and `hamiltorch`. They are research-stage materials: dependencies are not pinned, and compatibility with current software versions has not been independently verified. This repository is maintained as an archive of these explorations.

## Citation

If you use the methodology from the published research, please cite:

Duan, Leo L., Zeyu Yuwen, George Michailidis, and Zhengwu Zhang (2023). “Low Tree-Rank Bayesian Vector Autoregression Models.” *Journal of Machine Learning Research* 24(286): 1–35. https://jmlr.org/papers/v24/22-0360.html
