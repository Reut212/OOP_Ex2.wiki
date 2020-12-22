# Welcome to Ex2 Project – weighted & directed Graph. 

In this project we have 2 packages.

**Package api:**

>This package contains 5 Classes that give us the tools to build the 
weighted & directed Graph.

**_Class node_info - implements node_data_**

This class represents the vertex on the graph.
those vertex called nodes.
each node has his information which help us to build algorithms on the graph.
each node also has his unique key (2 nodes can not have the same key).
each node has A HashMap which contains all his neighbors.
a neighbor is a node that connected to another node with an edge between them.

This class has some functions that give us the information of the given node,
such as - `getKey()` , `getWeight()` , `getInfo()` , `getTag()` and so on.

**_Class edge_info - implements edge_data_**

*This class represents the edges on the graph.
edge can connect only from one node to another.
each edge has a personal information such as: weight,info , tag.
each edge has a direction , means that one connected node is the source
of the edge and the other one is the destenation of the edge.
V1>>>V2 

*This class has some functions that give us the information of the given edge,
such as - `getSrc()` , `getDest()` , `getWeight()` , `getInfo()` , `getTag()`.
functions to set the info like - `setWeight()` , `setInfo()` , `setTag()` .


**_Class DWGraph_DS - implements directed_weighted_graph._**

This class represents the graph which have vertex and edges.
The graph is using 2 HashMaps Data Structure.
one for the nodes and another one to the edges.

This class offers functions to get information about the graph such as:
`getNode()` , `nodeSize()` - how many nodes in the graph , `edgeSize()` - how many edged in the graph, 
 `getEdge()` , `getV()` - return a collection representing all the nodes in the graph , 
`getE()` - return a collection representing all the edges in the graph which getting out from this given node.
This class also offers functions to edit the graph such as:
`addNode()` , `connect()` - connect 2 nodes with an edge , `removeNode()` , `removeEdge()`. 
	
**_Class WGraph_Algo - implements weighted_graph_algorithms._**

This class represents the graph and the algorithms.
This class offers us functions such as:
`init()` - initialize the graph , `getGraph()` , `copy()` - compute a deep copy of this graph , 
`isConnected()` - returns true if and only if every vertex is reachable from every vertex in the graph,
`shortestPathDist()` - returns the length of the shortest path between node to another node.
`shortestPath()` - returns the the shortest path between src to dest - as an ordered List of nodes:
src--> n1-->n2-->...dest.
`save()` - Saves this weighted (directed) graph to the given file name - in JSON format.
`load()` - This method load a graph from JSON file to this graph.

**info:**
  `isConnected()` - Use `BFS` - [Breath-First-Search Algorithm] -> Granting each Vertex a Tag Value.
  > Explanation: each Vertex receive a Value that represent the number of Vertices from the Source Vertex.
  > The Graph is Directional, so we will Apply BFS on Graph and also on Graph^T - Opposite Directions.
  > The Graph isConnected if and only if Graph^T (Transpose) isConnected.

There are 2 Methods for receiving the Shortest Path -
Both Shortest Path Methods - Uses `BFS Algorithm` .


**_Class DWGraph_DS_Deserializer implements JsonDeserializer<directed_weighted_graph>_**

This Class receives a JSON String and Return Graph.


**Package gameClient:**

**This Package represents A Simple Game For Catching Pokemons on Graph Using Algorithms**

>**Classes `Range`, `Range2D`, `Range2Range`, `Point3D`**
> * For Implementing geo_location we use the Class - Point3D.
> * To Use GUI we use the other 3 Classes for Frame , and Point3D for placing the geo_location in the Graphics.
 
>**Class `CL_Agent`**

This class represents the agents in the game.
each agent has his speed and personal id.
the mission of the agent is to catch as much as pokemons as he can.
This class offers functions such as:
`getSrcNode()` - return the current node of the Agent.
`getValue()` - return the score that this Agent get based on his catches.
`getNextNode()` , `getID()` , `getLocation()` , `isMoving()` .
`toJSON()` - return information about this Agent as JSON String.

>**Class `CL_Pokemon`**

This class represents the pokemons in the graph.
each pokemon has his value and his position.
when a pokemon is getting eaten by an agent , a new pokemon
shows up instead on a random location.
The Algorithm decide the Agent which is the Ideal Pokemon for each Agent , 
based on the pokemon value and the distance between a pokemon and the Agent.
in order to catch a Pokemon the Agent must walk over the same edge of the Pokemon.

for example: the Agent must go from Vertex 4 to Vertex 6.
V4>>>>>>pokemon>>>>>V6
if the Agent will go from Vertex6 to Vertex4 he will not be able to catch the pokemon.


>**Class Arena**

This class represents the board of the graph.
this board always update himself with the corrent Pokemons locations with
the function `updateEdge(Pokemon , Graph)` .
Another functions: `getAgents(String,Graph)` - return the Agents at the current level.

>**Ex2 Class**

This class has the algorithm to play the game with the ideal score.
Whe algorithm works like that:
- We set the agents at the beginning of the game near the most values Pokemons.
- Calculate the ShortestPath from current Agent to all Pokemons using `shortestPathDist()`.
-When we are using ShortestPath the destenation is the Pokemon SOURCE node(read Class `CL_Pokemons` line 7).
- The Highest ratio between the Pokemon value and the distance between the Agent and the Pokemon,
 is the Ideal Pokemon that this Agent should catch.
-The Agents speed is based on the distance between them and the pokemons.
-The Agents steps are big until there is A Pokemon nearby,then their steps are small so that,
-the agent will catch the Pokemon and will not pass over him.

Our results are:
![](https://github.com/Reut212/OOP_Ex2/blob/master/PokemonGrades.png?raw=true)

😎
Enjoy!
