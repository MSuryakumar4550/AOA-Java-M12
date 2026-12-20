
# EX 2A – Assign Cookies using Greedy Algorithm

## DATE:
20/12/2026

## AIM:
To write a Java program to assign cookies to children based on their greed factors using the Greedy Algorithm. Each child can receive at most one cookie, and the goal is to maximize the number of content children.

## Algorithm
1. Start the program and read the number of children and cookies.
2. Read the greed factors of children and the sizes of cookies.
3. Sort both arrays in ascending order.
4. Use two pointers to compare the greed factor and cookie size. If the cookie size is greater than or equal to the child's greed factor, assign the cookie and increment the count. Move to the next cookie in every iteration.
5. Print the maximum number of content children and stop the program.

## Program:
```java
/*
Program to Assign Cookies using Greedy Algorithm
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Arrays;
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] g = new int[n];

        for (int i = 0; i < n; i++) {
            g[i] = sc.nextInt();
        }

        int m = sc.nextInt();
        int[] s = new int[m];

        for (int i = 0; i < m; i++) {
            s[i] = sc.nextInt();
        }

        Arrays.sort(g);
        Arrays.sort(s);

        int i = 0, j = 0;
        int count = 0;

        while (i < n && j < m) {

            if (s[j] >= g[i]) {
                count++;
                i++;
            }

            j++;
        }

        System.out.println(count);

        sc.close();
    }
}
```

## Output:
```text
Input:
3
1 2 3
2
1 1

Output:
1
```

## Result:
The Java program was successfully executed to maximize the number of content children by assigning cookies using the Greedy Algorithm, and the expected output was verified.
