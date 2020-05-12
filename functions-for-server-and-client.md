* Client-Server Modell. 
* LCR => Leader Election
* Multicast vs Unicast
* Python Programing
* Socket

1. Server:
* Dynamic discovery of Hosts
* Snapshot

* Elect leader
* Voting algorithm 

* Send heartbeat to other servers
* Receive heartbeat from other servers
* Coordinate broadcasts of clients
* Receive broadcast
* Establish connection with client -> TCP?
* Serve product/inventory page to client
* Receive buy request from client
* Send order information to client 
* confirmation of order
* cancellation if item is not available -> fault handling
* Update inventory list
* fault tolerance
* Coordinate inventory list with other servers -> timestamps of changes

2. Client:
* Broadcast to servers to announce presence -> UDP
* Establish connection with server -> TCP?
* Send buy request to server -> TCP?
* Receive order information
