This class implements the directed_weighted_graph interface.
It represents a directed weighted graph.

fields in this class: 
MC (Mode Count) - counts changes in the graph<br />
private int nodeSize - represents the number of nodes in the graph.
private int edgeSize - represents the number of directed edges in the graph.
public HashMap<Integer, node_data> nodes - represents a list of all nodes in the graph.
private HashMap<Integer, HashMap<Integer, edge_data>> edges - a list of all nodes that each one contains its list of neighbors and each neighbor contains the data of the directed edge between the node itself and the neighbor node.
Both lists which mentioned above implemented in a data structure - HashMap.
The first one implemented with a HashMap and the second with a HashMap in a HashMap.
The reason for using this data structure is because operations like adding / removing / searching executes at time complexity O(1).




