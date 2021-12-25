# Main methods in the project

## Main methods in DiGraph
#### remove_node
This method removes a node from the graph.
##### How the method works:
First we check if the node is in the graph, if it in the graph, increase the MC by the length of all the edges 
that coming out from the current node and subtract from the edge size this length.
Than, iterate over the keys and remove the edges (the relevant one), update the MC and remove the node from the list.

### remove_edge
This method removes a edge from the graph
##### How the method works:
First we check that id1 and id2 are in the graph, if it in the graph check if there is an edge between id1 to id2, if there is,
remove the edge, increase the MC by one and decrease the edge counter by one.

## Main methods in GraphAlgo
#### TSP
This method finds the shortest path that visits all the nodes in the list.
##### How the method works:
We first check if the graph is connected, if not it returns an empty list and inf.
Than, we check pick the first node in the list and check what is the distance of this node from the next node with the shortest_path algorithm.

#### shortest_path
This method checks what is the shortest path between two vertices in the graph.
##### How the method works:
We first check if the id's are in the graph, if they not we return an empty list and inf.
We initialize the weight of all the vertices to inf and run dijkstra on the graph, after that, the weight of id2 is the shortest distance
between id1 to id2 and it's tag is his parent in the path. We run over the tags in reverse and add it to the answer list.

#### centerPoint
This method finds the node that has the shortest distance to it's farthest node.
##### How the method works:
We run over the nodes in the graph, than we check what is the maximal distance of a node among the shortest distances from the other nodes.
If this distance is the smallest among the maximal distances, we save this node and the distance.

#### isConnected
This method checks if the graph is strongly connected.
##### How the method works:
First, we set the tags of the graph to 0, than we calculate the transpose graph and set the tags in this graph to 0.
After that we run BFS on the graph and check if all the tags are 1, if not that means there is a node that we didn't visit.
Than, we run BFS on the transpose graph and check if all the tags are 1, f not that means there is a node that we didn't visit.

#### save_to_json
This mathod save the graph into a json file (load from json is the same proccesse).
##### How the method works:
First, we create the new json file. Than we copy the nodes into a dictionary with the keys: "id" and "pos".
after that, we copy all the edges into a dictionary with the keys: "src", "w" and "dest".
after that, we write the content into the file with the method json.dump().
