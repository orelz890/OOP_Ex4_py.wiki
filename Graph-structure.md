# Graph:

The Graph interface is implemented in DiGraph class.

**Class mission** -> hold the given nodes and edges data.

**DiGraph data structure:**

Its nodes and edges are stored in a dict.
The edges dict contains an inner dict. Together, both keys represent the source and destination of a given edge.

There are some functions for our usage as well:

 * getters && setters
 * adding/removing a node/edge
 * connect - builds an edge
 * Iterators

**Node:**

This class represents the set of operations applicable on a node/vertex in a directional weighted graph.
Each node has a unique id number and a location("coordinates on a map").

**Edge:**

This class represents the set of operations applicable on a directional edge.
Every edge has its own source, destination (nodes) and weight.
The weight represents the cost of arrival from the source vertex to the destination vertex.
There are no negative weights nor edge from vertex to itself.

# Algorithm:

The GraphAlgoInterface is implemented in GraphAlgo class.
Which has its own graph object.

**class mission** -> implements functions that operates on the graph.

**abilities:** 
 * copy(Deep).
 * init - given a graph, initialize.
 * is_Connected -  Check if there is valid path from each node to the others.
 * shortest_Path_Dist - returns the weight of the shortest path between two Nodes.
 * shortest_Path - returns the actual shortest path(Nodes).
 * center - Finds the Node which minimizes the max distance to all the other nodes.
 * tsp - Computes a list of consecutive nodes which go over all the nodes in cities.
 * save - Saves the graph info into a json file.
 * load - Loads a graph info from given json file.

## UML:

![](https://github.com/orelz890/OOP_Ex3/blob/main/wiki_images/MyUML.png)
