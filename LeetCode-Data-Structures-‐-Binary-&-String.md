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
Input: strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]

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



***

## Interval

6. Insert Interval

7. Merge Interval

8. Non-overlapping Intervals

9. Meeting Rooms

10. Meeting Rooms II
Given a list of meeting time intervals where each interval contains a start and end time, determine the minimum number of conference rooms required to hold all the meetings without overlap.

Each room can host one meeting at a time.

Example 1:
Input: [[0, 30], [5, 10], [15, 20]]
Output: 2

Example 2:
Input: [[7, 10], [2, 4]]
Output: 1