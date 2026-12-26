## Valid Anagram

### Links: 
- **Problem:** [LeetCode #242 — Valid Anagram](https://leetcode.com/problems/valid-anagram/description/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/@mitaalisingh_tech)
_______________________________________________________________________________________________________________________________________________________________
### Thought Process:
- The collections module lets u simply count the number of the alphabets, so thats one way to do it
- another is make 2 dictionaries, keep a track of what each key has seen how many times then compare at last 
_______________________________________________________________________________________________________________________________________________________________
### Original Approach: 
Count how many times each character appears in `s` (`seen_s`) and `t` (`seen_t`) using two dictionaries, then check if both frequency maps are equal.

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        seen_s = {}
        seen_t = {}

        for ch in s:
            if ch not in seen_s:
                seen_s[ch] = 1
            else:
                seen_s[ch] += 1

        for ch in t:
            if ch not in seen_t:
                seen_t[ch] = 1
            else:
                seen_t[ch] += 1

        return seen_s == seen_t
```
_______________________________________________________________________________________________________________________________________________________________
### Another Approach: 
- Track seen items in a set as you iterate and return True on the first repeat.

```Python
from collections import Counter


class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        return Counter(s) == Counter(t)
```

_______________________________________________________________________________________________________________________________________________________________
### What I Learned
- the collections module and its function. 
