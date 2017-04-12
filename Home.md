Welcome to the cs1501_Study_Guide wiki!


Heaps:

	-complete binary search tree
	-left and right children have no relation to each other, just need parent to have higher priority than children
	-easily represent bst as array:
		-Use integer division (i.e 1/2 = 0):
			-parent(i) = (i-1)/2
			-left_child(i) = 2i+1
			-right_child(i) = 2i+2
	
	Find:
		-get root (highest priority)
		-O(1)
	
	Insert:
		-add new node to next available leaf
		-push new node up tree until heap property restored
		-lg(n) runtime
		
	Remove:
		-Delete last leaf node and place it in root node
		-Sink new root until heap property restored
		-lg(n) runtime
		
	Heap Sort:
		-Use min or max heap depending on sorting needs
		-use heap array, and "remove" root node by telling heap that the node is gone, but it really is just in correct spot in array now.
		-have heap restore heap property and repeat until heap is empty and array is sorted. 
		-Worst Case: nlg(n)
		-In-place
		-not stable
	
	Index PQ:
		-map each item in heap to an index in secondary data structure
		-updating is constant (NON indexed PQ updating is O(n))

Graphs:
	-Undirected Graph: Edges are unordered pairs (i.e (A,B) == (B,A))
	-Directed Graph: Edges are ordered pairs (i.e (A,B) != (B,A))
	-Adjacent vertices, or neighbors: Vertices connected by an edge
	-Sparse graph: e <= vlg(v)
	-Dense graph: e approaches max number of edges (i.e e == Max - epsilon)
	-complete graph has max number of edges
	
	Adjacency Matrix:
		-Rows/columns are vertex labels
			-M[i][j] = 1 if (i, j) ∈ E 
			-M[i][j] = 0 if (i, j) ∉ E
			
	Adjacency Lists:
		-A[i] contains a list of the neighbors of vertex i
		 
	-Path: a sequence of adjacent vertices
	-Simple Path: a path in which no vertices are repeated
	-Simple Cycle: a simple path with the same first and last vertex
	-Connected Graph: a graph in which a path exists between all vertex pairs
	-Connected Component: Connected subgraph of a graph
	-Acyclic Graph: a graph with no cycles
	-Tree: a connected, acyclic graph, has exactly v-1 edges
	
	Graph Traversal:
		-DFS
			-"Dive" as deep as possible into the graph first
			-Branch when necessary, branch to highest priority of current nodes children without backtracking unless necessary
			-Can be easily implemented recursively 
				- For each node, visit first unseen neighbor ○ Backtrack at dead ends (i.e., nodes with no unseen neighbors) 
					- Try next unseen neighbor after backtracking 
		-BFS
			-Search all directions evenly
			-i.e, from I, visit all of i's neighbors, then all of their neighbors, etc.
			-easily implemented using a queue
			-for each node visited, add all of its neighbors to the queue
			-pop head of the queue to be the next visited vertex
			-BFS traversals can be used to determine the shortest path between two vertices
			
		DFS pre-order traversal: right side gets the dot
		DFS in-order traversal: bottom gets the dot
		DFS post-order traversal: left side gets the dot
	
	-Biconnected Graphs: has at least 2 distinct paths (no common edges or vertices) between all vertex pairs
	
	-Any graph that has no articulation points is biconnected
	
		
