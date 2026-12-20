## 01. Trailing Zeroes in Factorial

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/trailing-zeroes-in-factorial5134/1)

### Problem Description

**Task:** For an integer n, find the number of trailing zeroes in n!.Examples :Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** 4! = 24 so the number of trailing zero is 0.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (Java)

- **Submitted:** 2026-12-20 15:23:44
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public static int trailingZeroes(int n) {
        // code here
        int count = 0;
        while(n>=5){
            count+=n/5;
            n/=5;
        }
        return count;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-08-20 10:37:10
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int trailingZeroes(int n) {
        int count = 0;
        while(n>=5){
                    n = n/5;
                    count +=n;
                    }
        return count;
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-06-03 17:34:32
- **Status:** Correct
- **Marks:** 0

```java
// User function Template for C++
class Solution {
  public:
  int countZeroes(int num)
  {
      int ans = 0;
      while(num>=5)
      {
          ans+=num/5;
          num/=5;
      }
      return ans;
  }
    int trailingZeroes(int n) {
        int hx = countZeroes(n);
        return hx;
    }
};
```

#### Solution 4 (Java)

- **Submitted:** 2025-12-15 21:00:36
- **Status:** Correct
- **Marks:** 2

```java
// User function Template for C++
class Solution {
  public:
    int trailingZeroes(int n) {
        // Write Your Code here
        int n1 = 0;
        while(n>=5){
            n1 = n1+n/5;
            n/=5;
        }
        return n1;
    }
};
```

*Generated on: 12/20/2026, 3:38:10 PM*