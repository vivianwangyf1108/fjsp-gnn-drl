# Flexible Job-Shop Scheduling with GNN and DRL

**Team project | Deep Learning | NYCU | Academic year 114, semester 2**

> **Project showcase:** This repository documents prior coursework. Original source code is no longer available; this is not a runnable implementation. All numerical results are historical, as reported in the original project summary.

## Project overview

The flexible job-shop scheduling problem (FJSP) requires assigning operations to eligible machines while respecting operation precedence and minimizing the makespan. This project explored whether search at inference time can improve a learned scheduling policy compared with greedy and sampling-based decoding.

## Methodology

1. Represent operation precedence and machine assignment relationships as a graph.
2. Encode the scheduling state with a graph neural network (GNN).
3. Use a deep reinforcement learning (DRL) policy to choose legal actions sequentially.
4. Apply Gumbel-Top-m candidate selection and rollout-based evaluation during inference.
5. Use sequential halving to eliminate weaker candidates and Dynamic k to adjust the number of candidates.

![Scheduling workflow](figures/methodology.png)

## Reported experimental results

Makespan (Cmax; lower is better), as recorded in the original project summary:

| Size | Decoding / search | Mk | e_la | r_la | v_la |
|---|---|---:|---:|---:|---:|
| 10×5 | Greedy | 201 | 1187.48 | 1030.83 | 955.9 |
| 10×5 | Sampling | 194.4 | 1116.33 | 986.1 | 932 |
| 10×5 | Gumbel Search | 187.6 | 1099.23 | 979.65 | 927.93 |
| 15×10 | Greedy | 197.7 | 1182.08 | 1031.33 | 954.33 |
| 15×10 | Sampling | 191.3 | 1118.35 | 987.08 | 931.45 |
| 15×10 | Gumbel Search | 189.3 | 1106.15 | 981.05 | 928.55 |

![Makespan comparison on Mk](figures/results.png)

### Dynamic k: reported search time

| Dynamic k | Mk | e_la | r_la | v_la |
|---|---:|---:|---:|---:|
| No | 39.43 | 29.28 | 56.74 | 73.61 |
| Yes | 13.93 | 15.36 | 15.28 | 15.1 |

The time unit and exact configuration were not specified in the available summary.

## Key findings

- On the 10×5 Mk benchmark, Gumbel Search reduced makespan from 201 to 187.6 (approximately 6.7% relative to greedy decoding).
- Dynamic k reduced the reported search time in the listed settings. The project summary describes comparable scheduling quality, but detailed paired quality results are unavailable.
- Inference-time search offers a way to improve decision quality without relying solely on the learned policy.

## My involvement and learning

I participated in this team project, developing an understanding of scheduling policies, search algorithms, experimental comparisons and the trade-off between solution quality and computational effort. The results represent the team's work, not an individual implementation claim.

## Project status and provenance

- Author of this portfolio summary: Yen-Fen Wang.
- Source: original academic portfolio, *Supplementary Review Materials* (交大其他有利審查文件), pp. 9–10.
- Figures are newly redrawn from documented methods and reported results; no new experiment was performed.
- No original code, raw data, model weights or training logs are included. Results have not been independently reproduced.
- Team results are presented as collaborative work. Individual task ownership is not specified in the available summary.
