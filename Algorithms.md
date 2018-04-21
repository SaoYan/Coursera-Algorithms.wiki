* [Week 1](#week_1)
  * [Union Find](#union_find)
    * [Algorithm 1 - Quick Find](#quick_find)
    * [Algorithm 2 - Quick Union](#quick_union)
    * [Improvement 1 - Weighted Quick Union](#weighted_quick_union)
    * [Improvement 2 - Path Compression](#path_compression)
    * [Summary](#union_find_summary)
    * [Application - Percolation](#percolation)

<h1 id="week_1">Week 1</h1>

<h2 id="union_find">Union-Find</h2>

Model the problem  

***Dynamic connectivity:*** Given a set of N objects.  
* Union command: connect two objects.  
* Find/connected query: is there a path connecting the two objects?

***Connections***.  
We assume "is connected to" is an equivalence relation:  
* Reflexive: *p* is connected to *p*.  
* Symmetric: if *p* is connected to *q*, then *q* is connected to *p*.  
* Transitive: if *p* is connected to *q* and *q* is connected to *r*,
then *p* is connected to *r*.  

***Connected components***  
Maximal set of objects that are mutually connected.

***Implementing the operations***  
* Union command: Replace components containing two objects
with their union.  
* Connected query: Check if two objects are in the same component.

<h3 id="quick_find">Algorithm 1 - Quick Find</h3>

1. Data structure
Integer array id[] of length N; p and q are connected if and only if they have the same id.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_1.png)
* Union command: To merge components containing p and q, change all entries whose id equals id[p] to id[q].  
* Connected query: Check if p and q have the same id.  

2. Implementation  
[Get access to complete code.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_1/QuickFind)
```
public class QuickFindUF {
  private int[] id;

  // initialization
  public QuickFindUF(int N) {
    id = new int[N];
    for (int i = 0; i < N; i++)
      id[i] = i;
  }

  // quick find
  public boolean isConnected(int p, int q) {
    boolean flag;
    try {
      flag = (id[q] == id[p]);
    }
    catch (ArrayIndexOutOfBoundsException e) {
      String error = String.format("index should be from 0 to %d\n", id.length-1);
      throw new RuntimeException(error);
    }
    return flag;
  }

  // union command
  public void union(int p, int q) {
    int pid, qid;
    try {
      pid = id[p];
      qid = id[q];
    }
    catch (ArrayIndexOutOfBoundsException e) {
      String error = String.format("index should be from 0 to %d\n", id.length-1);
      throw new RuntimeException(error);
    }
    for (int i =0; i < id.length; i++) {
      if (id[i] == pid)
        id[i] = qid;
    }
  }
}
```

3. Time complexity  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_2.png)

<h3 id="quick_union">Algorithm 2 - Quick Union</h3>

1. Data structure
Integer array id[] of length N; id[i] is parent of i.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_3.png)
* Union command: To merge components containing p and q, set the id of p's root to the id of q's root.  
* Connected query: Check if p and q have the same root.  

2. Implementation  
[Get access to complete code.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_1/QuickUnion)
```
public class QuickUnionUF {
  private int[] id;

  public QuickUnionUF(int N) {
    id = new int[N];
    for (int i =0; i < N; i++) {
      id[i] = i;
    }
  }

  private int findRoot(int p) {
    while (p != id[p])
      p = id[p];
    return p;
  }

  public boolean isConnected(int p, int q) {
    boolean flag;
    try {
      flag = (findRoot(q) == findRoot(p));
    }
    catch (ArrayIndexOutOfBoundsException e) {
      String error = String.format("index should be from 0 to %d\n", id.length-1);
      throw new RuntimeException(error);
    }
    return flag;
  }

  public void union(int p, int q) {
    int rootp, rootq;
    try {
      rootp = findRoot(p);
      rootq = findRoot(q);
    }
    catch (ArrayIndexOutOfBoundsException e) {
      String error = String.format("index should be from 0 to %d\n", id.length-1);
      throw new RuntimeException(error);
    }
    id[rootp] = rootq;
  }
}
```

3. Time complexity  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_4.png)

<h3 id="weighted_quick_union">Improvement 1 - Weighted Quick Union</h3>

1. The model  
* Goal: avoiding tall trees
* Keep track of size of each tree (number of objects).
* Always link root of smaller tree to root of larger tree.
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_5.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_6.png)

2. Implementation  
[Get access to complete code.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_1/WeightedQuickUnion)
Function *isConnected*: unchanged  
Function *union*: changed
```
if (size[rootp] < size[rootq]) {
  id[rootp] = id[rootq];
  size[rootq] += size[rootp];
}
else {
  id[rootq] = id[rootp];
  size[rootp] += size[rootq];
}
```

3. Analysis  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_7.png)  
**Proof**  
The depth of *x* increases by 1 whenever tree *T1* containing *x* is merged into another tree *T2*.  
* The size of the tree containing *x* at least doubles since | *T2* | ≥ | *T1* |.  
* Size of tree containing x can double at most *log2 N* times.  
Thus the depth of *x* increases for at most *log2 N* times.  
Based on the above proposition, the time complexity of weighted quick union is as follows.
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_8.png)

<h3 id="path_compression">Improvement 2 - Path Compression</h3>

1. The model  
Just after computing the root of p, set the id of each examined node to point to that root.  
Look at this simple demo:  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_9.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_10.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_11.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_12.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_13.png)  

2. Implementation  
[Get access to complete code.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_1/WeightedQuickUnionPC)
Modify the function *findRoot*.  
* "Full" Path Compression (just like the above demo): add second loop to *root()* to set the *id[]* of each examined node to the root.  
* "Half" Path Compression: Make every other node in path point to its grandparent (thereby halving path length).  
```
private int findRoot(int p) {
  while (p != id[p]) {
    id[p] = id[id[p]];
    p = id[p];
  }
  return p;
}
```

3. Analysis  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_14.png)

<h3 id="union_find_summary">Summary</h3>

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_15.png)

<h3 id="percolation">Application - Percolation</h3>

The model: refer to the slides.

[Get access to source code.]()
