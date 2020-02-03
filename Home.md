Internals:

- The system uses `connmark` to track the connection originated from the local, so the connections from other non-wireguard devices will not be routed to the wireguard tunnel.

TODO:

- [ ] Monitor the `freedns-go` and `any_proxy` and restart them in case of the crash
- [x] Automatically generate a test base network based on the namespace to verify the network configuration