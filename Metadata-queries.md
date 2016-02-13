This page collects input that guides the design of the API to query and analyze metadata.

### Operations

* Basic operations
  * *Filter:* as in SQL
  * *Project:* as in SQL
  * *Outer/inner equi-join:* connect metadata and schema elements that pertain to the same schema elements (e.g., find INDs whose right-hand side is also a UCC)
  * *Key-based/global aggregation:* group a collection of metadata elements (either by a key or all of them) and aggregate some non-key attributes with an aggregation function, such as `min`, `max`, `count`, `count-distinct`, `avg`, and `collect`
  * *Sort:* as in SQL
* Graph operations
  * *Clustering:* cluster based on the graph's topology
  * *Connected components*
  * *Transitive reduction:* remove edges of a graph that could be inferred from transitivity
  * *PageRank* 
* Data mining operations
  * *Clustering:* based on a user-defined distance function
  * *Frequent item sets / association rule mining*
  * *Classification/regression:* supervised learners/classifiers, such as SVMs, kNN, and logistic regression