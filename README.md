# Task 5: Wireshark ICMP Capture

## Gateway IP Used
- **Gateway IP:** `10.0.2.1` (interface `eth0`, VM IP `10.0.2.3`)

## Targets Captured
1. `google.pcapng` — 4 ICMP echo requests & 4 replies to `google.com` (`172.217.24.14`, avg RTT `54.888 ms`)
2. `gateway.pcapng` — 4 ICMP echo requests & 4 replies to `10.0.2.1`
3. `localhost.pcapng` — 4 ICMP echo requests & 4 replies to `127.0.0.1`

## Observations
- **Fastest:** `127.0.0.1` (localhost) — loopback interface with near-zero latency.
- **Moderate:** `10.0.2.1` (gateway) — local/virtual hop.
- **Slowest / Failed:** `google.com` — highest RTT across external hops (`min/avg/max = 21.749/54.888/138.649 ms`, 0% packet loss).
