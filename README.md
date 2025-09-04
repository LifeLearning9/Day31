# Day31: Given an integer array nums, move all 0s to the end of the array while maintaining the relative order of the non-zero elements. Do this in-place without making a copy of the array.

**TestCases**
Input: nums = [0,1,0,3,12]
Output: [1,3,12,0,0]


**Intuition**
1. We want to shift all non-zero elements forward while keeping their relative order.
2. After placing all non-zero elements, the remaining positions will be filled with zeroes.
3. This way, we don’t need extra memory and can solve it optimally in one pass.

**Algorithm**
1. Initialize a pointer index = 0 to keep track of where the next non-zero element should go.
2. Iterate through the array:
3. If the current element is non-zero, place it at nums[index] and increment index.
4. After the iteration, fill all remaining positions (from index to end) with 0

**Complexity Analysis**

Time Complexity:O(n)
Space Complexity:O(1)

O(1),
