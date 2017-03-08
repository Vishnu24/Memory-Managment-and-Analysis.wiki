Here I am describing types of memory leaks can be available in java application.
There are four common categories of memory usage problems in Java:

* Java heap memory leaks
* Heap fragmentation
* Insufficient memory resources
* Native memory leaks.

n general, a Java heap memory leak results when an application unintentionally (due to program logic error) holds on to references to objects that are no longer required. These unintentional object references prevent the built-in Java garbage collection mechanism from freeing the memory used by these objects. Common causes for these memory leaks are:

1. Insertion without deletion into collections
1. Unbounded caches
1. Un-invoked listener methods
1. Infinite loops
1. Too many session objects
1. Poorly written custom data structures.