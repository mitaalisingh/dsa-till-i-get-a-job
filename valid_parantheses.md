## Valid Parentheses

### Links:
- **Problem:** [LeetCode #20 — Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)
- **Youtube:** [This video is proof of me live coding it](https://www.youtube.com/watch?v=6w2fj9i7rPE)

### Thought Process:
- Return `True` if every opening bracket is closed by the same type, in the right order.
- What is a stack? LIFO, last in first out. The last bracket I opened has to be the first one I close.
- Make a map with the closing bracket as the key and the opening bracket as the value: `')': '('`
- Loop: if it's an opening bracket, store it in the stack. Else check in the map if it matches the last opening bracket in the stack.
- What to do when the first `i` iterates? The stack would always be empty then????
  - If it's an opening bracket, that's fine, it just gets stored.
  - If it's a closing bracket, there is nothing to match it with, so return `False`.

### Original Approach: (started on my own, used hints when I got stuck)
Push the opening brackets. For every closing bracket, pop the last one and check if they are a pair.
```text
eg: "([])"

(   opening  --> store        stack = (
[   opening  --> store        stack = ( [
]   closing  --> pop [  ✓     stack = (
)   closing  --> pop (  ✓     stack = empty  --> True
```

```python
class Solution:
    def isValid(self, s: str) -> bool:
        stack = []
        pairs = {')': '(', ']': '[', '}': '{'}

        for i in s:
            if i in pairs:  # means it is a closing bracket
                if len(stack) == 0:
                    return False

                top = stack.pop()
                if pairs[i] != top:
                    return False

            else:  # means it is an opening bracket
                stack.append(i)

        return len(stack) == 0
```
- Time: O(n) --> each bracket is stored once and popped at most once
- Space: O(n) --> in worst case they are all opening brackets, so the stack holds everything

### What I Learned:
- Check that the stack is not empty before `pop()`, or Python gives an error. This is where I got stuck.
- `return len(stack) == 0` goes at the very end, after the loop. If something is left in the stack, it was never closed, like `"(("`.
- Next time, write down the edge case first ("what if the stack is empty on a closing bracket?") and then code.
