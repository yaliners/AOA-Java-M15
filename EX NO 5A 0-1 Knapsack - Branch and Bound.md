
# EX 5A 0/1 Knapsack Problem - Branch&Bound 
## DATE: 10.12.26
## AIM:
To Write a Java program to solve 0/1 Knapsack problem using Branch and Bound Approach.
You are heading a college entrepreneurship cell that can invest in up to N student‑startups.

For each startup i you know: cost[i]  — the amount (in ₹ lakh) required to join the showcase profit[i] — the estimated profit (in ₹ lakh) you’ll gain if it succeeds You have a total budget of B ₹ lakh. Pick a subset of startups so that the sum of costs ≤ B and the sum of profits is maximised.

Because N can be as large as 50, a plain exhaustive search (2^N) is too slow.

The recommended approach is Branch & Bound with a fractional‑knapsack upper bound (but any algorithm that meets the constraints is accepted). 

Input Format

N

B

cost[1] cost[2] … cost[N]

profit[1] profit[2] … profit[N]

1 ≤ N ≤ 50

1 ≤ B ≤ 1 000 000

1 ≤ cost[i], profit[i] ≤ 10 000 

Output Format

maxProfit


## Algorithm
1. Start the program and read the number of items N, budget B, item costs, and profits.
2. Sort the items in descending order based on their profit-to-cost ratio.
3. Calculate the fractional upper bound to estimate the maximum possible profit within the remaining budget.
4. Use DFS with Branch and Bound to explore two choices: include or exclude the current item. Prune branches that exceed the budget or cannot improve the current best profit.
5. Display the maximum achievable profit and stop the program.  

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R
Register Number: 212224040325 
*/


import java.util.*;

public class StartupShowcaseOptimizer {

    static int N, B;
    static int[] c, p;
    static int best = 0;

    // Fractional upper bound
    static double bound(int idx, int cw, int cv) {

        if (cw >= B)
            return cv;

        double result = cv;
        int remaining = B - cw;

        for (int i = idx; i < N; i++) {
            if (c[i] <= remaining) {
                remaining -= c[i];
                result += p[i];
            } else {
                result += (double) p[i] * remaining / c[i];
                break;
            }
        }

        return result;
    }

    // DFS Branch and Bound
    static void dfs(int idx, int cw, int cv) {

        if (cw > B)
            return;

        if (cv > best)
            best = cv;

        if (idx == N)
            return;

        if (bound(idx, cw, cv) <= best)
            return;

        // Include current item
        dfs(idx + 1, cw + c[idx], cv + p[idx]);

        // Exclude current item
        dfs(idx + 1, cw, cv);
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        N = sc.nextInt();
        B = sc.nextInt();

        int[] cost = new int[N];
        int[] prof = new int[N];

        for (int i = 0; i < N; i++)
            cost[i] = sc.nextInt();

        for (int i = 0; i < N; i++)
            prof[i] = sc.nextInt();

        sc.close();

        Integer[] idx = new Integer[N];
        Arrays.setAll(idx, i -> i);

        Arrays.sort(idx, Comparator.comparingDouble(
            i -> -(double) prof[i] / cost[i]
        ));

        c = new int[N];
        p = new int[N];

        for (int i = 0; i < N; i++) {
            c[i] = cost[idx[i]];
            p[i] = prof[idx[i]];
        }

        dfs(0, 0, 0);

        System.out.println(best);
    }
}

```

## Output:
<img width="369" height="254" alt="image" src="https://github.com/user-attachments/assets/74b5e850-31ca-446a-83fb-c9b6f12bd642" />



## Result:
The program successfully solved 0/1 Knapsack problem using branch & bound and output is verified. 
