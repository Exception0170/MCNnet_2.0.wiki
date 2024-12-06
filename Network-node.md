# Node network
In MCNnet, all connections are made using nodes. There are 2 types of computers: client(server) and node.\
Nodes allow the connections between clients, as well as searching for clients, servicing domain names and pinging other clients.
## Connection scheme(if that makes sense)
[Client1] - [node1]--[node2] - [Client3]
## Node setup
From latest [Release](https://github.com/Kirill0170/MCNnet_2.0/releases) folder, enter the `Node` folder. There should be all the files required for starting a node.\
Just copy them to your OC computer HDD, and run `node` command in OpenOS.
### What `node.lua` does?
1. Checks libraries
2. Sets Up Node [IP](https://github.com/Kirill0170/MCNnet_2.0/wiki/IPv2)
3. Scans the network for other nodes with the same network name & connects
4. Starts the worker threads.
Worker threads are packet processors, to allow processing multiple packets at the same time.
### Node config
In `/usr/lib/nodeconfig.lua`, configurations is stored. (See [this](https://github.com/Kirill0170/MCNnet_2.0/blob/main/Node/lib/nodeconfig.lua))
If no such file is found, node will use default values.
### Miscellaneous
* To check node's status and connected IP's, press space.
* If all node's worker threads die, they are restarted.
