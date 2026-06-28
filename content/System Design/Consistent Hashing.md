

How do we know which event should be stored in which database? 
1. hash event id  - hash the event and then do modulo 

If events grow and a database is added, modulo number changes, and all the data needs to be recalculated and redistributed. 
Decommisioning also would cause redistribution


Consistent Hashing fixes this issue

1. create a hash ring (usually 0-2^32) 
2. Evenly distribute the database 
3. Hash the id, find on the ring and locate the next clockwise database 


How it solves:
1. Mass redistribution is avoided. Only the hashes on the spots needs to be moved.

How to make sure Data base is evenly distributed
Virtually place the databases that other points. 


When does this topic come up - Redis,cassandra, DynamoDB, CDN's
(Design distributed cache, message queue)