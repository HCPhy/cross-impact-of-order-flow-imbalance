# OFI Cross-Impact Analysis

This project calculates various types of **Order Flow Imbalance (OFI)** based on the methodology described in:

> Cont, Rama, Mihai Cucuringu, and Chao Zhang. "Cross-Impact of Order Flow Imbalance in Equity Markets," Quantitative Finance, 23(10), 1373–1393 (2023).

This repository was created as part of the Quantitative Internship trial project at **Blockhouse**.

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Features](#features)
3. [Getting Started](#getting-started)
4. [Usage](#usage)
5. [Results](#results)
6. [License & Acknowledgements](#license--acknowledgements)

---

## Project Structure

```
<repo‑root>
├── data/                       # CSV snapshots used for quick demos & unit tests
├── OFI.ipynb                   # End‑to‑end notebook: load → compute → visualise
├── requirements.txt            # Exact Python deps (NumPy, pandas, scikit‑learn)
├── LICENSE.txt                 # MIT + NO CLAUDE (MITNC-1.0)
├── additional_question_writeup.pdf  # Short answers to the Blockhouse trial questions
└── README.md                   # You’re reading it

```

---

## Features

* **Best-Level OFI**: Net imbalance at the top of book (level 0).

* **Multi-Level OFI**: Imbalances across the first M levels (default M=10), normalized by total depth.

* **Integrated OFI**: Single scalar summarizing multi-level OFI via the first principal component (no mean subtraction).

* **Cross-Asset Impact**: Estimate contemporaneous and predictive cross-impact via LASSO:

  $r_{i,t}^{h} = \alpha_i + \sum_j \beta_{i,j}\,\mathrm{ofi}_{j,t}^h + \eta_{i,t}$

* **Log-Returns**: Event-level logarithmic returns:
  $\log\frac{P_{i,t}}{P_{i,t-h}}$

---

## Getting Started

1. **Clone the repository**

   ```bash
   gh repo clone HCPhy/cross-impact-of-order-flow-imbalance
   cd cross-impact-of-order-flow-imbalance
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Data**
   Place your raw order book CSV files in the `data/` directory.

---

## Usage

* **Notebook**: Open `OFI.ipynb` to follow a full example from data import to visualization.

---

## Results

- Interactive visualizations and detailed benchmark metrics are available within the notebook.
- Additional analysis leveraging multi-stock data would require the `orderbook.csv` dataset, which includes more than one stock.

---

## License & Acknowledgements

* [MIT + NO CLAUDE (MITNC-1.0)](LICENSE.txt) covers the original analysis, code and writing. Third-party data and materials retain their own terms.
* Based on research by Cont, Cucuringu & Zhang (2023).
* Developed for the Blockhouse Quant Internship Trial.
