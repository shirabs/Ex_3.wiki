## **[Graph_Algo ](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L39)**

In this class we solved a algorithmic problems as - What is the shortest path in the graph, does the graph is a connective graph, how to read graph from file and how save graph as file.
![](https://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2015/05/1431391699Fotolia_64334859_Subscription_Monthly_M.jpg)
***
## **Methods**
* [public Graph_Algo()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L42)

Create new graph.
* [public Graph_Algo(graph g)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L46)

Create copy of the graph.
* [public void init(graph g)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L51)

This method get a graph from the user or from file and make him to the algo graph.
* [public void save(String file_name)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L91)

This method get a optional name and save the graph to a file.
* [public boolean isConnected()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L107)

This method check if exist a valid path from EVREY node to each.
* [public boolean connect(graph g)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L116)

* [public double shortestPathDist(int src, int dest)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L178)

This method get Src and Dest that represented by the key of the desired nodes and returns the length of the shortest path between src to dest.
* [public List<node_data> shortestPath(int src, int dest)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L194)

This method get Src and Dest that represented by the key of the desired nodes and return the vertexes that should pass in the shortest path.

* [public List<node_data> TSP(List<Integer> targets)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L237)

This method get group of Vertexes and return the most optional Path to visit each node in the targets List.

* [public graph copy()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L294)

Create deep copy of the graph.
* [private void upnode_max_and_notvisit_and_info()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L316)


* [private int smallest_node()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L328)

Get the Smallest node.

* [private boolean visitall()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L349)

Check if we visit in all nodes.

* [public String toString()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/algorithms/Graph_Algo.java#L361)

Return string of the graph.