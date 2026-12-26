## Group Anagrams

### Links:
- **Problem:** [LeetCode #49 — Group Anagrams](https://leetcode.com/problems/group-anagrams/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/@mitaalisingh_tech)

### Thought Process:
- Group strings that are anagrams of each other into sublists, and return all groups .
- I need to create groups which are anagrams within a list, so i need a sorted version of the words to see which are anagrams then group them.
- I add the sorted word as a key into the seen dictionary and then add all anagrams as values. 

### Original Approach:
Sort each string to build a dictionary key, initialize a list on first sight, and append the matches.

```python
class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        seen = {}
        for s in strs:
            s_sorted = "".join(sorted(s))
            if s_sorted not in seen:
                seen[s_sorted] = [s]
            else:
                seen[s_sorted].append(s)
        return list(seen.values())
```
