This class implements the geo_location interface.<br />
It represents a geo location <x,y,z>, aka Point3D.

#### Fields in this class: <br />
* *double x* 
* *double y*  
* *double z*  

#### GeoLocation methods: <br />
* *Constructors* - 
1. Gets x, y and z.
2. Gets only x and y. 
3. gets a String, splits it and initializes x, y and z.
* *Copy constructor* - Performs a deep copy of a given geo location.
* *double x()* - Returns x.
* *double y()* - Returns y.
* *double z()* - Returns z.
* *double distance(geo_location g)* - Calculates the distance between this geo location and a given one.
* *boolean equals(Object o)* - Equals method which returns true if this object and a given object are equals, false if not.
