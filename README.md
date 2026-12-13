# Assignment 4 – University/City Information and Navigation System

## Student Information

- **Student Name:** Saman Rafique
- **Roll Number:** F24-0001
- **City:** Jauharabad
- **Course:** Data Structures and Algorithms
- **Assignment Number:** 4
- **Programming Language:** C++

## Project Description

This project is a C++ based University/City Information and Navigation System. It demonstrates different data structures and algorithms used in information management, searching, navigation, and dependency management.

The project uses hashing to store and search location records, a Binary Search Tree (BST) to organize numerical keys, graphs to represent city locations and roads, Dijkstra's algorithm to find shortest paths, and topological sorting to manage task dependencies.

## Personalized Parameters

The following parameters are calculated using roll number F24-0001.

| Parameter | Value |
|---|---:|
| RR | 01 |
| T | 0 |
| U | 1 |
| Hash Table Size (m) | 12 |
| Graph Starting Vertex | 1 |
| Graph Destination Vertex | 4 |

### Calculations

**1. Hash Table Size**

m = 11 + (RR mod 5)

m = 11 + (1 mod 5) = 12

**2. BST Keys**

Formula:

key_i = (RR + 13 × i) mod 100

Generated keys:

`1, 14, 27, 40, 53, 66, 79, 92, 5, 18`

**3. Graph Starting Vertex**

Start = RR mod 7 = 1

**4. Graph Destination Vertex**

Destination = (RR + 3) mod 7 = 4

## Implemented Components

### 1. Hash Table – Chaining

The first part implements hashing using separate chaining.

Features:
- Inserts 10 location records.
- Uses the personalized hash function.
- Handles collisions using linked lists.
- Displays the complete hash table.
- Searches for an existing location.
- Searches for a missing location.
- Deletes a location record.
- Calculates the load factor after deletion.

Hash function:

`h(key) = (ASCII Sum(key) + RR) mod m`

### 2. Hash Table – Linear Probing

The second part implements hashing using linear probing.

Features:
- Inserts all 10 location records.
- Handles collisions using linear probing.
- Displays the hash table.
- Counts total insertion collisions.

### 3. Binary Search Tree (BST)

The third component implements a Binary Search Tree.

Features:
- Generates 10 personalized keys.
- Inserts keys in the required order.
- Displays the BST structure.
- Performs Inorder, Preorder and Postorder traversals.
- Calculates tree height.
- Finds the smallest and largest values.
- Searches for a generated key.
- Deletes the root node using the inorder successor.
- Displays the updated BST.

### 4. Graph, BFS and DFS

The fourth component implements a weighted, undirected graph using an adjacency list.

Seven locations are included:

| Vertex | Location |
|---|---|
| 0 | DHQ Hospital |
| 1 | Jauharabad Bus Station |
| 2 | Punjab College |
| 3 | Model Bazaar |
| 4 | D Park |
| 5 | Muhammad Hospital |
| 6 | Government Technical Model High School |

Features:
- Represents seven city locations.
- Includes 10 road connections.
- Takes road distances as input.
- Displays the adjacency list.
- Implements Breadth First Search (BFS).
- Implements Depth First Search (DFS).

### 5. Dijkstra's Algorithm

This component finds the shortest route between two locations.

Features:
- Uses an adjacency-list graph.
- Implements a binary Min-Heap.
- Calculates shortest distances.
- Reconstructs the shortest path.
- Displays the total route distance.

Starting Vertex: 1

Destination Vertex: 4

### 6. Topological Sorting and Cycle Detection

The final component demonstrates dependency management using a directed graph.

It includes six academic courses:

- Programming Fundamentals
- Object-Oriented Programming
- Data Structures
- Algorithms
- Database Systems
- Software Engineering

Features:
- Creates a directed dependency graph.
- Calculates indegrees.
- Implements Kahn's Algorithm.
- Uses an array-based queue.
- Displays a valid topological ordering.
- Adds a reverse dependency edge.
- Detects cycles when a complete topological ordering is not possible.

## Technologies Used

- C++
- Data Structures
- Algorithms
- Visual Studio Code
- Git and GitHub

## How to Compile and Run

### Using g++

Compile the program:

```bash
g++ -std=c++11 Assignment4.cpp -o Assignment4
```

Run on Windows:

```bash
Assignment4.exe
```

Run on Linux:

```bash
./Assignment4
```

### Using Visual Studio Code

1. Open the Assignment 4 project folder.
2. Open the C++ source file.
3. Open the integrated terminal.
4. Compile the program using g++.
5. Run the generated executable.
6. Enter the required road distances when prompted.

**Important:** Enter verified Google Maps road distances in kilometres, using the same travel mode for all connections.

## Project Folder Structure

```text
DSA-Assignment-4-F24-0001/
|
|-- README.md
|
|-- Source_Code/
|   |-- Assignment4.cpp
|
|-- Screenshots/
|   |-- Hashing_Chaining/
|   |-- Linear_Probing/
|   |-- Binary_Search_Tree/
|   |-- Graph_BFS_DFS/
|   |-- Dijkstra/
|   |-- Topological_Sorting/
|
|-- Report/
    |-- Assignment4_Report.pdf
```

## Conclusion

This project demonstrates the practical implementation of important Data Structures and Algorithms concepts using C++. It explains how hashing, trees, graphs, searching, shortest-path algorithms and topological sorting can be used in real-world information and navigation systems.

## Submission Checklist

- [ ] Complete C++ source code uploaded.
- [ ] README.md uploaded.
- [ ] Original execution screenshots included.
- [ ] Hashing screenshots included.
- [ ] BST diagram drawn by hand.
- [ ] Graph and Google Maps evidence included.
- [ ] Dijkstra heap states included.
- [ ] Topological sorting and cycle detection screenshots included.
- [ ] Reflection completed.
- [ ] Final report PDF uploaded.
- [ ] GitHub repository link included in the report.
