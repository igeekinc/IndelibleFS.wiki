#dbcas Database schema

##CAS table

The CAS table has one entry per Object ID/Version tuple.  CASID is either a CASSegmentID (unversioned segments) or another ObjectID for versioned segments.

Column|Type|Description
------|----|-----------
collectionid|integer|Which collection this segment belongs to (internal collection ID number)
cassegmentid|bytea|The object ID for the segment in binary form
versionid|bigint|Version ID for this version of the segment 
dataid| bigint|The internal dataID (maps to the data table) for the segment

##Data table

The data table is used to store the mapping between [[CASIdentifier]] (SHA-1/length) and the data ID (internal ID number
of the data).  This is the actual CAS table.  Also stores usage for this CASIdentifier in this instance.

  Column  |  Type   | Description          
----------|---------|------------
 id       | bigint  | The internal data ID of the segment (see CAS.dataID)
 casid    | bytea   | CASIdentifier (SHA-1/length)
 usage    | integer | Number of times this segment is referenced in this instance
 storenum | integer | Which CASStore the segment is stored in.

