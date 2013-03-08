NetflixGraph includes the optional concept of "connection models".  You can use NetflixGraph without concerning yourself with connection models, but they may be useful for some use cases.

NetflixGraph is extremely efficient at encoding connections between nodes.  There is a very small, but nonzero overhead cost for each node in the graph which has outgoing connections.  Sometimes, you may be interested in creating multiple graphs over the same set of nodes.  A "connection model" is a set of connections over the nodes in a graph.  A graph may have several connection models.

We can define a property as being segregated into connection models with the NFPropertySpec.PER_MODEL flag.  for these properties, connections should be added to an NFBuildGraph with the API methods which specify a "connectionModel" parameter.  Connections added for a connection model will be visible only for that model.

If we expand on the example from the [[Usage]] page, the movie "The Matrix" is rated "R" in the United States.  However, in Australia, it is rated "M".  In this case, we can think of each country as a "connection model".  We can define the NFGraphSpec:

bc.. import static com.netflix.nfgraph.NFPropertySpec.SINGLE
import static com.netflix.nfgraph.NFPropertySpec.MODEL_SPECIFIC

NFGraphSpec spec = new NFGraphSpec(
	new NFNodeSpec(
		"Movie",
		new NFPropertySpec("rated", "Rating", MODEL_SPECIFIC | SINGLE)
	),
	new NFNodeSpec("Rating")
);

p. When we add connections to our buildGraph, we add them to their respective connection models:

bc. buildGraph.addConnection("United States", "Movie", matrixOrdinal, "rated", ratedROrdinal);
buildGraph.addConnection("Australia", "Movie", matrixOrdinal, "rated", ratedMOrdinal);

And then when we retrieve the connections, we must specify the model as well:

bc. int ratedROrdinal = buildGraph.getConnection("United States", "Movie", matrixOrdinal, "rated");

Use of multiple connection models will add a minimum of one byte per model-specific connection set per node.  As a result, this feature should be used only when the number of connection models is and will remain low.  For the same reason, if multiple properties in your NFGraphSpec are specified as MODEL_SPECIFIC, then each property should ideally be segregated into the same set of models.

!=http://netflix.github.com/netflix-graph/images/connection-model.gif!  