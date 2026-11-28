[Question](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/description/)


## Implementation
Optimal solution
```python
def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        def dfs(root):
            if not root:
                return None
            if p.val < root.val and q.val < root.val:
                return dfs(root.left)

            elif p.val > root.val and q.val > root.val:
                return dfs(root.right)

            else:
                return root
            
        return dfs(root) 
```

## Complexities
- Time complexity: O(logn)
- Space complexity: O(h)
<img width="1431" height="721" alt="image" src="https://github.com/user-attachments/assets/aab59088-116d-4dc9-a43c-98b2d4ed6a5f" />

