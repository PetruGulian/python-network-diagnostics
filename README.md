# Python Network Diagnostics Toolkit

## Overview

This project aims to develop a collection of Python-based
network diagnostic tools for network and cloud infrastructure
troubleshooting.

The project is being developed incrementally as part of my
professional development in network automation and Python
programming.

## Current functionality (v0.1.0)

- Accepts an IP address or hostname as user input.
- Performs a connectivity check using ICMP.
- Evaluates the exit status of the ping command.
- Displays the connectivity status.
- Displays the original ping command output.

## Requirements

- Python 3
- Linux or macOS
- ping utility

No additional Python packages are required.

## Usage

```bash
python3 network_reachability.py
```
## Limitations

- Supports only one destination per execution.
- Does not currently implement input validation, logging or exception handling.
- Does not analyse packet loss or round-trip time (RTT).
- A failed ICMP connectivity check does not necessarily indicate that
  the destination is unavailable. ICMP traffic may be blocked or
  restricted by firewalls or other network devices.

## Project roadmap

- [x] Basic connectivity testing
- [ ] Input validation
- [ ] Logging
- [ ] Exception handling
- [ ] Multiple destination checks
- [ ] Packet loss and latency analysis
- [ ] DNS resolution testing
- [ ] TCP port connectivity testing
- [ ] CSV and JSON reporting
- [ ] Command-line arguments
- [ ] Concurrent connectivity checks
- [ ] Automated testing

## Development approach

This project is part of my professional development in Python
programming and network automation.

I use AI-assisted tools, including ChatGPT, as learning resources
to understand programming concepts, review code and identify
potential improvements. I actively participate in implementing
and testing the project's functionality.

## Author

Petru Gulian
