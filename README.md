# Operation Research: Logistic Optimization for Industrial Expansion

An Operations Research (OR) and Supply Chain optimization framework designed to solve warehouse facility location and multi-point vehicle routing for corporate expansion into new regional markets.

The project models the expansion into 150 major Russian cities by combining Mixed Integer Programming (MIP) for optimal facility placement with the Clarke-Wright Savings Heuristic for capacitated vehicle route synthesis.

---

## Key Features & Methodology

### 1. Facility Location Problem (FLP)
- **Model Type**: Mixed Integer Linear Programming (MILP) / Set Covering Problem.
- **Formulation**: Minimizes total warehouse construction and opening costs subject to:
  - **Coverage Constraint**: Every demand city within the service radius ($R \le 400\text{ km}$) must be covered by at least one distribution warehouse.
  - **Depot Guarantee**: Ensures primary hub connectivity.
  - **Exclusion Constraints**: Disallows placement in designated non-viable regional zones.
- **Solver**: Implemented in **GAMSPy** using the **IBM ILOG CPLEX** high-performance mathematical solver.

### 2. Capacitated Vehicle Routing Problem (CVRP)
- **Algorithm**: **Clarke-Wright Savings Heuristic**.
- **Mechanism**: Computes pairwise distance savings ($s_{ij} = d_{0i} + d_{0j} - d_{ij}$), iteratively merging round-trip customer routes into multi-stop loops while strictly adhering to vehicle capacity constraints ($C \le 5\text{ locations/trip}$).
- **Output**: Generates optimized dispatch schedules that drastically cut empty return trips and redundant haulage.

### 3. Comprehensive Cost Modeling
- **Capital Expenditure (CapEx)**: Facility construction and initial inventory setup costs.
- **Variable Operating Expenditure (OpEx)**: Per-kilometer haulage costs based on geodesic distances.
- **Fixed Dispatch Costs**: Base administrative and vehicle maintenance fees per dispatched route.

### 4. Geospatial Visualization
- Calculates precise ellipsoidal geodesic distances using the `geopy` library.
- Renders multi-color route maps and facility distributions using `matplotlib`.

---

## Project Structure

```
Operation Research Project/
├── data/
│   ├── Preprocessed_Russia_Cities_Database.csv  # Cleaned city coordinates, population, and cost metrics
│   └── ru.csv                                  # Raw regional geographical dataset
├── presentation/
│   └── Optimizing_Logistics_Operations_for_Industrial_Expansion.pdf  # Project slides
├── report/
│   └── Logistic_Report.pdf                      # Comprehensive technical research report
├── Logistic_Optimization.ipynb                  # Interactive Jupyter Notebook with end-to-end analysis
├── main.py                                      # Standalone optimization engine (GAMSPy + Clarke-Wright)
├── requirements.txt                             # Python dependencies
└── README.md
```

---

## Setup & Execution

### 1. Environment Setup

It is recommended to use a virtual environment:

```bash
python -m venv venv
venv\Scripts\activate  # On Windows
pip install -r requirements.txt
```

> **Note**: GAMSPy requires a valid GAMS license or demo license. You can install GAMSPy solvers via:
> ```bash
> gamspy install license
> gamspy install solver cplex
> ```

### 2. Running the Optimization Engine

To run the complete facility location solver and vehicle routing pipeline:

```bash
python main.py
```

### 3. Interactive Notebook

To explore the step-by-step mathematical model, intermediate formulations, and interactive plots:

```bash
jupyter notebook Logistic_Optimization.ipynb
```

---

## Results & Output

The solver outputs:
1. **Optimal Warehouse Locations**: Binary decision vector indicating optimal cities for warehouse placement.
2. **Synthesized Delivery Routes**: Consolidated vehicle loops starting and ending at primary distribution hubs.
3. **Financial Breakdown**:
   - Total warehouse capital expenditure
   - Variable driving and fuel costs
   - Fixed vehicle dispatch fees
   - Total industrial expansion investment
