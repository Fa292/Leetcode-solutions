[Question](https://leetcode.com/problems/search-in-rotated-sorted-array/description/)


## Implementation
Optimal solution
```python
def search(self, nums: list[int], target: int) -> int:
        def find(left, right):
            if left > right:
                return -1
            mid_index = (left + right) // 2
            mid = nums[mid_index]
            if mid == target:
                return mid_index
            if nums[left] <= mid:
                if nums[left] <= target < mid:
                    return find(left, mid_index - 1)
                else:
                    return find(mid_index + 1, right)
            else:
                if mid < target <= nums[right]:
                    return find(mid_index + 1, right)
                else:
                    return find(left, mid_index - 1)
        return find(0, len(nums) - 1)
```

## Complexities
- Time complexity: O(logn)
- Space complexity: O(logn)
<img width="1439" height="724" alt="image" src="https://github.com/user-attachments/assets/2b91300e-1d92-4f82-9c6a-df8f47ca6761" />

