# Create a graph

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

It return a graph you can use in the rest of you code.

```groovy
Graph graph = graph {
    ...
}
```

Edges and vertices my be added with the edge() and vertex() methods. These methods are used to configure the edge or vertex using a map, a closure, or both. The methods always return the edge or vertex for further configuration.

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

Vertices and edges can have traits. Traits may add properties and methods. There are a few traits that come with graph-dsl or you can make your own.

```groovy
vertex('E') {
    traits LinkedHashMap
}
edge ('C', 'E') {
    traits Weight
}
```

# Configuring traits