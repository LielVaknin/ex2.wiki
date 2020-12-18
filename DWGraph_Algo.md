This class includes in the api package and implements the dw_graph_algorithms interface.
It represents a Directed Weighted Graph Theory algorithms.

* There is 1 field in this class called g which its type is directed_weighted_graph interface.
The class includes a set of operations applicable on the graph g. 

#### DWGraph_Algo methods:

* *Default constructor* - creates a new empty graph.
* *public void init(directed_weighted_graph g)* - This method initializes the graph with the set of algorithms operates on.
* *public directed_weighted_graph getGraph()* -  Returns the underlying graph of which this class works.
* *public directed_weighted_graph copy()* - Computes a deep copy of this weighted graph.
* *public boolean isConnected()* -  Returns true if and only if (iff) there is a valid path from every node to each other node,rturnes true if this graph is connected, false if not.
* *public double shortestPathDist(int src, int dest)* - Returns the length of the shortest path between src to dest,
if there is no such path returns -1, using Dijkstra's algorithm (private method).
* *public List<node_data> shortestPath(int src, int dest)*- Returns the shortest path between src to dest - as an ordered List of nodes:
src --> n1 --> n2 -->...dest, if no such path - returns null.
Using Dijkstra's algorithm (shortestPathDist).
* *public boolean save(String file)* - Saves this directed weighted graph to the given file name - in JSON format using [gson](https://en.wikipedia.org/wiki/Gson) library.
* *public boolean load(String file)* - Loads a graph in JSON format using [gson](https://en.wikipedia.org/wiki/Gson) library to this graph algorithm. If the file was successfully loaded - the underlying graph of this class will be changed (to the loaded one), in case the graph was not loaded the original graph should remain "as is".

#### Private Methods 
* *private void dfsVisit(directed_weighted_graph graph, node_data src)* -
* *private void DFS(node_data src)* - 
* *private void DFS(node_data src)* - 
* *private void dfsVisit(node_data src)* - 
* *private void initFromJson(JsonObject json)* - 
* *private void loadNodes(JsonObject json, directed_weighted_graph newGraph)* - 
* *private void loadEdges(JsonObject json, directed_weighted_graph newGraph)* -