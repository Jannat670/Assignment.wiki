# Assignment No.2 

### Q1: What is Centralized and Distributed Database?


**Answer:**
### (A) Centralized Database:-

1) A centralized database (sometimes abbreviated CDB) is a database that is located, stored, and maintained in a single location. This location is most often a central computer or database system, for example a desktop or server CPU, or a mainframe computer.


2) A type of database system in which all system components reside at a single computer or site is known as centralized database system.


![picture not found](http://www.mystudyroom.com.np/notes/images/msr_1323314002.jpg)




### (B) Distributed Database:-
 

1) A distributed database is a database in which portions of the database are stored on multiple computers within a network. Users have access to the portion of the database at their location so that they can access the data relevant to their tasks without interfering with the work of others.

2) A type of database in which the database is stored on  physically across  computers or sites at different locations is known as distributed database. In a distributed database the computers are connected together by data  communication network.

The site of a distributed database may be spread over a large area connected via a wide area network (WAN) or over a small area such as a building or a campus connected via local area network (LAN).  


![picture is not found](http://www.csee.umbc.edu/portal/help/oracle8/server.815/a67775/ch3_eva4.gif)
 
### Q2: What is Advantages and Disadvantages of Centralized and Distributed Database?


**Answer: **

****Centralized Database:-****

**Advantages:**


Centralized databases have many advantage. Some of them are listed below:


* Data integrity is maximized and data redundancy is minimized

* Data security

* Generally easier data portability and database administration

* More cost effective than other types of database systems as labor, power supply and maintenance costs are  all       
  minimized.           

* Data kept in the same location is easier to be changed, re-organized, mirrored, or analyzed.

* All the information can be accessed at the same time from the same location. 

* Updates to any given set of data are immediately received by every end-user.


**Disadvantages:**

Centralized databases also have a certain amount of limitations, such as those described below:

* Centralized databases are highly dependent on network connectivity. The slower the internet connection is, the 
   longer the database access time needed will be.


* Bottlenecks can occur as a result of high traffic.

* Limited access by more than one person to the same set of data as there is only one copy of it and it is 
   maintained in a single location. This can lead to major decreases in the general efficiency of the system.    

* If there is no fault-tolerant setup and hardware failure occurs, all the data within the database will be lost.

* Since there minimal to none data redundancy, if a set of data is unexpectedly lost it is very hard to retrieve 
  it back, and in most cases it would have to be done manually.

****Distributed Database:-****


**Advantages:**

1) In a distributed database, data can be stored in different systems like personal computers, servers, mainframes, etc.

2) A user doesn’t know where the data is located physically. Database presents the data to the user as if it were located locally.

3) Database can be accessed over different networks.

4) Data can be joined and updated from different tables which are located on different machines.

5) Even if a system fails the integrity of the distributed database is maintained.

6) A distributed database is secure.

Disadvantages of distributed database:

1) Since the data is accessed from a remote system, performance is reduced.

2) Static SQL cannot be used.

3) Network traffic is increased in a distributed database.

4) Database optimization is difficult in a distributed database.

5) Different data formats are used in different systems.

6) Different DBMS products are used in different systems which increases in complexity of the system.

7) Managing system catalog is a difficult task.

8) While recovering a failed system, the DBMS has to make sure that the recovered system is consistent with other systems.

9) Managing distributed deadlock is a difficult task.





