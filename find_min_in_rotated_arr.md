[Question](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/description/)


## Implementation
Optimal solution
```python
def findMin(self, nums: list[int]) -> int:
        def search(left, right):
            if left == right:
                return nums[left]
            mid_index = (left + right) // 2
            mid = nums[mid_index]
            if mid > nums[right]:
                return search(mid_index + 1, right)
            else:
                return search(left, mid_index) 
        return search(0, len(nums) - 1) 
```

## Complexities
- Time complexity: O(logn)
- Space complexity: O(logn)
<img width="1440" height="725" alt="image" src="https://github.com/user-attachments/assets/6a380f83-bb37-4944-a79e-b1ad4e8b3ec8" />
