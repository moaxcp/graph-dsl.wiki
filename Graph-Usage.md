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

## vertex(String) and edge(String, String)
```groovy
vertex 'a'
vertex 'b'
edge 'a', 'b'
```

## vertex(Closure)

```groovy
vertex {
    name = 'a'
    connectsTo 'b'
}
```

## vertex(String, Closure)
```groovy
vertex ('a') {
    connectsTo 'b'
}
```

## edge(String, String)
```groovy
edge 'a', 'b'
```

# Create many vertices at once

## vertex(String...)

```groovy
vertex 'a', 'b', 'c'
```

# Create a graph using edge(String, String)

```groovy
graph {
    edge 'A', 'B'
    edge 'A', 'C'
    edge 'B', 'D'
    edge 'C', 'D'
}
```

# Traits

Vertices and edges can have traits. Traits may add properties and methods.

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