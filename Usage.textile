h2. Graph Lifecycle

Use of the NetflixGraph library is expected to generally follow a lifecycle:

# Define an "NFGraphSpec":http://netflix.github.com/netflix-graph/javadoc/index.html?com/netflix/nfgraph/spec/NFGraphSpec, which serves as the schema for the graph data.
# Instantiate an "NFBuildGraph":http://netflix.github.com/netflix-graph/javadoc/index.html?com/netflix/nfgraph/build/NFBuildGraph, then populate it with connections.
# Compress the NFBuildGraph, which will return a representation of the data as an NFCompressedGraph.
# Serialize the "NFCompressedGraph":http://netflix.github.com/netflix-graph/javadoc/index.html?com/netflix/nfgraph/compressed/NFCompressedGraph to a stream.  Netflix, for example, has a use case which streams this graph to Amazon Web Service's S3.
# Deserialize the stream where the compact in-memory representation of the graph data is necessary.

p=. !http://netflix.github.com/netflix-graph/images/nfgraph-usage.gif!

Your code to create the graph will resemble the following:

bc.. NFGraphSpec spec = new NFGraphSpec( ... );

NFBuildGraph buildGraph = new NFBuildGraph(spec);

for( ... each connection between nodes ... ) {
    graph.addConnection( ... );
}

NFCompressedGraph compressedGraph = buildGraph.compress();

OutputStream os = ... stream to where you want the serialized data ...;

compressedGraph.writeTo(os);

p. And your code to read the graph back into memory will resemble:

bc.. InputStream is = ... stream from where the serialized data was written ...;

NFGraph graph = NFCompressedGraph.readFrom(is);

h2. Defining a Schema

p. Before creating a graph, you will need to create an NFGraphSpec, which serves as a schema for your graph.  The schema defines the types of nodes in your graph, and the properties which are available for each type of node.  <p/>

For example, we may have a node type "Actor" and a node type "Movie".  "Actor" may point to "Movie" by some property "starredIn".  If this is a sufficient description of our data, we might define the following schema:

bc.. import static com.netflix.nfgraph.spec.NFPropertySpec.MULTIPLE;
import static com.netflix.nfgraph.spec.NFPropertySpec.COMPACT;

NFGraphSpec spec = new NFGraphSpec(
	new NFNodeSpec(
		"Actor",
		new NFPropertySpec("starredIn", "Movie", MULTIPLE | COMPACT)
	),
	new NFNodeSpec("Movie")
);

p. Notice the final parameter in the NFPropertySpec constructor.  Each property is configured with options described as constants in the class com.netflix.nfgraph.spec.NFPropertySpec.  One property from each of the following groups may be chosen.  These properties can be mixed and matched to describe a property specification:

bq.. SINGLE or MULTIPLE
COMPACT or HASH
GLOBAL or MODEL_SPECIFIC

p. SINGLE properties will allow zero or one connection per node.  MULTIPLE properties will allow 0 to many connections.

COMPACT properties will be represented in an NFCompressedGraph as variable-byte deltas.  HASH properties will be represented as variable-byte hashed arrays.  See [[Compact Representations]] for more details.

GLOBAL properties will not segregate connections into connection models.  MODEL_SPECIFIC properties will.  See [[Connection Models]] for more details.

If options from each group are not chosen, the defaults are MULTIPLE | COMPACT | GLOBAL.

A graph specification contains multiple node specification, and each node specification contain multiple property specifications:

bc.. import static com.netflix.nfgraph.spec.NFPropertySpec.MULTIPLE;
import static com.netflix.nfgraph.spec.NFPropertySpec.COMPACT;
import static com.netflix.nfgraph.spec.NFPropertySpec.HASH;

NFGraphSpec movieSpec = new NFGraphSpec(
	new NFNodeSpec(
		"Actor",
		new NFPropertySpec("starredIn", "Movie", MULTIPLE | COMPACT),
		new NFPropertySpec("costarredWith", "Actor", MULTIPLE | HASH)
		new NFPropertySpec("premieredIn", "Movie", SINGLE),
	),
	new NFNodeSpec(
		"Movie",
		new NFPropertySpec("rated", "Rating", SINGLE),
		new NFPropertySpec("starring", "Actor", MULTIPLE | HASH)
	),
        new NFNodeSpec("Rating")
);

h2. Building the Graph

Now that you've defined the schema for the graph, you'll need to populate it with some actual data.  The first step is to instantiate an NFBuildGraph with your schema.  Let's use the schema from above:

bc. NFBuildGraph buildGraph = new NFBuildGraph(movieSchema);

Now let's say we want to add a movie "The Matrix", starring "Keanu Reeves" and "Laurence Fishburne", which is rated "R".

In the NetflixGraph library, each node in your graph is expected to be uniquely represented as a "type" and "ordinal".  Each "type" will be referred to as a String.  An "ordinal", in this sense, is an integer that uniquely defines the node given its type.  For each type, we start by numbering each of our unique objects from 1 to n.  NetflixGraph provides an efficient and simple mechanism for doing this with the class "OrdinalMap":http://netflix.github.com/netflix-graph/javadoc/index.html?com/netflix/nfgraph/util/OrdinalMap.  


Let's say we want to refer to our nodes by their String representations.  We can use the OrdinalMap to assign ordinals as follows:

bc.. OrdinalMap<String> movieOrdinals = new OrdinalMap<String>();
OrdinalMap<String> actorOrdinals = new OrdinalMap<String>();
OrdinalMap<String> ratingOrdinals = new OrdinalMap<String>();

int matrixOrdinal = movieOrdinals.add("The Matrix");

int keanuOrdinal = actorOrdinals.add("Keanu Reeves");
int laurenceOrdinal = actorOrdinals.add("Laurence Fishburn");

int ratedROrdinal = ratingOrdinals.add("R");

p. Now this mapping will be maintained so long as we have a handle to the movieOrdinals and actorOrdinals maps.  We can add the relationships between these nodes using:

bc. buildGraph.addConnection("Actor", keanuOrdinal, "starredIn", matrixOrdinal);
buildGraph.addConnection("Actor", laurenceOrdinal, "starredIn", matrixOrdinal);
buildGraph.addConnection("Movie", matrixOrdinal, "starring", keanuOrdinal);
buildGraph.addConnection("Movie", matrixOrdinal, "starring", laurenceOrdinal);
buildGraph.addConnection("Movie", matrixOrdinal, "rated", ratedROrdinal);

p. This graph now has four connections populated.  Now, since we've added all of our connections to the graph, we can compress to obtain a read-only, memory-efficient representation of the connections we've added:

bc. NFCompressedGraph compressedGraph = buildGraph.compress();

h2. Using the Graph

p. Once we have our compressed graph, we can discard the build graph.  We will no longer need it.  Instead, we can use the compressed graph to find out who starred in The Matrix:

bc.. int matrixOrdinal = movieOrdinals.get("The Matrix");

OrdinalIterator iter = compressedGraph.getConnectionIterator("Movie", matrixOrdinal, "starring");

int currentOrdinal = iter.nextOrdinal();

while(currentOrdinal != OrdinalIterator.NO_MORE_ORDINALS) {
	System.out.println(movieOrdinals.get(currentOrdinal) + " starred in The Matrix!");
	currentOrdinal = iter.nextOrdinal();
}

p. Notice the use of an "OrdinalIterator":http://netflix.github.com/netflix-graph/javadoc/index.html?com/netflix/nfgraph/OrdinalIterator above.  You can also choose to retrieve these connections as an "OrdinalSet":http://netflix.github.com/netflix-graph/javadoc/index.html?com/netflix/nfgraph/OrdinalSet, which will allow you to determine the membership of a given node via the contains() operation.  In the case of single connections, you can also retrieve values as a single int:

bc. int ratedOrdinal = compressedGraph.getConnection("Movie", matrixOrdinal, "rating");
System.out.println("The Matrix is rated " + ratingOrdinals.get(ratedOrdinal);

h2. Moving the Data

NetflixGraph is designed to be moved around your application infrastructure.  You may want to build the graph on one machine, then move the compact serialized representation to another or many other machines.  The NFCompressedGraph class defines methods to serialize and deserialize this data to a stream.  For example, we could serialize this data to some file on the hard disk:

bc. OutputStream os = new FileOutputStream("/tmp/some-file");
compressedGraph.writeTo(os);

And then deserialize it later:

bc. InputStream is = new FileInputStream("/tmp/some-file");
NFCompressedGraph sameCompressedGraph = NFCompressedGraph.readFrom(is);

You'll want to decide where this OutputStream writes to, and the details about how this data ends up on the right machine is up to you.  In addition, this data will not automatically include the details about your node, so you will likely want to include this in your serialized representation.  In our example above, we _might_ include these mappings as follows:

bc.. DataOutputStream out = new DataOutputStream(someOutputStream);
serializeNodeDetails(movieOrdinals, out);
serializeNodeDetails(actorOrdinals, out);
serializeNodeDetails(ratingOrdinals, out);
compressedGraph.writeTo(out);
out.close();

... 

public void serializeNodeDetails(OrdinalMap<String> nodeMap, DataOutputStream out) {
	out.writeInt(nodeMap.size());
	for(String node : nodeMap) {
		out.writeUTF(node);
	}
}

p. And then when deserializing:

bc.. DataInputStream is = new DataInputStream(someInputStream);
OrdinalMap<String> movieOrdinals = deserializeNodeDetails(is);
OrdinalMap<String> actorOrdinals = deserializeNodeDetails(is);
OrdinalMap<String> ratingOrdinals = deserializeNodeDetails(is);
NFGraph graph = NFCompressedGraph.readFrom(is);
is.close();

...

public void deserializeNodeDetails(DataInputStream is) {
        int size = is.readInt();
	OrdinalMap<String> map = new OrdinalMap<String>(size);
	for(int i=0;i<size;i++) {
		map.add(is.readUTF());
	}
}

p. Of course, this is just a helpful example.  The serialized representation of your node objects is completely up to you.  The NetflixGraph library only provides functionality to generate a serialized representation of the NFCompressedGraph itself.