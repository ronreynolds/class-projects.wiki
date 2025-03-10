# objectives
* write an app that can determine if all the current values in a Sudoku are valid
  * i.e., none of the current values violate the rules of Sudoku
  * this does not mean the puzzle is solvable
* write code that can solve a given Sudoku
  * this one's going to be a bit trickier and is certain to have limitations 
  * it should be designed in a way that makes it straightforward (if not easy) to add new heuristics to apply to an unsolved Sudoku until a solution can probably be found.

# rules
* each row must have a single occurrence of numbers 1-9
* each column must have a single occurrence of numbers 1-9
* each block must have a single occurrence of numbers 1-9

# requirements
* <ins>`check(puzzle: char[][]): boolean`</ins>
  * returns `true` if the provided puzzle contains only valid values; `false` if any value violates a rule
  * array will always be 9x9 (should probably validate that just to be robust)
  * missing values are represented by '.'
* <ins>`solve(puzzle: char[][]): boolean`</ins>
  * uses `check` to first confirm that the puzzle is valid
    * internally this method should return a `SudokuPuzzle` object with all `Cell`s and `CellGroup`s populated
    * if the puzzle is invalid return `false`
  * iterate the `SudokuHeuristic` values until the puzzle is either solved or all rules are applied without solving the puzzle
  * if the puzzle is solved (`solved(): boolean` should be a method of `SudokuPuzzle`) print it out (`toString()`) and return `true`
  * otherwise return `false` and claim that "the puzzle is unsolvable" (by the current set of heuristics)

# thoughts
* the first problem is to load the data into a game-state
  * a 9x9 array is the simplest but on its own it's very inefficient for anything but searching rows
  * we can create extra fields which will make it faster to search columns and blocks
* to determine validity of a game-state requires iterating the 3 rules to determine if any of them are violated
  * once you've checked them against all 9 rows, 9 columns, and 9 cells you'll know **for certain** if the puzzle is valid
* to solve a Sudoku requires repeated application of various algorithms/heuristics/techniques
  * any time the game-state is changed (a value is found) it is quite common to reapply ALL heuristics again
    * this is not the most efficient way to solve a Sudoku but for a computer it should not matter
* keeping track of possible values at the cell and block (and row and column?) level is a free performance boost as it avoids having to cycle thru all the cells in a group to determine which values for which to check
  * it only requires a little extra bookkeeping (you have to remove a value from the possible set every time one is found)

## classes
* `Sudoku` - contains main() and perhaps some constants
  * could also keep the game-state here or keep it in a separate `SudokuPuzzle` class to hold state (cleaner code separation)
* `SudokuPuzzle` - contains the 81 `Cell` objects that represent the puzzle; also they're grouped into `CellGroup`s by rows, columns, and blocks
* `Cell` - contains coordinates of the cell along with its current value (can be null) and a set of possible values 
  * starts with all possible values from which possibles are removed as values are found in rows, columns, and blocks
  * possibles are cleared entirely if this cell's value is found
* `CellCoordinates` - a pair of ints (0-8) that contain the coordinates of a Cell in the Sudoku (tried making the ints 1-based; just caused headaches)
* `CellGroup` - contains references to 9 Cells and set of possible values for all 9 cells in the row, column, or block
  * this class made life a LOT easier; removes need for dealing with array indexes and even multi-dimensional arrays
  * also the order/location of cells in a BLOCK don't matter which is convenient; order in ROW and COLUMN are quite important
* `SudokuRule` - enum of the 3 rules to be used to validate all rows, columns, and blocks
* `SudokuSolver` - enum of the individual solution techniques used to find unknown values in a Sudoku
  * given a `SudokuPuzzle` a heuristic applies its specific rules to the puzzle state
    * if it finds new values it updates the proper `Cell`s (and their associated blocks, rows, and columns) and returns `true`
    * if it can't find new values it returns `false`

# Sudoku Solution Techniques
list of heuristics from https://www.sudoku-solutions.com/#tabs-2 
  * Simple (often called "Naked") Subsets
    * all based on looking at each cell in a group and evaluating based on their possible values
    * Simple Singles - only 1 value is valid for a particular cell
      * this means you can set that cell's value
    * Simple Pairs   - 2 cells in a group have only 2 possible (same) values
      * this means you can remove these possibles from all other cells in the same group
    * Simple Triples - like Simple Pairs but with 3 values and 3 cells
    * Simple Quads   - like Simple Pairs but with 4 values and 4 cells
  * Hidden Subsets
    * all based on looking at the possible values of a group and evaluating which cells in that group have each possible value
    * Hidden Singles - a cell in a group is the only cell with a particular possible value
      * this means you can set that cell's value
    * Hidden Pairs - 2 possible values are shared by only 2 cells in a group
      * this means you can remove all other possible values from those 2 cells (this is how it's different from a Simple Pair)
    * Hidden Triples
      * like Hidden Pairs but with 3 values and 3 cells
    * Hidden Quads
      * like Hidden Pairs but with 4 values and 4 cells
  * Interactions
    * based on looking at all cells with common possible values and determining if they share rows, columns, or groups
    * Pointing Pairs
    * Pointing Triples
  * X-Wing Family
    * X-Wing
      * 4 cells that share 2 rows and 2 columns which all have the same possible value
    * Swordfish
    * Jellyfish
  * Forced Chains
    * XY-Wing
    * XYZ-Wing

# Sudoku-related sites
* https://hodoku.sourceforge.net/en/tech_singles.php - **EXCELLENT** algorithm reference
* https://www.sudoku-solutions.com/
* https://sudokuspoiler.com/sudoku/sudoku9
* https://leetcode.com/problems/sudoku-solver/description/ <-- looks just like this problem in many ways
* https://www.sudoku9x9.com/sudokusolver/
* https://en.wikipedia.org/wiki/Sudoku
* https://en.wikipedia.org/wiki/Sudoku_solving_algorithms
  * not as informative as i had hoped; mostly the math of complexity and a brute-force solution
* https://www.conceptispuzzles.com/index.aspx?uri=puzzle/sudoku/techniques
  * basic techniques that work well for humans
* https://sudoku.com/sudoku-rules
  * somewhat click-heavy coverage of many of the rules
* https://www.puzzlesociety.com/the-solutionist/sudoku-solving-strategies
  * X-Wing, Swordfish, Forcing Chains, XY-Wing, Naked Pairs, Hidden Pairs, Pointing Pair, Nishio
* https://www.sudokuonline.io/tips/advanced-sudoku-strategies
  * describes X-Wing, Swordfish, Forcing Chains, XY-Wing, Unique Rectangle Type 1, Nishio (somewhat brute-force)