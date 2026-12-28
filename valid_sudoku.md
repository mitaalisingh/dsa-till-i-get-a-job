## Valid Sudoku

### Links:
- **Problem:** [LeetCode #36 — Valid Sudoku](https://leetcode.com/problems/valid-sudoku/)
- **Youtube:** [This video is me walking through it](https://www.youtube.com/watch?v=g9LYsZM3BtI)

### Thought Process:
- Return `True` if no number repeats in any row, column or 3x3 box, otherwise `False`.
- There are 3 rules (row, column, box), so I keep 3 trackers of what I have already seen, using `defaultdict(set)`.
- If the cell is `"."` it's empty, so just `continue`.
- For the boxes, divide the row and column by 3 (integer division), so all 9 cells of a box get the same key.

### Original Approach:
Go through every cell once. If the number is already in its row, column or box set, return `False`. Otherwise add it to all three.

`(r//3, c//3)` tells which box a cell is in:
```text
eg: r = 4, c = 7  -->  (4//3, 7//3)  -->  box (1, 2)
```

```python
from collections import defaultdict


class Solution:
    def isValidSudoku(self, board: list[list[str]]) -> bool:
        row = defaultdict(set)
        col = defaultdict(set)
        boxes = defaultdict(set)

        for r in range(9):
            for c in range(9):
                num = board[r][c]

                if num == ".":
                    continue

                box = (r//3, c//3)

                if num in row[r] or num in col[c] or num in boxes[box]:
                    return False

                row[r].add(num)
                col[c].add(num)
                boxes[box].add(num)

        return True
```
- Time: O(1) --> the board is always 9x9, so it's always 81 cells at most. For an n x n board it would be O(n²)
- Space: O(1) --> same reason, the board can't grow. For an n x n board it would be O(n²)

### What I Learned:
- `defaultdict(set)` makes an empty set by itself the first time I use a key, so I don't have to check if the key exists.
- A for loop inside a for loop doesn't automatically mean O(n²). Ask: can the loop get longer? `range(9)` can't, `range(len(nums))` can.
