# Benchmark Formulas for "Stochastic Boolean Satisfiability with Signed Weights"

This repository contains the benchmark formulas used for the experiments in the paper "Stochastic Boolean Satisfiability with Signed Weights."
All SSAT formulas are in SDIMACS format; the formulas for d4Max\* are in the CNF format it accepts.

The unpacked formulas take about 540 MB of disk space; most of it is the planning formulas in `Exp1b_ElimSSAT_without_BDD/ToiletA`.

## Solvers and settings

| Solver | Source | Command |
|---|---|---|
| SharpSSAT | <https://github.com/NTU-ALComLab/SharpSSAT> | `./SharpSSAT -s -p <formula>` |
| ClauSSat | <https://github.com/NTU-ALComLab/ClauSSat> | `./claussat -sguwc <formula>` |
| ElimSSAT | <https://github.com/NTU-ALComLab/elimssat> | `./abc -q "ssat <formula>"` |
| d4Max\* (randomly mapped cache experiment only) | <https://github.com/jm62300/d4> | `./maxT -i <formula>` |

Each run used one core, a time limit of 1000 s, and a memory limit of 16 GB.

## Formulas with signed weights

Formulas with signed weights are given after the conversion of Section 5, i.e., as standard SSAT formulas whose satisfying probability determines the weight of the original formula (Corollary in Section 5).
The XOR of the negatively weighted literals is encoded as a chain of two-input XOR gates and converted into CNF by Tseitin transformation.

## Folders

### `Exp1_impact_signed_weight` (Section 7.1, Table 2)

53 base formulas built from the ISCAS'85 circuits, grouped by prefix (`RE`, `RER`, `RERE`).

- `reference/<circuit>_<target>.sdimacs`: the formula without signed weights.
- `signed/<circuit>_<target>_k<k>_<seed>.sdimacs`: the formulas in which $k$ randomized variables carry weights $(\frac{1}{2},-\frac{1}{2})$, for $k = 1, 2, 4, 8$ and two random choices each.

### `Exp1b_ElimSSAT_without_BDD` (Section 7.1, Table 3)

45 E-MAJSAT planning formulas (`ToiletA`, `conformant`) for which ElimSSAT cannot build a BDD, with the same `reference`/`signed` layout and naming as `Exp1_impact_signed_weight`.
$k = 8$ is only used for formulas with at least 8 randomized variables, and only one $k = 8$ formula is generated when there are exactly 8.

### `Exp2_randomly_mapped_cache` (Section 7.2, Table 4)

The same 30 formulas (3 configurations, 10 instances each) in two formats:

- `d4Max/`: can be solved by d4Max\*;
- `SharpSSAT/`: the SSAT formulas solved by all three SSAT solvers.

### `Exp3_differential_privacy` (Section 7.3, Table 5)

Formulas for the two protocols $\mathcal{M}_1$ and $\mathcal{M}_2$, for $n = 1$ to $20$ participants:

- `M_1/one_coin_<n>.sdimacs`
- `M_2/two_coin_<n>.sdimacs`
