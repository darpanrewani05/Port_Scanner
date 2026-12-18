# Python TCP Port Scanner

A Python-based TCP Port Scanner that scans a user-defined range of ports on a target IP address or domain to identify open and closed TCP ports. It uses Python socket programming and multithreading to perform port scanning, with timeout and exception handling. Scan results are displayed in the terminal and saved to a text file for further analysis.

## Project Overview

This project was developed to understand TCP port scanning, socket programming, and basic network reconnaissance using Python.

The scanner resolves the target hostname, checks TCP connectivity across the specified port range, identifies port statuses, and records the scan results in a text file.

## Features

- **TCP Port Scanning:** Checks TCP ports on a specified target host.
- **Custom Port Range:** Allows users to define the starting and ending port numbers.
- **Hostname Resolution:** Accepts an IP address or domain name as the target.
- **Multithreading:** Uses Python threading to scan multiple ports concurrently.
- **Port Status Detection:** Identifies ports as OPEN or CLOSED based on TCP connection results.
- **Timeout Handling:** Uses socket timeouts to prevent indefinite waiting for connections.
- **Exception Handling:** Handles invalid hostnames, timeouts, and other scanning errors.
- **Result Logging:** Displays scan results in the terminal and saves them to `scan_results.txt`.
- **Scan Summary:** Records the target IP and scan timestamp in the output file.

## Technologies Used

- Python 3
- Socket Programming
- Threading
- TCP/IP Networking
- Datetime Module

## Project Structure

```text
Port_Scanner/
│
├── port_scanner.py
├── scan_results.txt
└── README.md
```

## File Description

- `port_scanner.py` – Main Python script containing the TCP port scanning logic, hostname resolution, multithreading, and result logging.
- `scan_results.txt` – Stores the target information, scan timestamp, and port scanning results.
- `README.md` – Project documentation.

## Requirements

- Python 3
- No external Python libraries required.

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/darpanrewani05/Port_Scanner.git
```

**2. Navigate to the project directory**

```bash
cd Port_Scanner
```

**3. Run the scanner**

```bash
python port_scanner.py
```

**4. Enter the target details**

The scanner will ask for:

- Target host (IP address or domain name)
- Starting port number
- Ending port number

Example:

```text
=== TCP Port Scanner ===
Enter target host (IP or domain): 127.0.0.1
Enter start port: 1
Enter end port: 100

Scanning target: 127.0.0.1
Port range: 1 - 100
```

The scanner displays the results and saves them in `scan_results.txt`.

## How It Works

1. Accepts the target IP address or domain name.
2. Resolves the hostname into an IP address.
3. Takes the starting and ending port numbers from the user.
4. Creates a separate thread for each port.
5. Uses TCP socket connections to check port availability.
6. Applies a timeout to connection attempts.
7. Displays the port status in the terminal.
8. Saves the scan results along with the target IP and timestamp.

## Limitations

- Supports TCP port scanning only; UDP scanning is not implemented.
- Does not identify running services or their versions.
- Does not perform operating system detection.
- Uses basic TCP connection-based port status detection.
- Creates a separate thread for each port, which may consume significant system resources when scanning large port ranges.

## Disclaimer

This project is intended for educational purposes and authorized network testing only.

Only scan systems and networks for which you have explicit permission. Do not use this tool against unauthorized targets.

## Author

**Darpan Rewani**

M.Sc. Cyber Security Student

GitHub: https://github.com/darpanrewani05
