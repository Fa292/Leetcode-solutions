[Question](https://leetcode.com/problems/binary-search/description/)


## Implementation
Optimal solution
```python
def search(self, nums: list[int], target: int) -> int:
        def bin_search(left, right):
            if left > right:
                return -1
            mid_index = (left + right) // 2
            mid = nums[mid_index]
            if mid == target:
                return mid_index
            elif mid > target:
                return bin_search(left, mid_index - 1)
            else:
                return bin_search(mid_index + 1, right)
        return bin_search(0, len(nums) - 1)
```

## Complexities
- Time complexity: O(logn)
- Space complexity: O(logn)

<img width="1438" height="732" alt="image" src="https://github.com/user-attachments/assets/a23858b5-ab71-4ea8-8788-c9939434c99c" />

