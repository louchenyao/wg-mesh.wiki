Notes:

- Routing a flow whose destination is a wan IP to a Wireguard tunnel may be implemented by marking this traffic via iptables. Be careful that iptables should also match the source IP by `-s LOCAL_IP`, to avoid route traffics incoming from other non-Wireguard devices. (A similar but different case: https://serverfault.com/a/395245)