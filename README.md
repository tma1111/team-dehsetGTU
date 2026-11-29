# Portfolio Selection with QAOA

**Qiskit Fall Fest 2026 Hackathon (QuantumGrad) · QAOA track, Beginner level**

**Team:** dehsetGTU · Semih, Besira, Ekin, Şevval

From 5 assets, choose **exactly 2** so that *risk − return* is as small as possible, and solve this with the
Quantum Approximate Optimization Algorithm (QAOA) in Qiskit. We first use standard QAOA with a penalty term, find out
where it falls short, and then improve it with a **constraint-preserving XY mixer**. We test both on synthetic data and on
**real Borsa Istanbul (BIST) stock data**, and check every result against the exact brute-force optimum.

All code and results are in [`portfolio_qaoa.ipynb`](portfolio_qaoa.ipynb).

---

# The problem

Each asset *i* gets a binary variable *xᵢ* (1 = buy, 0 = don't buy). The cost of a portfolio is

$$\text{cost}(x) = q\, x^T \Sigma x - \mu^T x \qquad \text{subject to} \quad \sum_i x_i = K$$

where *μ* are the expected returns, *Σ* is the covariance (risk) matrix and *q* is the risk weight (we use *q* = 0.5, *K* = 2).
With 5 assets there are 2⁵ = 32 bitstrings, of which only 10 satisfy the budget rule. This is small enough to find the exact
optimum by brute force, so we can measure exactly how well QAOA does.

# Quantum approach

**1. Penalty + cost Hamiltonian.** A QAOA circuit explores all bitstrings at once, so the budget rule is added to the cost
as a penalty *λ(Σxᵢ − K)²*. Substituting *xᵢ = (1 − Zᵢ)/2* gives a cost Hamiltonian with 5 *Z* terms (returns) and 10 *ZZ* terms
(joint risk and penalty). We verified that the Hamiltonian reproduces the classical cost on **all 32 bitstrings**.

**2. Standard QAOA.** Hadamard start, cost layer, X mixer, repeated *p* times. The angles are optimized with COBYLA.
We use **5 random starts** (a single start was unreliable: the energies of different starts varied by a factor of 5) and
**warm-start** each depth *p* from the optimum of depth *p* − 1.

**3. Constraint-preserving QAOA.** Instead of penalizing invalid portfolios, we never create them:
- the circuit starts in a **Dicke state**, an equal superposition of only the 10 valid portfolios;
- an **XY mixer** ½(XᵢXⱼ + YᵢYⱼ) on a ring of qubits only *swaps* assets ("sell one, buy another"), so the number
  of chosen assets never changes.

No penalty is needed (λ = 0), so the whole Hamiltonian is about risk and return.

**How we score results.** QAOA returns a probability distribution, so we report the probability of a **valid portfolio**,
the probability of the **optimal portfolio**, and a normalized approximation ratio, and compare each with a random guess.
We deliberately do *not* report "best sampled solution / optimum": with 32 bitstrings and thousands of shots, even random
guessing finds the optimum.

# Results

Probabilities from exact statevector simulation, depth *p* = 3:

| | Synthetic data | Real BIST data |
|---|---|---|
| Standard QAOA: valid portfolios | 99.2 % | 78.7 % |
| Standard QAOA: P(optimal portfolio) | 10.6 % | 30.5 % (2–3 % at *p* = 1–2) |
| **XY mixer + Dicke: valid portfolios** | **100 %** | **100 %** |
| **XY mixer + Dicke: P(optimal portfolio)** | **67.5 %** | **77.9 %** |
| Random choice among valid portfolios | 10 % | 10 % |

![Synthetic data](results_synthetic.png)
![Real BIST data](results_bist.png)

# Findings
1. **Standard QAOA learns the rule, not the optimum.** With depth, valid portfolios rise from 65 % (*p* = 1) to 99 % (*p* = 3),
   but among valid portfolios the result stays close to a random choice. The penalty dominates the Hamiltonian: in our
   synthetic example the penalty contributes ≈ 0.5 to every *ZZ* coefficient, the risk only ±0.005.
2. **λ is a trade-off.** Too small (0.1–0.2) and the rule is often broken; λ ≈ 0.5–1 works best; larger λ makes
   the optimization less stable.
3. **Building the constraint into the circuit works.** With the XY mixer every measurement is a valid portfolio, and the
   probability of the optimum grows steadily with depth on both datasets, far above random choice.

# Real data

Five BIST stocks from different sectors: THYAO (THY, airline), ASELS (Aselsan, defence), GARAN (Garanti BBVA, bank),
BIMAS (BİM, retail), TUPRS (Tüpraş, energy). *μ* and *Σ* are annualized from daily returns between
2025-11-27 and 2026-11-27 (downloaded once with `yfinance` and saved in `bist_prices.csv`). Returns are nominal in TRY, not inflation-adjusted.
For this period the optimal portfolio is **ASELS + TUPRS**. Because the returns are much larger than in the synthetic
example, the penalty is set to λ = 2 × max |μ| and checked against brute force.

*This is a demonstration of an algorithm, not investment advice.*

# How to run

```bash
pip install -r requirements.txt
jupyter notebook portfolio_qaoa.ipynb
```

Then run all cells (**Kernel → Restart Kernel and Run All Cells**). A full run takes about 10–15 minutes on a laptop.
The stock prices are included in bist_prices.csv, so no internet connection is needed. Everything runs on Qiskit's local statevector
simulator, so no quantum hardware or account is needed.

# Limitations and next steps

- **Problem size.** 5 assets (5 qubits) is small enough for brute force. The interesting regime is larger instances
  (e.g. 20–50 assets), where brute force is impossible and QAOA would have to be compared with classical heuristics.
- **Hardware.** All results are from noiseless simulation. A next step is running on real quantum hardware (IQM or IBM)
  with error mitigation, and checking how much of the XY-mixer advantage survives noise.
- **Dicke state preparation.** We prepare the Dicke state with Qiskit's generic `StatePreparation`, which is not
  efficient on hardware. Dedicated Dicke-state circuits exist and would be needed for larger problems.
- **Mixer design.** We used a ring of qubit pairs; other connectivity (e.g. all pairs) may mix faster.
- **Optimizer sensitivity.** XY-QAOA at *p* = 1 is very sensitive to tiny numerical differences in the input: on the same
  prices (downloaded directly vs. reloaded from CSV) it reached 15.7 % in one run and 59.6 % in another (different local
  minima). At *p* = 2–3 results were stable (≈ 72–78 %). Better initialization or more random starts could make this more robust.

# AI assistance

This was our first hackathon and we used AI assistance to learn and build the project. We used **Claude (Anthropic)** and **Gemini (Google)** to:
- explain the tutorial notebook, QAOA and the Hamiltonian encoding step by step;
- draft most of the code, which we ran, checked and debugged ourselves;
- suggest improvements (multiple random starts, warm start, the XY mixer, honest metrics);
- restructure the final notebook and draft this README;
- check the repository elements for any errors and omissions.

The experiments were run by our team, and every result in this README comes from our own runs of the notebook.

# Credits

This project builds on the hackathon tutorial *Combinatorial Optimization with QAOA: Max-Cut*
by Benjamin Tirado, BasQ Qiskit Fall Fest 2026 (text under CC BY 4.0, code under Apache 2.0).
Built with [Qiskit](https://www.ibm.com/quantum/qiskit), NumPy, SciPy, Matplotlib and yfinance.