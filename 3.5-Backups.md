MongoDB Backups

Snapshot

* Creates pointers between live data and a special snapshot volume
* Uses copy-on-write strategy to store only modified data.
* To restore mount snapshot on file system and copy all data
* Contains image of whole disk – may want to store all MongoDB data files on separate disk

Backup Methods 1 : Atlas ( for the MongoDB Atlas Cloud service)

* Atlas has built in backup service with several methods, only one backup method per project can be selected at a time. 
* Continuous backups: takes incremental snapshots and can restore database to any point in time within 24 last hours.
* Cloud Provider Snapshots: Takes snapshots for primary member of replica set at the time backup is enabled(and continues even if that member is no longer primary) and stores snapshots in same cloud region as cluster. This is only for Azure or Amazon backed replica sets, no backups for sharded clusters and Google Cloud Provider
* Query a Continuous Backup Snapshot: query a specific backup snapshot, which can be used to restore a subset within cluster, version comparison, or find best point in time to restore system. Some query restrictions apply. 

Backup Methods 2 Cloud Manager

* Cloud Manager: for cloud-based MongoDB deployments that are not on the MongoDB Atlas cloud
* A Backup Agent runs within infrastructure and  automatically backs up replica sets and sharded clusters by creating snapshots of data at user-specified intervals, 
* Allows recovery from snapshot or from checkpoint between snapshots, and at selected points in time
* Snapshots are full backups, and storage costs money. Size of snapshot = size of all indexes + documents for all databases

Backup Methods 2 Ops Manager

* Ops Manager: for non-cloud MongoDB deployments.
* Same software as Cloud Manager but can be installed on own infrastructure, available in Enterprise Advanced subscriptions.

Backup Methods 3: Copy Data Files

* Copying Underlying Data Files: create a backup using  cp or rsync command for direct file copying
* Need to stop mongodb service or run db.fsyncLock() to stop writing to database before running
* Create large backups, do not support point-in-time recovery for replica sets, must restore database on each server(limited to own server location).

Backup Methods 4: mongodump

* mongodump command can be used to create a BSON data dump of database contents. Only gets documents not indices
* mongorestore command can be used to populate database.
* Can slow down performance if memory does not fit all data, because they read entire database through memory. 
* Good for small deployment backups of other tools are not available.


