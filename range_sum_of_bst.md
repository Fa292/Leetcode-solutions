[Question](https://leetcode.com/problems/range-sum-of-bst/description/)


## Implementation
Optimal solution
```python
def rangeSumBST(self, root: TreeNode | None, low: int, high: int) -> int:
        
        def dfs(root):
            
            if not root:
                return 0
            if root.val < low:
                return dfs(root.right)
            elif root.val > high:
                return dfs(root.left)
            else:
                return root.val + dfs(root.left) + dfs(root.right)
        return dfs(root)
```

## Complexities
- Time complexity: O(n)
- Space complexity: O(h)
<img width="1438" height="732" alt="image" src="https://github.com/user-attachments/assets/b7b271e9-6a3d-40fc-8b9a-f9021337ecf1" />
