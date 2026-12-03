[Question](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/description/)


## Implementation
Optimal solution
```python
def serialize(self, root):
        
        result = []
        def dfs(node):
            if not node:
                result.append("N")
                return
            result.append(str(node.val))
            dfs(node.left)
            dfs(node.right)
            
            
        dfs(root)
        return ",".join(result)
        

    def deserialize(self, data):
        values = data.split(",")
        index = 0

        def dfs():
            nonlocal index

            value = values[index]
            index += 1

            if value == "N":
                return None

            node = TreeNode(int(value))
            node.left = dfs()
            node.right = dfs()

            return node

        return dfs()
```

## Complexities
- Time complexity: O(n)
- Space complexity: O(n)
<img width="1437" height="730" alt="image" src="https://github.com/user-attachments/assets/df7b0b60-67f4-4a72-8d12-456969685484" />

