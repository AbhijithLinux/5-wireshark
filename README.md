# Wireshark ICMP Capture

## Overview

This project demonstrates capturing and analyzing ICMP (Internet Control Message Protocol) traffic using Wireshark. Three separate packet captures were created, each containing exactly **4 ICMP Echo Requests** and **4 ICMP Echo Replies**.

## Files Included

- `google.pcapng` – ICMP capture for **google.com**
- `gateway.pcapng` – ICMP capture for the **default gateway**
- `localhost.pcapng` – ICMP capture for **127.0.0.1 (localhost)**

## Gateway IP

**10.0.2.1**

## Method

1. Started a new packet capture in Wireshark.
2. Sent exactly four ICMP echo requests (`ping -c 4`) to each target:
   - google.com
   - Default Gateway (10.0.2.1)
   - 127.0.0.1 (localhost)
3. Verified that each capture contained:
   - 4 ICMP Echo Requests
   - 4 ICMP Echo Replies
4. Saved each capture as a separate `.pcapng` file.

## Observations

| Target | Result | Observation |
|--------|--------|-------------|
| google.com | ✅ Success | Highest response time due to internet routing. |
| Default Gateway (10.0.2.1) | ✅ Success | Low latency since it is on the local network. |
| 127.0.0.1 (localhost) | ✅ Success | Fastest response because packets never left the local machine. |

## Summary

- **Fastest Target:** 127.0.0.1 (localhost)
- **Slowest Target:** google.com
- **Status:** All packet captures were completed successfully.

## Tools Used

- Kali Linux
- Wireshark
- Ping (ICMP)

---
**Author:** Abhijith B J
