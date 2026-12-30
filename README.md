# Python Network Checker

A small Python tool that checks whether hosts are reachable, tests which common TCP ports are open, and logs the results to a timestamped CSV. It is built to work in restricted environments such as Google Colab, where ICMP ping is often unavailable.

Built as a hands-on networking and troubleshooting project: DNS and port basics, handling tool failures honestly, and logging results for later review.

> **Use responsibly:** Only test hosts you own or have permission to test. The examples use well-known public services, and only three common ports are checked.

## Why this exists

My first version reported every host as unreachable, even `localhost`. The cause was that `ping` isn't available in Colab, and my script treated "ping couldn't run" as "host is down". This version separates **"can't tell"** from **"up"**, and uses TCP port checks (which work in restricted environments) as the primary test.

## Features

- **Two checks per host:** an ICMP ping, plus TCP connections to each configured port.
- **Honest statuses:** a host is `UP` only when something confirms it. Otherwise it is reported as `Unknown`, not guessed to be down.
- **Common port checks:** 53 (DNS), 80 (HTTP) and 443 (HTTPS) in the example run, easy to change.
- **CSV logging:** saves a timestamp, host, ping result, open ports and host status to `network_status.csv`.
- **Standard library only:** no extra packages to install.

## How it works

```
host list  ->  ping  ->  TCP port checks  ->  classify status  ->  network_status.csv
```

1. **Ping:** sends one ping with a 2-second timeout.
   - Success: `Yes`.
   - Failure, timeout, blocked ICMP or missing `ping` command: `Unknown`.
2. **TCP port check:** tries to connect to each configured port with a 1.5-second timeout. Ports that connect are recorded as open.
3. **Host status:**

| Status | Meaning |
|---|---|
| `UP` | At least one port connected, or the ping succeeded |
| `Unknown (Ping Blocked / No Open Ports)` | No port connected and the ping didn't succeed. The host could be down, or the environment could be blocking the tests |

## Quick start

No installation needed beyond Python 3. The tool uses only the standard library (`csv`, `socket`, `subprocess`, `platform`, `datetime`).

1. Open the notebook in Google Colab, or run it locally.
2. Edit the hosts and ports:

```python
hosts_to_check = [
    '8.8.8.8',         # Google Public DNS
    '1.1.1.1',         # Cloudflare DNS
    'github.com',
    'google.com',
    '192.168.1.99',    # private address, expected to be Unknown from Colab
]

ports_to_check = [53, 80, 443]
```

3. Run all cells. Results print to the screen and are saved to `network_status.csv`.

### Main functions

| Function | What it does |
|---|---|
| `ping_host(host)` | Pings once; returns `Yes` or `Unknown` |
| `check_ports(host, ports)` | Tries a TCP connection to each port; returns the open ones |
| `run_network_checker(hosts, ports, output_file)` | Runs both checks per host, classifies the result and writes the CSV |

## Output

`network_status.csv` has these columns: `Timestamp`, `Host`, `Reachable (Ping)`, `Open Ports`, `Host Status`.

| Timestamp | Host | Reachable (Ping) | Open Ports | Host Status |
|---|---|---|---|---|
| 2026-12-30 01:11:22 | 8.8.8.8 | Unknown | 53, 443 | UP |

Replace this example with a row or screenshot from your own run.

## Limitations

- **A failed ping is always reported as `Unknown`.** In a restricted environment a blocked ping can't be told apart from a dead host, so the tool never claims a host is `DOWN`.
- **Results depend on where it runs.** In Colab you see the network as seen from Google's cloud, not your home or office network. Private addresses such as `192.168.x.x` can't be reached from there.
- A port that times out may be blocked by a firewall rather than closed, so "no open ports" does not prove a host is down.
- Only a few TCP ports are checked, and UDP is not tested.
- Hosts are checked one at a time.
- The CSV is overwritten on every run, so there is no history of earlier checks.

## Next steps

- Append to the CSV (or add a run ID) so results build up into a history.
- Add a real `DOWN` status by distinguishing "no reply" from "ping unavailable".
- Check hosts in parallel.
- Read hosts and ports from a config file.
- Record connection latency and chart it.
- Add a command-line interface with `argparse`.

## What I learned

- A failed check doesn't always mean a failed system. Confirm the test tool itself works before trusting the result.
- Ping and TCP checks answer different questions, so combining them gives a more reliable picture.
- Clear statuses ("Unknown" vs "UP") make logs far more useful than a simple yes/no.

## License

MIT
