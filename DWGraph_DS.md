This class includes in the api package and implements the directed_weighted_graph interface.<br />
It represents a directed weighted graph.

#### Fields in this class: <br />
* *private int MC* (Mode Count) - Counts changes in the graph<br />
* *private int nodeSize* - Represents the number of nodes in the graph.<br />
* *private int edgeSize* - Represents the number of directed edges in the graph.<br />
* *public HashMap<Integer, node_data> nodes* - Represents a list of all nodes in the graph.<br />
* *private HashMap<Integer, HashMap<Integer, edge_data>> edges* - A list of all nodes that each one contains its list of neighbors and each neighbor contains<br /> the data of the directed edge between the node itself and the neighbor node.<br />

Both lists which mentioned above implemented in a data structure - HashMap.<br />
The first one implemented with a HashMap and the second with a HashMap in a HashMap.<br />
The reason for using this data structure is because operations like adding / removing / searching executes at time complexity O(1).

#### DWGraph_DS methods: <br />
* *Default constructor* - Creates a new empty graph.
* *Copy constructor* - Performs a deep copy of a given graph. 
* *public node_data getNode(int key)* - Returns the node_data by the node_id.
* *public edge_data getEdge(int src, int dest)* - Returns the data of the edge (src,dest), null if none.
* *public void addNode(node_data n)* - Adds a new node to the graph with a given node_data.
* *public void connect(int src, int dest, double w)* - Connects an edge with weight w between node src to node dest.
* *public Collection<node_data> getV()* - This method returns a pointer (shallow copy) for the collection representing all the nodes in the graph.
* *public Collection<edge_data> getE(int node_id)* - This method returns a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node).
* *public node_data removeNode(int key)* - Deletes the node (with the given ID) from the graph and removes all edges which starts or ends at this node.
* *public edge_data removeEdge(int src, int dest)* - Deletes from the graph the directed edge between src to dest.
* *public int nodeSize()* - Returns the number of vertices (nodes) in the graph.
* *public int edgeSize()* - Returns the number of directional edges in the graph.
* *public int getMC()* - Returns the Mode Count - for testing changes in the graph.
* *public String toString()* - Returns a string which represents all the nodes in the graph by their keys and the neighbors for each one of them. 
* *Equals & hashCode* methods.

  






