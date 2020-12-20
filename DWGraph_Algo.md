This class includes in the api package and implements the dw_graph_algorithms interface.<br />
It represents a Directed Weighted Graph Theory algorithms.

* There is 1 field in this class called g which its type is directed_weighted_graph interface.
The class includes a set of operations applicable on the graph g. 

#### DWGraph_Algo methods:

* *void init(directed_weighted_graph g)* - This method initializes the graph with the set of algorithms operates on.
* *directed_weighted_graph getGraph()* - Returns the underlying graph of which this class works.
* *directed_weighted_graph copy()* - Performs a deep copy of this directed weighted graph.
* *boolean isConnected()* - Returns true if and only if (iff) there is a valid path from every node to each other node (strongly connected) using [DFS algorithm](https://en.wikipedia.org/wiki/Depth-first_search).
* *double shortestPathDist(int src, int dest)* - Returns the length of the shortest path between src to dest, if there is no such path --> returns -1, using [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).
* *List<node_data> shortestPath(int src, int dest)* - Returns the shortest path between src to dest - as an ordered List of nodes: src --> n1 --> n2 -->...dest, if no such path --> returns null. Using [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) (shortestPathDist method).
* *boolean save(String file)* - Saves this directed weighted graph to the given file name - in JSON format using [gson](https://en.wikipedia.org/wiki/Gson) library.
* *boolean load(String file)* - Loads a graph in JSON format using [gson](https://en.wikipedia.org/wiki/Gson) library to this graph algorithm. If the file was successfully loaded - the underlying graph of this class will be changed (to the loaded one), in case the graph was not loaded the original graph should remain "as is".