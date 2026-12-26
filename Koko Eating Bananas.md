## 01. Koko Eating Bananas

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/koko-eating-bananas/1)

### Problem Description

**Task:** Koko is given an array arr[], where each element represents a pile of bananas. She has exactly k hours to eat all the bananas.Each hour, Koko can choose one pile and eat up to s bananas from it.If the pile has at least s bananas, she eats exactly s bananas.If the pile has fewer than s bananas, she eats the entire pile in that hour. Koko can only eat from one pile per hour. Your task is to find the minimum value of s (bananas per hour) such that Koko can finish all the piles within k hours.Examples:Input: arr[] = [5, 10, 3], k = 4

#### Examples

##### Example 1

- **Output:**
```text
10
```
- **Explanation:** If Koko eats at the rate of 10 bananas per hour, it will take 6 hours to finish all the piles.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * log(max(arr[i])))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-26 12:25:12
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int kokoEat(int[] arr, int k) {
        // code here
          int n = arr.length;
          int start = 0 , end = Integer.MIN_VALUE;
          for(int i = 0 ; i<n ; i++){
              if(arr[i]>end){
                  end = arr[i];
              }
              start+=arr[i];
          }
          start/=k;
          int ans = 0;
          while(start<=end){
              int mid = start + (end-start)/2;
              double value = mid;
              int time = 0;
              for(int i = 0 ; i<n ; i++){
                  double x = arr[i]/value;
                  time+=Math.ceil(x);
              }
              if(time<=k){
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

- **Submitted:** 2026-06-07 11:13:03
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int kokoEat(vector<int>& arr, int k) {
        // Code here
        std::sort(arr.begin() , arr.end());
        int min = 0;
        for(int i = 0 ; i<arr.size() ; i++)
        {
            min+=arr[i];
        }
        min = min/k;
        int start = 1, end = arr[arr.size()-1] , mid , ans = 0;
        while(start<=end)
        {
            mid = start + (end-start)/2;
            int hours = 0;
            for(int i = 0 ; i<arr.size() ; i++)
            {
                double x = arr[i];
                hours+=std::ceil(x/mid);
            }
            if(hours>k)
            start = mid+1;
            else
            {
                ans = mid;
                end = mid-1;
            }
        }
        return ans;
        
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-04-19 17:21:34
- **Status:** Correct
- **Marks:** 4

```java
import math

class Solution:
    def kokoEat(self, arr, k):
        arr.sort()
        start = int(sum(arr)/k)
        end = max(arr)
        ans = 0
        while start<=end:
            mid = int(start + (end-start)/2)
            hours = 0
            if mid==0:
                return 1
            for i in range(0 ,len(arr)):
                hours+=math.ceil(arr[i]/mid)
            if hours<=k:
                ans = mid
                end = int(mid-1)
            else:
                start = int(mid+1)
        return ans
```

*Generated on: 12/26/2026, 12:20:52 PM*