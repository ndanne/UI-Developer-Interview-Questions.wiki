Top 75 LeetCode Data Structures and Algorithms Questions for Coding Interviews.

## Array

### 1. Two Sum
_You are given an array of integers nums and an integer target. Your task is to find two distinct indices i and j such that the sum of nums[i] and nums[j] is equal to the target. You can assume that each input will have exactly one solution, and you may not use the same element twice._

### 2. Best Time to Buy and Sell Stock 
You are given an array prices where **prices[i]** is the price of a given stock on the ith day.
Your goal is to find the maximum profit you can make by choosing one day to buy a stock and a different future day to sell it.
Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

### 3. Contains Duplicate
For a given array of integers, nums, return true if it contains duplicates. Otherwise, return false.

Example 1:
Input: nums = [1,2,3,1], Output: true 
Example 2:
Input: nums = [1,2,3,4], Output: false 

### 4. Product of Array Except Self
Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.

You must write an algorithm that runs in O(n) time and without using the division operation.

Example 1:
Input: nums = [1,2,3,4], Output: [24,12,8,6]
Example 2:
Input: nums = [-1,1,0,-3,3], Output: [0,0,9,0,0]

Constraints: 2 <= nums.length <= 10^5 ,    -30 <= nums[i] <= 30
Solve this problem in O(1) space. (Output array does not count in space complexity.)


### 5. Maximum Subarray

Given an integer array nums, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum. 

**Example 1**: Input: nums = [-2,1,-3,4,-1,2,1,-5,4], Output: 6
_Explanation:_ The subarray [4,-1,2,1] has the largest sum 6.

**Example 3:** Input: nums = [5,4,-1,7,8], Output: 23
_Explanation:_ The subarray [5,4,-1,7,8] has the largest sum 23. 

**Constraints:**
1 <= nums.length <= 10^5
-10^4 <= nums[i] <= 10^4
Follow-up: Can you solve this problem in linear time and constant space?

### 6. Maximum Product Subarray
Given an integer array nums, find a contiguous subarray within the array that has the largest product of its elements, and return that product.
The test cases are designed so that the result will fit within a 32-bit signed integer.

Example 1: Input: nums = [2,3,-2,4], Output: 6
_Explanation_: The subarray [2,3] has the largest product, which is 6.

Example 2: Input: nums = [0, 2, -3, 4, -5], Output: 120
_Explanation_: The subarray [2, -3, 4, -5] has the largest product of 120.

Constraints:
1 <= nums.length <= 2 * 10^4
-10 <= nums[i] <= 10

NB: The product of any prefix or suffix of nums is guaranteed to fit within a 32-bit signed integer.

Follow up: Solve this problem in linear time and constant space.


### 7. Find Minimum in Rotated Sorted Array
Suppose you have an array of unique integers, initially sorted in ascending order. This array was rotated between 1 and n times, where n is the length of the array. For example:

* [4,5,6,7,0,1,2] is the result of rotating [0,1,2,4,5,6,7] four times.
* [0,1,2,4,5,6,7] remains the same after being rotated seven times.

When an array is rotated once, the last element moves to the front. In general, rotating an array [a[0], a[1], a[2], ..., a[n-1]] one time results in [a[n-1], a[0], a[1], a[2], ..., a[n-2]].
Given a sorted array that has been rotated, find the minimum element in the array.

**Example 1**: Input: nums = [3,4,5,1,2], Output: 1
_Explanation_: The original array was [1,2,3,4,5] rotated 3 times.

**Example 2**: Input: nums = [4,5,6,7,0,1,2], Output: 0
_Explanation:_ The original array was [0,1,2,4,5,6,7] and it was rotated 4 times.

### 8. Search in Rotated Sorted Array
You are given an integer array nums that is initially sorted in ascending order with distinct values. However, nums may have been rotated at an unknown pivot index k (where 1 <= k < nums.length). This rotation rearranges the elements to create a new array: [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For instance, [0,1,2,4,5,6,7] could be rotated at pivot index 3 to produce [4,5,6,7,0,1,2].

Given the array nums after the possible rotation and an integer target, your task is to find the index of target in nums. If target is not in nums, return -1.
Your solution must have a runtime complexity of O(log n).

Example 1:
Input: nums = [4,5,6,7,0,1,2], target = 0, Output: 4

Example 2:
Input: nums = [4,5,6,7,0,1,2], target = 3, Output: -1

### 9. 3 Sum

Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.
Notice that the solution set must not contain duplicate triplets.

Example 1:
Input: nums = [-1,0,1,2,-1,-4]
Output: [[-1,-1,2],[-1,0,1]]
_Explanation_:
nums[0] + nums[1] + nums[2] = (-1) + 0 + 1 = 0.
nums[1] + nums[2] + nums[4] = 0 + 1 + (-1) = 0.
nums[0] + nums[3] + nums[4] = (-1) + 2 + (-1) = 0.
The distinct triplets are [-1,0,1] and [-1,-1,2].
Notice that the order of the output and the order of the triplets does not matter.

Example 2:
Input: nums = [0,1,1]
Output: []
Explanation: The only possible triplet does not sum up to 0.

Example 3:
Input: nums = [0,0,0]
Output: [[0,0,0]]
_Explanation_: The only possible triplet sums up to 0.
**Constraints**:
3 <= nums.length <= 3000
-105 <= nums[i] <= 105

### 10. Container With Most Water
You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).
Find two lines that together with the x-axis form a container, such that the container contains the most water.
Return the maximum amount of water a container can store.
Notice that you may not slant the container.

Example 1:
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
_Explanation_: The above vertical lines are represented by array [1,8,6,2,5,4,8,3,7]. In this case, the max area of water (blue section) the container can contain is 49.

Example 2:
Input: height = [1,1],  Output: 1

**Constraints**:
n == height.length
2 <= n <= 105
0 <= height[i] <= 104


