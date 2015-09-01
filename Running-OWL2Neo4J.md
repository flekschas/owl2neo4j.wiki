[Home](../) ▸ [Wiki](./) ▸ [[Application]] ▸ **Running OWL2Neo4J**

---

#### Requirements

* [Neo4J][neo4j] up and running
* An [OWL][owl] ontology

#### Import an ontology

```
$ owl2neo4j -o pizza.owl \
            -n "Pizza Ontology" \
            -a pizza \
            -s http://localhost:7474 \
            -u neo4j \
            -p neo4j
```

#### Full interface

`owl2neo4j` is only a wrapper to make the JAR feel more like a normal executable but you can run the JAR directly for sure.

```
usage: java -jar Owl2Graph.jar -a <String> [-h] -n <String> -o <Path> -p
       <String> -s <URL> -u <String> [-v] [--version]
Import OWL into Neo4J as a labeled property graph.

 -a,--abbreviation <String>   Ontology abbreviation (E.g. go)
 -h,--help                    Shows this help
 -n,--name <String>           Ontology name (E.g. Gene Ontology)
 -o,--owl <Path>              Path to OWL file
 -p,--password <String>       Neo4J user password
 -s,--server <URL>            Neo4J server root URL
 -u,--user <String>           Neo4J user name
 -v,--verbosity               Verbose output
    --version                 Show version
```

**Importing large ontologies**:

By default the OWLAPI XML loader has a 64,000 triple limit. To increase the limit and being able to import larger ontologies start `Owl2Neo4J.jar` with `DentityExpansionLimit=<LARGE_NUMBER>` flag like so:

```
$ java -jar -DentityExpansionLimit=10000000 ./build/libs/Owl2Neo4J.jar \
    -o extra-large-pizza.owl \
    -n "Extra Large Pizza Ontology" \
    -a elpo \
    -s http://localhost:7474 \
    -u neo4j \
    -p neo4j
```

[neo4j]: http://neo4j.com/
[owl]: http://www.w3.org/2004/OWL/