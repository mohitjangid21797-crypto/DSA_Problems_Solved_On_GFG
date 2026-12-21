## 01. Missing in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/missing-number-in-array1416/1)

### Problem Description

**Task:** Given an array arr[] of size n - 1 containing distinct integers in the range [1, n]. The array represents a permutation of the integers from 1 to n with exactly one element missing.Find and return the missing element.Examples:Input: arr[] = [1, 2, 3, 5]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Only 1 is present so the missing element is 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-21 08:00:11
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    int missingNum(int arr[]) {
        // code here
        int actualSum = 0 , expectedSum = 0;
        for(int i = 1; i<=arr.length+1  ; i++){
            expectedSum+=i;
        }
        for(int i = 0 ; i<arr.length ; i++){
            actualSum+=arr[i];
        }
        return expectedSum-actualSum;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-01-02 22:35:48
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
  public:
    int missingNum(vector<int>& arr) {
        // code here
        int sum = (arr.size()+1)*(arr.size()+2)/2;
        int ans = 0;
        int i;
        for(i=0 ; i<arr.size() ; i++){
            ans+=arr[i];
        }
        return sum-ans;
    }
};
```

*Generated on: 12/21/2026, 8:14:36 AM*