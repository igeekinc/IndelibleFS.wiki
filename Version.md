#Version

An IndelibleVersion consists of a 64 bit timestamp and a 32 bit uniquifier.  Versions are created whenever an object is modified and the transaction committed.  Multiple modifications within a transaction only generate one version.  The version time is the time when the transaction is committed.

[IndelibleVersion JavaDoc] (http://igeekinc.github.io/IndelibleFSClient/javadoc/index.html?com/igeekinc/indelible/indeliblefs/core/IndelibleVersion.html)