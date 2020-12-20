This class included in the api package and implements the node_data interface.<br />
It represents the set of operations applicable on a node in a directed weighted graph.

### Fields in this class:

* *int key* - Each node in the graph has a unique key.
* *String nodeInfo*  
* *int nodeTag* 
* *double nodeWeight*  
* *geo_location nodeGeoLocatio* 

#### NodeData methods

* *Constructors -* <br />
1. *Default constructor: NodeData().*<br />
2. *Constructor: NodeData(int id).*<br />
3. *Copy constructor: NodeData(node_data node)* - Performs a deep copy of a given node.<br />
* *void setKey(int k)* - Gives a new key to the node which built in the default constructor.
* *int getKey()* - Returns the key (id) associated with this node.
* *geo_location getLocation()* - Returns the location of this node, if none returns null.
* *void setLocation(geo_location p)* - Allows changing this node's geo location.
* *double getWeight()* - Returns the weight associated with this node.
* *void setWeight(double w)* - Allows changing this node's weight.
* *String getInfo()* - Returns the remark (meta data) associated with this node.
* *void setInfo(String s)* - Allows changing the remark (meta data) associated with this node.
* *int getTag()* - Returns temporal data which can be used by algorithms.
* *void setTag(int t)* - Allows setting the "tag" value for temporal marking an node - common practice for marking by algorithms.
* *String toString()* - String which represents the key of this node.
