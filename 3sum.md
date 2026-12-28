## 3Sum

### Links:
- **Problem:** [LeetCode #15 — 3Sum](https://leetcode.com/problems/3sum/)
- **Youtube:** [This video is me planning it and walking through it](https://www.youtube.com/watch?v=g9LYsZM3BtI)

### Thought Process:
- Return all the unique triplets that add up to 0.
- This was new to me, so I worked it out on my iPad first instead of jumping into code.
- It's basically Two Sum with one extra number. Fix one number, then use two pointers (left and right) on the rest.
- The sign of the sum tells me which pointer to move, but this only works if the array is sorted:
  - sum < 0 --> too small, move left forward
  - sum > 0 --> too big, move right back
  - sum = 0 --> found one, save it
- The triplets have to be unique. After sorting, the duplicates sit next to each other, so they are easy to skip.

### Original Approach:
Sort the array, fix each number one by one, and use two pointers on everything after it.
```text
eg: [-1, 0, 1, 2, -1, -4]  -->  sorted: [-4, -1, -1, 0, 1, 2]

value = -4   every sum is less than 0       --> nothing found
value = -1   left = -1, right = 2   sum = 0 --> save [-1, 2, -1]
             left = 0,  right = 2   sum = 1 --> move right
             left = 0,  right = 1   sum = 0 --> save [0, 1, -1]
value = -1   same as the one before         --> skip
```

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        out = []
        nums.sort()

        for index, value in enumerate(nums):
            if index > 0 and value == nums[index-1]:
                continue
            left = index + 1
            right = len(nums) - 1

            while left < right:
                t_sum = nums[left] + nums[right] + value
                if t_sum < 0:
                    left += 1
                elif t_sum > 0:
                    right -= 1
                else:  # sum = 0
                    out.append([nums[left], nums[right], value])
                    left += 1
                    while left < right and nums[left] == nums[left-1]:
                        left += 1
        return out
```
- Time: O(n²) --> for every number, the two pointers walk through the rest once. Sorting is n log n, which is smaller
- Space: O(1) --> not counting the output, though Python's sort can use up to O(n) behind the scenes

### What I Learned:
- A new problem can be an old one with one extra step. 3Sum is Two Sum II inside a for loop.
- Duplicates get skipped in two places: the fixed number, and `left` after a match.
- `index > 0` is needed because for the first number, `nums[index-1]` is `nums[-1]`, which is the last element.
- `nums.sort()` sorts the same list, `sorted(nums)` gives back a new one. I forgot the syntax for this.
- I also wrote a comparison wrong the first time, so check the `<` and `>` before running.
