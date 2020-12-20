This class included in the api package and implements the edge_data interface.<br />
It represents the set of operations applicable on a directional edge in a directed weighted graph.

#### Fields in this class:

* *int src* - Represents the key of the source node of the directed edge.
* *int dest* - Represents the key of the destination node of the directed edge.
* *double edgeWeight* - Represents the weight of the directed edge.
* *String edgeInfo* - 
* *int edgeTag* - 

#### EdgeData methods

* *Constructors -*<br />
1. *Constructor: public EdgeData(int src,int dest, double edgeWeight).*<br />
2. *Copy constructor: public EdgeData(edge_data e)* - Performs a deep copy of a given edge.<br />
* *int getSrc()* - Returns the key of the source node of this edge.
* *int getDest()* - Returns the key of the destination node of this edge.
* *double getWeight()* - Returns the weight of this edge (positive value).
* *String getInfo()* - Returns the remark (meta data) associated with this edge.
* *void setInfo(String s)* - Allows changing the remark (meta data) associated with this edge.
* *int getTag()* - Returns temporal data which can be used by algorithms.
* *void setTag(int t)* - Allows setting the "tag" value for temporal marking an edge - common practice for marking by algorithms.