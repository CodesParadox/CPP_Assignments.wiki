# Deep Explanation of Algorithms.cpp

This page provides full detailed explanations for the graph algorithms implemented in Exercise 1.

## Algorithms

1. [isConnected](#isconnected)
2. [shortestPath](#shortestpath)
3. [isContainsCycle](#iscontainscycle)
4. [isBipartite](#isbipartite)
5. [negativeCycle](#negativecycle)



##  isConnected 

```cpp
bool Algorithms::isConnected(const Graph &g) {
    const auto& matrix = g.getMatrix();
    if (matrix.empty()) return false;
    vector<bool> visited(matrix.size(), false);
    queue<size_t> q;
    q.push(0);
    visited[0] = true;
    size_t numVisited = 1;
    while (!q.empty()) {
        size_t curr = q.front(); q.pop();
        for (size_t neighbor = 0; neighbor < matrix[curr].size(); ++neighbor) {
            if (matrix[curr][neighbor] && !visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
                ++numVisited;
            }
        }
    }
    return numVisited == matrix.size();
}
```

1. `const auto& matrix = g.getMatrix();`: Get the adjacency matrix of the graph.
2. `if (matrix.empty()) return false;`: If the matrix is empty, the graph is not connected.
3. `vector<bool> visited(matrix.size(), false);`: Create a vector to keep track of visited vertices.
4. `queue<size_t> q;`: Create a queue for BFS.
5. `q.push(0);`: Start BFS from vertex 0.
6. `visited[0] = true;`: Mark vertex 0 as visited.
7. `size_t numVisited = 1;`: Initialize the count of visited vertices.
8. `while (!q.empty()) {`: Continue BFS while there are vertices to explore.
9. `size_t curr = q.front(); q.pop();`: Get the next vertex to explore.
10. `for (size_t neighbor = 0; neighbor < matrix[curr].size(); ++neighbor) {`: Check all potential neighbors.
11. `if (matrix[curr][neighbor] && !visited[neighbor]) {`: If there's an edge and the neighbor is not visited.
12. `visited[neighbor] = true;`: Mark the neighbor as visited.
13. `q.push(neighbor);`: Add the neighbor to the queue for exploration.
14. `++numVisited;`: Increment the count of visited vertices.
15. `return numVisited == matrix.size();`: The graph is connected if all vertices were visited.

##  shortestPath 

```cpp
string Algorithms::shortestPath(const Graph &g, int start, int end) {
    const auto& matrix = g.getMatrix();
    if (start < 0 || static_cast<size_t>(start) >= matrix.size() || end < 0 || static_cast<size_t>(end) >= matrix.size()) {
        return "Invalid start or end vertex";
    }
    vector<bool> visited(matrix.size(), false);
    queue<pair<int, string>> q;
    q.push({start, to_string(start)});
    visited[static_cast<size_t>(start)] = true;
    while (!q.empty()) {
        pair<int, string> front = q.front(); q.pop();
        size_t currVertex = static_cast<size_t>(front.first);
        string& currPath = front.second;
        if (currVertex == static_cast<size_t>(end)) return currPath;
        for (size_t neighbor = 0; neighbor < matrix[currVertex].size(); ++neighbor) {
            if (matrix[currVertex][neighbor] && !visited[neighbor]) {
                visited[neighbor] = true;
                q.push({static_cast<int>(neighbor), currPath + "->" + to_string(neighbor)});
            }
        }
    }
    cout << "No path exists between " + to_string(start) + " and " + to_string(end) << endl;
    return "-1";
}
```

1. `const auto& matrix = g.getMatrix();`: Get the adjacency matrix.
2. `if (start < 0 || static_cast<size_t>(start) >= matrix.size() || end < 0 || static_cast<size_t>(end) >= matrix.size()) {`: Check if start and end vertices are valid.
3. `vector<bool> visited(matrix.size(), false);`: Create a vector to track visited vertices.
4. `queue<pair<int, string>> q;`: Create a queue to store vertices and their paths.
5. `q.push({start, to_string(start)});`: Add the start vertex and its path to the queue.
6. `visited[static_cast<size_t>(start)] = true;`: Mark the start vertex as visited.
7. `while (!q.empty()) {`: Continue BFS while there are vertices to explore.
8. `pair<int, string> front = q.front(); q.pop();`: Get the next vertex and its path.
9. `size_t currVertex = static_cast<size_t>(front.first);`: Get the current vertex.
10. `string& currPath = front.second;`: Get the current path.
11. `if (currVertex == static_cast<size_t>(end)) return currPath;`: If we've reached the end vertex, return the path.
12. `for (size_t neighbor = 0; neighbor < matrix[currVertex].size(); ++neighbor) {`: Check all potential neighbors.
13. `if (matrix[currVertex][neighbor] && !visited[neighbor]) {`: If there's an edge and the neighbor is not visited.
14. `visited[neighbor] = true;`: Mark the neighbor as visited.
15. `q.push({static_cast<int>(neighbor), currPath + "->" + to_string(neighbor)});`: Add the neighbor and its path to the queue.
16. `return "-1";`: If no path is found, return "-1".

##  isContainsCycle 

```cpp
bool Algorithms::isContainsCycle(const Graph &g) {
    const auto& matrix = g.getMatrix();
    vector<bool> visited(matrix.size(), false);
    string cyclePath;
    for (size_t i = 0; i < matrix.size(); ++i) {
        if (!visited[i]) {
            if (isContainsCycleUtil(g, i, visited, -1, cyclePath)) {
                cout << "Cycle found: " << cyclePath << endl;
                return true;
            }
        }
    }
    return false;
}

bool Algorithms::isContainsCycleUtil(const Graph &g, size_t currVertex, vector<bool> &visited, int parent, string& cyclePath) {
    visited[currVertex] = true;
    const auto& matrix = g.getMatrix();
    for (size_t neighbor = 0; neighbor < matrix[currVertex].size(); ++neighbor) {
        if (matrix[currVertex][neighbor]) {
            if (!visited[neighbor]) {
                cyclePath += to_string(currVertex) + "->" + to_string(neighbor) + ", ";
                if (isContainsCycleUtil(g, neighbor, visited, currVertex, cyclePath)) {
                    return true;
                }
                cyclePath = cyclePath.substr(0, cyclePath.rfind(to_string(currVertex) + "->" + to_string(neighbor)));
            } else if (neighbor != parent) {
                cyclePath += to_string(currVertex) + "->" + to_string(neighbor);
                return true;
            }
        }
    }
    return false;
}
```

isContainsCycle:
1. `const auto& matrix = g.getMatrix();`: Get the adjacency matrix.
2. `vector<bool> visited(matrix.size(), false);`: Create a vector to track visited vertices.
3. `string cyclePath;`: String to store the cycle path if found.
4. `for (size_t i = 0; i < matrix.size(); ++i) {`: Iterate through all vertices.
5. `if (!visited[i]) {`: If the vertex is not visited.
6. `if (isContainsCycleUtil(g, i, visited, -1, cyclePath)) {`: Call the utility function to check for cycles.
7. `cout << "Cycle found: " << cyclePath << endl;`: Print the cycle if found.
8. `return true;`: Return true if a cycle is found.
9. `return false;`: Return false if no cycle is found.

isContainsCycleUtil:
1. `visited[currVertex] = true;`: Mark the current vertex as visited.
2. `const auto& matrix = g.getMatrix();`: Get the adjacency matrix.
3. `for (size_t neighbor = 0; neighbor < matrix[currVertex].size(); ++neighbor) {`: Check all potential neighbors.
4. `if (matrix[currVertex][neighbor]) {`: If there's an edge to the neighbor.
5. `if (!visited[neighbor]) {`: If the neighbor is not visited.
6. `cyclePath += to_string(currVertex) + "->" + to_string(neighbor) + ", ";`: Add the edge to the cycle path.
7. `if (isContainsCycleUtil(g, neighbor, visited, currVertex, cyclePath)) {`: Recursively check the neighbor.
8. `return true;`: Return true if a cycle is found.
9. `cyclePath = cyclePath.substr(0, cyclePath.rfind(to_string(currVertex) + "->" + to_string(neighbor)));`: Remove the last edge if no cycle is found.
10. `} else if (neighbor != parent) {`: If the neighbor is visited and not the parent.
11. `cyclePath += to_string(currVertex) + "->" + to_string(neighbor);`: Add the edge to complete the cycle.
12. `return true;`: Return true as a cycle is found.
13. `return false;`: Return false if no cycle is found.

##  isBipartite

```cpp
string Algorithms::isBipartite(const Graph &g) {
    size_t numVertices = g.getMatrix().size();
    if (numVertices == 0) {
        return "Graph is empty, cannot determine if it's bipartite.";
    }
    vector<int> color(numVertices, -1);
    for (size_t i = 0; i < numVertices; ++i) {
        if (color[i] == -1) {
            queue<size_t> q;
            q.push(i);
            color[i] = 0;
            while (!q.empty()) {
                size_t curr = q.front(); q.pop();
                for (size_t neighbor = 0; neighbor < g.getMatrix()[curr].size(); ++neighbor) {
                    if (g.getMatrix()[curr][neighbor]) {
                        if (color[neighbor] == -1) {
                            color[neighbor] = 1 - color[curr];
                            q.push(neighbor);
                        } else if (color[neighbor] == color[curr]) {
                            cout << "Graph is not bipartite." << endl;
                            return "0";
                        }
                    }
                }
            }
        }
    }
    string groupA = "Group A: {", groupB = "Group B: {";
    for (size_t i = 0; i < numVertices; ++i) {
        if (color[i] == 0) {
            groupA += to_string(i) + ", ";
        } else {
            groupB += to_string(i) + ", ";
        }
    }
    if (!groupA.empty()) groupA.erase(groupA.length() - 2, 2);
    if (!groupB.empty()) groupB.erase(groupB.length() - 2, 2);
    groupA += "}";
    groupB += "}";
    return "Graph is bipartite.\n" + groupA + "\n" + groupB;
}
```

1. `size_t numVertices = g.getMatrix().size();`: Get the number of vertices.
2. `if (numVertices == 0) {`: Check if the graph is empty.
3. `vector<int> color(numVertices, -1);`: Create a vector to store colors (-1: uncolored, 0: color A, 1: color B).
4. `for (size_t i = 0; i < numVertices; ++i) {`: Iterate through all vertices.
5. `if (color[i] == -1) {`: If the vertex is uncolored.
6. `queue<size_t> q;`: Create a queue for BFS.
7. `q.push(i);`: Add the current vertex to the queue.
8. `color[i] = 0;`: Color the current vertex with color 0.
9. `while (!q.empty()) {`: Continue BFS while there are vertices to explore.
10. `size_t curr = q.front(); q.pop();`: Get the next vertex to explore.
11. `for (size_t neighbor = 0; neighbor < g.getMatrix()[curr].size(); ++neighbor) {`: Check all potential neighbors.
12. `if (g.getMatrix()[curr][neighbor]) {`: If there's an edge to the neighbor.
13. `if (color[neighbor] == -1) {`: If the neighbor is uncolored.
14. `color[neighbor] = 1 - color[curr];`: Color the neighbor with the opposite color.
15. `q.push(neighbor);`: Add the neighbor to the queue.
16. `} else if (color[neighbor] == color[curr]) {`: If the neighbor has the same color.
17. `return "0";`: The graph is not bipartite.
18. `string groupA = "Group A: {", groupB = "Group B: {";`: Prepare strings for the two color groups.
19. `for (size_t i = 0; i < numVertices; ++i) {`: Iterate through all vertices.
20. `if (color[i] == 0) {`: If the vertex is colored 0.
21. `groupA += to_string(i) + ", ";`: Add it to group A.
22. `} else {`: If the vertex is colored 1.
23. `groupB += to_string(i) + ", ";`: Add it to group B.
24. Remove trailing commas and spaces, close the braces.
25. `return "Graph is bipartite.\n" + groupA + "\n" + groupB;`: Return the result.

## [negativeCycle]()

```cpp
string Algorithms::negativeCycle(const ariel::Graph &g) {
    size_t numVertices = g.getMatrix().size();
    vector<int> dist(numVertices, INT_MAX);
    vector<int> parent(numVertices, -1);
    dist[0] = 0;
    for (size_t i = 0; i < numVertices - 1; ++i) {
        for (size_t u = 0; u < numVertices; ++u) {
            for (size_t v = 0; v < g.getMatrix()[u].size(); ++v) {
                if (g.getMatrix()[u][v] && dist[u] != INT_MAX && dist[u] + g.getMatrix()[u][v] < dist[v]) {
                    dist[v] = dist[u] + g.getMatrix()[u][v];
                    parent[v] = u;
                }
            }
        }
    }
    for (size_t u = 0; u < numVertices; ++u) {
        const vector<int> &neighbors = g.getMatrix()[u];
        for (size_t v = 0; v < numVertices; ++v) {
            if (neighbors[v] != 0) {
                if (dist[u] != INT_MAX && dist[u] + neighbors[v] < dist[v]) {
                    vector<int> cycle;
                    int vertex = static_cast<int>(v);
                    do {
                        cycle.push_back(vertex);
                        vertex = parent[static_cast<vector<int>::size_type>(vertex)];
                    } while (vertex != static_cast<int>(v));
                    string cycleString;
                    for (int i = cycle.size() - 1; i >= 0; --i) {
                        cycleString += to_string(cycle[static_cast<vector<int>::size_type>(i)]);
                        if (i > 0)
                            cycleString += "->";
                    }
                    cycleString += "->" + to_string(cycle.back());
                    return "Negative cycle found: " + cycleString;
                }
            }
        }
    }
    return "No negative cycle found in the graph";
}
```

Line-by-line explanation:

1. `size_t numVertices = g.getMatrix().size();`: Get the number of vertices in the graph.

2. `vector<int> dist(numVertices, INT_MAX);`: Initialize a vector to store the shortest distances from the source vertex to all other vertices. Initially, set all distances to infinity (INT_MAX).

3. `vector<int> parent(numVertices, -1);`: Initialize a vector to store the parent of each vertex in the shortest path tree.

4. `dist[0] = 0;`: Set the distance of the source vertex (vertex 0) to itself as 0.

5-11. This is the main Bellman-Ford algorithm loop:
   ```cpp
   for (size_t i = 0; i < numVertices - 1; ++i) {
       for (size_t u = 0; u < numVertices; ++u) {
           for (size_t v = 0; v < g.getMatrix()[u].size(); ++v) {
               if (g.getMatrix()[u][v] && dist[u] != INT_MAX && dist[u] + g.getMatrix()[u][v] < dist[v]) {
                   dist[v] = dist[u] + g.getMatrix()[u][v];
                   parent[v] = u;
               }
           }
       }
   }
   ```
   - It relaxes all edges |V| - 1 times, where |V| is the number of vertices.
   - For each edge (u, v), if the distance to v can be shortened by going through u, update the distance and parent.

12-31. This section checks for negative cycles:
   ```cpp
   for (size_t u = 0; u < numVertices; ++u) {
       const vector<int> &neighbors = g.getMatrix()[u];
       for (size_t v = 0; v < numVertices; ++v) {
           if (neighbors[v] != 0) {
               if (dist[u] != INT_MAX && dist[u] + neighbors[v] < dist[v]) {
                   // Negative cycle found, reconstruct the cycle
                   vector<int> cycle;
                   int vertex = static_cast<int>(v);
                   do {
                       cycle.push_back(vertex);
                       vertex = parent[static_cast<vector<int>::size_type>(vertex)];
                   } while (vertex != static_cast<int>(v));
                   string cycleString;
                   for (int i = cycle.size() - 1; i >= 0; --i) {
                       cycleString += to_string(cycle[static_cast<vector<int>::size_type>(i)]);
                       if (i > 0)
                           cycleString += "->";
                   }
                   cycleString += "->" + to_string(cycle.back());
                   return "Negative cycle found: " + cycleString;
               }
           }
       }
   }
   ```
   - After |V| - 1 relaxations, if we can still relax an edge, it means there's a negative cycle.
   - When a negative cycle is found, we reconstruct the cycle using the parent array.
   - We create a string representation of the cycle and return it.

32. `return "No negative cycle found in the graph";`: If no negative cycle is found after checking all edges, we return this message.

This function implements the Bellman-Ford algorithm to detect negative cycles in a weighted graph. It first attempts to find the shortest paths from a source vertex to all other vertices. If after |V| - 1 iterations (where |V| is the number of vertices) it's still possible to relax an edge, it means there's a negative cycle in the graph. The function then reconstructs this cycle and returns it as a string.

The time complexity of this algorithm is O(|V| * |E|), where |V| is the number of vertices and |E| is the number of edges. In the worst case (a complete graph), this becomes O(|V|^3).

