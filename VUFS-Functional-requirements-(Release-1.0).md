* F10-1 VUFS Snapshot Manager gets the last VUFS snapshot from ariADDna server.
* F10-2 VUFS Snapshot Manager make diff for changes on local storage.
* F10-3 File Splitter Service splits a file into parts (chunks). Size of each chunk equals to 5Mb.
* F10-4 VUFS Synchronization service contains snapshot VUFS in runtime.
* F10-5 VUFS Snapshot is an acyclic graph. Nodes of the graph are files. 
* F10-6 VUFS Folder is a special type of file which contains a set of files, filesystem property for this folder and VUFS property.
* F10-7 VUFS Files is a set of chunks and filesystem property. Every chunk can be stored at a cloud. Every chunk can have its own copy on another cloud if a user sets "mirror" or "high availability" allocation strategy.
* F10-8 VUFS supports "union" allocation strategy, i.e. the free space from all available clouds is united in one huge virtual cloud without possibility of backup and with only one copy of an uploaded file.
* F10-9 VUFS supports "mirror" allocation strategy, i.e. the free space of a huge virtual cloud is divided into 2 parts where N is a number of connected clouds. Each uploaded file has 2 copies. Auto-backup between clouds is supported.
* F10-10 VUFS supports "high availability" allocation strategy, i.e. the free space of a huge virtual cloud is divided into N parts where N is a number of connected clouds, by default N equals 3. Each file has three or more copies. Copies are distributed across all available clouds (it looks like a RAID-5 :)).
* F10-11 VUFS Synchronization service receives notification about pending changes in a set of files on clouds from Cloud Synchronization Service.
* F10-12 VUFS Synchronization service calls push notification about change VUFS snapshot.
* F10-13 VUFS Synchronization service makes diff for VUFS snapshot for send changes to client.
* F10-14 Allocated Storage Service gets from cloud available space
* F10-15 Allocated Storage Service makes response for clients about target for save each file parts (base on allocate strategy for folder contains this file).
* F10-16 Balancer Service make clouds health-check for monitoring availability.
* F10-17 Balancer Service base on clouds health-check and clients statistics make response for client about target cloud.
* F10-18 Balancer Service initiate relocate files parts if needed. (For example if one of N cloud is not available, but we have copy of part contains on not available cloud.)