* [10.1 Tries](#10_1)    
  * [10.1.1 Introduction](#10_1_1)  
  * [10.1.2 R-way tries](#10_1_2)  
  * [10.1.3 Ternary search tries](#10_1_3)
  * [10.1.4 Character-based operations](#10_1_4)   
* [10.2 Substring Search](#10_2)  
  * [10.2.1 Introduction](#10_2_1)  
  * [10.2.2 Brute force](#10_2_2)  
  * [10.2.3 Knuth-Morris-Pratt](#10_2_3)  
  * [10.2.4 Boyer-Moore](#10_2_4)  
  * [10.2.5 Rabin-Karp](#10_2_5)   


<h1 id="week_10">Week 10</h1>      

<h2 id="10_1">10.1 Tries</h2>     

<h3 id="10_1_1">10.1.1 Introduction</h3>    

1. Review - symbol table  

![](assets/Algorithm_week_10_1.png)    

Q. Can we do better?  
A. Yes, if we can avoid examining the entire key, as with string sorting.    

2. String symbol table API   

![](assets/Algorithm_week_10_2.png)    

3. Cost (Using symbol table implementation)   

![](assets/Algorithm_week_10_3.png)    

This lecture: **tries** - a data structure for efficiently searching with string keys   

<h3 id="10_1_2">10.1.2 R-way tries</h3>    

1. Tries - structure   

![](assets/Algorithm_week_10_4.png)    

2. Search in a trie   

* Search hit   

![](assets/Algorithm_week_10_5.png)    
![](assets/Algorithm_week_10_6.png)    

* Search miss   

![](assets/Algorithm_week_10_7.png)    
![](assets/Algorithm_week_10_8.png)    

3. Insertion into a trie   

![](assets/Algorithm_week_10_9.png)    

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/Tries_Construction_Demo.mp4) for a trie construction demo.    

4. Java implementation   

* Trie representation    

![](assets/Algorithm_week_10_10.png)    

* Java code    

![](assets/Algorithm_week_10_11.png)    
![](assets/Algorithm_week_10_12.png)      

5. Deletion   

![](assets/Algorithm_week_10_13.png)    
![](assets/Algorithm_week_10_14.png)      

6. Analysis   

![](assets/Algorithm_week_10_15.png)    
![](assets/Algorithm_week_10_16.png)      
**Solution**  Ternary search tries   

<h3 id="10_1_3">10.1.3 Ternary search tries</h3>    

1. Structure      

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/TST_Construction_Demo.mp4) for a TST construction demo.    

![](assets/Algorithm_week_10_17.png)      

**Exercise**  Which of the following are not key–value pairs in the TST shown below?   
![](assets/Algorithm_week_10_19.png)    
![](assets/Algorithm_week_10_20.png)      

2. Search   

![](assets/Algorithm_week_10_18.png)      

3. 26-way trie vs. TST   

![](assets/Algorithm_week_10_21.png)      

4. Java implementation   

![](assets/Algorithm_week_10_22.png)      
![](assets/Algorithm_week_10_23.png)      
![](assets/Algorithm_week_10_24.png)      

5. Analysis   

![](assets/Algorithm_week_10_25.png)      

**TST vs. hashing**   
![](assets/Algorithm_week_10_28.png)      

6. TST with R^2 branching at root   

![](assets/Algorithm_week_10_26.png)      
**Note**  need to deal with one- and two-letter words!   
![](assets/Algorithm_week_10_27.png)      

<h3 id="10_1_4">10.1.4 Character-based operations</h3>    

1. String symbol table API   

![](assets/Algorithm_week_10_29.png)      
![](assets/Algorithm_week_10_30.png)      

2. Warmup: ordered iteration   

![](assets/Algorithm_week_10_31.png)      
![](assets/Algorithm_week_10_32.png)      

3. Prefix matches   

![](assets/Algorithm_week_10_33.png)      

4. Longest prefix   

![](assets/Algorithm_week_10_34.png)      
![](assets/Algorithm_week_10_35.png)      

5. Application - T9 texting   

![](assets/Algorithm_week_10_36.png)      

**How to implement** An 8-way trie, where a key is a sequence of numbers and the value is the set of words in the dictionary corresponding to that numeric sequence.     

Why not a TST? (where a key is a sequence of numbers over the 8-digit alphabet (2 to 9) and the value is a set of words)   
Using an 8-way trie will be slightly faster than a TST; since *the alphabet size is so small*, the memory usage of a multi-way trie will not be excessive.     

6. Other advanced data structures   

* Patricia trie    

![](assets/Algorithm_week_10_37.png)      

* Suffix tree   

![](assets/Algorithm_week_10_38.png)      

### String symbol tables summary   

![](assets/Algorithm_week_10_39.png)      

<h2 id="10_2">10.2 Substring Search</h2>     

<h3 id="10_2_1">10.2.1 Introduction</h3>    

1. Intro     

![](assets/Algorithm_week_10_40.png)      

2. Application - Screen scraping    

![](assets/Algorithm_week_10_41.png)      
![](assets/Algorithm_week_10_42.png)      

<h3 id="10_2_2">10.2.2 Brute force</h3>    

1. Brute-force substring search    

Check for pattern starting at each text position.   

![](assets/Algorithm_week_10_43.png)      
![](assets/Algorithm_week_10_44.png)      

**alternate implementation**   

![](assets/Algorithm_week_10_47.png)      

2. Analysis   

* Worst case running time   
Brute-force algorithm can be slow if text and pattern are repetitive.    

![](assets/Algorithm_week_10_45.png)      

**Worst case** ~ M N char compares.     

* Backup issue   

![](assets/Algorithm_week_10_46.png)      

<h3 id="10_2_3">10.2.3 Knuth-Morris-Pratt</h3>    

1. Intuition   

![](assets/Algorithm_week_10_47.png)      

2. Deterministic finite-state automaton (DFA)    

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/Deterministic_Finite_state_Automaton.mp4) for a demo.    

![](assets/Algorithm_week_10_48.png)      

3. Interpretation   

![](assets/Algorithm_week_10_49.png)     

4. Java implementation    

![](assets/Algorithm_week_10_50.png)     

**Could use input stream!**   

![](assets/Algorithm_week_10_51.png)    

5. Build DFA given pattern    

Warmup Demo: [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/Knuth_Morris_Pratt_Construction_Demo.mp4)   

How to build? Systematic way:  

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/Knuth_Morris_Pratt_Construction.mp4) for a demo.    

* Match transition   

![](assets/Algorithm_week_10_52.png)    

* Mismatch transition   

![](assets/Algorithm_week_10_53.png)    
![](assets/Algorithm_week_10_54.png)    

**Java code**    

![](assets/Algorithm_week_10_55.png)    

**Disadvantage** Space issue   
For relatively small alphabets, this is no problem, because the search is so efficient this way.   
But if you're doing this for unicode for a long pattern maybe that's too much memory to devote to the DFA representation.    

6. Analysis    

![](assets/Algorithm_week_10_56.png)    

<h3 id="10_2_4">10.2.4 Boyer-Moore</h3>    

1. Intuition   

* Scan characters in pattern from right to left.   
* Can skip as many as M text chars when finding one not in the pattern.   

![](assets/Algorithm_week_10_57.png)    

2. How much to skip?   

![](assets/Algorithm_week_10_58.png)    
![](assets/Algorithm_week_10_59.png)    
![](assets/Algorithm_week_10_60.png)    
![](assets/Algorithm_week_10_61.png)    

3. Java implementation   

![](assets/Algorithm_week_10_62.png)    
![](assets/Algorithm_week_10_63.png)      

4. Analysis   

![](assets/Algorithm_week_10_64.png)    

<h3 id="10_2_5">10.2.5 Rabin-Karp</h3>    

1. Rabin-Karp fingerprint search    

![](assets/Algorithm_week_10_65.png)    

2. Efficiently computing the hash function   

![](assets/Algorithm_week_10_66.png)    
![](assets/Algorithm_week_10_67.png)    

3. Java code    

![](assets/Algorithm_week_10_68.png)    
![](assets/Algorithm_week_10_69.png)    

**Rabin-Karp substring search example**    
![](assets/Algorithm_week_10_70.png)    

4. Analysis   

![](assets/Algorithm_week_10_71.png)    
![](assets/Algorithm_week_10_72.png)    

### Substring search cost summary    

![](assets/Algorithm_week_10_73.png)    
