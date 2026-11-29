[Question](https://leetcode.com/problems/binary-tree-level-order-traversal/description/)


## Implementation
Optimal solution
```python
def rightSideView(self, root: TreeNode | None) -> list[int]:
        if not root:
            return []
        result = []
        def dfs(node, level):
            if not node:
                return 
            if level == len(result):
                result.append(node.val)
            dfs(node.right, level + 1)
            dfs(node.left, level + 1)
        dfs(root, 0)
        return result
```

## Complexities
- Time complexity: O(n)
- Space complexity: O(h)
<img width="1430" height="770" alt="image" src="https://github.com/user-attachments/assets/bec457d0-3899-4958-936d-7112cc328904" />
