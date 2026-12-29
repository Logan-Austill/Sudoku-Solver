[README.md](https://github.com/user-attachments/files/36987475/README.md)
# Sudoku-Solver
Backtracking algorithm that uses linear programming relaxation to solve sudoku puzzles

Create a virtual environment
Make sure pulp 3.3.0 is installed. NOT latest version
Execute with python3 main.py

Board dimensions must be altered within board_generatory.py -> generate_solved_board AND generate_puzzle
  Note: these values are squared to build board dimension ex: 3 = 9, 4 = 16 etc.
Empty cell ratio can also be altered via generate_puzzle

Depth cutoff for Feasability checks can be altered on line 57 of main.py


#############
IMPROVEMENTS:
#############

I experimented with changing the assignment threshold and my original suspissions were upheld. It does nothing

Empty cell percentage has zero effect on nodes expanded percentage with values ranging from 0.25 - 0.75 for 9x9 puzzles
Same for 16x16 puzzles but interestingly enough, 0 nodes are pruned on 16x16 puzzles

###############################\n
INTERMITTENT FEASABILITY CHECKS
###############################

9x9 puzzle, 0.5 empty ratio:
Every 10 variable tries = 11.48% node reduction
Every 25 variable tries = 7.65% node reduction
Every 50 variable tries = 6.12% node reduction

16x16 puzzle, 0.5 empty ratio:
Every 10 variable tries = 0.0% node reduction
Every 25 variable tries = 0.0% node reduction
Every 50 variable tries = 0.0% node reduction

From my research, the 16x16 puzzle introduces a large amount of symmetry which makes node pruning converge to non-existent
Essentially on a 9x9 board each cellhas a 9/10 (90%) chance of being assigned a "True"
on a 16x16 board each cell has a 16/17 (94.12%) chance of being assigned a "True"

25x25 puzzle with a 0.1 empty ratio was stopped at 61 million nodes expanded

#############
FINAL VERSION
#############

max depth = 10; empty cell ration = 0.5

9x9   
16x16 
25x25 
