## 01. Selection Sort

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/selection-sort/1)

### Problem Description

**Task:** Given an array arr[], use selection sort to sort arr[] in increasing order.Examples :Input: arr[] = [4, 1, 3, 9, 7]

#### Examples

##### Example 1

- **Output:**
```text
[14, 20, 30, 31, 38]
```
- **Explanation:** Maintain sorted (in bold) and unsorted subarrays. Select 1. Array becomes 1 4 3 9 7. Select 3. Array becomes 1 3 4 9 7. Select 4. Array becomes 1 3 4 9 7. Select 7. Array becomes 1 3 4 7 9. Select 9. Array becomes 1 3 4 7 9.Input: arr[] = [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 09:39:55
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    void selectionSort(int[] arr) {
        // code here
        for(int i = 0 ; i<arr.length-1 ; i++){
            int select = i;
            for(int j = i+1 ; j<arr.length ; j++){
                if(arr[select]>arr[j]){
                     int num1 = arr[select] , num2 = arr[j];
                num1 = num1 + num2;
                num2 = num1 - num2;
                num1 = num1 - num2;
                arr[select] = num1;
                arr[j] = num2;
                }
            }
        }
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-07-15 20:52:12
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    void selectionSort(vector<int> &arr) {
        // code here
         for(int i = 0 ; i<=arr.size()-2 ; i++)
         {
             for(int j = i+1 ; j<arr.size() ; j++)
             {
                 if(arr[i]>=arr[j])
                 {
                     swap(arr[i] , arr[j]);
                 }
             }
         }
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-01-02 21:48:15
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
  public:
    // Function to perform selection sort on the given array.
    void selectionSort(vector<int> &arr) {
        // code here
        int i , index  , j;
        for(i=0 ; i<arr.size() ; i++){
            index = i;
            for(j=i+1 ; j<arr.size() ; j++){
                if(arr[index]>arr[j])
                index = j;
            }
            swap(arr[index] , arr[i]);
        }
    }
};
```

*Generated on: 12/22/2026, 9:54:22 AM*