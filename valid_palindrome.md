## Valid Palindrome

### Links:
- **Problem:** [LeetCode #125 — Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/watch?v=Cj1uxg8baQA)

### Thought Process:
- Return `True` if the string reads the same forward and backward, ignoring symbols, spaces and upper/lower case.
- Likely a 2 pointer question: left starts from the zero index and right starts from the very last index.
- If a character is not alphanumeric (a comma, space or any punctuation), just move on until it is.
- Lower both characters so that capital and lowercase letters are equal, then compare. If they are not equal, return `False`.

### Original Approach:
Use two pointers and skip symbols with an inner `while` for each side.

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        left, right = 0, len(s)-1

        while left < right:
            while left < right and not s[left].isalnum():
                left += 1
            while left < right and not s[right].isalnum():
                right -= 1
            if s[left].lower() != s[right].lower():
                return False
            left += 1
            right -= 1

        return True
```
- Time: O(n) --> the pointers only move inward, so each character is passed once
- Space: O(1) --> just `left` and `right`

### Another Approach: (using `continue`)
- Same idea, but `continue` goes back to the top of the loop after every skip, so no inner loops are needed.

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        left = 0
        right = len(s)-1

        while left < right:
            if not s[left].isalnum():
                left += 1
                continue
            if not s[right].isalnum():
                right -= 1
                continue
            if s[left].lower() != s[right].lower():
                return False

            left += 1
            right -= 1

        return True
```
- Time: O(n)
- Space: O(1)

### What I Learned:
- `isalnum()` is `True` for letters and numbers only.
- `continue` skips the rest and starts the loop again, so the main loop does the `left < right` check for me.
- The last `left += 1` and `right -= 1` only run after a matching pair. If the loop ends, every pair matched, so return `True`.
