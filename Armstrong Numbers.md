## 01. Armstrong Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1)

### Problem Description

**Task:** Given a positive integer n, determine whether it is an Armstrong number or not.An Armstrong number is a number where, sum of each digit raised to the power digit count, is equal to the original number.Examples:Input: n = 153

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** 1³ + 5³ + 3³ = 153, which is equal to the original number.

##### Example 2

- **Input:**
```text
n = 1634Output: true
```
- **Output:**
```text
false
```
- **Explanation:** 1³ + 0³ + 0³ = 1, which is not equal to 100.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(d), where d is the number of digits in nAuxiliary Space: O(d)
- **Expected Auxiliary Space Complexity:** O(d)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-20 15:13:35
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int calPower(int n){
        int count= 0;
        while(n!=0){
            count++;
            n/=10;
        }
        return count;
    }
    public boolean checkArmstrong(int n){
        int ans = 0 , x = n;
        while(x!=0){
            int r = x%10;
            x/=10;
            int raiseToPower = Math.powExact(r , calPower(n));
            ans = ans + raiseToPower;
        }
        return ans==n;
    }
    public boolean armstrongNumber(int n) {
        // code here
        if(checkArmstrong(n))
        return true;
        else
        return false;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-06-03 17:19:28
- **Status:** Correct
- **Marks:** 0

```java
// User function Template for C++
class Solution {
  public:
  int countDigits(int x)
  {
      int r , count = 0;
      while(x!=0)
      {
          r = x%10;
          count+=1;
          x/=10;
      }
      return count;
  }
  bool isArmstrong(int num , int power)
  {
      int r , ans = 0  , x = num;
      while(num!=0)
      {
          r = num%10;
          num/=10;
          ans+=pow(r , power);
      }
      if(ans==x)
      return true;
      else
      return false;
  }
    bool armstrongNumber(int n) {
        int digits = countDigits(n);
        bool ans = isArmstrong(n , digits);
        return ans;
        
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-01-04 22:18:28
- **Status:** Correct
- **Marks:** 2

```java
// User function Template for C++
class Solution {
  public:
    bool armstrongNumber(int n) {
        // code here
        int count , r , n1,n2;
        n1 = n;
        n2 = n;
        int ans = 0;
        while(n!=0){
            r=  n%10;
            n/=10;
            count++;
        }
        while(n2!=0){
            r = n2%10;
            n2/=10;
            ans = ans + pow(r , count);
        }
        if(n1==ans)
        return 1;
        else
        return 0;
    }
};
```

*Generated on: 12/20/2026, 3:27:59 PM*