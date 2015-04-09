## Authentication Server

Indelible FS is a distributed system with many servers and clients interacting.  
All network communications is done using TLS authentication at minimum.
Whenever a TLS connection is established in Indelible FS, both client and server must present certificates that have
been signed by a recognized Authentication Server.

In Indelible FS, we identify Entities and Users.  Entities are the means by which Users interact with Indelible Objects.  Both 
clients and servers are assigned Entity ID's.  An Entity ID may identify a host/client pair, for example an Indelible FS client
or Indelible Backup client.  Restrictions may be put on which Users can be represented by an Entity.  We can use this, for example,
to restrict access so that Users from Company A can only be represented by Entities that are part of the Company A group.  If an
attacker attempts to impersonate the user from another system they will be rejected.

The first step for any interaction with the Indelible FS system is an Authentication Server request to authenticate the
Entity.
