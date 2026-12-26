## 01. Capacity To Ship Packages Within d Days

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/capacity-to-ship-packages-within-d-days/1)

### Problem Description

**Task:** Given arr[] of weights, find the minimum boat capacity to ship all weights within d days.
The items are loaded in the same order as their appearance.
The total weight should not exceed the computed capacity on any day.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 2, 1], d = 2
```
- **Output:**
```text
3
```
- **Explanation:** We can ship with boat capacity 3 in 2 days. Day 1- 1, 2 Day 2- 1

##### Example 2

- **Input:**
```text
arr[] = [9, 8, 10], d = 3
```
- **Output:**
```text
10
```
- **Explanation:** We can ship with boat capacity 10 in 3 days. Day 1- 9 Day 2- 8 Day 3- 10

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * log(sum(arr)))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (Java)

- **Submitted:** 2026-12-26 10:18:31
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int leastWeightCapacity(ArrayList<Integer> arr, int d) {
        // code here
        int n = arr.size();
        int start = Integer.MIN_VALUE , end = 0;
        for(int i = 0 ; i<n ; i++){
            int value = arr.get(i);
            if(value>start){
                start = value;
            }
            end+=value;
        }
        int ans = 0;
        while(start<=end){
            int mid = start + (end-start)/2;
            int capacity = 0 , days = 1;
            for(int i = 0 ; i<n ; i++){
                int x = arr.get(i);
                if(capacity+x>mid){
                    capacity = x;
                    days++;
                }
                else{
                    capacity+=x;
                }
            }
            if(days<=d){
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

- **Submitted:** 2026-12-26 10:17:05
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int leastWeightCapacity(ArrayList<Integer> arr, int d) {
        // code here
        int n = arr.size();
        int start = Integer.MIN_VALUE , end = 0;
        for(int i = 0 ; i<n ; i++){
            int value = arr.get(i);
            if(value>start){
                start = value;
            }
            end+=value;
        }
        int ans = 0;
        while(start<=end){
            int mid = start + (end-start)/2;
            int capacity = 0 , days = 1;
            for(int i = 0 ; i<n ; i++){
                int x = arr.get(i);
                if(capacity+x>mid){
                    capacity = x;
                    days++;
                }
                else{
                    capacity+=x;
                }
            }
            if(days<=d){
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

#### Solution 3 (Java)

- **Submitted:** 2026-06-06 18:50:43
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int leastWeightCapacity(vector<int>& arr, int D) {
        // code here
        int start = INT_MIN , end = 0 , mid , ans = 0 , n = arr.size();
        for(int i = 0 ; i<n ; i++)
        {
            if(arr[i]>start)
            start = arr[i];
        }
        for(int i = 0 ; i<n ; i++)
        {
            end+=arr[i];
        }
        while(start<=end)
        {
            mid = start + (end-start)/2;
            int days = 1 , capacity = 0;
            for(int i = 0 ; i<n ; i++)
            {
                capacity+=arr[i];
                if(capacity>mid)
                {
                    capacity = arr[i];
                    days+=1;
                }
            }
            if(days<=D)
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

#### Solution 4 (Java)

- **Submitted:** 2026-04-19 15:57:37
- **Status:** Correct
- **Marks:** 0

```java
#User function Template for python3

class Solution:
    def leastWeightCapacity(self, arr, n, d):
        start = max(arr)
        end = sum(arr)
        ans = 0
        while start<=end:
            mid = int(start + (end-start)/2)
            capacity = 0
            days = 1
            for i in range(0 , len(arr)):
                capacity+=arr[i]
                if capacity>mid:
                    capacity=arr[i]
                    days+=1
            if days<=D:
                ans = mid
                end= int(mid-1)
            else:
                start = int(mid+1)
        return ans
```

*Generated on: 12/26/2026, 10:14:23 AM*