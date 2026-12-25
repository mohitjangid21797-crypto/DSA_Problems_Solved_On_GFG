## 01. Count Occurrences in Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-occurrence2259/1)

### Problem Description

**Task:** Given a sorted array arr[] and a number target, find the number of occurrences of target in given array. Examples:Input: arr[] = [1, 1, 2, 2, 2, 2, 3], target = 2

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** target = 12 occurs 3 times in the given array so the output is 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (7)

#### Solution 1 (Java)

- **Submitted:** 2026-12-25 10:24:43
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    int countFreq(int[] arr, int target) {
        // code here
        int n = arr.length , start = 0 , end = n-1 , first = -1 , last = -1;
        while(start<=end){
            int mid = start + (end-start)/2;
            int value = arr[mid];
            if(value==target){
                first = mid;
                end = mid-1;
            }
            else if(value>target){
                end = mid-1;
            }
            else{
               start = mid+1; 
            }
        }
        start = 0;
        end = n-1;
         while(start<=end){
            int mid = start + (end-start)/2;
            int value = arr[mid];
            if(value==target){
                last = mid;
                start = mid+1;
            }
            else if(value>target){
                end = mid-1;
            }
            else{
               start = mid+1; 
            }
        }
        if(last==-1&&first==-1)
        return 0;
        else
        return last-first+1;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-25 10:24:32
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    int countFreq(int[] arr, int target) {
        // code here
        int n = arr.length , start = 0 , end = n-1 , first = -1 , last = -1;
        while(start<=end){
            int mid = start + (end-start)/2;
            int value = arr[mid];
            if(value==target){
                first = mid;
                end = mid-1;
            }
            else if(value>target){
                end = mid-1;
            }
            else{
               start = mid+1; 
            }
        }
        start = 0;
        end = n-1;
         while(start<=end){
            int mid = start + (end-start)/2;
            int value = arr[mid];
            if(value==target){
                last = mid;
                start = mid+1;
            }
            else if(value>target){
                end = mid-1;
            }
            else{
               start = mid+1; 
            }
        }
        if(last==-1&&first==-1)
        return 0;
        else
        return last-first+1;
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2026-06-05 22:06:47
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int countFreq(vector<int>& arr, int target) {
        // code here
        int start = 0 , end = arr.size()-1 , first = -1 , last = -1 , ans = 0 , mid;
        while(start<=end)
        {
            mid = start + (end-start)/2;
            if(arr[mid]==target)
            {
                first = mid;
                end = mid-1;
            }
            else if (arr[mid]>target)
            end = mid-1;
            else
            start = mid+1;
        }
        start = 0 , end = arr.size()-1;
        while(start<=end)
        {
            mid = start + (end-start)/2;
            if(arr[mid]==target)
            {
                last = mid;
                start = mid+1;
            }
            else if(arr[mid]>target)
            end = mid-1;
            else
            start = mid+1;
        }
        if(first==-1 && last==-1)
        return ans;
        else
        {
            ans = last-first+1;
            return ans;
        }
    }
};
```

#### Solution 4 (Java)

- **Submitted:** 2026-04-19 08:46:40
- **Status:** Correct
- **Marks:** 0

```java
class Solution:
    def countFreq(self, arr, target):
        start = 0
        l = len(arr)
        end = l-1
        first = -1
        last = -1
        while start<=end:
            mid = int(start + (end-start)/2)
            if arr[mid]==target:
                first = mid
                end = int(mid-1)
            elif arr[mid]>target:
                end = int(mid-1)
            else:
                start = int(mid+1)

        start = 0
        end  = l-1
        while start<=end:
            mid = int(start + (end-start)/2)
            if arr[mid]==target:
                last = mid
                start = int(mid+1)
            elif arr[mid]>target:
                end = int(mid-1)
            else:
                start = int(mid+1)


        if first==-1 and last==-1:
            return 0
        else:
            return last-first+1
```

#### Solution 5 (Java)

- **Submitted:** 2026-04-14 16:39:42
- **Status:** Correct
- **Marks:** 0

```java
class Solution:
    def countFreq(self, arr, target):
        start = 0
        end = len(arr)-1
        mid = int(start + (end-start)/2)
        count1 = -1
        count2 = -1
        while start<=end:
            if(arr[mid]==target):
                count1 = mid
                end = int(mid-1)
            elif(arr[mid]>target):
                end = int(mid-1)
            else:
                start = int(mid+1)
            mid = int(start + (end-start)/2)
        start = 0
        end = len(arr)-1
        mid = int(start + (end-start)/2)    
        while start<=end:
            if(arr[mid]==target):
                count2 = mid
                start = int(mid+1)
            elif(arr[mid]>target):
                end = int(mid-1)
            else:
                start = int(mid+1)
            mid = int(start + (end-start)/2)
        if count1==-1 and count2==-1:
            return 0
        else:
            return count2-count1+1
```

#### Solution 6 (Java)

- **Submitted:** 2026-01-29 22:57:59
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int countFreq(vector<int>& nums, int target) {
        // code here
int n = nums.size();
int start =0 , end = n-1 , first=-1 , last =-1;
  int mid = start + (end-start)/2;
    while (start<=end) {
        if (nums[mid]==target) {
            first=mid;
            end=mid-1;
        }
        else if (nums[mid]>target)
            end=mid-1;
        else
            start=mid+1;
        mid = start+(end-start)/2;
    }
     start =0 , end= n-1 ;
     mid = start + (end-start)/2;
    while (start<=end) {
        if (nums[mid]==target) {
            last=mid;
            start=mid+1;
        }
        else if (nums[mid]>target)
            end=mid-1;
        else
            start=mid+1;
        mid= start+(end-start)/2;
    }
    if(first==-1&& last==-1)
    return 0;
    else
    return last-first+1;
    }
};
```

#### Solution 7 (Java)

- **Submitted:** 2025-12-26 09:27:45
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
  public:
    int countFreq(vector<int>& arr, int target) {
        // code here
        int count  = 0;
        int i;
      for(i=0 ; i<arr.size() ; i++){
          if(arr[i]==target)
          count++;
      }
      return count;
    
    }
};
```

*Generated on: 12/25/2026, 10:25:20 AM*