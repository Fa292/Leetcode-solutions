[Question](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/description/)


## Implementation
Optimal solution
```python
def zigzagLevelOrder(self, root: TreeNode | None) -> list[list[int]]:
        
        if not root:
            return []
        ans = []
        def dfs(root, level):
            if not root:
                return
            if level == len(ans):
                ans.append([])
            if level % 2 == 0:
                ans[level].append(root.val)
            else:
                ans[level].insert(0, root.val)
            dfs(root.left, level + 1)
            dfs(root.right, level + 1)
            
                
        dfs(root, 0)
        return ans
```

## Complexities
- Time complexity: O(n)
- Space complexity: O(n)
<img width="1440" height="734" alt="image" src="https://github.com/user-attachments/assets/3ef622d5-0e94-40b5-a3ac-264a2920f587" />

