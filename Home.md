Internals:

- The system uses `connmark` to track the connection originated from the local, so the connections from other non-wireguard devices will not be routed to the wireguard tunnel.

TODO:

- [ ] Figure out which condition will trigger the kernel bug that degrades the network performance when using BBR
- [ ] Eliminate "TODO"s in the code.
- [ ] Monitor the `freedns-go` and `any_proxy` and restart them in case of the crash