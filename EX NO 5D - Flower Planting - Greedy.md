
# EX 5D Flower Planting.
## DATE: 10.12.26
## AIM:
To write a Java program to for given constraints.
You are given n gardens, labelled from 1 to n.

You also have a list called paths, where each element paths[i] = [xi, yi] represents a bidirectional road connectingthe  garden xi and garden yi.

You want to plant one flower in each garden, and there are exactly 4 types of flowers labelled as 1, 2, 3, and 4.

Your goal is to plant flowers such that:

No two connected gardens (i.e., connected via a path) have the same flower type.

Return any valid flower assignment as an array where:

answer[i] is the flower type planted in the (i+1) ᵗʰ garden

It is guaranteed that:

No garden is connected to more than 3 other gardens

A valid flower assignment always exists

<img width="177" height="292" alt="image" src="https://github.com/user-attachments/assets/36aa40cb-1cdd-4746-b1a6-fc51ce6e96aa" />

## Algorithm
1. Start the program and read the number of gardens n and paths between gardens.
2. Create an adjacency list to represent the connections between gardens.
3. Initialize an array flowers with zeros to store the flower types assigned to each garden.
4. Traverse each garden and check the flower types assigned to its neighboring gardens. Assign the first available flower type from 1 to 4.
5. Display the assigned flower types for all gardens and stop the program.   

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R
Register Number:  212224040325
*/


import java.util.*;

public class GardenFlowerPlanner {

    public static int[] assignFlowers(int n, int[][] paths) {

        List<List<Integer>> adj = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        for (int[] path : paths) {
            int u = path[0] - 1;
            int v = path[1] - 1;

            adj.get(u).add(v);
            adj.get(v).add(u);
        }

        int[] flowers = new int[n];

        for (int i = 0; i < n; i++) {

            boolean[] used = new boolean[5];

            for (int neighbor : adj.get(i)) {
                used[flowers[neighbor]] = true;
            }

            for (int f = 1; f <= 4; f++) {
                if (!used[f]) {
                    flowers[i] = f;
                    break;
                }
            }
        }

        return flowers;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int m = sc.nextInt();

        int[][] paths = new int[m][2];

        for (int i = 0; i < m; i++) {
            paths[i][0] = sc.nextInt();
            paths[i][1] = sc.nextInt();
        }

        int[] result = assignFlowers(n, paths);

        for (int flower : result) {
            System.out.print(flower + " ");
        }

        System.out.println();
        sc.close();
    }
}

```

## Output:
<img width="426" height="482" alt="image" src="https://github.com/user-attachments/assets/43a8be07-bfbf-42d7-9944-2d3e895f1d5a" />



## Result:
The program successfully implemented and the expected output is verified.
