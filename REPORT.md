# Lab report: Testing and Debugging 2048

Team members:

## 1. Metrics

Fill in one row per stage. Use the figures for `Cell` and `Board` (the reports exclude `MainCLI`).

| Stage (tag) | Tests (passing / total) | Cell: instr. / branch coverage | Board: instr. / branch coverage | Cell: mutation score | Board: mutation score |
|---|---|---|---|---|---|
| Baseline (`tests-v1`) | 46 / 59 | 96% / 89% | 97% / 93% | n/a | n/a |
| After improving coverage (`tests-v2`) | 48 / 62 | 100% / 100% | 99% / 95% | n/a | n/a |
| After fixing bugs (`fixed`) | 62 / 62 | 100% / 100% | 99% / 94% | | |
| Final (`final`) | | | | | |

## 2. Bugs found

| Issue | Summary | Class and method | Found by (test) | Hardest part of locating it |
|---|---|---|---|---|
| #1 | Invalid even values were accepted | `Cell(int)` | `constructorRejectsInvalidCellValue` | Distinguishing even numbers from powers of two |
| #2 | Copied boards shared internal row arrays | `Board(Board)` | `copyPreservesBoardAndCanBeChangedIndependently` | Identifying the shallow copy as the common cause of five failing tests |
| #3 | Downward movement reversed tile order | `Board.moveDown()` | `moveDownClosesGapsAndPreservesOrder` | Tracing the tile order through collection, merging and writing back |
| #4 | Newly merged tiles could merge again | `Board.moveUp()` | `moveUpMergesEachTileAtMostOnce` | Identifying the missing merge history and its effect on both tiles and score |
| #5 | Incorrect score awarded after merging | `Board.moveRight()` | `moveRightMergesClosestPairAndScoresTheNewTile` | Distinguishing the original tile value from the merged tile value |
| #6 | Vertical merges in the last column were ignored | `Board.isLosingBoard()` | `fullBoardWithVerticalMergeIsPlayable` | Identifying the loop boundary that excluded the last column |
| #7 | Zero-sized boards were accepted | `Board(int, Random)` | `constructorsRejectInvalidArguments` | Identifying the incorrect boundary condition at zero |
| #8 | Random tiles were always worth 2 | `Board.addRandomTile()` | `addRandomTileProducesExpectedFrequencies` | Identifying an unreachable condition caused by the exclusive upper bound of nextInt() |
| #9 | Equal boards produced different hash codes | `Board.hashCode()` | `equalBoardsHaveEqualHashCodes` | Distinguishing array identity from array contents in hash calculations |

## 3. Surviving mutants

| Class | Line | Mutation (as reported by PIT) | Killed by a new test, or equivalent? | Explanation |
|---|---|---|---|---|
| | | | | |

## 4. Reflection

Answer briefly.

1. Which bugs did your first test suite (`tests-v1`) find, and which ones did you find only later? What made
   the difference?
2. Did any bug survive a test suite with high coverage? Why could the suite execute the faulty code without
   failing?
3. Which bug was hardest to debug? How did the debugger help (or not)?
4. Which kinds of tests or test-design techniques would you use first next time?
