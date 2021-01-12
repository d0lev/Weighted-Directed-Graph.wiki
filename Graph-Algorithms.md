# Graph Algorithms

`GraphAlgo.py` offers methods and algorithms for a weighted directed graph in Python3.

## Algorithms:

| Algorithm | Details | Time Complexity |
|----------- | ------------- | ----------|
| `dijkstra()` | This method implements the Dijkstra algorithm .<br> and also keep on each node the shortest path from the source node.<br> These nodes enters a `PriorityQueue()` and the nodes that poll from the queue will be the nodes with the shortest distance priority<br> [ a tuple(weight, node) ]and also they will be marked as "visited" . <br>Variant of Queue that retrieves open entries in priority order (lowest first). <br>Entries are typically tuples of the form: ( priority number (weight / distance) , data (node) ). <br>it follows that the destination node will keep the shortest distance from the source node. dijkstra() is using the `graph.all_in_edges_of_node()` instead of transposing the graph. | <a href='https://camo.githubusercontent.com/08a6b9eea3147d57cf08a7a8cb4f2c3255694d82081bcc6ba26dcedf8b6ce5d4/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f65323231363262653835643036623334366633623766376161643937343664613063313031396339'><img src="https://camo.githubusercontent.com/08a6b9eea3147d57cf08a7a8cb4f2c3255694d82081bcc6ba26dcedf8b6ce5d4/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f65323231363262653835643036623334366633623766376161643937343664613063313031396339" referrerpolicy="no-referrer" alt="img"></a>|
| `kosaraju()` | This method implements the 'Kosaraju algorithm'.<br>The Python interpreter limits the depths of recursion to help you avoid infinite recursions,<br>resulting in stack overflows.This limit prevents infinite recursion from causing an overflow of<br>the C stack and crashing Python.<br>That's why instead of using `sys.setrecursionlimit` (which isn't permissioned in this task)<br>we implemented this method iterative way by using stacks ds to act like a recursion.<br>The first DFS `dfs_inner()` is to find all the vertices u that are reachable from vertex v.<br>The second DFS `dfs_reverse()` is to check the reverse, i.e if all u can reach v.<br>The reverse check on the second DFS is made by transposing and getting the graph via `graph_transpose()`.<br>Instead of testing each vertex u ( which are reachable from v) and can reach v back,<br>the second DFS on the transpose equivalently tests, if v can reach all u and in the end returning the<br>specific strongly component.| <a href='https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634'><img src="https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634" referrerpolicy="no-referrer" alt="img"></a>|
| `dfs_inner()` | This method is getting each unvisited vertex from `kosaraju()` first loop of vertices and fill the main `stack` of<br>the components traversal order by using `stack_like_rec` to act like a recursion (because of the restrictions<br>detailed in `kosaraju()` doc). This method is implementing the DFS algorithm iterative way. This is similar to BFS,<br>the only difference is queue is replaced by stack. Created a `stack_dfs` of nodes and visited array -> insert<br>the `vertex` in the `stack_dfs` -> run a while-loop till the `stack_dfs` is not empty -> pop the element from<br>the `stack_dfs` -> for every neighbour and unvisited node of current node, mark `visited` the node and<br>insert it in the `stack_dfs` -> insert it to `stack_like_rec` -> in the end pop all `stack_like_rec` to the main<br>`stack` (like a recursion).| <a href='https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634'><img src="https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634" referrerpolicy="no-referrer" alt="img"></a>|
| `dfs_reverse()` | This method is also using the DFS algorithm (iterative) but this time, it will traverse the transposed graph,<br>Every call to this method is given with a new empty component that will be filled with the nodes which from<br>the given vertex to its SSC.| <a href='https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634'><img src="https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634" referrerpolicy="no-referrer" alt="img"></a> | 





## Methods: 

get_graph

save_to_json

load_from_json

shortest_path

connected_component

connected_components

plot_graph