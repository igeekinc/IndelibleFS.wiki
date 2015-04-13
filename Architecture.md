# Indelible FS Architecture

[[Object ID]] - All Indelible Objects are identified by a globally unique ID called an Indelible Object ID

[[Version]] - All Indelible Objects have one or more versions that can be accessed.

[Firehose] (https://github.com/igeekinc/iGeekCommon/wiki/Firehose) - Asynchronous RPC mechanism used to connect Indelible FS components

[[Authentication Server]] - Authenticates and authorizes communications between Indelible FS components

[[Data Mover]] - Moves data between Indelible FS servers and clients, choosing the highest performance path

[[Immutable Objects]] - Indelible FS Objects are "immutable" - once a Object ID/Version ID tuple has been committed, the data and meta-data associated with that tuple can be deleted but not changed.

[[Uniblock]] - Bottom level of Indelible FS, provides Content Addressable Storage (CAS)

[[Transactions]] - Indelible FS is a transaction based filesystem and supports very large transactions

[[IndelibleFS]] - Hierarchical filesystem layer (POSIX compatible)

[[Garbage Collection]]