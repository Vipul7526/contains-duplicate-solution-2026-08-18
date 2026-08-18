# Contains Duplicate — Python Solution

A clean and optimized solution for **Contains Duplicate** (Array - Easy).

## Problem Overview
Efficient duplicate detection in integer arrays.

## Solution
```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        return len(nums) != len(set(nums))
```

## Complexity Analysis
Time Complexity: O(n)
Space Complexity: O(n)

---
Published as part of my coding practice and algorithm study journal.
