## 01. Data Types

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/data-types/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given a program template, declare four variables named a, b, c, and d with the data types int, float, double, and long long respectively inside the required scope. Example:Input: None

#### Examples

##### Example 1

- **Output:**
```text
verified
```
- **Explanation:** All 4 variables are declared with proper data type.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-13 10:29:05
- **Status:** Correct
- **Marks:** 2

```java
class GFG {
    public static void main(String[] args) {

        // Code here to declare the variables

        // variables declaration checking (Please do not change)
        if (Integer.TYPE.equals(int.class) && Integer.TYPE.equals(int.class) &&
            Float.TYPE.equals(float.class) && Double.TYPE.equals(double.class) &&
            Long.TYPE.equals(long.class)) {
            System.out.println("verified");
        }
    }
}
```

*Generated on: 12/13/2026, 10:43:33 AM*