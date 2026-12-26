## 01. Segregate 0s and 1s

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/segregate-0s-and-1s5106/1)

### Problem Description

**Task:** Given an array arr[] consisting of only 0's and 1's. Modify the array in-place to segregate 0s onto the left side and 1s onto the right side of the array. Examples :Input: arr[] = [0, 1, 0, 1, 0, 0, 1, 1, 1, 0]

#### Examples

##### Example 1

- **Output:**
```text
[1, 1]
```
- **Explanation:** There are no 0s in the given array, so the modified array is [1, 1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (Java)

- **Submitted:** 2026-12-26 16:55:05
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    void segregate0and1(int[] arr) {
        // code here
        int n = arr.length;
        int start = 0 , end = n-1;
        while(start<end){
            if(arr[start]==0){
            if(arr[end]==1){
                end--;
            }
            start++;
        }
            else{
                if(arr[end]==0){
                    int num1 = arr[start] , num2 = arr[end];
                    num1 = num1 + num2;
                    num2 = num1 - num2;
                    num1 = num1 - num2;
                    arr[start] = num1;
                    arr[end] = num2;
                    start++;
                }
                end--;
            }
        }
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-06-07 12:12:12
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    void segregate0and1(vector<int> &arr) {
        int start = 0 , end = arr.size()-1;
        while(start<=end)
        {
            if(arr[start]==0)
            start+=1;
            else
            {
                if(arr[end]==1)
                end-=1;
                else
                {
                    swap(arr[start] , arr[end]);
                    start+=1;
                    end-=1;
                }
            }
        }
        
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-04-19 18:19:20
- **Status:** Correct
- **Marks:** 0

```java
class Solution:
    def segregate0and1(self, arr):
        start = 0
        end = len(arr)-1
        while start<end:
            if arr[start]==0:
                start+=1
            else:
                if arr[end]==0:
                    arr[start] , arr[end] = arr[end] , arr[start]
                    start+=1
                    end-=1
                else:
                    end-=1
```

#### Solution 4 (Java)

- **Submitted:** 2026-04-17 16:01:13
- **Status:** Correct
- **Marks:** 0

```java
class Solution:
    def segregate0and1(self, arr):
        arr.sort()
```

#### Solution 5 (Java)

- **Submitted:** 2026-04-17 15:58:39
- **Status:** Correct
- **Marks:** 2

```java
class Solution:
    def segregate0and1(self, arr):
        start = 0
        end = len(arr)-1
        while start<end:
            if arr[start]==0:
                start = int(start+1)
            else:
                if arr[end]==0:
                    arr[start],arr[end] = arr[end] , arr[start]
                    start = int(start+1)
                    end = int(end-1)
                else:
                    end = int(end-1)
```

*Generated on: 12/26/2026, 4:50:50 PM*