[Home](../) ▸ [Wiki](./) ▸ [[About]] ▸ **What is a labeled property graph?**

---

[[images/labeled_property_graph.png]]
<sub>
**Figure 1** A simple labeled property graph.
</sub>

The labeled property graph model consists of a set of nodes (sometimes called vertices) V and edges (sometimes called arcs or links) E. An edge is always related to exactly two nodes with a fixed direction from a start to an end node, defining the property graph as a directed graph. Apart from that, two nodes can be connected by multiple edges at the same time, thus being a multigraph. Both, nodes and edges, can store a set of key-value pairs, called properties and nodes can be tagged with labels additionally.

#### Neo4J's terminology

Neo4J refers to edges as relationships.