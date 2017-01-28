graphs will be a script. The script will be the dsl. This is very similar to how Gradle does things. The following creates a graph with two nodes and one edge.

    import traits.Weight //adds weight(Closure c) and getWeight()
    import traits.Value //adds value property

    graphTraits Weight //this graph has the Weight trait and will always have the Name trait

    name = 'job1'
    weight { //may want a getVerticeWeight and getEdgeWeight from two different graph traits.
        vertices.inject(0) { sum, vertice ->
            sum + vertice.value.size()
        } + edges.inject(0) { sum, edge ->
            sum + edge.value.size()
        }
    }

    verticeTraits Weight, Value //all vertices will always have the name trait but other traits can be added.

    vertice('step1') {
        value = new OutputStep()
        weight = { value.size() }
    }

    vertice('step2') {
        value = new InputStep()
        weight = { value.size() }
    }

    edgeTraits Weight, Value //edges do not have Name for now. Perhaps they should

    edge {
        first = 'step1'
        second = 'step2'
        value = new LinkedBlockingQueue()
        weight {
            value.size()
        }
    }

Vertices could have traits like OutputQueueOne, OutputQueueTwo, and InputQueueOne. These can represent the queues. There can be traits for and start() method on graph startup, step() can be added by a trait for work, end() can be added for the end of the graph working.

The graph can be composed of verteces that have these traits and algoriths can be used to create executor tasks from the graph.
