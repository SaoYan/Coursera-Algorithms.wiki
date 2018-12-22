* [6.1 Hash Tables](#6_1)    
  * [6.1.1 Hash functions](#6_1_1)  
  * [6.1.2 Separate chaining](#6_1_2)
  * [6.1.3 Linear probing](#6_1_3)  
  * [6.1.4 Hash table context](#6_1_4)  
* [6.2 Symbol Table Applications](#6_2)   
  * 6.2.1 Sets  
  * 6.2.2 Dictionary clients  
  * 6.2.3 Indexing clients  
  * 6.2.4 Sparse vectors   


<h1 id="week_6">Week 6</h1>      

<h2 id="6_1">6.1 Hash Tables</h2>     

**Hashing - basic plan**  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_1.png)   

Two collision resolution methods: separate chaining ([6.1.2](#6_1_2)), linear probing ([6.1.3](#6_1_3)).   

<h3 id="6_1_1">6.1.1 Hash functions</h3>   

1. Basic idea   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_2.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_3.png)   

2. Java library implementations   

* integers, booleans, and doubles   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_4.png)   

* strings    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_5.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_6.png)    

* user-defined types   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_7.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_8.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_9.png)   

3. Modular hashing    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_10.png)    

4. Uniform hashing assumption   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_14.png)   

<h3 id="6_1_2">6.1.2 Separate chaining</h3>    

1. Basic idea   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_11.png)   

2. Java implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_12.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_13.png)   

3. Analysis  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_15.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_16.png)    

Hashing is preferred:  
* for short keys where the hash function is easy to compute    
* where we don't need ordered symbol table operations    

<h3 id="6_1_3">6.1.3 Linear probing</h3>   

1. Basic idea    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_17.png)    

2. Java implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_18.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_19.png)   

3. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_20.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_21.png)   

<h3 id="6_1_4">6.1.4 Hash table context</h3>   

For more details, read the slides and refer to the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_6/hash_tables_context.mp4).   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_6_22.png)   

<h2 id="6_2">6.2 Symbol Table Applications</h2>    

Read the slides.   
