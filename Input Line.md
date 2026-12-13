## 01. Input Line

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/input-a-line/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given an input string s that may contain multiple words separated by spaces, read the entire line of input and print it as it is.Examples :Input: s = "hello world"

#### Examples

##### Example 1

- **Output:**
```text
Welcome to GeeksForGeeksExplanation: The full line contains words separated by single spaces. The complete line is read without truncating at spaces and printed.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-13 08:59:28
- **Status:** Correct
- **Marks:** 2

```java
import java.io.*;
import java.util.*;

class GFG {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String s;

        // code here
        s = br.readLine();

        System.out.println(s);
    }
}
```

*Generated on: 12/13/2026, 9:13:58 AM*