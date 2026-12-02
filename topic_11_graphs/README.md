# Graphs

**Announcements 30 Nov 2026**
1. Matrix multiplication runtime
    1. <https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf>
    1. <https://news.ycombinator.com/item?id=50637220>
    1. <https://scottaaronson.blog/?p=10379>

1. Quiz Wednesday on matrix multiplication:
    1. Notes packet at: <https://github.com/mikeizbicki/quiz/blob/master/quiz_python_in_shell/topic06_matrices.pdf>
    1. 2 points/problem.

<img src=img/graphs.jpg width=400px/>

Graphs are one of the key unifying concepts in computer science.
Many problems can be solved by:
1. convert the problem into the language of graphs, and then
2. use an appropriate graph algorithm.

For example:
1. Most [GOFAI](https://en.wikipedia.org/wiki/GOFAI) (Good Old Fashioned Artificial Intelliigence) problems fit this pattern.
    Even in the age of ChatGPT, most "AI" problems are GOFAI problems.
1. Many of the classic SWE (SoftWare Engineer) leetcode interview questions fit this pattern.

    Idea of the problems:
    1. Convert the problem into a graph
    1. Run standard graph algorithm on that graph

    The other common patterns are:
    1. first sort the data with a clever key
    1. divide and conquer (binary search, merge sort --- recursion, runtime with master theorem)
    1. dynamic programming (recursion with memoization)

    If you go on to take CSCI148 Graph Algorithms with Prof Sarah Cannon,
    you'll cover these concepts in great detail.

Key vocabulary:
1. node
1. edge
1. weight
1. label
1. directed/undirected
1. path
1. cycle
1. acyclic
1. shortest path
1. shortest path tree

We will cover three graph algorithms in this class.
Remarkably, they have essentially the same pseudocode,
but by swapping which data structure we use,
we get different algorithms.

| Algorithm | ADT (Data Structure) | Run Time ($V$ = vertices, $E$ = edges) |
| --------- | -------------- | -------- |
| Depth First Search (DFS) | Stack (list/deque) | $O(V + E)$ |
| Breadth First Search (BFS) | Queue (deque) | $O(V + E)$ |
| Dijkstra's Algorithm (shortest path) | Priority Queue (heap) | $O( (V + E) \log V)$ |

Textbook reference: [chapter 8](https://runestone.academy/runestone/books/published/pythonds/Graphs/toctree.html)

Applications of Dijkstra's algorithm:
1. [Google Maps](https://www.google.com/maps/@39.0188644,125.7397457,13555m/data=!3m1!1e3?hl=en)
1. <https://expedia.com> - [Delta Airlines flight graph](https://bpb-us-e1.wpmucdn.com/blogs.cornell.edu/dist/a/1688/files/2015/09/DeltaUS-Route-map-24mtlxy.png)
1. [Internet routing](https://en.wikipedia.org/wiki/Open_Shortest_Path_First) - <https://www.submarinecablemap.com/>
1. [videogame pathfinding](https://www.jdxdev.com/blog/wp-content/uploads/2021/03/astar_path-1024x578.png) - [chess](https://i.pinimg.com/736x/91/c8/f1/91c8f11db855b9838066191020bbc668.jpg) - [tic tac toe](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRcmZIcJrH5Wb_P4RJZfy-v47mt5JkOlufscE4Zt6EJKnj6i_MtTVYFxy2F&s=10)
1. [6 Degrees of Kevin Bacon](https://blogs.ams.org/mathgradblog/2013/11/22/degrees-kevin-bacon/) - [graph image](https://www.readingeagle.com/wp-content/uploads/migration/2014/03/b438966aea73342155c6954f69865263.jpg?w=640)
1. [Catching criminals](https://www.researchgate.net/profile/Joseph-Olusina-2/publication/335387366_Journey_to_Crime_Using_Dijkstra%27s_Algorithm/links/5f045b90a6fdcc4ca452fdeb/Journey-to-Crime-Using-Dijkstras-Algorithm.pdf) - [Mexican Cartel Social Network Graph](https://www.bakerinstitute.org/sites/default/files/2023-10/USMX-CN-101723-Figure01.png)

## Lab

<!--
See instructions in [lab-deploying.md](lab-deploying.md)
-->
TBA

### Homework

Follow the instructions at <https://github.com/mikeizbicki/risk>

Code walkthrough video: <https://youtu.be/pnts50_8680>
