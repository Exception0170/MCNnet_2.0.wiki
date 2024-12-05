# IPv2
File: [Global/lib/ipv2.lua](https://github.com/Kirill0170/MCNnet_2.0/blob/main/Global/lib/ipv2.lua)\
Used by: Clients & Nodes\
This wiki has info about `2.3 BETA` version.\
Should be put into `/lib/ipv2.lua`\
## Environmental variables
OS ENV variable `this_ip` -> this computer's IPv2.\
OS ENV variable `node_uuid` (client only) -> current connected node's network card UUID.
## Functions
### `ip.ver()` 
* Returns ipv2 version.
### `ip.isIPv2(given_ip,check_if_node)`
* Checks if `given_ip` is an IPv2. If `check_if_node` is `true`, then also checks is `given_ip` is a node IPv2.
* Returns `true` or `false`
### `ip.isUUID(str)` 
* Checks if `str` is an UUID.
### `ip.set(given_ip,isNode)`
* Sets OS ENV variable `this_ip` to `given_ip`(if `given_ip` is valid, of course)
* If `isNode` is true, will also check if `given_ip` is node IPv2.
* Returns true/false, depending on whether IP was set.
### `ip.remove()`
* Sets OS ENV variable `this_ip` to nil.
### `ip.getParts(given_ip)`
* Separates parts of `given_ip`
* Returns nil if `given_ip` is not an IPv2 or two strings
## Functions for nodes only
### `ip.gnip()`
* Returns this computer's node IPv2.
* Should only be used by nodes.

