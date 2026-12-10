## 01. Bipartite Graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bipartite-graph/1)

### Problem Description

**Task:** Given an undirected graph represented by an adjacency list adj[][], check whether the graph is bipartite or not.A bipartite graph is a graph whose vertices can be colored using two colors such that no two adjacent vertices have the same color. Equivalently, the vertices can be divided into two disjoint sets such that:Every edge connects a vertex from one set to a vertex in the other set.No edge connects two vertices within the same set.Examples:Input: adj[][] = [[1], [0, 2], [1]]

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The vertices can be colored using two colors such that every pair of adjacent vertices has different colors.Input: adj[][] = [[3, 2], [2], [0, 1, 3], [0, 2]]Output: false Explanation: The vertices form a triangle, so it is not possible to color them using two colors without two adjacent vertices having the same color.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (5)

#### Solution 1 (Java)

- **Submitted:** 2026-12-10 19:50:38
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isBipartiteGraph(int node ,ArrayList<Integer>Coloured , ArrayList<ArrayList<Integer>> Adj){
        int length = Adj.get(node).size();
        int color = Coloured.get(node);
        for(int i = 0  ;i<length  ; i++){
            int value = Adj.get(node).get(i);
            int isColoured  = Coloured.get(value);
             // Color is not assigned to neighbours
             if(isColoured==-1){
                 Coloured.set(value , (color+1)%2);
                 if(!isBipartiteGraph(value , Coloured , Adj))
                 return false;
             }
            // Color is already assigned to neighbours
            else{
                if(isColoured==color)
                return false;
            }
        }
        return true;
    }
    public boolean isBipartite(ArrayList<ArrayList<Integer>> Adj) {
        // code here
        int vertex = Adj.size();
        ArrayList<Integer>Coloured = new ArrayList<>();
        for(int i = 0  ; i<vertex ; i++)
        Coloured.add(i , -1);
        
        boolean ans = true;
        for(int i = 0 ; i<vertex ; i++){
            if(Coloured.get(i)==-1){
                Coloured.set(i , 0);
                ans = isBipartiteGraph(i , Coloured , Adj);
                break;
            }
        }
        if(ans)
        return true;
        else
        return false;
                        
                        
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-10 19:50:29
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isBipartiteGraph(int node ,ArrayList<Integer>Coloured , ArrayList<ArrayList<Integer>> Adj){
        int length = Adj.get(node).size();
        int color = Coloured.get(node);
        for(int i = 0  ;i<length  ; i++){
            int value = Adj.get(node).get(i);
            int isColoured  = Coloured.get(value);
             // Color is not assigned to neighbours
             if(isColoured==-1){
                 Coloured.set(value , (color+1)%2);
                 if(!isBipartiteGraph(value , Coloured , Adj))
                 return false;
             }
            // Color is already assigned to neighbours
            else{
                if(isColoured==color)
                return false;
            }
        }
        return true;
    }
    public boolean isBipartite(ArrayList<ArrayList<Integer>> Adj) {
        // code here
        int vertex = Adj.size();
        ArrayList<Integer>Coloured = new ArrayList<>();
        for(int i = 0  ; i<vertex ; i++)
        Coloured.add(i , -1);
        
        boolean ans = true;
        for(int i = 0 ; i<vertex ; i++){
            if(Coloured.get(i)==-1){
                Coloured.set(i , 0);
                ans = isBipartiteGraph(i , Coloured , Adj);
                break;
            }
        }
        if(ans)
        return true;
        else
        return false;
                        
                        
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2026-12-10 18:18:51
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isBipartite(ArrayList<ArrayList<Integer>> Adj) {
        // code here
        int vertex = Adj.size();
        Queue<Integer>q= new ArrayDeque<>();
                ArrayList<Integer>Coloured = new ArrayList<>();
                for (int i = 0; i <vertex; i++) {
                    Coloured.add(-1);
                }

                   boolean ans = true;
                // if graph is disconnected then:
                        for (int i1 = 0; i1 <vertex; i1++) {
                            if(Coloured.get(i1)==-1){
                               q.add(i1);
                        Coloured.set(i1 , 0);
                        while (!q.isEmpty()) {
                            int temp = q.poll();
                            int color = Coloured.get(temp);
                            int length = Adj.get(temp).size();
                            for (int i = 0; i <length; i++) {
                                int index = Adj.get(temp).get(i);
                                if(Coloured.get(index)==-1){
                                    if(color == 0)
                                        Coloured.set(index , 1);
                                    else
                                        Coloured.set(index, 0);

                                    q.add(index);
                                }
                                else
                                {
                                    if(Coloured.get(index)==color){
                                        ans = false;
                                        break;
                                    }
                                    else
                                        continue;
                                }
                            }
                        }

                            }
                        }
                        if(ans)
                        return true;
                        else
                        return false;
                        
                        
    }
}
```

#### Solution 4 (Java)

- **Submitted:** 2026-12-10 18:18:37
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isBipartite(ArrayList<ArrayList<Integer>> Adj) {
        // code here
        int vertex = Adj.size();
        Queue<Integer>q= new ArrayDeque<>();
                ArrayList<Integer>Coloured = new ArrayList<>();
                for (int i = 0; i <vertex; i++) {
                    Coloured.add(-1);
                }

                   boolean ans = true;
                // if graph is disconnected then:
                        for (int i1 = 0; i1 <vertex; i1++) {
                            if(Coloured.get(i1)==-1){
                               q.add(i1);
                        Coloured.set(i1 , 0);
                        while (!q.isEmpty()) {
                            int temp = q.poll();
                            int color = Coloured.get(temp);
                            int length = Adj.get(temp).size();
                            for (int i = 0; i <length; i++) {
                                int index = Adj.get(temp).get(i);
                                if(Coloured.get(index)==-1){
                                    if(color == 0)
                                        Coloured.set(index , 1);
                                    else
                                        Coloured.set(index, 0);

                                    q.add(index);
                                }
                                else
                                {
                                    if(Coloured.get(index)==color){
                                        ans = false;
                                        break;
                                    }
                                    else
                                        continue;
                                }
                            }
                        }

                            }
                        }
                        if(ans)
                        return true;
                        else
                        return false;
                        
                        
    }
}
```

#### Solution 5 (Java)

- **Submitted:** 2026-12-10 18:11:15
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isBipartite(ArrayList<ArrayList<Integer>> Adj) {
        // code here
        int vertex = Adj.size();
        Queue<Integer>q= new ArrayDeque<>();
                ArrayList<Integer>Coloured = new ArrayList<>();
                for (int i = 0; i <vertex; i++) {
                    Coloured.add(-1);
                }

                q.add(0);
                Coloured.set(0 , 0);
                boolean ans = true;
                while (!q.isEmpty()) {
                    int temp = q.poll();
                    int color = Coloured.get(temp);
                    int length = Adj.get(temp).size();
                    for (int i = 0; i <length; i++) {
                        int index = Adj.get(temp).get(i);
                        if(Coloured.get(index)==-1){
                            if(color == 0)
                                Coloured.set(index , 1);
                            else
                                Coloured.set(index, 0);

                            q.add(index);
                        }
                        else
                        {
                            if(Coloured.get(index)==color){
                                ans = false;
                                break;
                            }
                            else
                                continue;
                        }
                    }
                }
                if(ans)
                return true;
                else
                return false;
    }
}
```

*Generated on: 12/10/2026, 8:05:30 PM*