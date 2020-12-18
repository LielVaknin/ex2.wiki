This class includes in the api package and implements the directed_weighted_graph interface.<br />
It represents a directed weighted graph.

#### Fields in this class: <br />
* *private int MC* (Mode Count) - counts changes in the graph<br />
* *private int nodeSize* - represents the number of nodes in the graph.<br />
* *private int edgeSize* - represents the number of directed edges in the graph.<br />
* *public HashMap<Integer, node_data> nodes* - represents a list of all nodes in the graph.<br />
* *private HashMap<Integer, HashMap<Integer, edge_data>> edges* - a list of all nodes that each one contains its list of neighbors and each neighbor contains<br /> the data of the directed edge between the node itself and the neighbor node.<br />

Both lists which mentioned above implemented in a data structure - HashMap.<br />
The first one implemented with a HashMap and the second with a HashMap in a HashMap.<br />
The reason for using this data structure is because operations like adding / removing / searching executes at time complexity O(1).<br />






