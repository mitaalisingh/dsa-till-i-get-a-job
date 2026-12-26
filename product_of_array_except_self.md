## Product of Array Except Self

### Links:
- *Problem:* [LeetCode #238 — Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/description/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/@mitaalisingh_tech)

### Thought Process:
- Multiplying all the other numbers for every position works, but it's slow
- For each position, answer = (product of everything on the left) × (product of everything on the right)

### Orignal Approach:
Go left to right and store the left product in `answer`. Then go right to left and multiply by the right product.
```text
eg: [1, 2, 3, 4]
(1) just do it for every single element
(2)
+-----------------------------------+
| org   :  1 [ 1,  2,  3,  4 ] 1    |
| left  :    [ 1,  2,  6, 12 ]      |
| right :    [24, 24, 12,  4 ]      |
+-----------------------------------+
```

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        answer = [1] * n

        left = 1
        right = 1
        for i in range(n):
            answer[i] = left
            left = left * nums[i]

        for i in range(n - 1, -1, -1):
            answer[i] = answer[i] * right
            right = right * nums[i]

        return answer
```
### What I Learned: 
* `range(n)` gives numbers, which I can use as indexes
* `i` is the position, `nums[i]` is the value
* `range(n - 1, -1, -1)` goes backwards
