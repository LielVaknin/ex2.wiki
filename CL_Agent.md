This class includes in the gameClient package.<br />
It represents an agent in the game.

#### Fields in this class:

* *int id* 
* *double value* 
* *int src* 
* *int dest*
* *double speed*
* *geo_location pos*

#### CL_Agent methods:

* *Constructor - public CL_Agent(int id, double value, int src, int dest, double speed, geo_location pos)*
* *int getId()* - Returns the id of this agent.
* *double getValue()* - Returns the value of this agent.
* *int getSrc()* - Returns the key of the source node which this agent is currently stands on.
* *void setSrc(int src)* - Allows to set the key of the source node which this agent is currently stands on.
* *int getDest()* - Returns the key of the destination node which this agent is about to reach.
* *void setDest(int dest)* - Allows to set the key of the destination node which this agent is about to reach.
* *double getSpeed()* - Returns the speed of this agent.
* *geo_location getPos()* - Returns geo location <x,y,z>, aka Point3D, of this agent.
* *void setPos(geo_location pos)* - Allows to set the geo location <x,y,z>, aka Point3D, of this agent.

![Agent](https://github.com/LielVaknin/ex2/blob/master/resources/agent.png)



