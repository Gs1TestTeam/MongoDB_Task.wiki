# How MongoDB stores data on-disk?

## How SQL Server stores file ?
<hr/>

- A record, also known as a row, is the       smallest storage structure in a SQL         Server data file.
  
- Data records are stored in a fixedvar       format

    ![FixedVar](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/how1.PNG)

 - SQL Server organizes and stores            records in smaller units of data, known    as pages. 
  
 - A page is always exactly 8 KB (8192        bytes) in size and contains two major      sections, the header and the body. The     header has a fixed size of 96 bytes and    has the same contents and format,          regardless of the page type. It contains   information such as how much space is      free in the body, how many records are     stored in the body, the object to which    the page belongs and, in an index, the     pages that precede and succeed it.

    ![Page](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/how2.PNG)

## How MongoDB Stores Data on-disk?
<hr/>

- MongoDB is a document-oriented database. 
  
- Instead of storing your data in tables      made out of individual rows, like a         relational database does, it stores your    data in collections made out of             individual documents.
  
- In MongoDB, a document is a big JSON blob   with no particular format or schema.
  
- **WiredTiger Storage Engine**.
  Default for all versions is currently WiredTiger. It is multithreaded and benefits from use of XFS file system.
WiredTiger uses document-level concurrency control for write operations. As a result, multiple clients can modify different documents of a collection at the same time.

- A given mongo database is broken up into    a series of BSON files on disk, with        increasing size up to 2GB. BSON is its      own format, built specifically              for MongoDB. MongoDB stores the data on     the disk as BSON in your data path          directory, which is usually /data/db.

    ![Data File Allocation](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/how3.PNG)

 ![To Sum Up](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/how4.PNG)

![BSON Encoding](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/how5.PNG)


- We can find BSON file specification and information about WiredTiger storage Engine in the links below:
	- http://bsonspec.org/
	
    - https://docs.mongodb.com/v3.0/core/wiredtiger/

