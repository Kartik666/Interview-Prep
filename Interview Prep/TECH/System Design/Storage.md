**Databases**
Databases are programs that either use disk or memory to do 2 core things:
1. Record Data
2. Query Data
In general, they are themselves servers that are long lived and interact with the rest of your application through network calls, with protocols on top of TCP or even HTTP.

Some databases only keep records in memory, and the users of such databases are aware of the fact that those records may be lost forever if the machine or process dies.

**Disk**
Usually refers to either HDD (Hard Disk Drive) or SDD (Solid State Drive).
Data written to disk will persist through power failures and general machine crashes. Disk is also referred to as **non-volatile storage**
  
SSD is far faster than HDD (see latencies of accessing data from SSD and HDD) but also far more expensive from a financial point of view. Because of that, HDD will typically be used for data that's rarely accessed or updated, but that's stored for a long time, and SSD will be used for data that's frequently accessed and updated.

**Memory (RAM)**
Data stored in memory will be lost when the process that has written the data dies.

**Persistent Storage (Disk)**
Usually refers to disk, but in general it is any form of storage that persists if the process in charge of managing it dies.


  