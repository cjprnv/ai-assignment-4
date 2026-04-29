# 🧩 CSP Algorithms

Classic **Constraint Satisfaction Problems (CSP)** solved in Python using backtracking, forward checking, and smart heuristics — including Map Coloring, Sudoku, and Cryptarithmetic.

## 📌 About

This repository implements a general-purpose CSP framework from scratch and applies it to four well-known problems from AI literature (Russell & Norvig, *Artificial Intelligence: A Modern Approach*). Each solution showcases how CSP techniques efficiently narrow down the search space.

## 📂 Contents

| File | Problem | Description |
|------|---------|-------------|
| `task1_australia_map_coloring.py` | **Australia Map Coloring** | Colors 7 states/territories with 3 colors such that no two adjacent regions share a color |
| `task2_telangana_map_coloring.py` | **Telangana Map Coloring** | Same approach applied to Telangana's districts |
| `task3_sudoku_csp.py` | **Sudoku** | Solves a 9×9 Sudoku puzzle by treating each cell as a CSP variable |
| `task4_cryptarithmetic.py` | **Cryptarithmetic** | Solves the classic SEND + MORE = MONEY puzzle |

## 🧠 Concepts & Techniques

- **Backtracking Search** — Systematic depth-first assignment with undo
- **Forward Checking** — Prunes domains of unassigned neighbors after each assignment
- **MRV Heuristic** — Minimum Remaining Values: pick the most constrained variable first
- **LCV Heuristic** — Least Constraining Value: prefer values that leave neighbors more options
- **Arc Consistency (AC-3)** — Propagates constraints to reduce domains early

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Standard Library | Data structures, logic |

## 🚀 Getting Started

### Prerequisites
- Python 3.7+

### Run a problem

```bash
# Clone the repo
git clone https://github.com/cjprnv/csp-algorithms.git
cd csp-algorithms

# Unzip the files
unzip files.zip

# Run Australia map coloring
python task1_australia_map_coloring.py

# Solve Sudoku
python task3_sudoku_csp.py

# Solve SEND + MORE = MONEY
python task4_cryptarithmetic.py
```

## 📊 Sample Output

```
==================================================
  Australia Map Coloring — CSP Solution
==================================================
  WA              →  Red
  NT              →  Green
  SA              →  Blue
  Queensland      →  Red
  NSW             →  Green
  V               →  Red
  T               →  Red

  Backtracks needed: 0
  ✓ All constraints satisfied!
==================================================
```

```
SEND + MORE = MONEY Solution:
S=9, E=5, N=6, D=7, M=1, O=0, R=8, Y=2
  9567 + 1085 = 10652 ✓
```

## 🔍 CSP Framework Overview

```
Variables  →  States, cells, or letters
Domains    →  Possible values for each variable
Constraints→  Rules that valid assignments must satisfy
Solver     →  Backtracking + Forward Checking + MRV + LCV
```

## 📚 Reference

Russell, S. & Norvig, P. — *Artificial Intelligence: A Modern Approach*, Chapter 5

## 🙋 Author

**cjprnv** — [github.com/cjprnv](https://github.com/cjprnv)
