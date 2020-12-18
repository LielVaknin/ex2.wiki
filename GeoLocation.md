This class implements the geo_location interface.<br />
It represents a geo location <x,y,z>, aka Point3D.

#### Fields in this class: <br />
* *private double x* 
* *private double y*  
* *private double z*  

#### GeoLocation methods: <br />
* *Constructors* - 
1. Gets x, y and z.
2. Gets only x and y. 
3. gets a String, splits it and initializes x, y and z.
* *Copy constructor* - Performs a deep copy of a given geo location.
* *public double x()* - Returns x.
* *public double y()* - Returns y.
* *public double z()* - Returns z.
* *public double distance(geo_location g)* - Calculates the distance between this geo location and a given one.
* *public boolean equals(Object o)* - Equals method which returns true if this object and a given object are equals, false if not.
