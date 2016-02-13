This page collects input that guides the design of the API to query and analyze metadata.

### Goals

The goal of the metadata query API is to let users analyze and interactively explore the metadata stored in a metadata store. In particular, we want to attain the following goals:

* **Ease of use.** The API should be rather high-level and offer a rich set of operations. In particular, it should hide data modeling details of the underlying persistence layer, be it SQLite or Cassandra.
* **Polyglot data modeling.** Different types of metadata adhere to different data models beyond the relational model and some types of metadata even have multiple interpretations. For instance, UCCs and INDs can basically be modeled as a set of sets. However, INDs can moreover be interpreted as (hyper-)graph. We want to accommodate as much data models as possible to support a wide set of analytical operations. Besides that, it should be possible to mix the different data models to compose complex, rich analytics.
* **Extensibility.** Although, we plan to offer a rich set of operations, the API should be extensible by custom operators. This is of high importance, as new use cases might entail highly specialized operators.

### Data models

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
* Specialized
  * *PK/FK classification*

### Supposed queries