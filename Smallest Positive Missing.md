## 01. Smallest Positive Missing

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/smallest-positive-missing-number-1587115621/1)

### Problem Description

**Task:** Given an integer array arr[]. the task is to find the smallest positive number missing from the array.Note: Positive number starts from 1. The array can have negative integers too.Examples:Input: arr[] = [2, -3, 4, 1, 1, 7]

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** Smallest positive missing number is 3.

##### Example 2

- **Input:**
```text
arr[] = [5, 3, 2, 5, 1]
```
- **Output:**
```text
1
```
- **Explanation:** Smallest positive missing number is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 08:24:32
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int missingNumber(int[] arr) {
        // code here
        Map<Integer , Boolean> m = new HashMap<>();
               for (int i = 0; i < arr.length; i++) {
                   m.put(arr[i] , true);
               }

               int ans = 1;
               for (int i = 0; i < arr.length; i++) {
                   if(m.get(ans)==null)
                   {
                       break;
                   }
                   ans++;
               }
               return ans;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-07-15 20:43:33
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  public:
    int missingNumber(vector<int> &arr) {
        // code here
        unordered_map<int , bool>m;
        for(int i = 0 ; i<arr.size() ; i++)
        {
            if(arr[i]>0)
            {
                m[arr[i]] = 1;
            }
        }
        int n = pow(10 , 6) , ans = 0;
        for(int i = 1 ; i<=n ; i++)
        {
            if(!m[i])
            {
                ans = i;
                break;
            }
        }
        return ans;
    }
};
```

*Generated on: 12/22/2026, 8:38:58 AM*