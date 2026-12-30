# Python Network Checker

A robust, environment-aware network reachability checking tool designed specifically for restricted cloud runtime environments (such as Google Colab, Jupyter Notebooks, or firewalled sandboxes) where standard ICMP ping is blocked or disabled.

## Features
- **Dual-Method Verification:** Dynamically utilizes both ICMP Ping requests and TCP port handshake checks.
- **Sandbox Friendly:** Distinguishes between verified offline targets (`DOWN`) and systems where ICMP ping fails due to local firewall restrictions (`Unknown - Ping Blocked`).
- **Flexible Port Scanning:** Targets standard infrastructure ports like `53` (DNS), `80` (HTTP), and `443` (HTTPS) to verify active targets.
- **Automated CSV Logging:** Logs all check results with precise timestamps, open ports, and simplified statuses into `network_status.csv`.
- **Data Analysis Ready:** Includes boilerplate logic to load, display, and analyze the resulting dataset using Pandas.

## How it Works
1. **Ping:** Attempts to ping the host.
   - If the ping succeeds: Status is **UP**.
   - If the ping fails due to an error, timeout, or local environment restriction, it is marked as `Unknown`.
2. **TCP Port Check:** Attempts to connect to specified TCP ports (e.g., 53, 80, 443).
   - If any port connects: Status is immediately upgraded to **UP**.
3. **Final Classification:**
   - **UP:** Confirmed connection via Ping or Open TCP Ports.
   - **Unknown (Ping Blocked / No Open Ports):** No ports responded and ping could not be verified (common inside notebook environments).
   - **DOWN:** Confirmed unreachable (only if ICMP ping is fully active but returns host unreachable).
