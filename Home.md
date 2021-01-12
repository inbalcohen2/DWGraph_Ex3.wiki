## Welcome to the DWGraph_Ex3 wiki!

This project is the fourth and last of the projects we have dealt with and built graphs.
We started with simple graphs and in each project we progressed to complex graphs to a weighted directed graph,
We created a system of building the graph, creating the node vertices and even in the previous project it was divided into two parts,
 the first building the graph and the second building a game.

The other three projects were written in the Java programming language, while this project was in the Python programming language.
We made a parallel between the first part of the previous project which dealt with a directed and weighted graph, 
between this project only in different programming languages.
We learned the differences in writing the functions, algorithms and building the whole graph system.

### This project has started sending parts:
1) Graph class implementation:
We used the GraphInterface definition to implement the DiGraph class.
In addition, we created 2 more departments:
- nodeData: In this class we have implemented operations at a node (vertex) in a weighted graph (directional) .id, location, weight, tag of each vertex.
- edgeData In this class we performed operations on the edges of the graph.
 Each edge consists of 2 nodes - src and dest and each edgee has a weight.

2) We implemented the GraphAlgo class that inherits from the class (the abstract (GraphAlgoInterface).
In the GraphAlgo class we created the graph that is made up of the vertices and ribs, and the connections between them that we created in the other classes and used them in that class.
And more, in this department we created:
### we used 2 algorithms:
- Tarajan algorithm: In order to find the binding elements in a graph, or of a certain vertex and return its list of binding elements in the -connected_component function, or to return all the binding elements in the graph in the -connected_components function.
- Dijkstra algorithm - to find the shortest route in the graph, and to return the list of sides in the shortest route in the graph.
 In method: shortestpath

For these two parts we created test classes - through UnitTesting,:
- TestDiGraph
- TestAlgoGraph

3) In this section we compared the code we wrote against parallel solutions in the previous project,
We made the comparison as follows:
Correctness test - on the same test files the same json files,
Comparative test of runtime on the same scenarios - with an emphasis on the algorithms.
We have attached graphs of the results - runtimes of the algorithms
In Python (in this project), in Java, and in Networkx (we used this directory, which someone has already built to compare the results of our algorithms with the results of the library)

- We have attached the tests to each of them which can be seen that below each graph diagram there is a data table of the runtimes of the algorithms.
 In addition, we also included a comprehensive comparative test of Python, Java and Networkx on the graphs.


