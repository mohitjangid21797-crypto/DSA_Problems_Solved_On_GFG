## 01. Allocate Minimum Pages

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1)

### Problem Description

**Task:** Given an array arr[] of integers, where each element arr[i] represents the number of pages in the i-th book. You also have an integer k representing the number of students. The task is to allocate books to each student such that:Each student receives atleast one book.Each student is assigned a contiguous sequence of books.No book is assigned to more than one student.All books must be allocated.The objective is to minimize the maximum number of pages assigned to any student. In other words, out of all possible allocations, find the arrangement where the student who receives the most pages still has the smallest possible maximum. If it is not possible to allocate books to all students, return -1;Examples:Input: arr[] = [12, 34, 67, 90], k = 2

#### Examples

##### Example 1

- **Output:**
```text
113
```
- **Explanation:** Allocation can be done in following ways: = > [12] and [34, 67, 90] Maximum Pages = 191 = > [12, 34] and [67, 90] Maximum Pages = 157 = > [12, 34, 67] and [90] Maximum Pages = 113.The third combination has the minimum pages assigned to a student which is 113.Input: arr[] = [15, 17, 20], k = 5Output: -1Explanation: Since there are more students than total books, it's impossible to allocate a book to each student.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O( n × log(sum(arr)))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-06-06 18:06:39
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int findPages(vector<int> &arr, int k) {
        int start  = INT_MIN , end = 0 , mid , n = arr.size() , ans = 0;
        for(int i = 0 ; i<n ; i++)
        {
            end+=arr[i];
        }
        for(int  i = 0 ; i<n ; i++)
        {
            if(arr[i]>start)
            start = arr[i];
        }
        if(n<k)
        return -1;
        while(start<=end)
        {
            mid = start + (end-start)/2;
            int student = 1 , pages = 0;
            for(int i = 0 ; i<n ; i++)
            {
                pages+=arr[i];
                if(pages>mid)
                {
                    pages = arr[i];
                    student+=1;
                }
            }
            if(student<=k)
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

#### Solution 2 (Java)

- **Submitted:** 2026-04-19 11:28:31
- **Status:** Correct
- **Marks:** 0

```java
class Solution:
    def findPages(self, arr, k):
        start = max(arr)
        end = sum(arr)
        n = len(arr)
        ans = -1
        if n<k:
            return -1
        while start<=end:
            mid = int(start + (end-start)/2)
            pages = 0
            student = 1
            for i in range(0  , len(arr)):
                pages = int(pages+arr[i])
                if pages>mid:
                    pages=arr[i]
                    student = int(student+1)
            if student>k:
                start = int(mid+1)
            else:
                ans = mid
                end = int(mid-1)
        return ans
```

#### Solution 3 (Java)

- **Submitted:** 2026-04-16 09:37:37
- **Status:** Correct
- **Marks:** 4

```java
class Solution:
    def findPages(self, arr, k):
        n = len(arr)
        if n<k:
            return -1
        ans = 0
        start = max(arr)
        end = sum(arr)
        while start<=end:
            mid = int(start + (end-start)/2)
            page = 0
            count = 1
            for i in range(0 , n):
                page = int(page + arr[i])
                if page>mid:
                    page = arr[i]
                    count = int(count+1)
            if count<=k:
                ans = mid
                end = int(mid-1)
            else:
                start = int(mid+1)
        return ans
```

*Generated on: 12/26/2026, 8:31:11 AM*