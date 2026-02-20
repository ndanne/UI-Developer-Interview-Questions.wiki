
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
<img width="2008" height="2210" alt="image" src="https://github.com/user-attachments/assets/c820fabf-a986-4d5f-b2b9-74339c9a4dfe" />

Input: adjList = [[2,4],[1,3],[2,4],[1,3]]
Output: [[2,4],[1,3],[2,4],[1,3]]

Example 2:
Input: adjList = [[]]
Output: [[]]

Example 3:
Input: adjList = []
Output: []

Constraints:
Node.val is unique for each node.
There are no repeated edges and no self-loops in the graph.
The Graph is connected and all nodes can be visited starting from the given node.
