# Simulating Infectious Disease: Agent-Based SI Model

An agent-based simulation of an **SI (Susceptible → Infectious)** epidemic model on a 2D grid, built in Python with an automated data pipeline that runs tens of thousands of simulations and exports the results for analysis.

The goal was to answer: **which real-world epidemic curve does a simple SI model most closely resemble** (point source, continuous, propagated, or intermittent), and how do the results compare against real CDC outbreak data?

---

## What It Does

1. **Places N agents** randomly on a 100×100 grid with solid walls (no wrapping)
2. **Infects one or more agents** at timestep 0
3. **Runs the simulation**: at each timestep, every agent moves, then infected agents infect any susceptible agents in the 8 surrounding cells
4. **Records the epi-curve**: newly infected and total infected per timestep, saved to CSV
5. **Visualizes the outbreak** as a live heat grid of the infection spreading from its source

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.13.1 |
| Simulation & data | NumPy (2D grid, vectorized lookups) |
| Visualization | Matplotlib (heat grid of the spreading outbreak) |
| Data output | CSV (one row per simulation run) |
| Analysis | Google Sheets API (aggregated epi-curves with standard deviation) |

---

## How It Works

### The Agent

Each `Patient` object has:
- A position `(posX, posY)` on the grid
- A `sick` flag (susceptible or infected)
- A `move()` method: shuffles the 8 directions and moves to the first valid empty cell
- An `infect_near()` method: checks all 8 neighbors and infects any susceptible agent

The grid uses `np.nan` for empty cells, so checking whether a cell is occupied is an O(1) lookup.

### The Simulation Loop

```
1. Place N agents randomly on the grid
         ↓
2. Infect Agent[0] (plus Agent[1] / Agent[2] in multi-source runs)
         ↓
3. Each timestep:
      a. Every agent moves one step
      b. Every infected agent infects adjacent susceptible agents
      c. Record newly infected and total infected
         ↓
4. Repeat until every agent is infected
         ↓
5. Append the run as a new row in the simulation's CSV file
```

### The Automation Pipeline

An automation script runs all four simulations in batches of 100. Each run appends one row to its CSV file (one value per timestep). Once a batch finishes, the data is pushed to Google Sheets through its API, which generates averaged epi-curve charts with standard deviation for each configuration.

---

## Simulation Configurations

| Simulation | Script | Grid | Population | Density | Initial Sources |
|---|---|---|---|---|---|
| 1 | `projTestTESTING.py` | 100×100 | 6,000 | 60% | 1 |
| 2 | `projTestDOUBLESTART.py` | 100×100 | 6,000 | 60% | 2 |
| 3 | `projTestTripleSTART.py` | 100×100 | 6,000 | 60% | 3 |
| 4 | `projTestMORESPACE.py` | 100×100 | 3,500 | 35% | 1 |

**Total runs across all simulations: 102,939**

---

## Findings

The averaged epi-curves produced a sharp rise and fall that most closely matched a **point-source outbreak**, rather than the propagated curve expected from person-to-person spread. The results were compared against real CDC data from the 2009–2010 Salmonellosis outbreak and the 1970–1971 Aberdeen, South Dakota measles outbreak.

Key factors:
- **Walls matter.** The enclosed grid isolates the population, which keeps the outbreak from spreading the way a propagated outbreak would.
- **More sources, faster outbreak.** More initial infected agents raised the peak and shortened the outbreak.
- **More space, more time.** Lower density (35%) stretched the outbreak over more timesteps because agents met less often.

---

## Project Structure

```
simulatingInfectiousDisease/
  myProject/
    projTestTESTING.py       ← Sim 1: 60% density, 1 source
    projTestDOUBLESTART.py   ← Sim 2: 60% density, 2 sources
    projTestTripleSTART.py   ← Sim 3: 60% density, 3 sources
    projTestMORESPACE.py     ← Sim 4: 35% density, 1 source
  LICENSE.txt
  README.md
```

---

## Running Locally

### Prerequisites

- Python 3.13+
- pip

### Install dependencies

```bash
pip install numpy matplotlib
```

### Run a simulation

```bash
cd myProject
python projTestTESTING.py
```

A working run displays a heat grid of the infection growing from a single source. Results are saved to a `.csv` file named after the script. If the file already exists, new runs are appended to it.

---

## Author

Nestor Garcia-Lujano — [GitHub](https://github.com/nestorisok) | [LinkedIn](https://www.linkedin.com/in/nestor-g-976032160/)

Built at California State University, Fresno for Computer Science Simulation course CSCI154
