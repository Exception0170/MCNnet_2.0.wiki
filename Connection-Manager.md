# Connection Manager
Also known as `cm`, is a network connections manager for clients.\
See: [Client/bin/cm.lua](https://github.com/Kirill0170/MCNnet_2.0/blob/main/Client/bin/cm.lua) for code.\
Write `cm` in OpenOS terminal for information.\
Usage: `cm <subcommand> <options>`
## Subcommands
### `ver`
* shows version info, duh
### `netsearch`
* Search for networks.
* Saves searched networks
* Saves last connected name
### `connect <none/name>`
* Tries to connect to network with given name.
* If no name is given, connects to last connected(useful to reconnect after restarting)
### `disconnect`
* you guessed it
### `reconnect`
* disconnect and run `cm connect`
### `status`
* Shows current connection status
* Doesn't check if node is online
### `nping`
* pings node
* use `--n=<number>` option to ping node `<number>` times
* use `--t=<number>` option for timeout of `<number>` seconds
### `c2cping <IPv2>`
* tries pinging given address
* Note that MNCP c2c ping service should be running at destination server