## 01. Painter's Partition Problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/the-painters-partition-problem1535/1)

### Problem Description

**Task:** Given an array arr[] where each element denotes the length of a board, and an integer k representing the number of painters available. Each painter takes 1 unit of time to paint 1 unit length of a board.Each painter can paint only a contiguous sequence of boards (no skipping or splitting allowed).Find the minimum amount of time required to paint all the boards.Examples:Input: arr[] = [5, 10, 30, 20, 15], k = 3

#### Examples

##### Example 1

- **Output:**
```text
1000
```
- **Explanation:** There is only one painter, so the painter must paint all boards sequentially. The total time taken will be the sum of all board lengths, i.e., 100 + 200 + 300 + 400 = 1000.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * log(sum(arr)))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (Java)

- **Submitted:** 2026-12-26 09:50:33
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int minTime(int[] arr, int k) {
        // code here
        int n = arr.length;
        int start = Integer.MIN_VALUE , end = 0;
        for(int i = 0 ; i<n ; i++){
            if(arr[i]>start)
            start = arr[i];
            
            end+=arr[i];
        }
        int ans = 0;
        while(start<=end){
            int  mid = start + (end-start)/2;
            int time = 0 , p  = 1;
            for(int i = 0 ; i<n ; i++){
                if(time+arr[i]>mid){
                    time = arr[i];
                    p++;
                }
                else{
                    time+=arr[i];
                }
            }
            if(p<=k){
                ans = mid;
                end = mid-1;
            }
            else{
                start = mid+1;
            }
        }
        return ans;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-06-06 18:30:03
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int minTime(vector<int>& arr, int k) {
        // code here
        int start = INT_MIN , end = 0 , mid , ans = 0 , n = arr.size();
        for(int i = 0 ; i<n ; i++)
        {
            if(arr[i]>start)
            start = arr[i];
        }
        for(int i = 0  ; i<n ; i++)
        {
            end+=arr[i];
        }
        while(start<=end)
        {
            mid = start + (end-start)/2;
            int painter = 1 , lengthofwalls = 0;
            for(int i = 0 ; i<n ; i++)
            {
                lengthofwalls+=arr[i];
                if(lengthofwalls>mid)
                {
                    lengthofwalls = arr[i];
                    painter+=1;
                }
            }
            if(painter<=k)
            {
                ans = mid;
                end = mid-1;
            }
            else
            start = mid+1;
        }
        return ans;
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-04-19 15:48:11
- **Status:** Correct
- **Marks:** 0

```java
class Solution:
    def minTime (self, arr, k):
        start = max(arr)
        end = sum(arr)
        ans = 0
        while start<=end:
            mid = int(start+ (end-start)/2)
            painter = 1
            length = 0
            for i in range(0 , len(arr)):
                length +=arr[i]
                if length>mid:
                    length = arr[i]
                    painter+=1
            if painter<=k:
                ans = mid
                end = int(mid-1)
            else:
                start = int(mid+1)
        return ans
```

#### Solution 4 (Java)

- **Submitted:** 2026-04-16 11:49:32
- **Status:** Correct
- **Marks:** 0

```java
class Solution:
    def minTime (self, arr, k):
        start = max(arr)
        end = sum(arr)
        ans = -1
        while start<=end:
            mid = int(start + (end-start)/2)
            painter = 1
            length = 0
            for i in range(0 , len(arr)):
                length = int(length + arr[i])
                if length>mid:
                    length = arr[i]
                    painter = int(painter+1)
            if painter<=k:
                ans = mid
                end = int(mid-1)
            else:
                start = int(mid+1)
        return ans
```

#### Solution 5 (Java)

- **Submitted:** 2026-04-16 11:29:17
- **Status:** Correct
- **Marks:** 8

```java
class Solution:
    def minTime (self, arr, k):
        start = max(arr)
        end = sum(arr)
        ans = -1
        while start<=end:
            mid = int(start + (end-start)/2)
            painter = 1
            length = 0
            for i in range(0 , len(arr)):
                length = int(length + arr[i])
                if length>mid:
                    length = arr[i]
                    painter = int(painter+1)
            if painter<=k:
                ans = mid
                end = int(mid-1)
            else:
                start = int(mid+1)
        return ans
```

*Generated on: 12/26/2026, 9:46:25 AM*