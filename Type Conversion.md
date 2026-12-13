## 01. Type Conversion

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/type-conversion--151956/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given a double value d, typecast it to an integer value and print it.Example:Input: d = 10.23

#### Examples

##### Example 1

- **Output:**
```text
19Explanation: The integer value of 19.1 is 19.
```
- **Explanation:** The integer value of 10.23 is 10.Input: d = 19.1

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-13 10:31:56
- **Status:** Correct
- **Marks:** 1

```java
import java.io.*;
import java.util.*;

class GFG {
    public static void main(String args[]) {
        Scanner sc = new Scanner(System.in);
        double d = sc.nextDouble();

        // code here
        int x = (int)d;
        System.out.println(x);
    }
}
```

*Generated on: 12/13/2026, 10:46:23 AM*