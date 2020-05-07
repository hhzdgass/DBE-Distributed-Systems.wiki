# Introduction
Our distributed systems application will be an online shop. It will consist of multiple clients and servers. The servers will elect a lead server, which will act as the primary communicator between the clients and the online shop.
The lead server will serve a simple shop page to the clients, on which the clients can then order a certain amount of products. The lead server will keep an inventory list and update the list acordingly to the orders of the clients.
The lead server will push the updated inventory list to the other servers so they can also keep track of the updated inventory.  
If the lead server fails, another server will be elected as lead server and take over as the new lead server. This will be triggered by the missing heartbeat of the original lead server on a failure.


# Requirements analysis

which algorithms?  
need a listener  
multithreading  
broadcast  
dynamic discovery  

The lead server sends out a heartbeat in a set interval to let all other servers know that it is still there. Should this heartbeat disappear for some reason. The remaining servers will restart the the election process.

Each server replicates the current inventory list of the lead server as a snapshot at a given interval.

## Server Process

1. Am I lead server?
2. Check for other servers -> dynamic discovery
3. Is another server the lead server? If not, start election process
4. Lead server gets elected. Send/receive lead server heartbeat
5. On received heartbeat, create a snapshot of the lead servers inventory list.
6. If heartbeat of lead server disappears, go back to 2.


# Architecture design

The client side will be simple in design. The functions of the client will consist of announcing it's presence to the server, so a connection can be established between the client and the server. The client doesn't which server it will connect to, it will just announce it's general presence to the listener. Otherwise the client will only receive information from the lead server.  

The servers will handle most of the functions. There will be a lead server and one or more servers that replicate the status of the lead server.  
.......

