### Backup creation
1. Backup creation process starts from creating backup of selected database. This step produces stream, from which backup can be read. 
2. Next step is applying of processors. Each processor takes a stream as input and produces another stream. If there are multiply processors, it works as pipe: output of previous processor will be an input of current processor. The order of applying is significant.
3. Last step is backup uploading. Backup can be uploaded to multiply storages. Uploading is performing in parallel.

![Backup creation process](https://i.imgur.com/dDjjmjG.png)

***

### Backup restoration
![Backup restoration process](https://i.imgur.com/7KKp0Kq.png)


***


### Backup deletion
![Backup deletion process](https://i.imgur.com/O7F4Gbu.png)