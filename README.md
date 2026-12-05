# HOMEWORK-02: PSO vs differential evolution

Owen Hyatt, Evolutionary AI, 10/13/2026.

## Requirements
- Python 3 with numpy (Part 1) and numpy + pybullet (Part 2). I used Python 3.13 and PyBullet 3.2.7.
- gnuplot (Part B).
- Run everything from this folder. Commands below use `python`; on my Windows machine
  I used the full path to the venv python.

## Files
Provided:
replay.py, arm-visualize.py, arm-viewer.py

## Part A: implementations and checks
python test_optimizers.py          # sphere check at 1530 evaluations, same seed gives same result
python test_de_requirements.py     # checks the four DE requirements

## Part B: figures (n = 2)
gnuplot sphere.gp                  # writes sphere_surface.png, sphere_contour.png
gnuplot rastrigin.gp               # writes rastrigin_surface.png, rastrigin_contour.png

## Part C: benchmark experiment (30 seeds, 1530 evaluations per run)
python run_part1.py                # prints the table, writes the 4 result CSVs

## Part F: budget search
python run_budget_search.py --gens 5 10 20 40 --runs 3 --target 8
(writes budget_search.csv, budget_search_config.json)

## Part G: arm competition (budget 1230, seeds 0-9)
python run_arm.py --gens 40 --methods PSO
python run_arm.py --gens 40 --methods DE
python summarize_arm.py            # table, best-angle files, re-simulation check

## Replaying the winning throws
python arm-visualize.py            # reads arm_best_angles.csv (the DE winner)
python replay.py "--angles=<seven angles>"

## Parameters and settings used
Part 1: n= 10, [-5.12, 5.12], population = 30, generations = 50, evaluations per run = 1530, seeds = 0-29
Part 2: n = 7, [-pi/2, pi/2], population = 30, generations = 40, evaluations per run = 1230, seeds = 0-9
w = 0.7, c1=c2=1.4
F = 0.5, CR = 0.9, r1, r2, r3 are distinct and random. 
# evolutionaryAI
Project and homework problems for Evolutionary AI Course

# Homework 1

This project implements and compares search algorithms to solve two classic problems: the **15-Puzzle** and a **Railroad Navigation Network**.

## Project Files

* 'boards.ipynb' - Jupyter notebook containing the 4x4 puzzle logic, Manhattan distance heuristic, and search implementations (A* and Greedy Best-First). Runs test boards and exports results. (Includes provided file material)
* 'Astar-railway.ipynb' - Jupyter notebook for the railroad network graph search (DFS, BFS, UCS, Greedy, and A*). (Includes provided file material)
* 'graph.json' - Station coordinates and connection data used by the railway script. (Provided file)
* 'check_submission.py' - Script provided to validate 'puzzle-solutions.json' output formatting. (Provided file)
* 'puzzle-solutions.json' - Generated benchmark results. 
* 'AI Report.pdf' - Final written report.

## How to Run

### 15-Puzzle
1. Open 'boards.ipynb' in Jupyter Notebook or other.
2. Run all cells to process the initial test boards.
3. The script verifies board solvability before running searches and automatically saves the output to 'puzzle-solutions.json'.
4. To test a custom starting board, pass a row-formatted string ('"1 2 7 3 / 5 6 _ 4 / 9 10 11 8 / 13 14 15 12"').

### Railroad Problem
1. Make sure 'graph.json' is in the same location as 'Astar-railway.ipynb'.
2. Open and run 'Astar-railway.ipynb' to load the railway graph and run the routing searches.

Check submission directly using 'check_submission.py'.
