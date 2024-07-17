# Exercise 1: Graph Algorithms

This page provides detailed explanations for the graph algorithms implemented in Exercise 1.


## Algorithms

1. [isConnected](#isconnected)
2. [shortestPath](#shortestpath)
3. [isContainsCycle](#iscontainscycle)
4. [isBipartite](#isbipartite)
5. [negativeCycle](#negativecycle)


_click on the function title to see more details about the code lines_

## [**isConnected**](https://github.com/CodesParadox/CPP_Assignments/wiki/Deep-Lines-Explanation#isconnected)
This function checks if the graph is connected, meaning there is a path between every pair of vertices.

### Algorithm: Breadth-First Search (BFS)
BFS is used because it efficiently explores all vertices reachable from a starting point.

### Implementation Details

- We start BFS from vertex 0 and count the number of visited vertices.
- If all vertices are visited, the graph is connected.
- Time Complexity: O(V + E), where V is the number of vertices and E is the number of edges.
- Space Complexity: O(V) for the visited array and queue.

## [**shortestPath**](https://github.com/CodesParadox/CPP_Assignments/wiki/Deep-Lines-Explanation#shortestpath)
Finds the shortest path between two vertices in an unweighted graph.

### Algorithm: Breadth-First Search (BFS)
BFS is optimal for finding the shortest path in unweighted graphs because it explores vertices in order of their distance from the start.

### Implementation Details

- We use a queue to store vertices and their paths.
- Each time we visit a new vertex, we append it to the current path.
- If we reach the end vertex, we return the current path.
- Time Complexity: O(V + E)
- Space Complexity: O(V) for the queue and visited array

## [**isContainsCycle**](https://github.com/CodesParadox/CPP_Assignments/wiki/Deep-Lines-Explanation#iscontainscycle)
Detects if the graph contains a cycle.

### Algorithm: Depth-First Search (DFS)
DFS is used because it can efficiently detect back edges, which indicate cycles in a graph.

### Implementation Details

- We use DFS to explore the graph, keeping track of the parent vertex.
- If we encounter a visited vertex that's not the parent, we've found a cycle.
- We also keep track of the cycle path for reporting purposes.
- Time Complexity: O(V + E)
- Space Complexity: O(V) for the recursion stack and visited array

## [**isBipartite**](https://github.com/CodesParadox/CPP_Assignments/wiki/Deep-Lines-Explanation#isbipartite)
Determines if the graph is bipartite (can be colored with two colors such that no adjacent vertices have the same color).

### Algorithm: Breadth-First Search (BFS)
BFS is used because it can efficiently color vertices level by level, which is ideal for bipartite checking.

### Implementation Details

- We use BFS to color the vertices, starting with color 0.
- For each uncolored neighbor, we assign the opposite color.
- If we encounter a colored neighbor with the same color as the current vertex, the graph is not bipartite.
- If we can color all vertices without conflicts, the graph is bipartite.
- Time Complexity: O(V + E)
- Space Complexity: O(V) for the color array and queue

## [**negativeCycle**](https://github.com/CodesParadox/CPP_Assignments/wiki/Deep-Lines-Explanation#negativecycle)
Detects if the graph contains a negative cycle (a cycle whose edge weights sum to a negative value).

### Algorithm: Bellman-Ford
The Bellman-Ford algorithm is used because it can detect negative cycles in weighted graphs.

### Implementation Details

- We run V-1 iterations of relaxation (where V is the number of vertices).
- If we can still relax an edge after V-1 iterations, we've found a negative cycle.
- We then reconstruct the cycle using the parent array.
- Time Complexity: O(V^3) in the worst case (dense graph)
- Space Complexity: O(V) for the distance and parent arrays

These algorithms provide a comprehensive suite of graph analysis tools, covering connectivity, shortest paths, cycle detection, bipartiteness, and negative cycle detection. They use fundamental graph traversal techniques (BFS and DFS) and the Bellman-Ford algorithm to efficiently solve these problems.
