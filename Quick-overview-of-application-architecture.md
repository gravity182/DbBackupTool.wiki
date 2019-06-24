### Backup creation
1. Backup creation process starts with creating backup of selected database. This step produces stream, from which backup can be read. 
2. Next step is applying of processors. Each processor takes a stream as input and produces another stream. If there are multiply processors, it works as pipe: output of previous processor will be an input of current processor. The order of applying is significant.
3. Last step is backup uploading. Backup can be uploaded to multiply storages. Uploading is performing in parallel.

![Backup creation process](https://i.imgur.com/dDjjmjG.png)

***

### Backup restoration
1. Backup restoration starts with downloading backup from selected storage. This stream produces stream, from which downloaded backup can be read. Backup is not loaded fully into memory, as it can be too large, so normally downloading should be kind of streaming. 
2. If there are any processors were applied on backup, we need to deprocess downloaded backup to get plain-text backup. Deprocessors will be applied in the same order in which processors were applied.
3. Last step is backup restoring. This step takes stream as input to read plain-text backup from it. Restoring is performing in single transaction mode and if server fails or any exception happens, transaction will be discarded.

![Backup restoration process](https://i.imgur.com/7KKp0Kq.png)

***

### Backup deletion
Backup deletion process is pretty straightforward. It just deletes backup from every storage, where backup was uploaded.
Deleting is performing in parallel.

![Backup deletion process](https://i.imgur.com/O7F4Gbu.png)