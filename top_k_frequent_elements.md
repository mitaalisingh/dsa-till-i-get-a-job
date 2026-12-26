## Top K Frequent Elements

### Links:
- **Problem:** [LeetCode #347 — Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/@mitaalisingh_tech)

### Thought Process:
- Return any `k` elements that appear the most times in `nums`.
- Counting frequencies first gives each number's exact occurrence count, so I don't need to track indices or positions.
- My first pass used `Counter.most_common(k)`, which is super clean and passed, though it still sorts/ranks frequencies rather than hitting the $O(n)$ follow-up.

### Original Approach:
Use `Counter` to count frequencies and `.most_common(k)` to grab the top `k` pairs, then extract the numbers.

```python
from collections import Counter

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        count = Counter(nums)
        freq = count.most_common(k)
        out = []
        for num, _ in freq:
            out.append(num)
        return out
```
### What I Learned:
- `Counter.most_common(k)` is super clean and passed all 26 test cases, though its worst case cost if all elements are unique)
- Bucket sort (indexing lists by frequency up to `len(nums)`) is the better alternative when you want to avoid sorting counts
