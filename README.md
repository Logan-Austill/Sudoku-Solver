[README.md](https://github.com/user-attachments/files/36987475/README.md)
# Sudoku-Solver
Backtracking algorithm that uses linear programming relaxation to solve sudoku puzzles

######
SETUP:
######

Create a virtual environment
Make sure pulp 3.3.0 is installed. NOT latest version
Execute with python3 main.py

###############
Mutable Values:
###############

board_rows     :    adjusts the dimension of the generated board
board_empty    :    adjusts the amount of empty cells in the board
max_lp_depth   :    maximum depth of feasibility checks

board_rows - Found on line 6 in main.py. Ex: board_rows = 3 will result in a 9 x 9 sudoku board
board_empty - Found on line 8 in main.py as a value 0.0 - 1.0
max_lp_depth - Found on line 57 in main.py. Set to 12 by default

#############
IMPROVEMENTS:
#############

I experimented with changing the assignment threshold and my original suspicions were upheld. It does nothing

Empty cell percentage has zero effect on nodes expanded percentage with all values besides the min and max for 9x9 puzzles
Same for 16x16 puzzles but interestingly enough, 0 nodes are pruned on 16x16 puzzles

###############################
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

25x25 puzzle with a 0.5 empty ratio was stopped at 61 million nodes expanded

From my research, the 16x16 puzzle introduces a large amount of symmetry which makes node pruning converge to non-existent
Essentially on a 9x9 board each cell has a 9/10 (90%) chance of being assigned a "True"
on a 16x16 board each cell has a 16/17 (94.12%) chance of being assigned a "True"
More on this after I've done more research

#############
FINAL VERSION
#############

I changed the way the LP Model is called so that we reuse the same one instead of creating a new one with every check.
The next change was to peak at the board during a feasibility check for a valid solution.
A few minor quality of life improvements were also made but did not impact performance.
