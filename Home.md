NetflixGraph is a compact in-memory data structure used to represent directed graph data.  You can use NetflixGraph to vastly reduce the size of your application's memory footprint, potentially by an "order of magnitude":http://techblog.netflix.com/2013/01/netflixgraph-metadata-library_18.html or more.  If your application is I/O bound, you may be able to remove that bottleneck by holding your entire dataset in RAM.  This may be possible with NetflixGraph; you'll likely be very surprised by how little memory is actually required to represent your data.

NetflixGraph provides an API to translate your data into a graph format, compress that data in memory, then serialize the compressed in-memory representation of the data so that it may be easily transported across your infrastructure.

NetflixGraph can be used to maintain any data, so long as it is "phrased" in the form of a directed graph.  To learn more about representing data sets as directed graphs, see [[Directed Graph Representation]].

Support for NetflixGraph can be obtained through the "NetflixGraph google group":https://groups.google.com/group/netflix-graph.

h2. Sections

# [[Usage]]
# [[Compact Representations]]
# [[Connection Models]]
# [[Directed Graph Representation]]