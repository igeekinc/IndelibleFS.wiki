#Version

An IndelibleVersion consists of a 64 bit timestamp and a 32 bit uniquifier.  Versions are created whenever an object is modified and the transaction committed.  Multiple modifications within a transaction only generate one version.  The version time is the time when the transaction is committed.

A version can be set for accessing a [[Collection]] or [[Volume]].  The version specified does not need to match any versions that exist in the Collection/Volume.  When objects are accessed, the most recent version of the object less than or equal to the version specified will be returned.

[IndelibleVersion JavaDoc] (http://igeekinc.github.io/IndelibleFSClient/javadoc/index.html?com/igeekinc/indelible/indeliblefs/core/IndelibleVersion.html)