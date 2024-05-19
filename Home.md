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

There is a potential issue of a node appearing twice in the topological sort order.  We must investigate whether this is possible by analysing the algorithm and exercising it with inputs crafted to bring out this behaviour.  An example might be a Node with two outputs connected to different nodes.  We will employ simple behaviours as a double for the real ones.  Typically a node will just copy its inputs to its outputs to simulate a process or copy an internal port to an output which is a real constant.

## Dear ImGUI integration

This is an immediate mode GUI library that emphasizes simplicity, suitable for real-time applications such as games.
There is another library that uses ImGUI to draw nodes, select and connect them.  However, it seems to define the model too, making it incompatible with nodebackend.

The next best thing is to use it as a starting point for a Dear ImGUI-based node editor for nodebackend.  It provides bezier operations useful for drawing curves to connect the nodes.
