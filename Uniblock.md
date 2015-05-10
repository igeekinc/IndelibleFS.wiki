#Uniblock

Uniblock is Indelible's bottom layer data store.  Uniblock stores variable length, immutable segments.  Segments are identified by a CASIdentifier, which consists of a SHA1 hash and the segment length and also by an [[Object ID]].

Uniblock also provides the [[Collection]] abstraction, which is equivalent to a volume.  A Collection consists of a set of segments and a meta data resource, identified by a CASCollectionID [[Object ID]].

Uniblock supports versioned and unversioned segments.  Unversioned segments are assigned a CASSegmentID (Object ID) when they are stored.  Versioned segments are stored with an ObjectID provided when the segment is created.

Segments may be retrieved by CASIdentifier (hash value) or by Object ID.

Each Indelible FS instance has a single Uniblock [CASStoreManager] (http://igeekinc.github.io/IndelibleFS/javadoc/index.html?com/igeekinc/indelible/indeliblefs/uniblock/casstore/CASStoreManager.html) instance.  The CASStoreManager allocates CASStoreCollection connections to Collections and 
stores data using [[CASStore]] plugins.  There may be multiple CASStores attached to a CASStoreManager and they may use different implementations.  CASStores may be local or remote.

Multiple implementations are possible.  The current implementation [[dbcas]] uses a SQL database (PostgreSQL usually) to manage metadata and transactions.