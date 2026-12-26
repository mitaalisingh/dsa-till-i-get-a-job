## Two Sum II

### Links:
- **Problem:** [LeetCode #167 — Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/watch?v=Cj1uxg8baQA)

### Thought Process:
- Return the positions of the two numbers that add up to `target`. Positions start from 1, not 0.
- The array is already sorted, so put one pointer at each end and check the sum.
- Sum too big --> move `right` back. Sum too small --> move `left` forward.

### Original Approach:
Use two pointers and move them inward until the sum matches.
```text
eg: [2, 7, 11, 15], target = 9

2 + 15 = 17   sum > target  --> right - 1
2 + 11 = 13   sum > target  --> right - 1
2 + 7  = 9    found         --> return [1, 2]
```

```python
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        left = 0
        right = len(numbers) - 1
        while left < right:
            summ = numbers[left] + numbers[right]
            if summ == target:
                return [left+1, right+1]
            elif summ > target:
                right -= 1
                continue
            else:
                left += 1
                continue
```
- Time: O(n) --> each step moves one pointer inward
- Space: O(1) --> just `left` and `right`

### What I Learned:
- Two pointers works here because the array is sorted, so I always know which pointer to move.
- Passed on the second try, the first one failed because I wrote a name wrong.
