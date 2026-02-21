## Binary

### 1. Sum of Two Integers
Given two integers a and b, return the sum of the two integers without using arithmetic operators.

### 2. Number of 1 Bits
Write a function that takes the binary representation of an unsigned integer and returns the number of '1' bits it has

### 3. Counting Bits
Given an integer n, return an array ans of length n+1 such that for each i (0 <= i <= n), ans[i] is the number of 1's in the binary representation of i. Without using any builtin functions.

### 4. Missing Number
Given an array nums containing n distinct numbers in the range [0, n], return the only number in the range that is missing from the array.

### 5. Reverse Bits
Reverse the bits of a given 32-bit unsigned integer. Input and output are signed integers. Input is a 32-bit binary string.


## String

### 6. Longest Substring Without Repeating Characters
Given a string s, find the length of the longest substring without repeating characters.

### 7. Longest Repeating Character Replacement
You are given a string s and a non-negative integer k. You can change at most k characters in the string s to any other uppercase English letter. Your goal is to find the length of the longest substring in s that contains the same letter after performing these operations.

Examples:
* Input: A string `s = "ABAB"` and `k = 2`.
> * You can replace both 'A's with 'B's or vice versa.
> * The longest substring with the same letter would be "BBBB" of length 4.

* Input: A string s = "AABABBA" and k = 1.
> * You can replace the middle 'A' with 'B', forming "AABBBBA".
> * The longest substring with the same letter would be "BBBB" of length 4.

### 8. Minimum Window Substring
Given two strings s and t of lengths m and n respectively, return the minimum window substring of s such that every character in t (including duplicates) is included in the window. If there is no such substring, return the empty string "".

_The testcases will be generated such that the answer is unique._

Example 1:
Input: `s = "ADOBECODEBANC", t = "ABC"`
Output: `"BANC"`
Explanation: The minimum window substring "BANC" includes 'A', 'B', and 'C' from string t.

**Constraints:**
m == s.length
n == t.length
1 <= m, n <= 105
s and t consist of uppercase and lowercase English letters.

### 9. Valid Anagram
Given two strings s and t, return true if t is an anagram of s, and false otherwise.  An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once. 
Example 1:
Input: `s = "anagram", t = "nagaram"`
Output: true

### 10. Group Anagrams
Given an array of strings strs, group the strings that are anagrams of each other together. An anagram is a word formed by rearranging the letters of another word, using all the original letters exactly once. Return the grouped anagrams in any order. 

Example 1:
Input: strs = `["eat","tea","tan","ate","nat","bat"]`
Output: `[["bat"],["nat","tan"],["ate","eat","tea"]]`

### 11. Valid Parenthesess
Given a string s containing only the characters '(', ')', '{', '}', '[', and ']', determine if it is a valid string.

**A string is considered valid if it meets the following conditions:**
* Open brackets ('(', '{', '[') must be closed by the same type of brackets.
* Open brackets must be closed in the correct order.
* Every closing bracket has a corresponding open bracket of the same type.

Examples:
Input: s = "()"
Output: true
Explanation: The string contains a valid pair of parentheses.
Input: s = "()[]{}"
Output: true
Explanation: The string contains valid pairs of parentheses, square brackets, and curly braces.

### 12. Valid Palindrome
Given a string s, determine if it is a palindrome after converting all uppercase letters to lowercase and removing all non-alphanumeric characters. A palindrome is a phrase that reads the same forwards and backwards.

### 13. Longest Palindromic Substring
Given a string s, find and return the longest palindromic substring within s.

Examples:
* * Input: s = "babad"
> > Output: "bab"
> > Explanation: "aba" is also a valid palindromic substring.
* * Input: s = "cbbd"
* * Output: "bb"

### 14. Palindromic Substrings
Given a string s, find and return the number of palindromic substrings it contains.
A string is considered a palindrome if it reads the same backward as forward.
A substring is a contiguous sequence of characters within the string.

Examples:
* * Input: s = "abc"
> > Output: 3
* * Explanation: Three palindromic substrings: "a", "b", "c".

* * Input: s = "aaa"
* * Output: 6
* * Explanation: Six palindromic substrings: "a", "a", "a", "aa", "aa", "aaa".


***

## Matrix

### 6. Set Matrix Zeroes
Given an m x n integer matrix matrix, if an element is 0, set its entire row and column to 0's.  You must do it in place. 
<img width="641" height="241" alt="image" src="https://github.com/user-attachments/assets/3403c3c7-73cd-4822-a696-5150028dd1eb" />
Input: matrix = `[[0,1,2,0],[3,4,5,2],[1,3,1,5]]`
Output: `[[0,0,0,0],[0,4,5,0],[0,3,1,0]]`

### 7. Spiral Order Traversal [Spiral Matrix]
Given a matrix of size m x n, return its elements in spiral order.
<img width="242" height="242" alt="image" src="https://github.com/user-attachments/assets/11b8024a-b702-4a7f-9ba9-9b325d62ebb8" />

### 8. Rotate Image
You are given an n x n 2D matrix(square) representing an image, rotate the image by 90 degrees (clockwise).

__You have to rotate the image in-place, which means you have to modify the input 2D matrix directly. DO NOT allocate another 2D matrix and do the rotation.__



### 9. Rotate Image (anti-clockwise)
You are given a square matrix matrix. Rotate the matrix anti-clockwise by 90 degree.
__Note: Solve this problem in O(1) space.__
Example 1 (2x2)
Input:
`[ 1  2 ]
[ 3  4 ]`
 
Output (90° Anti-Clockwise):
`[ 2  4 ]
[ 1  3 ]`

Example 2 (3x3)
* Input:
`[ 1  2  3 ]
[ 4  5  6 ]
[ 7  8  9 ]`
 
* Output (90° Anti-Clockwise):
`[ 3  6  9 ]
[ 2  5  8 ]
[ 1  4  7 ]`

### 10. Word Search
Given an m x n grid of characters board and a string word, the goal is to determine if word can be formed by using characters from board where adjacent cells (horizontally or vertically) in the grid are used only once.

Example 1:
Input:
board = `[["A","B","C","E"],
         ["S","F","C","S"],
         ["A","D","E","E"]]`
word = "ABCCED"
Output: true

Constraints:
* m equals the length of board
* n equals the length of board[i]
* 1 <= m, n <= 6
* 1 <= word.length <= 15
* board and word consist of only lowercase and uppercase English letters.