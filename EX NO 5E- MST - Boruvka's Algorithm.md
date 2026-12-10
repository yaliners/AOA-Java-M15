
# EX 5E Minimum Spanning Tree -Boruvka's Algorithm
## DATE: 10.12.26
## AIM:
To write a Java program to for given constraints.
Boruvka's Algorithm - Minimum Spanning Tree

Find the MST using Boruvka's Algorithm for a weighted undirected graph.
<img width="292" height="235" alt="image" src="https://github.com/user-attachments/assets/06246b27-37a9-40a8-bd7a-37a1d5187cd1" />

## Algorithm
1. Start the program and read the number of vertices V, edges E, and their weights.
2. Initialize the parent array so that each vertex belongs to its own component.
3. Find the cheapest outgoing edge for every component by comparing the weights of available edges.
4. Add the selected cheapest edges to the MST using Union-Find operations and merge the connected components. Repeat until only one component remains or no more merging is possible.
5. Display the total weight of the Minimum Spanning Tree and stop the program.  

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R
Register Number:  212224040325
*/


import java.util.*;

public class BoruvkaMST {

    static int[] parent;

    static int find(int i) {
        if (parent[i] != i)
            parent[i] = find(parent[i]);
        return parent[i];
    }

    static void union(int x, int y) {
        parent[find(x)] = find(y);
    }

    static int boruvkaMST(int V, List<Edge> edges) {

        parent = new int[V];

        for (int i = 0; i < V; i++) {
            parent[i] = i;
        }

        int components = V;
        int mstWeight = 0;

        while (components > 1) {

            int[] cheapest = new int[V];
            Arrays.fill(cheapest, -1);

            for (int i = 0; i < edges.size(); i++) {

                Edge e = edges.get(i);

                int set1 = find(e.src);
                int set2 = find(e.dest);

                if (set1 != set2) {

                    if (cheapest[set1] == -1 ||
                        edges.get(cheapest[set1]).weight > e.weight) {
                        cheapest[set1] = i;
                    }

                    if (cheapest[set2] == -1 ||
                        edges.get(cheapest[set2]).weight > e.weight) {
                        cheapest[set2] = i;
                    }
                }
            }

            int merged = 0;

            for (int i = 0; i < V; i++) {

                if (cheapest[i] != -1) {

                    Edge e = edges.get(cheapest[i]);

                    int set1 = find(e.src);
                    int set2 = find(e.dest);

                    if (set1 != set2) {

                        System.out.println("Edge: " + e.src + "-" +
                            e.dest + " Weight: " + e.weight);

                        mstWeight += e.weight;
                        union(set1, set2);
                        components--;
                        merged++;
                    }
                }
            }

            if (merged == 0)
                break;
        }

        return mstWeight;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int V = sc.nextInt();
        int E = sc.nextInt();

        List<Edge> edges = new ArrayList<>();

        for (int i = 0; i < E; i++) {
            edges.add(new Edge(sc.nextInt(), sc.nextInt(), sc.nextInt()));
        }

        int totalWeight = boruvkaMST(V, edges);

        System.out.println("Total Weight of MST: " + totalWeight);

        sc.close();
    }
}

class Edge {
    int src, dest, weight;

    Edge(int s, int d, int w) {
        src = s;
        dest = d;
        weight = w;
    }
}

```

## Output:
<img width="653" height="509" alt="image" src="https://github.com/user-attachments/assets/cee79c25-c0d5-4f22-ac53-b66dd7f6f393" />



## Result:
The program successfully implemented and the expected output is verified.
