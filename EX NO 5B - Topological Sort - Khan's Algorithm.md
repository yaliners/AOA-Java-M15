
# EX 5B Topological Sort - Khan's Algorithm
## DATE: 10.12.26
## AIM:
To write a Java program to for given constraints.
Problem Description:
A software development team is preparing for a product release. The release consists of multiple tasks, each dependent on other tasks being completed first. You are to determine a valid order in which all tasks can be completed. If it's not possible due to cyclic dependencies, output that the release cannot be scheduled.

Each task is labeled from 0 to n-1. The dependencies are provided in the form of pairs [a, b] which means task a depends on task b.

Implement a program to find a valid task execution order using topological sort.

Input Format:

An integer n — number of tasks.

An integer m — number of dependencies.

m lines follow with two integers a and b — representing a depends on b.

Output Format:

If a valid order exists, print the task numbers in a possible execution order (space-separated).

If not, print "Release cannot be scheduled".

<img width="341" height="363" alt="image" src="https://github.com/user-attachments/assets/f0355541-4f66-49da-bcd3-171a799a7c1f" />

## Algorithm
1. Start the program and read the number of tasks n and dependencies.
2. Create an adjacency list and calculate the indegree of each task.
3. Add all tasks with indegree 0 to a queue.
4. Apply Kahn's Topological Sorting algorithm by removing tasks from the queue, updating the indegrees of dependent tasks, and adding newly available tasks to the queue.
5. If all tasks are processed, display the task order; otherwise, display "Release cannot be scheduled" because a cycle exists. Stop the program.   

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R 
Register Number:  212224040325
*/


import java.util.*;

public class prog {

    public static List<Integer> findTaskOrder(int n, int[][] dependencies) {

        List<List<Integer>> adj = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        int[] indegree = new int[n];

        for (int[] dep : dependencies) {
            int a = dep[0];
            int b = dep[1];

            adj.get(b).add(a);
            indegree[a]++;
        }

        Queue<Integer> queue = new LinkedList<>();

        for (int i = 0; i < n; i++) {
            if (indegree[i] == 0) {
                queue.add(i);
            }
        }

        List<Integer> result = new ArrayList<>();

        while (!queue.isEmpty()) {
            int task = queue.poll();
            result.add(task);

            for (int next : adj.get(task)) {
                indegree[next]--;

                if (indegree[next] == 0) {
                    queue.add(next);
                }
            }
        }

        if (result.size() != n) {
            return null;
        }

        return result;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int m = sc.nextInt();

        int[][] dependencies = new int[m][2];

        for (int i = 0; i < m; i++) {
            dependencies[i][0] = sc.nextInt();
            dependencies[i][1] = sc.nextInt();
        }

        List<Integer> result = findTaskOrder(n, dependencies);

        if (result == null) {
            System.out.println("Release cannot be scheduled");
        } else {
            for (int task : result) {
                System.out.print(task + " ");
            }
        }

        sc.close();
    }
}

```

## Output:

<img width="703" height="554" alt="image" src="https://github.com/user-attachments/assets/7a137c9f-7d28-45b7-bffc-828dbb362713" />


## Result:
The program successfully implemented and the expected output is verified.
