# Game Class

## Functions: process & Abilities

## Self:
self.client: saves our server!
self.agents: a dictionary soring the given edges. 
self.pokemons: a dictionary soring the given pokemon's.
self.graph_algo: a GraphAlgo storing the given graph.


## load_game_data:

Input: self & 3 json str given from the server
OutPut: None
* agents_str = string storing a json data about the given agents.
* pokemons_str = string storing a json data about the given pokemons.
* graph_str = string storing a json data about the given graph.

In the process of extracting the relevant data from the pokemons_str,
it also finds the edge on the graph were the pokemon lies and set his src & dest accordingly.

**We use this function Every iteration in order to be coherent with the current server state.**

## allocate_all:

Ingut: self
output: None
Goes through all the agent. For each, sends to priority_allocation function to get his next step.

## priority_allocation:

Input: self, agent.
outPut: None
Given an agent, allocates the pokemon with the highest priority to him (dist/value == priority).
When allocated, he will not change course for any one!
The allocation is preformed by this function but, in order to move forward,
it sends the agent and next step fund to update_agent_task function.

## update_agent_task

Input: self, agent, next step.
output: None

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


  

