
# EX 1C – Job Sequencing using Greedy Approach

## DATE:
20/12/2026

## AIM:
To write a Java program to schedule jobs using the Greedy Approach to maximize the total profit while completing the maximum number of jobs within their deadlines. Each job takes one unit of time and has a unique job ID, deadline, and profit.

## Algorithm
1. Start the program and read the number of jobs, job IDs, deadlines, and profits.
2. Sort all jobs in descending order of profit.
3. Find the maximum deadline and create an array of available time slots.
4. Assign each job to the latest available time slot before or on its deadline. If a slot is available, schedule the job and update the total profit and job count.
5. Display the scheduled jobs, maximum number of jobs completed, and total profit. Stop the program.

## Program:
```java
/*
Program to implement Job Sequencing using Greedy Approach
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.*;

public class Main {

    static class Job {
        int id, deadline, profit;

        Job(int id, int deadline, int profit) {
            this.id = id;
            this.deadline = deadline;
            this.profit = profit;
        }
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        Job[] jobs = new Job[n];

        for (int i = 0; i < n; i++) {
            int id = sc.nextInt();
            int deadline = sc.nextInt();
            int profit = sc.nextInt();

            jobs[i] = new Job(id, deadline, profit);
        }

        Arrays.sort(jobs, (a, b) -> b.profit - a.profit);

        int maxDeadline = 0;

        for (Job job : jobs) {
            maxDeadline = Math.max(maxDeadline, job.deadline);
        }

        int[] slots = new int[maxDeadline + 1];
        Arrays.fill(slots, -1);

        int count = 0;
        int totalProfit = 0;

        for (Job job : jobs) {

            for (int j = job.deadline; j > 0; j--) {

                if (slots[j] == -1) {
                    slots[j] = job.id;
                    count++;
                    totalProfit += job.profit;
                    break;
                }
            }
        }

        System.out.print("Scheduled Jobs: ");

        for (int i = 1; i <= maxDeadline; i++) {
            if (slots[i] != -1) {
                System.out.print(slots[i] + " ");
            }
        }

        System.out.println();
        System.out.println("Maximum Jobs: " + count);
        System.out.println("Total Profit: " + totalProfit);

        sc.close();
    }
}
```

## Output:
```text
Input:
4
1 4 20
2 1 10
3 1 40
4 1 30

Output:
Scheduled Jobs: 3 1
Maximum Jobs: 2
Total Profit: 60
```

## Result:
The Java program was successfully executed to schedule jobs using the Greedy Approach, maximizing the total profit while completing the maximum number of jobs within their deadlines. The expected output was verified.
