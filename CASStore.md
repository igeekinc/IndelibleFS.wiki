#CASStore

A CASStore stores variable length segments identified by [[CASIdentifier]] (hash ID).  Since the data in the segment is uniquely identified by the CASIdentifier, segments are always immutable.  CASStores can store, retrieve, verify and delete segments.

A CASStore has a CASStoreID ([[Object ID]]) that uniquely identifies it.

Multiple implementations of the CASStore are available.

[[MapDBFSCASStore]] - this is the current default CASStore, stores data using the local file system and a MapDB index
[[S3CASStore]] - Stores data in S3