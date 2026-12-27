# INC-0002 | Restoring Wi-Fi connectivity on Windows

In this simulated help desk exercise, I investigated why a Windows PC could no longer open websites. I recorded a working connection, disconnected the PC from Wi-Fi to reproduce the issue, then reconnected it and verified recovery.

[View the original support ticket (PDF)](./INC-0002-Network-Connectivity.pdf)

**Technician** Omar Lopez · **Priority** Medium · **Status** Resolved

## How I isolated the problem

1. I used `ipconfig` to identify the active Wi-Fi adapter and its default gateway. I tested the gateway and an external address separately.
2. After disconnecting Wi-Fi, I ran `ipconfig` again. The adapter showed “Media disconnected” and no IPv4 address or gateway.
3. I ran `ping 8.8.8.8`. All four responses said “Destination host unreachable.” Windows reported 0% loss, but the responses came from the local PC. None came from the destination.
4. I reconnected to the original wireless network and confirmed that the IPv4 address, subnet mask and gateway matched the baseline.

## Connectivity checks

| Test | Before | Disconnected | Reconnected |
|---|---|---|---|
| Gateway ping | 4 ms | Not tested | 3 ms |
| External ping | 37 ms | Unreachable | 49 ms |
| Wi-Fi status | Connected | Disconnected | Connected |

Each time shown is the average of four successful round trips.

## DNS and browser verification

My initial lookup returned a name with a local network suffix. I used `nslookup www.google.com.` with a final period to query the exact name. It returned public IPv4 and IPv6 addresses both before the exercise and after reconnection. I then opened Google in Microsoft Edge to confirm web access had returned.

## What I learned

The most useful clue was the source of the ping replies. Reading the address and message together explained why the packet summary alone could be misleading.

*This was a controlled home lab. The Wi-Fi disconnection was intentional.*