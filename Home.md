![enter image description here](https://fontmeme.com/temporary/09edf7fb7bab635db4105fcdc06ed7ac.png)


This project is the 3rd assignment given in the Object Oriented course.
The game itself works on a directed weighted graph, and it's built upon two parts:

 - Directed Weighted Graph which represents the game platform.
 - The game api which represents the game itself.

## ![enter image description here](https://fontmeme.com/temporary/dc8205d6a1db267e268ef27c2e1c7f88.png)
In this section you can find a variety of methods that deals with the Directed Weighted Graph.

## **NodeData** - implements **node_data**

 
***Fields:***
key  - Integer
tag - Integer
weight  - Double
info - String
neighbors - List
location - geoLocation

|Method|Description|
|--|--|
|getKey|Returns the key (id) associated with this node |
|getLocation|Returns the location of this node|
|getWeight|Returns the weight associated with this node|
|setWeight|Sets the weight associated with this node|
|getTag and setTag|Returns or Sets the tag associated with this node|
|addNi|adds a new node to the associated node's neigbour list.|

## **EdgeData** - implements **edge_data**

 
 ***Fields:***
src - Integer
dest - Integer
weight - Double
info - String
secInfo - String
tag - Integer

|Method|Description|
|--|--|
|getSrc|Returns The id of the source node of this edge|
|getDest|Returns The id of the destination node of this edge|
|getWeight|Returns the weight of this edge|

## **DwGraph_DS** - implements **directed_weighted_graph**

 ***Fields:***
graph - HashMap
edges -HashMap
mc - Integer

|Method|Description|
|--|--|
|generateKey|Generates a key via string by recieving 2 different nodes|
|hasEdge|Checks if 2 nodes has an edge between them|
|getNode|returns the wanted node via given interger|
|getEdge|returns the wanted edge via given source and destination|
|addNode|adds a new node to the graph by recieving an interger|
|connect|attempts to connect two given nodes with a given integer that represents the edge's weight|
|getV|returns a pointer (shallow copy) for the collection representing all the nodes in the graph|
|getE|Returns a pointer (shallow copy) for the collection representing all the edges|
|removeNode|Deletes the node (with the given ID) from the graph|
|removeEdge|Deletes the edge from the graph|
|nodeSize|Returns the number of vertices (nodes) in the graph|
|edgeSize|Returns the number of edges (assume directional graph)|

## **DWGraph_Algo** - implements **dw_graph_algorithms**

 
  ***Fields:***
que - Queue 
checkNodes - HashSet  
transposeCheckNodes - HashSet
vis - Map 
prev - Map  
pQue - PriorityQueue

|Method|Description|
|--|--|
|init|Initialize the graph on which this set of algorithms operates on|
|getGraph|Return the underlying graph of which this class works|
|copy|Compute a deep copy of this weighted graph|
|isConnected|Returns true if and only if (iff) there is a valid path from each node to each other node in the graph|
|shortestPathDist|returns the length of the shortest path between src to dest|
|shortestPath|returns the the shortest path between src to dest - as an ordered List of nodes|
|save|Saves this weighted (directed) graph to the given file name - in JSON format|
|load|Loads a graph from a given file name in JSON format|


![enter image description here](https://fontmeme.com/temporary/9e393bb4e2133aae5cb47a74b9043c8d.png)

We'll divide this part into smaller segments meaning we'll take a quick look at each of the relevant classes that builds the game's api.

 - ***Arena :*** This class represents the map of which the game is played on.
 - ***CL_Agent :*** This class represents agents running around the map of the game.
 - ***CL_Pokemon :*** This class represents the pokemon which needed to be collected.
 - ***Ex2 :*** This class represents the sum of all the other classes and the one of which the 				                game runs through.

## ***Ex2 Methods :***

  ***Fields:***
frame - MyFrame (gui)
arena - Arena (map) 
movesCount - Integer  
playerID - Long;  
scenario_num - Integer;  
dt - Long;

|Method|Description|
|--|--|
| login | The login function, asks for the entry of an id and a level number |
|  init| Initialize the game client |
| moveAgents | moving all agents at the same time using the nextNode fucntion |
| nextNode | setting the next node using a given agent,graph and source node |
| secAgentNextNode | setting the next node using a given agent, this method is used if and only if two agents are headed towards the same pokemon.  |
