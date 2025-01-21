# MCNnet's IPv2
IPv2 is responsible for setting and checking IPs. They are used in order to shorten network card UUIDs.\
`ipv2.lua` [library](https://github.com/Kirill0170/MCNnet_2.0/wiki/Library:-ipv2.lua)
## IPv2
Consists of two parts: `<Node>:<Client>`\
`<Node>` is first 4 letters of node's network card UUID.\
`<Client>` is first 4 letters of client's network card UUID.\
For nodes, `<Client>` field is '0000'
IPv2 node part can be shortened: `:<client>`, which means the target client is connected to the same node
### Examples
`12ab:34cd` - client `34cd` at node `12ab`\
`12ab:0000` - node 12ab\
`:78ef` - if client is in `12ab:0000` network, its `12ab:78ef` client
### Miscellaneous
* Q: Why IPv2? A: Because ip was used before I decided to just shorten networkUUIDs, like IPv6. So i decided to name it as IPv2. 