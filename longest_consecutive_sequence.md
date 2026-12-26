## Longest Consecutive Sequence

### Links:
- **Problem:** [LeetCode #128 — Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/watch?v=Cj1uxg8baQA)

### Thought Process:
- Find the length of the longest run of consecutive numbers in an unordered array.
- You could just sort it and then see which numbers are in sequence, but they asked for O(n), so we can't sort.
- So make `nums` into a set first, then check if the number before it (`num - 1`) exists. If it doesn't, this number is either the 1st number of a sequence or not part of a longer one.
- From the start, keep checking the next number and keep increasing the length for as long as it's in the set.

### Original Approach: (understood from Greg Hogg's solution)
`length` is the streak I'm counting right now, `longest` is the best streak so far.
```text
eg: [100, 4, 200, 1, 3, 2]

start   streak          length   longest = max(longest, length)
100     100               1      max(0, 1) = 1
200     200               1      max(1, 1) = 1
1       1 → 2 → 3 → 4     4      max(1, 4) = 4
```

```python
class Solution:
    def longestConsecutive(self, nums: list[int]) -> int:
        s = set(nums)
        longest = 0
        for num in s:
            if num-1 not in s:
                next_num = num+1
                length = 1
                while next_num in s:
                    length += 1
                    next_num += 1
                longest = max(longest, length)
        return longest
```
- Time: O(n) --> the while loop only runs from the start of a streak, so its steps add up to at most n in total
- Space: O(n) --> the set holds up to n numbers

### Another Approach: (sorting)
- Sort first, then walk once. Add 1 while the numbers continue and reset to 1 when the streak breaks.

```python
class Solution:
    def longestConsecutive(self, nums: list[int]) -> int:
        if not nums:
            return 0

        nums.sort()
        length = longest = 1

        for i in range(1, len(nums)):
            if nums[i] == nums[i-1]:
                continue
            if nums[i] == nums[i-1] + 1:
                length += 1
            else:
                length = 1
            longest = max(longest, length)

        return longest
```
- Time: O(n log n) --> because of the sort
- Space: O(1) --> only `length` and `longest`, though Python's sort can use up to O(n) behind the scenes

### What I Learned:
- Why a set? Checking if a number is in a list goes one by one, but a set works out where the number would be and looks only there, so it's about 1 check.
- `length` starts again at 1 for every new streak, so `longest` is there to remember the best one.
- A set has no index I can use (`s[0]` doesn't work). Lists and tuples do.
- Two loops one after another is n + n = 2n, which is still O(n).
