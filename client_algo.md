# Game Class
## Functions: process & Abilities

## get_graph:

returns the directed graph on which the algorithm works on.

## load_from_json:

Loads a graph from a json file.

## save_to_json:

Saves the graph in JSON format to a file

## shortest_path:

Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm (total cost(weight), list(path))

The Idea for this function is also based on the Dijkstra's algorithm.

**Mission** -> Return the list of nodes which represent the shortest path from a given src node to the given dest                 And the path cost(weight).

**Implementation:**

**Step 1:** Do dijkstra on the src node.

**Step 2:** Check if the returned value shows a valid path(using flag).

**Step 3:** Go to the dest node tag and start gathering fathers(tag value stores this node father id) to a list.

**Step 4:** The list we made is reversed. therefore, reverse it.

**Last**, return the list and the dest node w (after the dijkstra its stores the shortest dist from src to it).
   
     
## shortest_Path_Dist:

Returns only the total cost(weight) of the shortest path.

## TSP:

**Description:** Finds the shortest path that visits all the nodes in the list.

https://www.sanfoundry.com/java-program-implement-traveling-salesman-problem-using-nearest-neighbour-algorithm/

The Idea for this function is a Greedy algorithm.

**Mission** ->  Given a city nodes the function Returns a list of nodes represents the shortest path throw all.

**Implementation**:

**Step 1:** Chose the first node & Add it to the ans array.

**Step 2:** Find the closest node in the given city to this node(lets call it CN).

**Step 3:** Get the path between them, and add it to the ans array.

**Step 4:** Remove the current node from cities and add CN

**Step 5:** Loop till there are no more nodes in cities.

**Last**, return the ans list.


## centerPoint:

**Mission** -> Find the NodeData which minimizes the max distance to all the other nodes.

**Implementation:**

**Step 1:** Check if the graph is connected. If not return null

**Step 2:** ForEach node in the graph call dijkstra, And find the max weight value.

**Step 3:** If this value is lower than the last canter update, update the center to this value.

**Last**, return the center.

## plot_graph:

Plots the graph.


  

