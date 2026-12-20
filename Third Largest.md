## 01. Third Largest

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/third-largest-element/1)

### Problem Description

**Task:** Given an array, arr[] of positive integers. Find the third largest element in it. Return -1 if the third largest element is not found. We need to count duplicates when considering third largest. For example, third largest in [1, 20, 20, 10, 30] is 20. Examples:Input: arr[] = [2, 4, 1, 3, 5]Output: 3Explanation: The third largest element in the array [2, 4, 1, 3, 5] is 3.Input: arr[] = [10, 2]Output: -1Explanation: There are less than three elements in the array, so the third largest element cannot be determined.Input: arr[] = [5, 5, 5]Output: 5Explanation: In the array [5, 5, 5], the third largest element can be considered 5, as there are no other distinct elements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (Java)

- **Submitted:** 2026-12-20 17:36:29
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int thirdLargest(List<Integer> arr) {
        // code here
        if(arr.size()<3)
        return -1;
        PriorityQueue<Integer>pq = new PriorityQueue<>();
        for(int i = 0 ; i<3 ; i++){
            int num = arr.get(i);
            pq.add(num);
        }
        
        for(int i = 3 ; i<arr.size() ; i++){
            int top = pq.peek();
            int num = arr.get(i);
            if(num>top){
                pq.poll();
                pq.add(num);
            }
        }
        return pq.poll();
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-20 17:36:18
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int thirdLargest(List<Integer> arr) {
        // code here
        if(arr.size()<3)
        return -1;
        PriorityQueue<Integer>pq = new PriorityQueue<>();
        for(int i = 0 ; i<3 ; i++){
            int num = arr.get(i);
            pq.add(num);
        }
        
        for(int i = 3 ; i<arr.size() ; i++){
            int top = pq.peek();
            int num = arr.get(i);
            if(num>top){
                pq.poll();
                pq.add(num);
            }
        }
        return pq.poll();
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2026-09-26 21:34:51
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int thirdLargest(vector<int> &arr) {
       if(arr.size()==2||arr.size()==1)
       return -1;
       sort(arr.begin() , arr.end());
       return arr[arr.size()-3];
    }
};
```

#### Solution 4 (Java)

- **Submitted:** 2026-09-26 20:43:28
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int thirdLargest(vector<int> &arr) {
       if(arr.size()==2||arr.size()==1)
       return -1;
       sort(arr.begin() , arr.end());
       return arr[arr.size()-3];
    }
};
```

#### Solution 5 (Java)

- **Submitted:** 2026-09-26 20:37:34
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int thirdLargest(vector<int> &arr) {
       if(arr.size()==2||arr.size()==1)
       return -1;
       sort(arr.begin() , arr.end());
       return arr[arr.size()-3];
    }
};
```

*Generated on: 12/20/2026, 5:51:34 PM*