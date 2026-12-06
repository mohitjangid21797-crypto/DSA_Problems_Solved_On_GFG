## 01. Print With Space

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-with-space/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given two strings a and b, print them on the same line with a single space between them. Print a newline after the output.

#### Examples

##### Example 1

- **Input:**
```text
a = "Hello", b = "World"
```
- **Output:**
```text
Hello World
```
- **Explanation:** a and b are printed in a single line and a space separates them.

##### Example 2

- **Input:**
```text
a = "Geeks", b = "for"
```
- **Output:**
```text
Geeks for
```
- **Explanation:** a and b are printed in a single line and a space separates them.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 20:32:48
- **Status:** Correct
- **Marks:** 1

```java
import java.util.Scanner;

class GFG {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String a = sc.next();
        String b = sc.next();

        // code here
        System.out.println(a + " " + b);
    }
}
```

*Generated on: 12/6/2026, 8:47:21 PM*