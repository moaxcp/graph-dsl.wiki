My original idea was to use traits to change the behavior of a Graph object. When I ran into trouble I came up with this script to simplify the use case.

```groovy
#!/usr/bin/env groovy
class Edge {}
trait DirectedEdge {}
class Graph {
    def edge() {
        newEdge()
    }
    def newEdge() {
        return new Edge()
    }
}
trait DirectedGraph {
    def newEdge() {
        return new Edge().withTraits(DirectedEdge)
    }
}

def graph = new Graph()
assert graph.newEdge() instanceof Edge : 'newEdge returns Edge'
assert graph.edge() instanceof Edge : 'edge returns an Edge'

def dgraph = new Graph() as DirectedGraph
assert dgraph.newEdge() instanceof DirectedEdge : 'newEdge returns DirectedEdge'
assert dgraph.edge() instanceof DirectedEdge : 'edge returns DirectedEdge'
```

It turns out that traits do not work the way I expected. The final assert fails which is one of the keys to changing the behavior of Graph to work like a DirectedGraph.

When I got stuck I asked [this question](http://stackoverflow.com/questions/41787144/why-doesnt-edge-return-a-directededge) on stack overflow.

```groovy
#!/usr/bin/env groovy
class Edge {}
trait DirectedEdge {}
class Graph {
    def apply(Class pluginClass) {
        def plugin = pluginClass.newInstance()
        plugin.apply(this)
    }
    def edge() {
        newEdge()
    }
    def newEdge() {
        return new Edge()
    }
}

class DirectedGraph {
    def apply(Graph graph) {
        graph.metaClass.newEdge = { ->
            return graph.&newEdge().withTraits(DirectedEdge)
        }
    }
}

def graph = new Graph()
assert graph.newEdge() instanceof Edge : 'newEdge returns Edge'
assert graph.edge() instanceof Edge : 'edge returns an Edge'

def dgraph = new Graph()
dgraph.apply DirectedGraph
assert dgraph.newEdge() instanceof DirectedEdge : 'newEdge returns DirectedEdge'
assert dgraph.edge() instanceof DirectedEdge : 'edge returns DirectedEdge'
```