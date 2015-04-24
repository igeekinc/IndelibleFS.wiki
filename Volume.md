Volume
======

A volume is a collection of [[IndelibleFSFileObject|IndelibleFSObject]]s identified by an [[IndelibleFSObjectID|Object-ID]] with associated metadata.

A volume has a set of core metadata in the resource named `com.igeekinc.indelible.indeliblefs.core.volumeResources`. Some of these properties are read-only.  The following properties are defined

|Property name|Use|User settable|
--------------|---|-------------|
|com.igeekinc.indelible.indeliblefs.core.volumeName|Name of the volume|Y|

A volume may have snapshots defined on it.  A snapshot identifies a [[version]] that should be kept.  Snapshots are defined in the resource named `com.igeekinc.indelible.indeliblefs.core.volumeSnapshots`


[[Javadoc|http://igeekinc.github.io/IndelibleFSClient/javadoc/com/igeekinc/indelible/indeliblefs/IndelibleFSVolumeIF.html]]