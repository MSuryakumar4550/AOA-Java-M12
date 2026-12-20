
# EX 2B – Jump Game using Greedy Algorithm

## DATE:
20/12/2026

## AIM:
To write a Java program to find the minimum number of jumps required to reach the last index of a given array using the Greedy Algorithm. Each element represents the maximum number of steps that can be jumped forward from that position. If reaching the last index is not possible, return -1.

## Algorithm
1. Start the program and read the size and elements of the array.
2. Initialize variables `jumps`, `currentEnd`, and `farthest` to 0.
3. Traverse the array and update `farthest` to find the maximum reachable index.
4. If the current index reaches `currentEnd`, increment the number of jumps and update `currentEnd`. If the current index cannot move further, return -1.
5. Print the minimum number of jumps required to reach the last index and stop the program.

## Program:
```java
/*
Program to find Minimum Jumps using Greedy Algorithm
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    public static int minJumps(int[] nums) {

        int n = nums.length;

        if (n <= 1) {
            return 0;
        }

        int jumps = 0;
        int currentEnd = 0;
        int farthest = 0;

        for (int i = 0; i < n - 1; i++) {

            farthest = Math.max(farthest, i + nums[i]);

            if (i == currentEnd) {

                if (farthest == currentEnd) {
                    return -1;
                }

                jumps++;
                currentEnd = farthest;

                if (currentEnd >= n - 1) {
                    return jumps;
                }
            }
        }

        return -1;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] nums = new int[n];

        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }

        System.out.println(minJumps(nums));

        sc.close();
    }
}
```

## Output:
```text
Input:
5
2 3 1 1 4

Output:
2
```

```text
Input:
5
3 2 1 0 4

Output:
-1
```

## Result:
The Java program was successfully executed to find the minimum number of jumps required to reach the last index using the Greedy Algorithm, and the expected output was verified.
