# Optimization‑for‑Machine‑Learning
Many tasks in statistical learning — like building estimators or classifiers — reduce to minimizing an empirical risk. This repository explores optimization methods as the backbone of practical machine learning, grounded in the theory of optimization.

## 📁 Repository structure
| File | Description |
|------|--------------|
| `TP_MNIST_ALEJOS_RODRIGUEZ.ipynb` | A Jupyter Notebook focusing on the MNIST dataset and exploring optimization‑based methods in training a classifier. |
| `data_center_TP_notebook_ALEJOS_ARRIETA.ipynb` | Another notebook exploring a “data center” dataset / scenario (via a data matrix) and optimization methods in that context. |
| `data_center_data_matrix.npy` | Raw data matrix used in the “data center” notebook. |
| `data_center_helper.py` | A helper Python script with utilities for loading/processing the data center dataset and supporting the notebook. |
| `LICENSE` | MIT License for the project. |
| `README.md` | (this file) Provides overview, usage instructions, and context. |

## 🎯 Purpose & Motivation
The goal of this project is to provide a hands‑on exploration of optimization techniques applied to machine learning tasks.

Key motivations:
- Highlight how optimization algorithms (gradient descent, variants, maybe second‑order, coordinate descent, etc.) play a role in practical ML.  
- Provide worked notebooks that apply these methods on real datasets (e.g., MNIST, a “data center” dataset) so that one can compare different optimization strategies, observe convergence behaviour, trade‑offs (speed vs accuracy), etc.  
- Serve both as educational material and a base for further experimentation.

## 📝 Notebooks overview
### 1. TP_MNIST_ALEJOS_RODRIGUEZ.ipynb
- Dataset: MNIST handwritten digits.
- Objective: Train a classifier and explore different optimization methods.
- Structure: Data preprocessing → model definition → optimization/training → evaluation.

### 2. data_center_TP_notebook_ALEJOS_ARRIETA.ipynb
- Dataset: Data center dataset from `data_center_data_matrix.npy`.
- Objective: Explore optimization in a domain‑specific context.
- Structure: Data loading → model definition → optimization → evaluation.

## 🚀 Getting started
### Prerequisites
- Python 3.x  
- Jupyter Notebook / JupyterLab  
- Required packages: `numpy`, `scipy`, `matplotlib`, `pandas`, `scikit‑learn`

### Installation
```bash
git clone https://github.com/fredo123aaa/Optimization-for-Machine-Learning.git
cd Optimization-for-Machine-Learning
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt  # or manually install dependencies
jupyter notebook
```

## 📊 Learning outcomes
- Understand optimization as the core of machine learning model training.
- See how solver choice and parameters affect learning performance.
- Compare optimization methods on benchmark and real‑world datasets.

## 🧩 Extensions
- Add solvers like RMSProp, Adam, L‑BFGS, etc.
- Test different datasets (e.g., CIFAR, Kaggle).
- Add convergence visualizations and benchmarks.

## 📝 References
- Inspired by courses like *Optimization for Machine Learning* (EPFL).  
- Textbook: *Convex Optimization for Machine Learning* (Now Publishers).

## 📄 License
This project is licensed under the **MIT License**.
