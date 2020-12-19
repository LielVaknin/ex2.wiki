This class includes in the api package and implements the node_data interface.<br />
It represents the set of operations applicable on a node in a directed weighted graph.

### Fields in this class:

* *int key* - Each node in the graph has a unique key.
* *String nodeInfo*  
* *int nodeTag* 
* *double nodeWeight*  
* *geo_location nodeGeoLocatio* 

#### NodeData methods

* *Copy constructor* - Performs a deep copy of a given node.
* *void setKey(int k)* - 
* *int getKey()* - Returns the key (id) associated with this node.
* *geo_location getLocation()* - Returns the location of this node, if none returns null.
* *void setLocation(geo_location p)* - Allows changing this node's geo location.
* *double getWeight()* - Returns the weight associated with this node.
* *void setWeight(double w)* - Allows changing this node's weight.
* *String getInfo()* - Returns the remark (meta data) associated with this node.
* *void setInfo(String s)* - Allows changing the remark (meta data) associated with this node.
* *int getTag()* - Returns temporal data which can be used by algorithms.
* *void setTag(int t)* - Allows setting the "tag" value for temporal marking an node - common practice for marking by algorithms.
* *String toString()* - Returns a String which represents the key of this node.
* *boolean equals(Object o)* - Equals method.
* *Equals & hashCode* methods.
