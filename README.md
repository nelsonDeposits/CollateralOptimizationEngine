# Collateral Optimization Engine

### Collateral Allocation and Repo Financing Optimisation Engine

A C# (.NET 10) project combining financial modelling, linear programming and software development. The engine determines the best allocation of securities to mobilise in order to cover collateral requirements at minimum economic cost.

---

## 1. Project Overview

Investment banks hold portfolios of securities (government bonds, corporate bonds, equities) that can be mobilised as collateral to secure financial transactions or meet contractual obligations towards counterparties.

Not all securities are equally attractive. Their mobilisation depends on market value, haircut, availability, opportunity cost and eligibility with each counterparty.

**Problem statement:** how can the bank select the combination of securities to mobilise so that collateral requirements are met while the total economic cost is minimised?

The engine is formulated as a linear programme solved with the CBC solver from Google OR-Tools. The project is split into six progressive versions, each adding an operational or financial constraint.

---

## 2. Project Roadmap

| Version | Main feature | Status |
|---|---|---|
| V1 | Simple collateral allocation: one counterparty, one requirement | Implemented |
| V2 | Counterparty-specific eligibility of securities | Implemented |
| V3 | Concentration limits by asset class | Implemented |
| V4 | Multi-counterparty optimisation with shared inventory | Implemented |
| V5 | Dynamic, multi-period optimisation | Data provided, code not implemented |
| V6 | Repo financing integration | Data provided, code not implemented |

Each version keeps the architecture of the previous one and extends its data and linear programme.

---

## 3. Notation and Mobilisation Cost

Notation used throughout the project:

- $x_i$: market value of security $i$ mobilised;
- $Q_i$: market value of security $i$ available;
- $h_i$: haircut on security $i$, as a proportion;
- $c_i$: annual economic cost of mobilising security $i$;
- $R$: collateral requirement;
- $d$: mobilisation period, in days.

The collateral value recognised for a mobilised security is $x_i(1 - h_i)$.

The mobilisation cost follows the ACT/360 convention:

$$
C_i = x_i \, c_i \, \frac{d}{360}
$$

---

## 4. V1 – Simple Collateral Allocation

### Objective

Determine the quantities of securities to mobilise to meet a single collateral requirement at minimum economic cost.

### Assumptions

- One counterparty and one collateral requirement.
- One currency: EUR.
- All securities are eligible.
- Haircuts and costs are known and constant.
- Mobilised amounts may be fractional.

### Linear programme

$$
\min_{x} \sum_{i} x_i \, c_i \, \frac{d}{360}
\quad \text{s.t.} \quad
\sum_{i} x_i (1 - h_i) \geq R,
\qquad 0 \leq x_i \leq Q_i \quad \forall i
$$

If the problem is infeasible, the engine allocates the full available inventory and marks the requirement as `PARTIALLY_SATISFIED`.

### Numerical example

| Security | Available value | Haircut | Annual cost |
|---|---|---|---|
| A | €6M | 2% | 0.10% |
| B | €6M | 5% | 0.05% |
| C | €6M | 10% | 0.02% |

For $R = 10{,}000{,}000$ EUR and $d = 30$ days, the programme becomes:

$$
\min Z = \frac{30}{360}\left(0.001\,x_A + 0.0005\,x_B + 0.0002\,x_C\right)
$$

$$
0.98\,x_A + 0.95\,x_B + 0.90\,x_C \geq 10{,}000{,}000,
\qquad 0 \leq x_A, x_B, x_C \leq 6{,}000{,}000
$$

### Expected output

The engine returns the selected securities, the market values mobilised, the collateral values recognised, the cost of each mobilisation, the total cost and the remaining inventory.

---

## 5. V2 – Eligibility Management

### Objective

A counterparty does not necessarily accept every security in the bank's inventory. This version introduces eligibility.

### New data

$$
a_{ij} =
\begin{cases}
1 & \text{if security } i \text{ is eligible with counterparty } j \\
0 & \text{otherwise}
\end{cases}
$$

The haircut now depends on the security-counterparty pair.

### Linear programme

Only securities eligible with counterparty $j$ are optimised:

$$
\min_{x} \sum_{i \in E_j} x_i \, c_i \, \frac{d_j}{360}
\quad \text{s.t.} \quad
\sum_{i \in E_j} x_i (1 - h_{ij}) \geq R_j,
\qquad 0 \leq x_i \leq Q_i
$$

where $E_j$ is the set of securities eligible with counterparty $j$.

---

## 6. V3 – Concentration Constraints

### Objective

Prevent an allocation from being excessively concentrated on a single issuer, asset class or security category.

### New data

- $g(i)$: group (asset class) to which security $i$ belongs;
- $L_g$: maximum amount that can be mobilised for group $g$.

### Concentration constraint

For each group $g$:

$$
\sum_{i : g(i) = g} x_i \leq L_g
$$

The subject also describes a percentage-based variant, where $\alpha_g$ is the maximum share allowed for group $g$ of the total mobilised value:

$$
\sum_{i : g(i) = g} x_i \leq \alpha_g \sum_{i} x_i
$$

The full programme becomes:

$$
\min_{x} \sum_{i} x_i \, c_i \, \frac{d}{360}
\quad \text{s.t.} \quad
\sum_{i} x_i (1 - h_i) \geq R,
\qquad 0 \leq x_i \leq Q_i,
\qquad \sum_{i : g(i) = g} x_i \leq L_g \quad \forall g
$$

---

## 7. V4 – Multi-Counterparty Optimisation

### Objective

Extend the problem to several counterparties with different requirements. The inventory is shared: the same security cannot be mobilised for several obligations at once.

### Variables and parameters

- $x_{ij}$: market value of security $i$ mobilised with counterparty $j$;
- $R_j$: collateral requirement of counterparty $j$;
- $h_{ij}$: haircut on security $i$ with counterparty $j$;
- $c_{ij}$: economic cost of mobilisation;
- $Q_i$: available inventory of security $i$.

### Linear programme

$$
\min \sum_{i} \sum_{j} x_{ij} \, c_{ij} \, \frac{d_j}{360}
$$

$$
\sum_{i} x_{ij} (1 - h_{ij}) \geq R_j \quad \forall j,
\qquad
\sum_{j} x_{ij} \leq Q_i \quad \forall i,
\qquad
x_{ij} \geq 0
$$

The inventory constraint ensures that a security is never allocated more than once.

In the implementation, V4 concentration limits apply **per counterparty**: for each asset class $k$ and each counterparty $j$, $\sum_{i \in k} x_{ij} \leq L_k$. One asset class can therefore be fully used with two different counterparties, as long as each limit holds.

---

## 8. V5 – Dynamic Optimisation (planned)

### Objective

Introduce a time dimension to handle several periods and changing collateral requirements.

### New data

- $t$: time index;
- $R_{jt}$: requirement of counterparty $j$ in period $t$;
- $Q_{it}$: inventory available in period $t$;
- $c_{ijt}$: mobilisation cost in period $t$.

### Linear programme

$$
\min Z = \sum_{t} \sum_{i} \sum_{j} x_{ijt} \, c_{ijt} \, \frac{d_t}{360}
$$

$$
\sum_{i} x_{ijt} (1 - h_{ijt}) \geq R_{jt} \quad \forall j, t
\qquad
\sum_{j} x_{ijt} \leq Q_{it} \quad \forall i, t
$$

The data for this version is in `Inputs/V5`, but the code does not yet implement it. A later extension could include maturities, securities returns and transfer costs between periods.

---

## 9. V6 – Collateral and Repo Financing Optimisation (planned)

### Objective

Jointly manage collateral and Repo financing. A Repo is a financing transaction secured by securities. The bank aims to meet its cash needs while making the best use of its securities inventory.

### New data

For each financing operation $j$:

- $F_j$: cash amount required;
- $r_j$: Repo rate;
- $d_j$: financing term.

### Variables

- $x_{ij}$: market value of security $i$ allocated to Repo $j$;
- $f_j$: cash raised through Repo $j$.

### Linear programme

$$
\min Z = \sum_{i,j} x_{ij} \, c_{ij} \, \frac{d_j}{360} + \sum_{j} f_j \, r_j \, \frac{d_j}{360}
$$

$$
\sum_{i} x_{ij} (1 - h_{ij}) \geq f_j \quad \forall j,
\qquad
f_j \geq F_j \quad \forall j,
\qquad
\sum_{j} x_{ij} \leq Q_i \quad \forall i
$$

This is a first approximation. A complete model would account for alternative funding sources, maturities, contractual constraints, transaction costs and interactions between operations.

---

## 10. Software Architecture

| Class | Responsibility |
|---|---|
| `Security` | Security: identifier, type, market value, economic cost, asset class |
| `SecurityInventory` | Set of securities; computes values and costs; updates after allocation |
| `Counterparty` | Counterparty and dictionary of its eligible securities with their haircut |
| `CollateralRequirement` | Collateral requirement: amount, duration, counterparty |
| `ConcentrationLimits` | Concentration limits by asset class |
| `Input` | Data loaded for one version |
| `CsvDataLoader` | Reads CSV files (CsvHelper) |
| `InputLoader` | Selects which files to read for each version |
| `ICollateralOptimizer` | Common optimiser interface: `Solver(Input)` |
| `CollateralOptimizerV1` to `V4` | Linear programme formulation and solving, per version |
| `OptimizationEngine` | Selects the optimiser for the chosen version |
| `Output` | Result per requirement: allocations, remaining inventory, total cost |
| `AllocationStatus` | Status (`SATISFIED`, `PARTIALLY_SATISFIED`, `NOT_SATISFIED`) and amounts covered |
| `Program` | Entry point: loading, execution, JSON export |

---

## 11. Input Data

CSV files are UTF-8 encoded, with a header row and comma separators. Decimals use a point. Amounts are in EUR and costs are annual rates.

| Version | Files |
|---|---|
| V1 | `securities_inventory.csv` (`SecurityId`, `SecurityType`, `MarketValue`, `Haircut`, `EconomicCost`); `collateral_requirements.csv` (`CollateralId`, `CollateralValue`, `DurationDays`) |
| V2 | `securities_inventory.csv` (without `Haircut`); `collateral_eligibility.csv` (`SecurityId`, `CounterpartyId`, `IsEligible`, `Haircut`); `collateral_requirements.csv` (with `CounterpartyId`) |
| V3 and V4 | Same files as V2, plus `concentration_limits.csv` (`LimitId`, `AssetClass`, `MaxMarketValue`) and the `AssetClass` column in `securities_inventory.csv` |
| V5 and V6 | Data provided in `Inputs/V5` and `Inputs/V6`, not read by the programme |

---

## 12. Output

Each run writes `Outputs/<version>/output_<version>.json`. For each requirement, the file contains:

- the requirement (`CollateralRequirement`);
- the status and amounts covered (`AllocationStatus`);
- the market value allocated per security (`Allocations`);
- the remaining inventory (`UpdatedInventory`);
- the total economic cost (`TotalEconomicCost`).

The programme also prints the total economic cost for the version run.

---

## 13. Configuration Parameters

| Parameter | Description | Where to set it |
|---|---|---|
| `version` | Version to run (`V1` to `V4`) | `Program.cs` |
| `rootPath` | Root folder containing `Inputs/` and `Outputs/` | `Program.cs` |
| `MarketValue` | Market value available per security ($Q_i$) | `securities_inventory.csv` |
| `Haircut` / counterparty haircut | Haircut $h_i$ or $h_{ij}$ | `securities_inventory.csv` (V1); `collateral_eligibility.csv` (V2 to V4) |
| `EconomicCost` | Annual economic cost $c_i$ | `securities_inventory.csv` |
| `CollateralValue` | Requirement $R$ or $R_j$ | `collateral_requirements.csv` |
| `DurationDays` | Duration $d$ or $d_j$ in days | `collateral_requirements.csv` |
| `MaxMarketValue` | Concentration limit $L_g$ | `concentration_limits.csv` |

Parameters must use consistent units: haircuts as proportions (0.02 for 2%), costs as annual rates, durations in days.

---

## 14. Building and Running

Prerequisites: .NET SDK 10.0. NuGet dependencies are `CsvHelper` 33.1.0 and `Google.OrTools` 9.15.6755 (which includes the CBC solver).

```bash
git clone https://github.com/YOUR_ACCOUNT/CollateralOptimizationEngine.git
cd CollateralOptimizationEngine
dotnet restore
dotnet build
dotnet run --project CollateralOptimizationEngine/CollateralOptimizationEngine.csproj
```

The version to run is set in `Program.cs`:

```csharp
OptimizationVersion version = OptimizationVersion.V3;
```

The root path is hard-coded in `Program.cs`. Adapt it to your machine, for example with `AppContext.BaseDirectory`, otherwise the programme will not find the data.

---

## 15. Current Limitations

- In V1 to V3, requirements are processed sequentially: a requirement processed first may use securities that would be useful to later ones. Only V4 optimises all requirements simultaneously.
- V5 and V6 are not implemented in the code.
- Maturities, securities returns, transaction costs and transfer costs between periods are not modelled.
- Allocations are fractional: market values are not rounded to whole securities.
- The root path is hard-coded.

---

## 16. Future Developments

- Implement V5: multi-period optimisation with changing requirements and inventories.
- Implement V6: trade-off between Repo financing and collateral mobilisation.
- Model maturities and securities returns.
- Model transaction costs and transfer costs between periods.
- Solve all requirements simultaneously in V1 to V3, to remove the effect of processing order.
- Sensitivity analysis on haircuts, costs and concentration limits.

---

## 17. References

- [Google OR-Tools](https://developers.google.com/optimization): linear programming solver (CBC).
- [CsvHelper](https://joshclose.github.io/CsvHelper/): CSV reading in C#.
- Project brief: `collateral_optimization_project.pdf`.

---

**Collateral Optimization Engine — Global Markets**

*Project — November 2026*
