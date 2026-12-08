## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)

### Problem Description

**Task:** Given a directed graph with V vertices, numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices reachable from vertex u through a directed edge, check whether the graph contains a cycle.Return true if cycle exists, otherwise; return false.Note: The graph may have multiple connected components. Self-loops are allowed, but repeated edges are not allowed.Examples:Input: adj[][] = [[1], [2], [0, 3], []]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The graph does not contain any cycle.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-08 19:49:32
- **Status:** Correct
- **Marks:** 0

```java
import java.util.*;

class Solution {
    public boolean DetectCycle(int node , ArrayList<Boolean>visited ,ArrayList<ArrayList<Integer>> adj , ArrayList<Boolean>path)
    {
        path.set(node , true);
        for(int i = 0 ; i<adj.get(node).size() ; i++)
        {
            if(path.get(adj.get(node).get(i))==true)
            return true;
            if(visited.get(adj.get(node).get(i))==true)
            continue;
            if(DetectCycle(adj.get(node).get(i) , visited , adj , path))
            return true;
        }
        path.set(node , false);
        return false;
        
    }
    public boolean isCyclic(ArrayList<ArrayList<Integer>> adj) {
        // code here
        int vertex = adj.size();
        ArrayList<Boolean>visited = new ArrayList<>();
        ArrayList<Boolean>path = new ArrayList<>();
        for(int i = 0 ; i<vertex ; i++)
        visited.add(false);
        for(int i = 0 ; i<vertex ; i++)
        path.add(false);
        for(int i = 0 ; i<vertex ; i++)
        {
            if(visited.get(i)==false && DetectCycle(i , visited , adj , path))
            return true;
        }
        return false;
        
        
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-08 19:49:04
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public boolean DetectCycle(int node , ArrayList<Boolean>visited ,ArrayList<ArrayList<Integer>> adj , ArrayList<Boolean>path)
    {
        path.set(node , true);
        for(int i = 0 ; i<adj.get(node).size() ; i++)
        {
            if(path.get(adj.get(node).get(i))==true)
            return true;
            if(visited.get(adj.get(node).get(i))==true)
            continue;
            if(DetectCycle(adj.get(node).get(i) , visited , adj , path))
            return true;
        }
        path.set(node , false);
        return false;
        
    }
    public boolean isCyclic(ArrayList<ArrayList<Integer>> adj) {
        // code here
        int vertex = adj.size();
        ArrayList<Boolean>visited = new ArrayList<>();
        ArrayList<Boolean>path = new ArrayList<>();
        for(int i = 0 ; i<vertex ; i++)
        visited.add(false);
        for(int i = 0 ; i<vertex ; i++)
        path.add(false);
        for(int i = 0 ; i<vertex ; i++)
        {
            if(visited.get(i)==false && DetectCycle(i , visited , adj , path))
            return true;
        }
        return false;
        
        
    }
}
```

*Generated on: 12/8/2026, 8:04:05 PM*