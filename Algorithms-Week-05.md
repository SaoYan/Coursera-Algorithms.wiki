* [5.1 Balanced Search Trees](#5_1)    
  * [5.1.1 2-3 search trees](#5_1_1)  
  * [5.1.2 Left-leaning red black BSTs](#5_1_2)  
  * [5.1.3 B-trees](#5_1_3)  
* [5.2 Geometric Applications](#5_2)   
  * [5.2.1 1d range search](#5_2_1)  
  * [5.2.2 Line segment intersection](5_2_2)  
  * [5.2.3 KD-trees](#5_2_3)   
  * [5.2.4 Interval search trees](#5_2_4)  
  * [5.2.5 Rectangle intersection](#5_2_5)


<h1 id="week_5">Week 5</h1>      

<h2 id="5_1">5.1 Balanced Search Trees</h2>    

**Symbol table review**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_1.png)   

* 2-3 search trees: the model  
* Left leaning red black BSTs: concise and efficient implementation of the model   
* B-trees: a generalization  

<h3 id="5_1_1">5.1.1 2-3 search trees</h3>    

1. Concept  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_2.png)    

2. 2-3 tree construction  

[lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_5/2-3-tree.mp4)  Watch the demo in the video!    

3. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_3.png)   

**Symbol Table implementations: summary**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_4.png)   

4. 2-3 tree implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_5.png)   

<h3 id="5_1_2">5.1.2 Left-leaning red black BSTs</h3>  

1. Concept  

* Represent 2–3 tree as a BST.  
* Use "internal" left-leaning links as "glue" for 3–nodes.  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_6.png)   

2. Properties  

* No node has two red links connected to it.  
* [**perfect black balance**] Every path from root to null link has the same number of black links.  
* Red links lean left.  
* **1–1 correspondence** between 2–3 trees and left-leaning red black BSTs.   
* **Most of the ops do not need to be re-implement at all!**  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_8.png)   

3. Java representation  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_7.png)   

4.  Basic operations  

* Left rotation.  
During the construction of a tree, or during an insertion operation, sometimes we wind up with red links that are leaning in the wrong direction. In this case we need to *rotation* operation.    

*Before rotation*  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_9.png)   

*Rotation code*    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_11.png)  

*After rotation*  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_10.png)   

* Right rotation  
In order to get the insertion done properly we sometimes need to take a left-leaning red link and *temporarily* make it lean right.      

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_12.png)    

* Color flip   

Sometimes during the insertion, we might wind up with a node that's got two red links coming out of it. That's corresponds precisely to our temporary 4-node when we're doing 2-3 trees. To split the 4-node, all we need to do is change colors (not need to change any links!)   

*Before flip*   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_13.png)   

*Code*    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_15.png)   

*After flip*    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_14.png)    

5. Insertion   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_16.png)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_17.png)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_18.png)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_19.png)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_20.png)   

**Java Implementation**  

The key to understanding this code is to realize that the same code handles all of the cases by *reducing one case to another*.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_21.png)  

6. Analysis    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_22.png)    

**Symbol Table implementations: summary**    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_23.png)   

<h3 id="5_1_3">5.1.3 B-trees</h3>    

Read the slides and refer to the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_5/B-trees.mp4).      

<h2 id="5_2">5.2 Geometric Applications</h2>    

**Overview**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_42.png)   

<h3 id="5_2_1">5.2.1 1d range search</h3>    

Read the slides.   

<h3 id="5_2_2">5.2.2 Line segment intersection</h3>    

Read the slides and refer to the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_5/line_segment_intersection.mp4).    

<h3 id="5_2_3">5.2.3 KD-trees</h3>    

*KD* represents K-dimensional. In this lecture we consider 2D case.   

1. Model and APIs   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_24.png)   

2. Grid implementation: concepts and problem    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_25.png)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_26.png)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_27.png)  

**Solution:** Use a tree to represent a recursive subdivision of 2d space.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_28.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_29.png)   

3. 2d tree - construction   

Recursively partition plane into two half-planes.  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_30.png)    

4. 2d tree - implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_31.png)   

5. Case study    

* Range search in a 2d tree   

Very similar to searching in a normal BST. (For example: rect lies at the left of node 1, so go to the left link...)    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_32.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_33.png)  

* Nearest neighbor search in a 2d tree   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_5/NN_2d_tree.MOV).   
**Note how to cut out the subtrees that cannot contain closer points.**    
The following animation may help to understand.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/NN_2DTree_animation.gif)   

<h3 id="5_2_4">5.2.4 Interval search trees</h3>    

1. Model and APIs   

**Nondegeneracy assumption:** No two intervals have the same left endpoint.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_34.png)     
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_35.png)     

2. Interval search trees representation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_36.png)   

3. Insertion    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_37.png)   

4. Search   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_38.png)   

**Correctness**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_39.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_40.png)   

5. Analysis   

**Implementation** Use a red-black BST to guarantee performance.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_5_41.png)   

<h3 id="5_2_5">5.2.5 Rectangle intersection</h3>    

Read the slides.  
