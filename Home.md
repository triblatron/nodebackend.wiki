Welcome to the nodebackend wiki!

The evaluation of nodes will proceed thus:

* Perform a topological sort of the graph
* for each node in the order do
  * call node.update()
    * Evaluate the inputs and set the outputs 
    * for each port do
      * for each outgoing connection do
        * copy the output value to the input port using a SetVisitor

There may be an optimisation where we only copy the outputs that have changed but we will still need a virtual call to determine this.

We need to finish benchmarking and choose a Port implementation that is performant enough without imposing limitations such as having to cast it to a concrete type to set its value.
