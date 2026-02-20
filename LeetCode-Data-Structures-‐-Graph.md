
1. Clone Graph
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


2. Course Schedule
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
