# Mathematical Modeling and Discrete-Event Simulation of Container Terminal Operations Using GI/G/c Queuing Theory: A Case Study of Jebel Ali Port

## Results

### Surplus-Capacity Baseline and Resilience Under Single-Factor Shocks
Across the 2,888-day empirical record for Jebel Ali Port (`port744`, $c = 26$ berths across four terminals), baseline operations exhibit substantial surplus capacity ($\rho = 0.1306$), with zero queueing in both the analytical $GI/G/c$ approximation ($W_q = 0.0000\text{ h}$) and the discrete-event simulation (Sim $W_q = 0.0000\text{ h}$, 95% CI: $[0.0000, 0.0000]$; Sim $L_q = 0.0000$).

Crucially, single-factor disruptions do not push the system into congestion:
- **Scenario S1 (Heavy Surge, $\lambda \times 2.5$):** Utilization rises to $\rho = 0.3265$, yet queueing remains absent ($W_q = 0.0000\text{ h}$ analytically and in DES; $L_q = 0.0000$).
- **Scenario S2 (Slower Service, $18\text{ h}$):** Utilization similarly reaches $\rho = 0.3265$ with no queueing onset ($W_q = 0.0000\text{ h}$, $L_q = 0.0000$).

### Congestion-Onset Threshold Under Compounded Stress
Congestion emerges only when arrival surges and service slowdowns compound simultaneously in **Scenario S3** ($\rho = 0.8162$). At this threshold, the analytical $GI/G/c$ model predicts $W_q = 0.1768\text{ h}$, while the DES (50 replications, 395-day horizon, 30-day warm-up) yields a lower but strictly positive waiting time of $0.0621\text{ h}$ (95% CI: $[0.0584, 0.0657]$) and a mean queue length of $L_q = 0.0732$. The gap between the analytical and simulated values highlights the importance of pairing closed-form $GI/G/c$ approximations with DES when evaluating transient and finite-horizon dynamics near the onset of congestion.

| Scenario | $c$ | $\rho$ | Analytic $W_q$ (h) | Sim $W_q$ (h) | 95% CI (h) | Sim $L_q$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline ($\lambda=11.32$, srv$=7.2\text{h}$) | 26 | 0.1306 | 0.0000 | 0.0000 | [0.0000, 0.0000] | 0.0000 |
| S1: Heavy Surge ($\lambda \times 2.5$) | 26 | 0.3265 | 0.0000 | 0.0000 | [0.0000, 0.0000] | 0.0000 |
| S2: Slower Service (srv$=18\text{h}$) | 26 | 0.3265 | 0.0000 | 0.0000 | [0.0000, 0.0000] | 0.0000 |
| S3: Surge + Slower | 26 | 0.8162 | 0.1768 | 0.0621 | [0.0584, 0.0657] | 0.0732 |

---

## Discussion

### Structural Surplus Capacity and Non-Linear Congestion Onset
The empirical stress-testing results for Jebel Ali Port ($c = 26$ berths across four terminals) illustrate a classic **threshold regime** rather than a smooth, linear accumulation of berth queues. Under baseline conditions ($\rho = 0.1306$) and isolated single-factor shocks—whether a $2.5\times$ arrival surge (**S1**, $\rho = 0.3265$) or a slowdown in mean service time to $18\text{ h}$ (**S2**, $\rho = 0.3265$)—both the analytical $GI/G/c$ approximation and the discrete-event simulation (DES) report zero waiting time ($W_q = 0.0000\text{ h}$). In multi-server hubs with substantial berth reserves, single-dimension perturbations are absorbed by parallel service capacity before queue formation becomes observable.

Congestion only materializes under **compounded stress** in **Scenario S3** ($\rho = 0.8162$), where simultaneous demand amplification and service deceleration push utilization into the high-sensitivity region of queueing systems. From an operational standpoint, this finding cautions port planners against relying on single-variable sensitivity checks: a hub can appear immune to isolated shocks yet cross a congestion-onset boundary rapidly when disruptions overlap.

### Interpreting the Analytical–Simulation Gap in Scenario S3
At the congestion threshold (**S3**), the closed-form $GI/G/c$ model overpredicts mean waiting time relative to the DES ($0.1768\text{ h}$ versus $0.0621\text{ h}$, 95% CI: $[0.0584, 0.0657]$; simulated queue length $L_q = 0.0732$). Three methodological mechanisms explain this divergence:
- **Finite-Horizon and Warm-Up Dynamics:** Analytical $GI/G/c$ formulas characterize steady-state limits, whereas the 50-replication DES over a 395-day horizon with a 30-day warm-up captures transient buildup and recovery, dampening extreme tail contributions.
- **Discrete Berth Allocation and Variability Mapping:** Multi-server approximations rely on moment-matching and heavy-traffic adjustments that can exaggerate delay when $\rho$ approaches $0.82$ with $c = 26$, whereas explicit event scheduling reflects discrete berth availability.
- **Parameterization Sensitivity:** The stress test evaluates exogenous shock multipliers on empirical `port744` summaries rather than terminal-specific berth assignment rules, draft restrictions, or vessel-class priority queues.

### Practical Implications and Limitations
For strategic benchmarking, pairing $GI/G/c$ screening with DES provides a practical two-stage workflow: analytical expressions rapidly filter benign regimes, while DES refines delay estimates near operational inflection points. Nevertheless, several limitations bound external validity:
- **Aggregate Port Representation:** Treating the hub as a pooled $c = 26$ system abstracts away inter-terminal transfer friction, crane allocation, and yard congestion.
- **Scope Boundaries:** These findings characterize surplus-capacity stress-testing at Jebel Ali Port and should not be generalized directly to capacity-constrained hubs or substituted for dedicated dissertation modeling of Port Sudan.

---

## Conclusion and Future Work
This study presented a surplus-capacity stress-testing framework for Jebel Ali Port ($c = 26$ berths, `port744` empirical dataset) by contrasting closed-form $GI/G/c$ queueing approximations with a 50-replication discrete-event simulation (DES). The results demonstrate that baseline operations ($\rho = 0.1306$) and isolated single-factor shocks (**S1** and **S2**, each at $\rho = 0.3265$) produce zero queueing, whereas congestion onset emerges only under compounded stress in **Scenario S3** ($\rho = 0.8162$). At this threshold, the analytical model estimates $W_q = 0.1768\text{ h}$ while the DES yields $0.0621\text{ h}$ (95% CI: $[0.0584, 0.0657]$, $L_q = 0.0732$), confirming the value of combining analytical screening with finite-horizon simulation. All scenario metrics are archived in `proposal/results/tables/scenarios_26.csv` alongside the Colab notebook (`Jabel_Ali.ipynb`).

Future work can extend this benchmark by incorporating terminal-level berth assignment, crane and yard constraints, and multi-period shock durations, while keeping dedicated dissertation modeling of Port Sudan as a separate research track.
