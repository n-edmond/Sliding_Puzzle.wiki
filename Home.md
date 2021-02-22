# Solving an 8_Puzzle using A* in C++

The 8 puzzle is a 3x3  sliding puzzle that consists of 8 numbered square tiles in no particular order and 1 empty slot. The empty space allows for a tile to move vertically up or down or horizontally to the right or left depending on the location of the empty space in relation to the tile the user wishes to move. The goal of the puzzle is to get the starting state of the puzzle into a goal state in which the numbers are all in order and the empty space is on the lower right-hand side.

### _How to Use and Create Product_
* [How to Use Program](#how-to-use-program)
* [How to Create Program](#how-to-create-program)
* [References](#references)

#### How to Use Program
This program serves to demonstrate the A* algorithm in action with the use of Manhattan distance as the heuristic. It will show the user how to solve the puzzles listed in the input.txt if it is solvable; otherwise, it will state the puzzle cannot be solved and move to the next puzzle if applicable. 
The goal state of this particular puzzle is 
```  
    1 2 3
    4 5 6
    7 8 E 
```
Where E indicates empty space. The string E is included in the .txt file. 

This program requires no real input from the user and will only need to be run. If the user wishes to make changes to the matrixes provided, they would need to add their desired matrix to the input.txt file or provide their own file similar to the layout given.

When the user runs the program, The program will begin attempting to solve the puzzle. If the puzzle is solvable, it will show every step required to get to the goal state. 

![solve_puzzle_3](https://github.com/n-edmond/Sliding_Puzzle/blob/main/solve_puzzle_3.png)

If the puzzle is not solvable it will state that there is no solution and will continue to the next puzzle if applicable. 

![solve_puzzle_2](https://github.com/n-edmond/Sliding_Puzzle/blob/main/solve_puzzle_2.png)

All outputs are displayed on the screen and the program will stop running after it has encountered all the puzzles in the file. 

#### How to Create Program
IN PROGRESS

#### References
https://blog.goodaudience.com/solving-8-puzzle-using-a-algorithm-7b509c331288

https://www.geeksforgeeks.org/check-instance-8-puzzle-solvable/