#IndelibleFS

Indelible FS implements object storage and a traditional, POSIX-style, hierarchical file system with files and directories.

[[Volume]] - An IndelibleFS volume maps directly to a Uniblock [[Collection]].
Volumes contain a single file system and have their own policies and ownership.

[[IndelibleFSObject]] - All filesytem objects are IndelibleFSObjects

[[IndelibleDirectoryNode]] - a directory in an IndelibleFS Volume

[[IndelibleFileNode]] - a file in an IndelibleFS Volume

[[IndelibleSymlinkNode]] - a symbolic link in an Indelible FS Volume

## Implementations

The current implementation [[IndelibleFSCAS]] uses a SQL database backend (typically PostgreSQL) to store some of the metadata and manage transactions.