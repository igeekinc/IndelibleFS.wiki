# Indelible OID Generator ID
Provides distributed OID generation capability

Difficult to really get something unique, so use as many factors possible

IP addresses should be unique, but too much NAT happening

MAC (Ethernet) addresses should be unique but not every machine has one

Time (if granular enough) would be almost unique but clocks are usually only granular to the “tick” 

Random numbers _might_ be unique

Crammed together, we might have something here

System needs to be secure and should not reveal system information through OID’s – cryptographic hashing is our friend
