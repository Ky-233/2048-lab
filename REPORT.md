# Lab report: Testing and Debugging 2048

Team members: Siyuan Liao (999019805)

## 1. Metrics

Fill in one row per stage. Use the figures for `Cell` and `Board` (the reports exclude `MainCLI`).

| Stage (tag) | Tests (passing / total) | Cell: instr. / branch coverage | Board: instr. / branch coverage | Cell: mutation score | Board: mutation score |
|---|---|---|---|---|---|
| Baseline (`tests-v1`) | 46 / 59 | 96% / 89% | 97% / 93% | n/a | n/a |
| After improving coverage (`tests-v2`) | 48 / 62 | 100% / 100% | 99% / 95% | n/a | n/a |
| After fixing bugs (`fixed`) | 62 / 62 | 100% / 100% | 99% / 94% | 93% | 91% |
| Final (`final`) | 66 / 66 | 100% / 100% | 100% / 99% | 93% | 96% |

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
| Cell | 37 | changed conditional boundary | Equivalent | Changing `value > 0` to `value >= 0` only affects the evaluation when value is zero. Since `0 & (-1)` equals zero, the overall condition remains false. Both implementations behave identically for all inputs. |
| Cell/Board | 119/606 | replaced int return with 0 | Survived — specification-compliant but not strictly equivalent | The mutant always returns 0. Although its return value differs from the original implementation, it still satisfies the hashCode contract, which requires equal objects to have equal hash codes but does not require unequal objects to have different hash codes. Killing this mutant would require an additional constraint beyond the specification. |
| Board | 306 | changed conditional boundary | Equivalent | Changing `>` to `>=` only causes an additional assignment when both values are equal. The maximum value remains unchanged. |
| Board | 406/452/497/543 | changed conditional boundary | Equivalent | In all four movement methods, changing `<` to `<=` adds one extra empty cell to the temporary list. Only the first `size` elements are written back to the board, so the additional element has no effect on the resulting board, score or return value. |
| Board | 221/235/248 (two mutants) | removed call to validatePosition / changed conditional boundary | Killed by a new test | Added `invalidPositionsTriggerExplicitValidation()` using `assertThrowsExactly()` to distinguish explicit position validation from Java's implicit array bounds checking. The original `assertThrows()` also accepted `ArrayIndexOutOfBoundsException`, a subclass of `IndexOutOfBoundsException`. |
| Board | 361/460/505/551 | replaced boolean return with true | Killed by a new test | Added `allDirectionsReturnFalseWhenNoMoveIsPossible()` to verify that all four directions return false when no movement is possible. The original tests only checked this behavior for leftward movement. |
| Board | 588/591 | replaced boolean return with false/true | Killed by a new test | Added `boardEqualsItselfButRejectsNullAndOtherTypes()` to verify that a board equals itself but does not equal null or an object of another type. |
| Board | 569 | removed call to java/util/List::sort | Survived — specification-compliant in tested cases but not strictly equivalent | Removing the sorting operation can change the mapping between random indices and empty positions without affecting the uniform probability distribution. The Javadoc does not specify an ordering of empty positions. A new test confirmed reproducibility with identical seeds in the tested environment. However, HashSet does not guarantee iteration order, so reproducibility across environments is not guaranteed. |


## 4. Reflection

1. Which bugs did your first test suite (`tests-v1`) find, and which ones did you find only later? What made the difference?

   My first test suite (`tests-v1`) revealed all nine bugs identified during the lab. Specification-based testing, equivalence partitioning and boundary value analysis helped expose invalid input handling, while carefully designed board configurations revealed defects in movement and merging behavior. The improved test suite (`tests-v2`) revealed an additional failure caused by the existing `moveDown()` bug. Mutation testing later exposed weaknesses in the test suite, but no additional bugs were found.

2. Did any bug survive a test suite with high coverage? Why could the suite execute the faulty code without failing?

   No additional real bugs were found after achieving high coverage. However, because the test suite was designed manually, some cases were overlooked under the assumption that similar behaviors were equivalent. For example, unsuccessful movement was only tested in the left direction, allowing mutants that always returned true for other directions to survive. Similarly, `assertThrows()` accepted implicit array bounds exceptions even when explicit position validation was removed. These examples demonstrate that high coverage does not guarantee effective fault detection.

3. Which bug was hardest to debug? How did the debugger help (or not)?

   The most challenging bug to debug was the shallow copy in the Board copy constructor. It caused five test failures that initially appeared to be separate problems. Using breakpoints and the Watch panel, I discovered that the original board and its copy had different outer arrays but shared the same row arrays. This explained why modifying one board also affected the other and why successful moves without merging incorrectly returned false.

4. Which kinds of tests or test-design techniques would you use first next time?

   I would start with specification-based testing, using equivalence partitioning and boundary value analysis to select representative inputs. I would also design additional tests to verify whether operations assumed to be equivalent actually exhibit the same behavior. Furthermore, I would perform a preliminary code review to identify straightforward bugs and confirm them through targeted tests before fixing them.
