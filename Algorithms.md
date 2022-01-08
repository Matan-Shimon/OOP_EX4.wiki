# DFS Algorithm logic
The algorithm logic is based on the following:
1) changing the node tag to 1.
2) going through all of his edges.
3) for each edge, the algorithm will call the DFS again with the dest key.
4) by that, the algorithm will go through all of the accesible nodes in a depth search from the specific node.

# Transpose Algorithm logic
The algorithm logic is based on the following:
1) copying the graph.
2) going through all of the edges.
3) for each edge, we are changing the direction of the edge (source and dest).
4) if both edges exist between two node (for both ways), we just swapping the weight between them.
5) if an edge exist only in one way we will remove the edge and create it in the opposite way.

# Is Connected Algorithm logic
The algorithm logic is based on the following:
1) copying the graph.
2) choosing a specific (random) node and running on the copied graph it DFS algorithm.
2) if theres a node in the copied graph that his tag didn't change to 1, then we return false.
3) if all nodes tag has been changed to 1, we will reset the nodes of the copied graph and perform a Transpose algorithm on the copied graph.
4) now we will perform again a DFS algorithm from the same node.
5) if there's a node with tag 0, we will return false, else, true.

# Dijkstra Algorithm logic
The algorithm logic is based on the following:
1) creating a priority queue.
2) adding the node to the queue.
3) going through all of his edges.
4) if the node dest tag of the specific edge is 0 we will add it to the queue.
5) calculting the weight of each node and updating it.
6) after going through all of his edges, we will change the source tag to 1.
7) by that, we will prevent from going back to a node that has already been "scanned".

# Main Algorithm logic
The algorithm logic is based on the following:
1) while the program is running we always update our current pokemons.
2) we will also update the src, dest and position for each agent.
3) we will also update the pokemons that going to be eaten by a certain agent on the way, that means that if a certain agent has a path and on the way there's a pokemon, we will mark that pokemon as "eaten" too.
4) we will run on the agent list, if the dest of current agent is -1, means that the agent has no mission.
5) if it is, we will check if we already gavev him a mission (by looking at his current path).
6) if the current agent path len is 0, means the agent has no mission, we will assign him a new mission by calling the "closest_pokemon"  function.
7) the closest pokemon function calculates the closest pokemon (who's eaten attribute is different from True) by position and the pokemon value.

# Shortest Path Algorithm logic
The Shortest Path algorithm logic is based on the following:
1) copying the graph and creating a list of NodeData.
2) sending the source and dest nodes to the Shortest Path Distance Algorithm.
2) if it won't return us -1, that means that there's a track between them.
3) we will transpose the copied graph.
4) now we will start from the dest node, add it to the list, and check for his neighbors which neighbor weight + edge weight = dest weight.
5) the one node that will give us the equality is our next node, we will add it to the list, and now check on this node, the previous question.
6) we will continue doing that until we will get to the source node.
7) in the end, we will reverse the list.
8) checking the weight of the dest node.