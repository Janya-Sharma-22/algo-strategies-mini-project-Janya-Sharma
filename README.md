# algo-strategies-mini-project-<yourname>

> **Solving Real-World Problems Using Algorithmic Strategies**

---

## Project Overview

This mini-project demonstrates four algorithmic strategies applied to realistic problems, all implemented together in a single Google Colab notebook for convenience:

* **All tasks are bundled in:** `/algo_strategies_notebook.ipynb`

The four problems covered:

1. **Scheduling TV Commercials to Maximize Impact** — Greedy (Job Sequencing)
2. **Maximizing Profit with Limited Budget** — Dynamic Programming (0/1 Knapsack)
3. **Solving Sudoku Puzzle** — Backtracking
4. **Password Cracking (Naive)** — Brute-force (educational & safety-restricted demo)

Each section in the notebook includes:

* a clean, runnable Google Colab code cell
* algorithm implementation with comments
* performance profiling (time and memory where appropriate)
* visualization (Matplotlib) of trade-offs
* short analysis of complexity and real-world constraints

> NOTE: This project targets **Google Colab** as the execution environment. Local virtualenv instructions are provided for packaging and GitHub uploads.

---

## Repository Structure (actual)

```
algo-strategies-mini-project-Janya-Sharma/
│  └─ algo_strategies-notebook.ipynb 
├─ README.md
└─ .gitignore, requirements.txt
```

---

## Quick Start — Google Colab

1. Open Google Colab and upload (or open) `algo_strategies-notenook.ipynb`.
2. Run the top setup cell to ensure required packages are present. Example setup cell (copy/paste):

```python
# Colab setup: install required packages (Colab usually already has these)
!pip install -q matplotlib numpy memory_profiler

import numpy as np
import matplotlib.pyplot as plt
from memory_profiler import memory_usage
import time

print('Environment ready: NumPy', np.__version__, 'Matplotlib', plt.__version__)
```

3. Execute cells in order (each problem section is self-contained). Modify inputs where needed to experiment.

---

## Local Setup (optional — for GitHub and packaging)

If you want to create a local Python virtual environment and validate the code locally, follow these steps (tested on macOS/Linux/WSL; Windows users can use `python -m venv` and PowerShell):

```bash
# 1. Clone your private repo (replace <your-repo-url>)
git clone <your-repo-url>
cd algo-strategies-mini-project-<yourname>

# 2. Create virtual environment
python3 -m venv .venv

# 3. Activate venv
# macOS / Linux / WSL:
source .venv/bin/activate
# Windows (PowerShell):
# .\.venv\Scripts\Activate.ps1

# 4. Upgrade pip and install requirements
pip install --upgrade pip
pip install -r requirements.txt

```
---

## How the single Notebook is structured

* **Section 0: Workspace Bootstrap** — Setup cell, safety notes, and environment validation (test plot)
* **Section 1: Problem 1 — Greedy (Job Sequencing)**
* **Section 2: Problem 2 — 0/1 Knapsack (Dynamic Programming)**
* **Section 3: Problem 3 — Sudoku (Backtracking)**
* **Section 4: Problem 4 — Brute-force (Educational & Safety-Restricted)**
* **Section 5: Summary & References**

Each section contains an explanation, runnable code, profiling outputs, plots, and a short complexity analysis.

---

## Safety & Ethics (especially for Problem 4)

Problem 4 contains **only** safe, educational demonstrations:

* **No** code that attempts to brute-force or compromise real accounts by default.
* Demo code is intentionally restricted to tiny synthetic charsets/lengths and/or purely analytical simulations (search-space size and time estimates).

If you include any runnable brute-force demo, ensure it is constrained to synthetic passwords you own or generated for classroom use, and that you do not use it against real systems.

---

## License

This project is provided under the **MIT License** — feel free to modify for coursework. Add a `LICENSE` file if required by your institution.

---
