## 01. Reverse Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-an-array/1)

### Problem Description

**Task:** Given an array of integers arr[], reverse the array in place.Examples:Input: arr = [1, 4, 3, 2, 6, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1]Explanation: The array has only single element, hence the reversed array is same as the original.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (Java)

- **Submitted:** 2026-12-21 07:54:37
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public void reverseArray(int arr[]) {
        // code here
        int start = 0 , end = arr.length-1;
        while(start<=end){
            int num1 = arr[start] , num2 = arr[end];
            num1 = num1 + num2;
            num2 = num1 - num2;
            num1 = num1 - num2;
            arr[start] = num1;
            arr[end] = num2;
            start++;
            end--;
        }
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-07-13 17:41:38
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    void reverseArray(vector<int> &arr) {
      int start = 0 , end = arr.size()-1;
      while(start<end)
      {
          swap(arr[start] , arr[end]);
          start++;
          end--;
      }
        
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-06-04 18:00:53
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    void reverseArray(vector<int> &arr) {
        int start = 0 , end = arr.size()-1;
        while(start<=end)
        {
            swap(arr[start] , arr[end]);
            start+=1;
            end-=1;
        }
      
        
    }
};
```

#### Solution 4 (Java)

- **Submitted:** 2026-01-05 23:00:49
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
  public:
    void reverseArray(vector<int> &arr) {
        // code here
        int n = arr.size();
        for(int i = 0 ; i<n/2; i++){
            swap(arr[i] , arr[n-1-i]);
        }
    }
};
```

*Generated on: 12/21/2026, 8:09:08 AM*