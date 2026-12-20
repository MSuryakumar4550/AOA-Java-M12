
# EX 2D – Pattern Matching using Naive Approach

## DATE:
20/12/2026

## AIM:
To write a Java program to find all occurrences of a given pattern in a text string using the Naive Pattern Matching Approach. The program compares the pattern with every possible position in the text and prints the starting indices where the pattern is found.

## Algorithm
1. Start the program and read the text string and pattern string.
2. Find the lengths of the text and pattern.
3. Traverse the text from index 0 to n-m using a for loop.
4. Compare the pattern characters with the corresponding text characters. If all characters match, print the starting index of the pattern.
5. Repeat until all possible positions are checked and stop the program.

## Program:
```java
/*
Program to implement Pattern Matching using Naive Approach
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String text = sc.nextLine();
        String pattern = sc.nextLine();

        int n = text.length();
        int m = pattern.length();

        boolean found = false;

        for (int i = 0; i <= n - m; i++) {

            int j;

            for (j = 0; j < m; j++) {

                if (text.charAt(i + j) != pattern.charAt(j)) {
                    break;
                }
            }

            if (j == m) {
                System.out.println("Pattern found at index " + i);
                found = true;
            }
        }

        if (!found) {
            System.out.println("Pattern not found");
        }

        sc.close();
    }
}
```

## Output:

```text
Input:
THIS IS A TEST TEXT
TEST

Output:
Pattern found at index 10
```

```text
Input:
AABAACAADAABAABA
AABA

Output:
Pattern found at index 0
Pattern found at index 9
Pattern found at index 12
```

## Result:
The Java program was successfully executed to find all occurrences of the given pattern in the text using the Naive Pattern Matching Approach, and the expected output was verified.
