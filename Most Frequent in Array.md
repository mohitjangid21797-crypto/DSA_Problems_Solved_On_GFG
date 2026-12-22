## 01. Most Frequent in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/most-frequent-element-in-an-array/1)

### Problem Description

**Task:** You are given an integer array arr[], return the element which occurs maximum times. If multiple such elements exists return the maximum element.Example: Input: arr[] = [1, 2, 2, 2, 4, 1]Output: 2Explanation: 2 is most frequent element of this array with 3 occurrences.Input: arr[] = [1, -5, 8, 1]Output: 1Explanation: 1 is most frequent element of this array with 2 occurrences.Input: arr[] = [3, 0, 0, 3, 8]Output: 3Explanation: 0 and 3 are two most frequent elements of this array. 3 is the maximum one.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 08:58:42
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int mostFreqEle(int[] arr) {
        // code here
      Map<Integer, Integer>m = new HashMap<>();
             for (int i = 0; i < arr.length; i++) {
                 m.put(arr[i] , 0);
             }
             for (int i = 0; i < arr.length; i++) {
                 m.put(arr[i] , m.get(arr[i])+1);
             }
             int ans = arr[0];
             for (int i = 1; i < arr.length; i++) {
                 if (m.get(ans)<m.get(arr[i])) {
                     ans = arr[i];
                 }
                 else if (m.get(ans)==m.get(arr[i])) {
                     ans = Math.max(ans, arr[i]);
                 }
             }
             return ans;
              
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-22 08:58:32
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int mostFreqEle(int[] arr) {
        // code here
      Map<Integer, Integer>m = new HashMap<>();
             for (int i = 0; i < arr.length; i++) {
                 m.put(arr[i] , 0);
             }
             for (int i = 0; i < arr.length; i++) {
                 m.put(arr[i] , m.get(arr[i])+1);
             }
             int ans = arr[0];
             for (int i = 1; i < arr.length; i++) {
                 if (m.get(ans)<m.get(arr[i])) {
                     ans = arr[i];
                 }
                 else if (m.get(ans)==m.get(arr[i])) {
                     ans = Math.max(ans, arr[i]);
                 }
             }
             return ans;
              
    }
}
```

*Generated on: 12/22/2026, 9:13:08 AM*