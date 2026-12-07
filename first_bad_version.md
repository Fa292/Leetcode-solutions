[Question](https://leetcode.com/problems/first-bad-version/description/)


## Implementation
Optimal solution
```python
class Solution:
    def firstBadVersion(self, n: int) -> int:
        def search_version(left, right):
            if left == right:
                return left
            mid = (left + right) // 2
            
            if isBadVersion(mid):
                return search_version(left, mid) 
            else:
                return search_version(mid + 1, right)
            
        return search_version(1, n)
```

## Complexities
- Time complexity: O(logn)
- Space complexity: O(logn)
<img width="1434" height="731" alt="image" src="https://github.com/user-attachments/assets/fcb22cb8-e0a6-4785-895c-7561a764ec17" />
