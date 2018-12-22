* [5.1 Balanced Search Trees](#5_1)    
  * [5.1.1 2-3 search trees](#5_1_1)  
  * [5.1.2 Left-leaning red black BSTs](#5_1_2)  
  * [5.1.3 B-trees](#5_1_3)  
* [5.2 Geometric Applications](#5_2)   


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

<h3 id="5_1_3">5.1.3 B-trees</h3>  

<h2 id="5_2">5.2 Geometric Applications</h2>    
