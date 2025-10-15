# Team Orienting Problem (TOP) Solver

A Python implementation for solving the Team Orienting Problem using Genetic Algorithms and Particle Swarm Optimization (PSO).

## Description

The **Team Orienting Problem (TOP)** is a variant of the classic Orienteering Problem where multiple vehicles (or teams) must visit a subset of nodes (or locations) to maximize the total collected score, subject to time constraints for each vehicle. Each node has:
- A **location** (x, y coordinates)
- A **score** (reward value)

The problem constraints are:
- Each vehicle has a **time budget** (Tmax) it cannot exceed
- All vehicles start and end at designated locations
- Each node can be visited by at most one vehicle
- The objective is to **maximize the total score** collected by all vehicles

This repository implements two optimization algorithms to solve TOP instances:
1. **Genetic Algorithm** - An evolutionary approach with selection, crossover, and mutation operators
2. **Particle Swarm Optimization (PSO)** - A swarm intelligence-based metaheuristic

## Features

- ✅ **Genetic Algorithm solver** with multiple mutation strategies
- ✅ **Particle Swarm Optimization (PSO)** solver
- ✅ **Graph-based representation** using NetworkX
- ✅ **Visualization tools** for path display using Tkinter
- ✅ **Batch processing** for multiple problem instances
- ✅ **Performance analysis** with statistics and visualization
- ✅ **Multiple test instance sets** (21, 32, 33, 64, 66, 100, 102 nodes)

## Installation

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Dependencies

Install required packages:

```bash
pip install numpy pandas matplotlib seaborn networkx
```

Or if you have a requirements file:

```bash
pip install -r requirements.txt
```

## Project Structure

```
Team-Orienting-Problem/
├── main.py                 # Main execution script
├── genetic_Solver.py       # Genetic Algorithm implementation
├── PSO.py                  # Particle Swarm Optimization implementation
├── parser.py               # Instance file parser
├── graphic_util.py         # Visualization utilities
├── Format.txt              # Instance format specification
├── Instances/              # Test instances directory
│   ├── Set_21_234/        # 21-node instances
│   ├── Set_32_234/        # 32-node instances
│   ├── Set_33_234/        # 33-node instances
│   ├── Set_64_234/        # 64-node instances
│   ├── Set_66_234/        # 66-node instances
│   ├── Set_100_234/       # 100-node instances
│   └── Set_102_234/       # 102-node instances
├── results.csv            # Output results file
└── README.md              # This file
```

## Usage

### Running the Genetic Algorithm

Execute the main script to solve instances using the Genetic Algorithm:

```bash
python3 main.py
```

The script will:
1. Load all instance files from the `Instances/` directory
2. Run the genetic algorithm on each instance (multiple runs per instance)
3. Collect performance metrics (scores, execution times)
4. Generate visualizations and statistical analysis
5. Save results to `results.csv`

### Configuration

In `main.py`, you can adjust:
- **Number of runs per instance**: `num_runs = 3`
- **Algorithm parameters** in the `generate_solution()` function:
  - `nb_vehicule = 2` - Number of vehicles/teams
  - `max_distance = 10` - Time budget per vehicle
  - `nb_agent = 30` - Population size (genetic algorithm)
  - `nb_generation = 80` - Number of generations

### Using the PSO Solver

The PSO implementation is available in `PSO.py`. To use it:

```python
from PSO import PSO

# Initialize PSO solver
pso = PSO(uav_num=2, target_num=20, targets=targets_list, 
          vehicles_speed=1.0, time_lim=10.0)

# Run optimization
solution, elapsed_time = pso.run()
```

## Instance Format

Test instances follow this format (as described in `Format.txt`):

```
n <number_of_vertices>
m <number_of_paths>
tmax <time_budget>
<x1> <y1> <score1>
<x2> <y2> <score2>
...
```

Where:
- **n** = Number of vertices/nodes
- **m** = Number of paths/vehicles
- **tmax** = Available time budget per path
- **x, y** = Coordinates of each point
- **score** = Score/reward value for visiting the point

**Important notes:**
- First point is the **starting location**
- Last point is the **ending location**
- **Euclidean distance** is used for edge weights

### Example Instance

```
n 21
m 3
tmax 13.3
4.600  7.100   0      # Starting point (score = 0)
5.700  11.400  20     # Node with score 20
4.400  12.300  20
...
5.000  5.600   0      # Ending point (score = 0)
```

## Genetic Algorithm Details

The genetic algorithm implementation includes:

### Key Components
- **Fitness Function**: Sum of scores collected by all vehicles
- **Selection**: Top 10 best agents from each generation
- **Mutation Operators**:
  - `mutation()` - Random path modifications
  - `mutation2()` - Alternative mutation strategy
  - `mutation3()` - Distance-aware mutations
- **Crossover**: Combines paths from two parent solutions
- **Random Injection**: Adds new random solutions to maintain diversity

### Algorithm Flow
1. Generate initial population of random solutions
2. For each generation:
   - Evaluate fitness of all agents
   - Select top performers
   - Apply mutations (5 times per best agent)
   - Perform crossover between best agents
   - Inject random solutions
3. Return the best solution found

## Visualization

The `graphic_util.py` module provides visualization using Tkinter:

```python
from graphic_util import print_path

# Visualize a solution
print_path(graph, solution)
```

This displays:
- Green: Starting location
- Red: Ending location
- Colored arrows: Paths for each vehicle
- Numbers: Score values at each node

## Performance Analysis

The main script generates several visualizations:
- Average score vs. execution time
- Number of nodes vs. execution time
- Number of nodes vs. average score
- Number of edges vs. performance metrics
- Regression plots for correlation analysis

Results are saved to `results.csv` with columns:
- `file`: Instance filename
- `average_score`: Mean score across runs
- `average_time`: Mean execution time
- `solution`: Best solution found
- `nodes`: Number of nodes in the graph
- `edges`: Number of edges in the graph

## References

- See `PSO_algo.pdf` for PSO algorithm details
- See `Rapport_Projet_TOP_RO06.pdf` for project documentation (in French)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is available for educational and research purposes.

## Authors

Alexandre Laval and contributors