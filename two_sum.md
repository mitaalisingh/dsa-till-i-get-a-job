## Two Sum

### Links:
- **Problem:** [LeetCode #1 — Two Sum](https://leetcode.com/problems/two-sum/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/@mitaalisingh_tech)
______________________________________________________________________________________________________________________________________________________________________________________
### Thought Process:
- Return the indices of the two numbers in nums that add up to target
- final to store what we have already seen, then run a condition to check whatever we will be seeing next is not already a part of what we have already seen and stored in final

______________________________________________________________________________________________________________________________________________________________________________________

### Original Approach: 
Use a dictionary (`final`) to map each seen value to its index while iterating through `nums`. For each element, check if its complement (`target - num`) is already in `final`; if so, return the pair of indices.

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        final = {}
        for index, num in enumerate(nums):
            remain = target - num
            if remain not in final:
                final[num] = index
            else:
                return (index, final[remain])
```
______________________________________________________________________________________________________________________________________________________________________________________
### What I learned: (more like noticed) 
- u need to use the dictionary to keep track of the index with the number.
