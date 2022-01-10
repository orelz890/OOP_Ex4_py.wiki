# Game Class

## Functions: process & Abilities

## Self:
self.client: saves our server!

self.agents: a dictionary soring the given edges.
 
self.pokemons: a dictionary soring the given pokemon's.

self.graph_algo: a GraphAlgo storing the given graph.


## load_game_data:

Input: self & 3 json str given from the server

Output: None

* agents_str = string storing a json data about the given agents.

* pokemons_str = string storing a json data about the given pokemons.

* graph_str = string storing a json data about the given graph.

In the process of extracting the relevant data from the pokemons_str,
it also finds the edge on the graph were the pokemon lies and set his src & dest accordingly.

**We use this function Every iteration in order to be coherent with the current server state.**

## allocate_all:

Ingut: self

Output: None

Goes through all the agent. For each, sends to priority_allocation function to get his next step.

## priority_allocation:

Input: self, agent.

output: None

Given an agent, allocates the pokemon with the highest priority to him (dist/value == priority).

When allocated, he will not change course for any one!

The allocation is preformed by this function but, in order to move forward,
it sends the agent and next step fund to update_agent_task function.

## update_agent_task

Input: self, agent, next step.
output: None

Given the next step, it calls the server function in charge on the movement (choose_next_edge) with the data he got. 
