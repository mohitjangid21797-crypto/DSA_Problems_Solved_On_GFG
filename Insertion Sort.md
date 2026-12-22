## 01. Insertion Sort

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/insertion-sort/1)

### Problem Description

**Task:** Given an array arr[] of positive integers.The task is to complete the insertsort() function which is used to implement Insertion Sort. Examples:Input: arr[] = [4, 1, 3, 9, 7]

#### Examples

##### Example 1

- **Output:**
```text
[1, 4, 9]Explanation: The sorted array will be [1, 4, 9].
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 10:18:21
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    // Please change the array in-place
    public void insertionSort(int arr[]) {
        // code here
        int n = arr.length;
        for(int i = 1 ; i<n ; i++){
            for(int j = i ; j>0  ; j--){
                if(arr[j]<arr[j-1]){
                    int num1 = arr[j] , num2 = arr[j-1];
                    num1 = num1 + num2;
                    num2 = num1 - num2;
                    num1=  num1  - num2;
                    arr[j] = num1;
                    arr[j-1] = num2;
                }
            }
        }
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-07-15 21:03:15
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    void insertionSort(vector<int>& arr) {
        for(int i = 1 ; i<=arr.size()-1 ; i++)
        {
            for(int j = i ; j>=0 ; j--)
            {
                if(arr[j]<=arr[j-1])
                swap(arr[j] , arr[j-1]);
            }
        }
        
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-01-02 18:19:53
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
  public:
    void insertionSort(vector<int>& arr) {
        // code here
        int i , j;
        for(i=1 ; i<=arr.size()-1 ; i++){
            for(j=i ; j>0 ; j--){
                if(arr[j]<arr[j-1])
                swap(arr[j] ,arr[j-1]);
                else
                break;
            }
        }
    }
};
```

*Generated on: 12/22/2026, 10:32:40 AM*