## 01. Pair With Difference

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-pair-given-difference1559/1)

### Problem Description

**Task:** Given an array, arr[] and an integer x, return true if there exists a pair of elements in the array whose absolute difference is x, otherwise, return false.Examples:Input: arr[] = [5, 20, 3, 2, 5, 80], x = 78

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** There is no pair with absolute difference of 45.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (Java)

- **Submitted:** 2026-12-26 17:48:53
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean findPair(int[] ques, int x) {
        // code here
        ArrayList<Integer>arr = new ArrayList<>();
        for(int i = 0 ; i<ques.length ; i++){
            arr.add(ques[i]);
        }
        int n = arr.size();
        arr.sort(null);
        for(int i = 0 ; i<n ; i++){
            int start = i+1 , end = n-1;
            while(start<=end){
                int mid = start + (end-start)/2;
                int value = arr.get(mid);
                int diff = value - arr.get(i);
                if(diff==x){
                    return true;
                }
                else if(diff<x){
                    start = mid+1;
                }
                else{
                    end = mid-1;
                }
            }
        }
        
        return false;
        
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-26 17:48:36
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean findPair(int[] ques, int x) {
        // code here
        ArrayList<Integer>arr = new ArrayList<>();
        for(int i = 0 ; i<ques.length ; i++){
            arr.add(ques[i]);
        }
        int n = arr.size();
        arr.sort(null);
        for(int i = 0 ; i<n ; i++){
            int start = i+1 , end = n-1;
            while(start<=end){
                int mid = start + (end-start)/2;
                int value = arr.get(mid);
                int diff = value - arr.get(i);
                if(diff==x){
                    return true;
                }
                else if(diff<x){
                    start = mid+1;
                }
                else{
                    end = mid-1;
                }
            }
        }
        
        return false;
        
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2026-06-07 15:56:14
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    bool findPair(vector<int> &arr, int x) {
        sort(arr.begin() , arr.end());
        int start = 0 , end = 1 , ans = false;
        while(end<=arr.size()-1)
        {
            if(arr[end]==arr[start])
            end+=1;
            int diff = arr[end] - arr[start];
            if(diff==x)
            {
                ans = true;
                break;
            }
            else if(diff<x)
            end+=1;
            else
            start+=1;
        }
        return ans;
        
    }
};
```

#### Solution 4 (Java)

- **Submitted:** 2026-04-19 21:05:58
- **Status:** Correct
- **Marks:** 0

```java
from typing import List


class Solution:
    def findPair(self, arr: List[int], target: int) -> int:
        arr.sort()
        start = 0
        end = 1
        while end<len(arr) :
            if start==end:
                end+=1
                continue
            x = arr[end]-arr[start]
            if x==target:
                return True
            elif x<target:
                end+=1
            else:
                start+=1
        return False
```

#### Solution 5 (Java)

- **Submitted:** 2026-04-19 20:35:33
- **Status:** Correct
- **Marks:** 0

```java
from typing import List


class Solution:
    def findPair(self, arr: List[int], target: int) -> int:
        arr.sort()
        for i in range(0 , len(arr)-1):
            start = i+1
            end = len(arr)-1
            x = target+arr[i]
            while start<=end:
                mid = int(start + (end-start)/2)
                if arr[mid]==x:
                    return True
                elif arr[mid]<x:
                    start = int(mid+1)
                else:
                    end = int(mid-1)
```

*Generated on: 12/26/2026, 5:44:40 PM*