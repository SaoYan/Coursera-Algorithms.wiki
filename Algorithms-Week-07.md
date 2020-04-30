* [7.1 Undirected Graphs](#7_1)    
  * [7.1.1 Introduction](#7_1_1)  
  * [7.1.2 APIs](#7_1_2)
  * [7.1.3 Depth-first search](#7_1_3)  
  * [7.1.4 Breadth-first search](#7_1_4)  
  * [7.1.5 Connected components](#7_1_5)    
  * [7.1.6 Challenges](#7_1_6)   
* [7.2 Directed Graphs](#7_2)  
  * [7.2.1 Introduction](#7_2_1)  
  * [7.2.2 APIs](#7_2_2)  
  * [7.2.3 Search](#7_2_3)  
  * [7.2.4 Topological sort](#7_2_4)  
  * [7.2.5 Strong components](#7_2_5)     


<h1 id="week_7">Week 7</h1>      

<h2 id="7_1">7.1 Undirected Graphs</h2>     

<h3 id="7_1_1">7.1.1 Introduction</h3>    

**Graph** Set of *vertices* connected pairwise by *edges*   
**Degree (or valency) of a vertex** the number of edges incident to the vertex  
**Path** Sequence of vertices connected by edges  
**Cycle** Path whose first and last vertices are the same  
Two vertices are *connected* if there is a path between them.    
**Connected components** subsets of the graph where each pair of vertices is connected   

![](assets/Algorithm_week_7_1.png)    

**Examples of graph-processing problems**   

![](assets/Algorithm_week_7_2.png)  

<h3 id="7_1_2">7.1.2 APIs</h3>    

1. Graph representation - overview   

* **Graph drawing** Provides intuition about the structure of the graph; can be misleading!   

![](assets/Algorithm_week_7_3.png)    

* Data structure - Vertex representation   

In his lecture, we use integers between *0* and *V – 1* to represent vertices. We can convert the integers to the actual vertex names via symbol table.    

![](assets/Algorithm_week_7_4.png)  

* Handling anomalies  

![](assets/Algorithm_week_7_5.png)    

2. APIs   

![](assets/Algorithm_week_7_6.png)   

**Typical graph-processing code using the above APIs**   

![](assets/Algorithm_week_7_7.png)    

3. Set-of-edges graph representation  

Maintain a list of the edges (linked list or array).  
(Not widely used: inefficient for implementing graph operations.)    

![](assets/Algorithm_week_7_8.png)   

4. Adjacency-matrix graph representation   

(Not widely used: too memory-consuming (*N^2*))   

![](assets/Algorithm_week_7_9.png)   

5. Adjacency-list graph representation   

Maintain vertex-indexed array of lists.   
(Actually we use an abstract data type called *bags* rather than lists. *Bag* is implemented with a linked list, but we don't have to think about it when we're talking about graphs.)   

![](assets/Algorithm_week_7_10.png)   
![](assets/Algorithm_week_7_11.png)   

![](assets/Algorithm_week_7_12.png)   

<h3 id="7_1_3">7.1.3 Depth-first search</h3>  

1. Basic idea & Design pattern   

![](assets/Algorithm_week_7_13.png)     

**How to implement?**  

![](assets/Algorithm_week_7_14.png)     

2. Demo & Implementation   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_7/Depth_First_Search.mp4) for a demo!  

Java code (using the graph APIs)   

![](assets/Algorithm_week_7_15.png)     

3. DFS properties   

![](assets/Algorithm_week_7_16.png)    
![](assets/Algorithm_week_7_17.png)      

4. Depth-first search application: flood fill  

![](assets/Algorithm_week_7_18.png)      

<h3 id="7_1_4">7.1.4 Breadth-first search</h3>    

1. Basic idea   

![](assets/Algorithm_week_7_19.png)      

2. Demo & Implementation   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_7/Breadth_First_Search.mp4) for a demo!  

Java code (using the graph APIs)   

![](assets/Algorithm_week_7_20.png)     

3. BFS properties   

![](assets/Algorithm_week_7_21.png)     

4. Breadth-first search application    

**routing** Fewest number of hops in a communication network.   

<h3 id="7_1_5">7.1.5 Connected components</h3>    

1. Connectivity queries   

![](assets/Algorithm_week_7_22.png)     

2. Connected components   

![](assets/Algorithm_week_7_23.png)    

3. Basic idea   

![](assets/Algorithm_week_7_24.png)    

4. Demo & Implementation   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_7/Connected_Components.mp4) for a demo!   

![](assets/Algorithm_week_7_25.png)    
![](assets/Algorithm_week_7_26.png)    

<h3 id="7_1_6">7.1.6 Challenges</h3>    

1. Is a graph bipartite?   

**[bipartite](https://en.wikipedia.org/wiki/Bipartite_graph)** a graph whose vertices can be divided into two disjoint and independent sets *U* and *V* such that every edge connects one vertex in *U* to one in *V*.    

![](assets/Algorithm_week_7_27.png)     

2. Find a cycle   

![](assets/Algorithm_week_7_28.png)    

3. Find a (general) cycle that uses every edge exactly once (Euler cycle)  

![](assets/Algorithm_week_7_29.png)    

4. Find a cycle that visits every vertex exactly once (Hamilton cycle)  

![](assets/Algorithm_week_7_30.png)    

5. Are two graphs identical except for vertex names?  

![](assets/Algorithm_week_7_31.png)    

6. Lay out a graph in the plane without crossing edges   

![](assets/Algorithm_week_7_32.png)    

<h2 id="7_2">7.2 Directed Graphs（Digraph）</h2>     

**Overview**   

![](assets/Algorithm_week_7_59.png)    

<h3 id="7_2_1">7.2.1 Introduction</h3>    

![](assets/Algorithm_week_7_33.png)    

![](assets/Algorithm_week_7_34.png)    

<h3 id="7_2_2">7.2.2 APIs</h3>    

1. Digraph APIs   

![](assets/Algorithm_week_7_35.png)    

2. Adjacency-lists digraph representation    

![](assets/Algorithm_week_7_39.png)    

![](assets/Algorithm_week_7_36.png)    

3. Java implementation    

Review the implementation for the undirected graph:    

![](assets/Algorithm_week_7_37.png)    

The only modification is the *addEdge()* method!   

![](assets/Algorithm_week_7_36.png)    

<h3 id="7_2_3">7.2.3 Search</h3>    

**Reachability Problem** Find all vertices reachable from s along a directed path.   

1. Depth-first search     

* Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_7/Digraph_Depth_First_Search.mp4) for a demo.    

![](assets/Algorithm_week_7_42.png)    

* The code is precisely the same as undirected graph!   

![](assets/Algorithm_week_7_40.png)    

* Digraph depth-first search summary   

![](assets/Algorithm_week_7_41.png)    

2. Breadth-first search    

* Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_7/Digraph_Breadth_First_Search.mp4) for a demo.    

![](assets/Algorithm_week_7_43.png)    

* Extension: Multiple-source shortest paths    

![](assets/Algorithm_week_7_44.png)    

**How to implement?** Use BFS, but initialize by *enqueuing all source vertices*.     

* Again, the code is identical to undirected graphs.   

* Application: web crawler   

![](assets/Algorithm_week_7_45.png)    
![](assets/Algorithm_week_7_46.png)    

**Why not use DFS?** If using DFS, you're gonna go far away in your search for the web. There's some web pages that would trap such a search by creating new web pages and make links to them the first time you visit them. You wouldn't get very far with BFS, and that's often what you want for such a search.     

<h3 id="7_2_4">7.2.4 Topological sort</h3>    

1. Concept   

![](assets/Algorithm_week_7_47.png)    

![](assets/Algorithm_week_7_51.png)    

**Case study**: Precedence scheduling   

![](assets/Algorithm_week_7_48.png)    

2. Solution    

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_7/Digraph_Topological_Sort.mp4) for a demo.    

![](assets/Algorithm_week_7_49.png)    

3. Correctness proof   

![](assets/Algorithm_week_7_50.png)    

<h3 id="7_2_5">7.2.5 Strong components</h3>     

1. Concept   

![](assets/Algorithm_week_7_52.png)    
![](assets/Algorithm_week_7_53.png)   

**Each vertex is its own strong component.**    

2. Kosaraju-Sharir algorithm    

* Intuition   

![](assets/Algorithm_week_7_54.png)   

* Demo   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_7/Digraph_Strong_Components.mp4) for a demo.    

![](assets/Algorithm_week_7_55.png)   
![](assets/Algorithm_week_7_56.png)   

* Implementation   

**Review: Connected components in an undirected graph**   

![](assets/Algorithm_week_7_60.png)     

**Only modify two lines! Strong components in a digraph**   

![](assets/Algorithm_week_7_57.png)     

* Analysis   

![](assets/Algorithm_week_7_58.png)     

* One more thing...   

![](assets/Algorithm_week_7_61.png)     
