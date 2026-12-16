## Contains Duplicate

### Links: 
- **Problem:** [LeetCode #217 — Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
_______________________________________________________________________________________________________________________________________________________________
### Thought Process:
- Return `True` if any value appears at least twice in `nums`, otherwise `False`.
- so basically, in eg 1. 1 is repeating, so we just took length of the array and then we took it a converted it into a set and then took its length. 
now if the orignal length of the array is bigger then that obviously means something is duplicate. we dk what but we weren't asked about that so its fine. 

_______________________________________________________________________________________________________________________________________________________________
### Orignal Approach: 
Compare `len(nums)` with `len(set(nums))`. Since `set` wouldn't consist of duplicates, the comparsion will be proof something is being repeated or not. 

```python
def contains_duplicate(nums: list[int]) -> bool:
    return len(nums) != len(set(nums))
```
- Time: O(n)  --> iterates only once 
- Space: O(n) --> in worst case, it simply stores all elements if they are all distinct.

_______________________________________________________________________________________________________________________________________________________________
### Another Approach: (found online)
- Track seen items in a set as you iterate and return True on the first repeat.

```Python
def contains_duplicate(nums: list[int]) -> bool:
    seen: set[int] = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False
```

_______________________________________________________________________________________________________________________________________________________________
### What I Learned
- --> why considered a 2nd a better practice? so in this case if the duplicate it at index '1' it need not iterate through it all and just simply return true
- --> point to keep in mind both are good practices for different reasons, since orignal written can be faster, its one liner and works when duplicates appear late or not at all. 
