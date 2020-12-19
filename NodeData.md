This class includes in the api package and implements the node_data interface.<br />
It represents the set of operations applicable on a node in a directed weighted graph.

### Fields in this class:

* *private int key* - Each node in the graph has a unique key.
* *private String nodeInfo*  
* *private int nodeTag* 
* *private double nodeWeight*  
* *private geo_location nodeGeoLocatio* 

#### NodeData methods

* *Copy constructor* - Performs a deep copy of a given node.
* *void setKey(int k)* - 
* *public int getKey()* - Returns the key (id) associated with this node.
* *public geo_location getLocation()* - Returns the location of this node, if none returns null.
* *public void setLocation(geo_location p)* - Allows changing this node's geo location.
* *public double getWeight()* - Returns the weight associated with this node.
* *public void setWeight(double w)* - Allows changing this node's weight.
* *public String getInfo()* - Returns the remark (meta data) associated with this node.
* *public void setInfo(String s)* - Allows changing the remark (meta data) associated with this node.
* *public int getTag()* - Returns temporal data which can be used by algorithms.
* *public void setTag(int t) - Allows setting the "tag" value for temporal marking an node - common practice for marking by algorithms.
* *public String toString()* - Returns a String which represents the key of this node.
* *public boolean equals(Object o)* - Equals method.
* *Equals & hashCode* methods.
