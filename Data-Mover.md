# Data Mover

The Data Mover moves data efficiently and securely between Indelible FS components.  When data needs to be moved, a Network Data Descriptor is created.
The Network Data Descriptor contains a hash of the data along with the information of how to access the data.  If the size of the data is small, it may 
be contained within the Network Data Descriptor.

Data is moved between a Source and a Receiver.  
Before a Network Data Descriptor is sent, it is registered with a Data Mover Session at the Source mover.
Data Mover Sessions are identified by a DataMoverSessionID.  Each Mover that can receive from the Session must have a SessionAuthentication token that is
presented when setting up access to the Session.

Connections between Source and Receiver occur over SSL sockets or local (Unix domain) sockets.

When data is requested from a NetworkDataDescriptor via the getData method, the NetworkDataDescriptor finds the local runtime's DataMoverReceiver and
invokes the DataMoverReceiver.getDataFromDescriptor method.  If the data is contained within the NetworkDataDescriptor it is immediately returned.  Otherwise,
the DataMoverReceiver checks to see if it has a connection already open to the source described in the descriptor.  If not, it attempts to open a connection.
After the connection has been established, the DataMoverReceiver sends an open session command to the receiver using the SessionAuthentication token that was previously
registered.

If the connection to the source fails, an exception is thrown.  Typically the reason for the connection failure is network asymmetry caused by a firewall or NAT.
Data mover requests are usually the end result of a read or write request from a client to a server.  Read requests from a client to a server require that the
client be able to connect to the server, so the DataMoverReceiver connection to the DataMoverSource will usually succeed, unless there has been some kind
of a network partition between the time the read request returned with the NetworkDataDescriptor and the time that the data is requested.  Write requests,
however, will cause the server's DataMoverReceiver to attempt to connect to the client's DataMoverSource.  At this point, the firewall/NAT may interfere in
the request.  The client should catch the exception from the write request and open a reverse connection from its DataMoverSource to the server's DataMoverReceiver.
This is usually handled by the server proxy.  Once the reverse connection has been established the client should retry the write request.  Once the session has
been established and cached subsequent requests will use it.

If the connection and session are established, the DataMoverReceiver sends a request for the NetworkDataDescriptor ID to the DataMoverSource.  The DataMoverSource
validates that the ID has been registered to the session and if it has, returns the data to the DataMoverReceiver.

The Data Mover protocol can be invoked asynchronously so that data may be streamed.  It is also possible to forward SessionAuthentications and NetworkDataDescriptors
for third-party I/O.  In this way multiple servers can be involved in the control flow but data can flow directly between the client and the server
that has the data without being copied by each of the intervening servers.
