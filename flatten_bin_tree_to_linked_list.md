[Question](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/description/)


## Implementation
Optimal solution
```python
def flatten(self, root: TreeNode | None) -> None:
        if not root:
            return []
        prev = None
        def preorder(node):
            nonlocal prev
            if not node:
                return
            left = node.left
            right = node.right
            node.left = None
            if prev:
                prev.right = node
            prev = node
            preorder(left)
            preorder(right)
        preorder(root)
```

## Complexities
- Time complexity: O(n)
- Space complexity: O(h)
<img width="1440" height="734" alt="image" src="https://github.com/user-attachments/assets/c2d4a8d4-0b01-483e-a9a5-1bfbee055d74" />
