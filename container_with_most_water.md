## Container With Most Water

### Links:
- **Problem:** [LeetCode #11 — Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/watch?v=6w2fj9i7rPE)

### Thought Process:
- Find the two lines that hold the most water, and return that area.
- I vaguely remembered a two pointer explanation from a few days ago, so I put left and right at both ends.
- Write the math before the code: `area = width * height`
  - width = `right - left` (indexes 0 to 8 give a width of 8, even though the length is 9)
  - height = `min(height[left], height[right])`, because water overflows above the shorter wall
- The area changes every time a pointer moves, so keep the biggest one seen so far.
- The shorter wall is what limits the area, so move that one. Keeping it can never give a bigger area, because the width only gets smaller.

### Original Approach:
Start with the widest container, save the best area, then move whichever wall is shorter.
```text
eg: [1, 8, 6, 2, 5, 4, 8, 3, 7]

left = 0 (1), right = 8 (7)  -->  8 * min(1, 7) = 8    left is shorter   --> move left
left = 1 (8), right = 8 (7)  -->  7 * min(8, 7) = 49   right is shorter  --> move right
... nothing after this beats 49
```

```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        left = 0
        right = len(height)-1
        m_area = 0

        while left < right:
            area = (right-left) * min(height[left], height[right])
            m_area = max(m_area, area)

            if height[left] < height[right]:
                left += 1
            else:
                right -= 1

        return m_area
```
- Time: O(n) --> each step moves one pointer inward
- Space: O(1) --> just `left`, `right` and `m_area`

### What I Learned:
- Writing the formula first (`area = width * height`) made the code easy to write.
- Same idea as `longest` in Longest Consecutive Sequence: `area` is the current one, `m_area` remembers the best one.
- My Time Limit Exceeded came from a small variable mix-up, not from the idea. If a pointer doesn't move, the while loop never ends.
