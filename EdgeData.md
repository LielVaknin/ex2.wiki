This class includes in the api package and implements the edge_data interface.<br />
It represents the set of operations applicable on a directional edge in a directed weighted graph.

#### Fields in this class:

* *private int src* - Represents the key of the source node of the directed edge.
* *private int dest* - Represents the key of the destination node of the directed edge.
* *private double edgeWeight* - Represents the weight of the directed edge.
* *private String edgeInfo* - 
* *private int edgeTag* - 

#### EdgeData methods

* *Constructor* - gets src, dest and edgeWeight and build a new edge.
* *Copy constructor* - Performs a deep copy of a given edge.
* *public int getSrc()* - Returns the id of the source node of this edge.
* *public int getDest()* - Returns the id of the destination node of this edge.
* *public double getWeight()* - Returns the weight of this edge (positive value).
* *public String getInfo()* - Returns the remark (meta data) associated with this edge.
* *public void setInfo(String s)* - Allows changing the remark (meta data) associated with this edge.
* *public int getTag()* - Temporal data which can be used by algorithms.
* *public void setTag(int t)* - Allows setting the "tag" value for temporal marking an edge - common
practice for marking by algorithms.
* *public boolean equals(Object o)* - Equals method which returns true if this object and a given object are equals, false if not.
* *public int hashCode()* - A hash code method.