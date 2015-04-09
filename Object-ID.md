# Indelible Object ID
Design criteria

World wide uniqueness

Distributed generation

Non-informative – an OID is just an OID, not a disk address, host reference, etc.

Uses a [[generator ID]] + timestamp + uniquifier to be unique.  Generator ID provides global uniqueness, 
ObjectIDFactory ensures that OIDs produced with a given generator ID are unique.

OIDs are typed for convenience

All Indelible objects have an OID except for OID Generators which have a Generator ID

<table>
<tr><td>Field</td><td>Size (Bytes)</td></tr>
<tr><td>Version</td><td>1</td></tr>
<tr><td>Type</td><td>1</td></tr>
<tr><td>Generator ID</td><td>16</td></tr>
<tr><td>Timestamp</td><td>8</td></tr>
<tr><td>Uniquifier</td><td>4</td></tr>
<tr><td>Reserved</td><td>2</td></tr>
</table>

[ObjectID JavaDoc](http://igeekinc.github.io/iGeekCommon/javadoc/index.html?com/igeekinc/indelible/oid/ObjectID.html)