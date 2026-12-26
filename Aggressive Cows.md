## 01. Aggressive Cows

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/aggressive-cows/1)

### Problem Description

**Task:** Given an integer array arr[], which denotes the positions of stalls. All the positions are distinct. There are k aggressive cows.Assign the cows to the stalls such that the minimum distance between any two cows is maximized.Examples:Input: arr[] = [1, 2, 4, 8, 9], k = 3

#### Examples

##### Example 1

- **Output:**
```text
4
```
- **Explanation:** The first cow can be placed at arr[0], the second at arr[1], and the third at arr[4]. In this arrangement, the minimum distance between any two cows is 4 (between arr[1] and arr[4]), which is the maximum possible among all valid arrangements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (Java)

- **Submitted:** 2026-12-26 11:15:09
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int aggressiveCows(int[] nums, int k) {
        // code here
        ArrayList<Integer>arr = new ArrayList<>();
        int n = nums.length;
        for(int i = 0 ; i< n ; i++){
            arr.add(nums[i]);
        }
        arr.sort(null);
        int last = arr.get(n-1);
        int first = arr.get(0);
        int start = 1 , end = last - first;
        int ans = 0;
        while(start<=end){
            int mid = start + (end-start)/2;
            int distance = first , cows = 1;
            for(int i = 0 ; i<n ; i++){
                int value = arr.get(i);
                if(value>=distance+mid){
                    distance = value;
                    cows++;
                }
            }
            if(cows<k){
                end = mid-1;
            }
            else{
                ans = Math.max(ans , mid);
                start = mid+1;
            }
        }
        return ans;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-06-07 10:04:51
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int aggressiveCows(vector<int> &stalls, int k) {
        int n = stalls.size();
       std::sort(stalls.begin() , stalls.end());
        int start = 1 , end = stalls[n-1]-stalls[0] , mid , ans = 0;
        while(start<=end)
        {
            mid = start + (end-start)/2;
            int stall = stalls[0] , cows =1;
            for(int i = 0 ; i<n ; i++)
            {
                if(stall+mid<=stalls[i])
                {
                    stall  = stalls[i];
                    cows+=1;
                }
            }
            if(cows>=k)
            {
                ans = mid;
                start = mid+1;
            }
            else
            end = mid-1;
        }
        return ans;
        
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-04-19 16:46:02
- **Status:** Correct
- **Marks:** 0

```java
class Solution:
    def aggressiveCows(self, arr, k):
        x = len(arr)
        arr.sort()
        start = 1
        end = arr[x-1] - arr[0]
        ans = x
        while start<=end:
            mid = int(start + (end-start)/2)
            stalls = arr[0]
            cows  = 1
            for i in range(0 , len(arr)):
                if stalls+mid<=arr[i]:
                    cows+=1
                    stalls = arr[i]
            if cows>=k:
                ans = mid
                start = int(mid+1)
            else:
                end = int(mid-1)
        return ans
```

#### Solution 4 (Java)

- **Submitted:** 2026-04-16 15:28:12
- **Status:** Correct
- **Marks:** 4

```java
class Solution:
    def aggressiveCows(self, stalls, k):
        stalls.sort()
        x = len(stalls)
        start = 1
        end = stalls[x-1] - stalls[0]
        ans = -1
        while start<=end:
            mid = int(start + (end-start)/2)
            count = 1
            pos = stalls[0]
            for i in range(1 , x):
                if pos+mid<=stalls[i]:
                    count = int(count+1)
                    pos = stalls[i]
            if count>=k:
                ans = mid
                start = int(mid+1)
            else:
                end = int(mid-1)
        return ans
```

*Generated on: 12/26/2026, 11:10:53 AM*