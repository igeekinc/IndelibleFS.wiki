#Immutable Objects

One of the design goals of Indelible FS is to allow for distributed access and updates, even in the event of network partitions.  Since all data in Indelible FS is identified by a [[CASIdentifier]], data is not changeable - it can be released but changing the data will change the CASIdentifier.  Since an object's metadata is itself identified by a CASIdentifier, making the objects immutable is a logical step.

When objects are immutable, many of the problems of keeping objects in sync go away.  There are new problems introduced, of course, but the benefits seem to outweigh the problems so far.

