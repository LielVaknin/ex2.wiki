This class includes in the gameClient package and implements the agent interface.<br />
It represents an agent in the game.

#### Fields in this class:

* *int id* 
* *double value* 
* *int src* 
* *int dest*
* *double speed*
* *geo_location pos*

#### CL_Agent methods:

* *Constructor* - public CL_Agent(int id, double value, int src, int dest, double speed, geo_location pos)
* *int getId()* - Returns the id of the agent.
* *void setId(int id)* - Allows to set the id of the agent.
* *double getValue()* - Returns the value of the agent.
* *void setValue(double value)* - Allows to set the value of the agent.
* *int getSrc()* - Returns the id of the source node which the agent is currently stands on.
* *void setSrc(int src)* - Allows to set the id of the source node which the agent is currently stands on.
* *int getDest()* - Returns the id of the destination node which the agent is about to reach.
* *void setDest(int dest)* - Allows to set the id of the destination node which the agent is about to reach.
* *double getSpeed()* - Returns the speed of the agent.
* *void setSpeed(double speed)* - Allows to set the speed of the agent.
* *geo_location getPos()* - Returns geo location <x,y,z>, aka Point3D of the agent.
* *void setPos(geo_location pos)* - Allows to set the geo location <x,y,z>, aka Point3D of the agent.

![Agent](https://github.com/LielVaknin/ex2/blob/master/resources/agent.png)



