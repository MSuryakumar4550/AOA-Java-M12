
# EX 2E – Longest Palindromic Substring using Manacher's Algorithm

## DATE:
20/12/2026

## AIM:
To write a Java program to find the longest palindromic substring in a given string using Manacher's Algorithm.

## Algorithm
1. Read the input string from the user.
2. Transform the string by inserting special separator characters between characters to handle both odd-length and even-length palindromes uniformly.
3. Create an array to store the palindrome radius at each position and initialize the centre and right boundary.
4. For each position, use the mirror position to optimize expansion, then expand around the current position while the characters match.
5. Update the centre and right boundary whenever a longer palindrome is found, and finally extract and display the longest palindromic substring.

## Program:
```java
/*
Program to find the Longest Palindromic Substring using Manacher's Algorithm
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    public static String longestPalindrome(String s) {
        if (s == null || s.length() == 0) {
            return "";
        }

        StringBuilder transformed = new StringBuilder("^");

        for (int i = 0; i < s.length(); i++) {
            transformed.append("#");
            transformed.append(s.charAt(i));
        }

        transformed.append("#$");

        String t = transformed.toString();
        int n = t.length();

        int[] p = new int[n];

        int center = 0;
        int right = 0;

        int maxLength = 0;
        int centerIndex = 0;

        for (int i = 1; i < n - 1; i++) {

            int mirror = 2 * center - i;

            if (i < right) {
                p[i] = Math.min(right - i, p[mirror]);
            }

            while (t.charAt(i + 1 + p[i]) ==
                   t.charAt(i - 1 - p[i])) {
                p[i]++;
            }

            if (i + p[i] > right) {
                center = i;
                right = i + p[i];
            }

            if (p[i] > maxLength) {
                maxLength = p[i];
                centerIndex = i;
            }
        }

        int start = (centerIndex - maxLength) / 2;

        return s.substring(start, start + maxLength);
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a string: ");
        String s = sc.nextLine();

        String result = longestPalindrome(s);

        System.out.println("Longest Palindromic Substring: " + result);

        sc.close();
    }
}
```

## Output:
```text
Input:
babad

Output:
Longest Palindromic Substring: bab
```

Another Example:
```text
Input:
cbbd

Output:
Longest Palindromic Substring: bb
```

## Result:
The Java program was successfully executed using Manacher's Algorithm to find the longest palindromic substring, and the expected output was verified.
