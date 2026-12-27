# Mathematical Modeling and Discrete-Event Simulation of Container Terminal Operations Using GI/G/c Queuing Theory: A Case Study of Jebel Ali Port

Independent academic study testing a surplus-capacity container port system (26 berths across 4 terminals; IMF PortWatch `port744`, 2,888 days) to identify the exact congestion onset threshold, distinct from doctoral dissertation research on Port Sudan.

## Key Parameters & Scenarios
- Arrivals: $\lambda \approx 11.32$ vessels/day, $C_a^2 \approx 0.1457$
- Replications: 50 independent runs (395 days, 30-day warm-up, 95% CI)
- Scenarios: Baseline, S1 (surge $\times 2.5$), S2 (slower service: 18h), S3 (compounded stress)

## Repository Structure
- `proposal/proposal_en.md`
- `proposal/proposal_ar.md`
- `src/` (analytical $GI/G/c$ and DES scripts)
- `results/` (tables and figures)
