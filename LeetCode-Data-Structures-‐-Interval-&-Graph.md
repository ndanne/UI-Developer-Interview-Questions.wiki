## Interval

### 1. Insert Interval

You are given a list of non-overlapping intervals sorted by their start points. You are also given a new interval [start, end].
Insert the new interval into the list of intervals, merging any overlapping intervals if necessary. Return the updated list of intervals.

Example 1:
Input: `intervals = [[1,3],[6,9]], newInterval = [2,5]`
Output: `[[1,5],[6,9]]`

Example 2:
Input: `intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]`
Output: `[[1,2],[3,10],[12,16]]`
Explanation: The new interval [4,8] overlaps with [3,5], [6,7], and [8,10], so they are merged into [3,10].

### 2. Merge Interval
Given a list of intervals [start, end], merge overlapping intervals to create a list of non-overlapping intervals that cover all input intervals.
Example 1:
* Input: `intervals = [[1,3],[2,6],[8,10],[15,18]]`
* Output: `[[1,6],[8,10],[15,18]]`
> * Explanation: Intervals [1,3] and [2,6] overlap, so they are merged into [1,6].
Example 2:
* Input: `intervals = [[1,4],[4,5]]`
* Output: `[[1,5]]`
> * Explanation: Intervals [1,4] and [4,5] overlap, so they are merged into [1,5].

Constraints:
> * 1 <= intervals.length <= 10^4
> * Each interval has length 2.
> * 0 <= starti <= endi <= 10^4

### 3. Non-overlapping Intervals
Given a list of intervals [start, end], find the minimum number of intervals needed to remove to make the remaining intervals non-overlapping.

Example 1: Input: `intervals = [[1,2],[2,3],[3,4],[1,3]]`
Output: 1
Explanation: _Removing [1,3] makes the rest non-overlapping._

Example 2: Input: `intervals = [[1,2],[1,2],[1,2]]`
Output: 2
Explanation: Need to remove two [1,2] to make the rest non-overlapping.

### 4. Meeting Rooms
Given an array of meeting time intervals consisting of start and end times `[[s1,e1],[s2,e2],...] (si < ei),` determine if a person could attend all meetings.
_NB: (0,8),(8,10) is not conflict at 8_

Example 1:
Input: `[[0,30],[5,10],[15,20]]`
Output: false

Example 2:
Input: `[[7,10],[2,4]]`
Output: true

### 5. Meeting Rooms II
Given a list of meeting time intervals where each interval contains a start and end time, determine the minimum number of conference rooms required to hold all the meetings without overlap.
_Each room can host one meeting at a time._

Example 1:
Input: `[[0, 30], [5, 10], [15, 20]]`
Output: 2

Example 2:
Input: `[[7, 10], [2, 4]]`
Output: 1

## Graph

### 1. Clone Graph

Given a connected undirected graph represented as an adjacency list, with nodes having a value and a list of neighbors, create a deep copy (clone) of the graph.
Each node in the graph has an integer value, and the graph is represented by a list of its adjacency lists.

`class Node {
    public int val;
    public List neighbors;
}
`
_You need to return the reference to the cloned graph, where the first node has a value of 1._

Example 1:
<img width="420" height="500" alt="image" src="https://github.com/user-attachments/assets/c820fabf-a986-4d5f-b2b9-74339c9a4dfe" />

Input: adjList = `[[2,4],[1,3],[2,4],[1,3]]`
Output: `[[2,4],[1,3],[2,4],[1,3]]`

Example 2:
Input: adjList = [[]]
Output: `[[]]`

Example 3:
Input: adjList = []
Output: []

Constraints:
Node.val is unique for each node.
There are no repeated edges and no self-loops in the graph.
The Graph is connected and all nodes can be visited starting from the given node.


### 2. Course Schedule

There are a total of numCourses courses you have to take, labeled from 0 to numCourses-1. You are given an array prerequisites where prerequisites[i] = **[ai, bi] **indicates that you must take course bi first if you want to take course ai.

For example, _the pair [0, 1], indicates that to take course 0 you have to first take course 1._
_Return true if you can finish all courses. Otherwise, return false._

Example 1:
Input: numCourses = 2, prerequisites = `[[1,0]]`
Output: true
Explanation: There are a total of 2 courses to take.
To take course 1 you should have finished course 0. So it is possible.

Example 2:
Input: numCourses = 2, prerequisites = `[[1,0],[0,1]]`
Output: false
Explanation: There are a total of 2 courses to take.
To take course 1 you should have finished course 0, and to take course 0 you should also have finished course 1. So it is impossible.

Constraints:
0 <= prerequisites.length <= 5000
prerequisites[i].length == 2
0 <= ai, bi < numCourses
All the pairs prerequisites[i] are unique.

### 3. Pacific Atlantic Waterflow

You have a rectangular island with heights given for each cell. Water can flow from a cell to its neighboring cells if they are at the same or lower height. The island is bordered by the Pacific Ocean on the left and top, and the Atlantic Ocean on the right and bottom.
Find and return the coordinates of cells where water can flow to both the Pacific and Atlantic Oceans.

Example 1:

<img width="573" height="573" alt="image" src="https://github.com/user-attachments/assets/272be95a-9b24-4496-a43c-ee3aa131b20f" />

Input: heights = `[[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]`
Output: `[[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]`

Example 2:
Input: heights = `[[1]]`
Output: `[[0,0]]`

### 4. Number of Islands

Count the number of islands in a 2D grid, where each '1' represents land, and '0' represents water. Islands are connected vertically or horizontally, and are surrounded by water on all sides.

Example 1:
Input: grid = `[
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]`
Output: 1

Example 2:
Input: grid = `[
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]`

### 5. Alien Dictionary

You are given a list of non-empty words sorted lexicographically in a new alien language. Find and return the order of letters in this language.

Assumptions:
* * All letters are lowercase.
* * The dictionary is invalid if a string a is a prefix of string b and b appears before a.
* * If the order is invalid, return an empty string.
* * There might be multiple valid orders, return the smallest in normal lexicographical order.

Example 1:
Input：["wrt","wrf","er","ett","rftt"]
Output："wertf"

Explanation：
from "wrt"and"wrf" ,we can get 't'<'f'
from "wrt"and"er" ,we can get 'w'<'e'
from "er"and"ett" ,we can get 'r'<'t'
from "ett"and"rftt" ,we can get 'e'<'r'
So return "wertf"

Example 2:
Input：["z","x"]
Output："zx"
Explanation：
from "z" and "x"，we can get 'z' < 'x'
So return "zx"

Example 3:
Input:
[
  "z",
  "x",
  "z"
]
Output: "" 
Explanation: The order is invalid, so return "".

Example 4:
Input: ["apple"]
Output: "aelp"

### 5. Graph Valid Tree
Given `n` nodes labeled from 0 to `n-1` and a list of undirected edges (each edge represented by a pair of nodes), determine if these edges form a valid tree.

__A valid tree has the following properties:__
1. 1. It must have n-1 edges to connect n nodes without forming any cycles.
1. 2. All nodes must be connected.

Example 1:
Input: n = 5, edges = `[[0,1], [0,2], [0,3], [1,4]]`
Output: true

Example 2:
Input: n = 5, edges = `[[0,1], [1,2], [2,3], [1,3], [1,4]]`
Output: false

### 6. Number of Connected Components in an Undirected Graph

Given n nodes labeled from 0 to n-1 and a list of undirected edges (each edge represented by a pair of nodes), find the number of connected components in the undirected graph.
Example 1:
Input: n = 5, edges = `[[0, 1], [1, 2], [3, 4]]`
     0          3
     |          |
     1 --- 2    4
Output: 2

Example 2:
Input: n = 5, edges = `[[0, 1], [1, 2], [2, 3], [3, 4]]`
     0           4
     |           |
     1 --- 2 --- 3
Output: 1

Note:
No duplicate edges will appear in edges.
Since all edges are undirected, [0, 1] is the same as [1, 0] and will not appear together in edges.* 