## Welcome to the DWGraph_Ex3 wiki!

This project is the fourth and last of the projects we have dealt with and built graphs.
We started with simple graphs and in each project we progressed to complex graphs to a weighted directed graph.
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
In the GraphAlgo class we created the graph that is made up of the vertices and edges, and the connections between them that we created in the other classes and used them in that class.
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
In Python (in this project), in Java, and in Networkx (we used this directory, 
which someone has already built to compare the results of our algorithms with the results of the library)

- We have attached the tests to each of them which can be seen that below each graph diagram there is a data table of the runtimes of the algorithms.

## Comparative results:

The tests were run on a systemwith the following specs:

<img src="https://scontent.ftlv1-1.fna.fbcdn.net/v/t1.0-9/138734389_4256069417743400_8178921197062199123_n.jpg?_nc_cat=107&ccb=2&_nc_sid=730e14&_nc_ohc=f8d-dbG2TnQAX_pzU89&_nc_ht=scontent.ftlv1-1.fna&oh=b54cc5a7ad8d371d04b667b8f04e4bf3&oe=6023E6E0" width="520" height="320">



### Java
<img src="https://scontent.ftlv1-1.fna.fbcdn.net/v/t1.0-9/138398538_4256043114412697_196483155632851615_o.jpg?_nc_cat=106&ccb=2&_nc_sid=730e14&_nc_ohc=5Odt5lLN8W8AX9qchSP&_nc_ht=scontent.ftlv1-1.fna&oh=727fe83d825d3cb101c13a421bc4e62d&oe=60249738" width="700" height="400">



### Python:

 <img src="https://scontent.ftlv5-1.fna.fbcdn.net/v/t1.0-9/138187228_4252865394730469_1967892766406936052_o.jpg?_nc_cat=106&ccb=2&_nc_sid=730e14&_nc_ohc=9wwfPHYsHyAAX9m4mzc&_nc_ht=scontent.ftlv5-1.fna&oh=7d2365c26a1df9b9842fc509482e7d3a&oe=6024561B" width="700" height="400">

### Networkx:

<img src="https://scontent.ftlv5-1.fna.fbcdn.net/v/t1.0-9/138064004_4252865398063802_2532825376174938053_o.jpg?_nc_cat=102&ccb=2&_nc_sid=730e14&_nc_ohc=OFvK8R_XqHkAX_0E6X5&_nc_ht=scontent.ftlv5-1.fna&oh=d7e8e65513d636759f3e5f4b8dffa8a5&oe=60239655" width="700" height="400">

## comparision of run times:

<img src="https://scontent.ftlv1-1.fna.fbcdn.net/v/t1.0-9/138936802_4258056437544698_3249527797592635263_o.jpg?_nc_cat=100&ccb=2&_nc_sid=730e14&_nc_ohc=jZQrM8QbzQ0AX9ZB_I9&_nc_ht=scontent.ftlv1-1.fna&oh=7067a0c313a93eabd7c4e0a5c415ecd4&oe=60271BED
" width="800" height="500">

<img src="https://scontent.ftlv1-1.fna.fbcdn.net/v/t1.0-9/138605545_4258055574211451_6165853594396538461_o.jpg?_nc_cat=107&ccb=2&_nc_sid=730e14&_nc_ohc=B2bgZnj1fw0AX_yf6XY&_nc_ht=scontent.ftlv1-1.fna&oh=45eb7dc7bf36b9feed978d2548e505aa&oe=6026C438" width="700" height="150">



