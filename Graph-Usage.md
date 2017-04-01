Graph is the main object within graph-dsl.

```groovy
def graph = new Graph()
```

The graph method is a good entry point to the dsl.

```groovy
import static graph.Graph.graph
graph {
    ...
}
```

Edges and vertices my be added with the edge() and vertex() methods. These methods have many features.

# Create two vertices and one edge

```groovy
vertex 'a'
vertex 'b'
edge 'a', 'b'
```

```groovy
vertex {
    name = 'a'
    connectsTo 'b'
}
```

```groovy
vertex ('a') {
    connectsTo 'b'
}
```

```groovy
edge 'a', 'b'
```

# Create many vertices at once

    vertex 'a', 'b', 'c'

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

Edges and vertices can be added with traits.

```groovy
graph.with {
    vertex name: 'E', traits: [LinkedHashMap]
    edge one: 'C', two: 'E', traits: [Weight]
}
```

A third set of methods for vertex and edge allows for a closure to be passed that allows a developer to configure the resulting vertex or edge.

```groovy
graph.with {
    vertex name: 'E', traits: [LinkedHashMap], {
        key = 'value'
    }
}