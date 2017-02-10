Graph is the main object within graph-dsl.

```groovy
def graph = new Graph()
```

Edges and vertices my be added with the edge() and vertex() methods.

```groovy
graph.with {
    vertex 'A'
    vertex 'B'
    vertex 'C'
    vertex 'D'

    edge 'A', 'B'
    edge 'A', 'C'
    edge 'B', 'D'
    edge 'C', 'D'
}
```

