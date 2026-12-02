[Question](https://leetcode.com/problems/count-complete-tree-nodes/)


## Implementation
Optimal solution
```python
def countNodes(self, root: TreeNode | None) -> int:
        def dfs(node):
            if not node:
                return 0
            curr = node
            left_count = 0
            while curr:
                curr = curr.left
                if curr:
                    left_count += 1
            curr = node
            right_count = 0
            while curr:
                curr = curr.right
                if curr:
                    right_count += 1
            if left_count == right_count:
                return (2 ** (left_count + 1)) - 1
            else:
                return 1 + dfs(node.left) + dfs(node.right)
        return dfs(root)
```

## Complexities
- Time complexity: O(log^2n)
- Space complexity: O(logn)
<img width="1439" height="735" alt="image" src="https://github.com/user-attachments/assets/de4a7096-b70a-4797-83d2-528a64cc7183" />
