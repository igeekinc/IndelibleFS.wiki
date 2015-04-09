# Indelible Object ID
Design criteria

World wide uniqueness

Distributed generation

Non-informative – an OID is just an OID, not a disk address, host reference, etc.

Uses generator ID + timestamp + uniquifier to be unique

OIDs are typed for convenience

All Indelible objects have an OID except for OID Generators which have a Generator ID

## Indelible OID Generator ID
Provides distributed OID generation capability

Difficult to really get something unique, so use as many factors possible

IP addresses should be unique, but too much NAT happening

MAC (Ethernet) addresses should be unique but not every machine has one

Time (if granular enough) would be almost unique but clocks are usually only granular to the “tick” 

Random numbers _might_ be unique

Crammed together, we might have something here

System needs to be secure and should not reveal system information through OID’s – cryptographic hashing is our friend

<table>
<tr><td>Field</td><td>Size (Bytes)</td></tr>
<tr><td>Version</td><td>1</td></tr>
<tr><td>Type</td><td>1</td></tr>
<tr><td>Generator ID</td><td>16</td></tr>
<tr><td>Timestamp</td><td>8</td></tr>
<tr><td>Uniquifier</td><td>4</td></tr>
<tr><td>Reserved</td><td>2</td></tr>
</table>