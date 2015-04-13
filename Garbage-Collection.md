#Garbage Collection

Indelible FS Garbage Collection works in two stages.

All versions are kept for a defined amount of time (KeepAllTime), typically one hour, unless the system runs out of space, in which case it may be configured to discard old objects rather than issuing an out of space warning.

After KeepAllTime, objects may be eligible to be released.  Indelible FS will always keep the most recent version of an object.  The most recent version may include a version that was created within KeepAllTime.  Versions that are part of a [[Snapshot]] will also be retained.  Versions are defined to be part of a snapshot if they are the most recent version less than or equal to the Snapshot version.

If, for example, an object X/V1 is created and then no new versions of X are created, X/V1 will be retained indefinitely.

If an object Y/V1 is created and then another version, Y/V2 is created, and no Snapshots are created, when KeepAllTime has passed, Object Y/V1 will be released.

If an object Z with versions V1 and V3 is created, if a Snapshot V2 is created before KeepAllTime has expired, Z/V1 and Z/V3 will be retained.

If an object W with versions V1, V3, V4 is created and Snapshots V2 and V3 are created, V1, V3 and V4 will be kept until  a version > V5 is created OR one of the Snapshots is released.  If, for example, Snapshot V3 is released, then W/V3 will be eligible for release.

Versions that are currently in use in a transaction will be ineligible for release until the transaction finishes.  A version is in-use in a transaction if it was the top version for an object when the transaction started.
