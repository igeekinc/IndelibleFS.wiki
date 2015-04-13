# Transactions

Indelible FS supports transactions.  The semantics of Indelible FS transactions are similar to SQL transactions with [multiversion concurrency control] (http://en.wikipedia.org/wiki/Multiversion_concurrency_control).

Transactions are provided by IndelibleServerConnectionIF and CASCollectionConnection connections.
Once a transaction is started, no changes made by other transactions will be visible on that connection.  The changes made inside of a transaction are not visible until the transaction is committed.

Transactions may be committed or rolled back.  At commit time, a [[Snapshot]] may be created or a Snapshot may be made later.

A [[Version]] is created when the transaction is committed.  The Version is timestamp/uniqifier are allocated when the transaction is commited.