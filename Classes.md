# The classes of the project

### Node
This class represent a node in a directed graph.
#### Variables:
* id - the id of the node.
* location - geolocation of the node (x,y,z).
* weight - used in dijkstra algorithm.
* tag - used in dijkstra algorithm.
#### Methods:
The only methods this class contains are comparison methods (comparing nodes by weight).
The methods are used in dijkstra algorithm.

### GraphAlgo
This class implements the interface GraphAlgoInterface.
#### Variables:
* g - Directed Graphs.
#### Methods:
More information about the methods is under the section 'Methods'.

### DiGraph
This class implements the interface GraphInterface and represent a directed graph.
#### Variables:
* Nodes - list that contains the nodes of the graph.
* Edges - list that contains the nodes of the graph and the edges between them.
* MC - the mode counter of the graph.
* edgeCounter - the number of the edges in the graph
#### Methods:
More information about the methods is under the section 'Methods'.

#### test_DiGraph
Test class for the methods in DiGraph.

#### test_GraphAlgo
Test class for the methods in GraphAlgo.

#### test_Performance
Class to test the time of the functions.

