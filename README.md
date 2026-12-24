# 🔍 Python Port Scanner

> A fast, multi-threaded TCP & UDP port scanner built using Python's `socket` and `concurrent.futures` modules — checks which ports are open on a given IP address or domain.

---

## 📖 About

This program scans a target IP address (or domain name) across all ports (`1–65535`) using either **TCP** or **UDP** and reports which ones are **open**, writing the results to a text file. Ports that are closed or unresponsive are printed to the console.

If you pass a domain name instead of an IP address, the program automatically resolves it to an IP using `socket.gethostbyname()`.

---

## ✨ Features

- 💻 **CLI Arguments** — Pass target IP/URL and protocol (`--tcp` or `--udp`) directly from the command line
- 🌐 **Flexible Target Input** — Accepts either an IPv4 address (`-i`) or a domain name (`-u`)
- ⚡ **Multi-Threaded Scanning** — Uses `ThreadPoolExecutor` (200 concurrent workers) to scan all `1–65535` ports rapidly
- 🔌 **TCP & UDP Support** — Choose between TCP (`--tcp`) or UDP (`--udp`) scanning modes
- 📄 **Automated Reporting** — Saves all discovered open ports to `<ip>_ports.txt`
- 🐍 **Zero External Dependencies** — Built purely with Python's standard library (`socket`, `argparse`, `concurrent.futures`)

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone [https://github.com/adwaithsuvish/port-scanner.git](https://github.com/adwaithsuvish/port-scanner.git)
cd port-scanner

# View the help menu
python main.py -h
```

### Help Menu

```text
usage: main.py [-h] (-i IP | -u URL) (--tcp | --udp)

Scans the ports of a specific ip address

options:
  -h, --help         show this help message and exit
  -i IP, --ip IP     Specify the ip address
  -u URL, --url URL  Specify the url/weblink
  --tcp              Specify the TCP protocol
  --udp              Specify the UDP protocol
```

---

## 💡 Usage & Examples

### Scan an IP Address (TCP)
```bash
python main.py -i 127.0.0.1 --tcp
```

### Scan a Domain Name (UDP)
```bash
python main.py -u localhost --udp
```

### Console Output
```text
Port 21 is closed(TCP)
Port 22 is closed(TCP)
Port 80 is closed(TCP)
...
```

Open ports found during the scan are saved to a file like `127.0.0.1_ports.txt` in the same folder:
```text
Port 80 is open(TCP)
Port 443 is open(TCP)
```

---

## ⚠️ Known Limitations

- **Both Protocols Simultaneously**: `--tcp` and `--udp` are currently mutually exclusive, so scanning both in a single command is not supported yet.
- **Custom Port Ranges**: Always scans the full `1–65535` range rather than allowing a custom range or top-ports flag.
- **URL Formatting**: The `-u` / `--url` flag expects a bare domain name (e.g., `example.com`) rather than a full URL with `http://` or `https://`.

---

## 🧩 Planned Improvements

- [ ] Add `-p` / `--ports` argument to specify custom port ranges (e.g., `-p 1-1000`)
- [ ] Add `--both` flag to scan TCP and UDP in a single run
- [ ] Add `-t` / `--threads` flag to customize worker thread count
- [ ] Strip `http://` and `https://` prefixes automatically when `-u` is used

---

## 🛠️ Built With

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

---

## 📌 Why I Built This

Port scanning is one of the most fundamental techniques in network security — understanding which ports are open on a system is often the first step in both offensive (penetration testing) and defensive (hardening a system) security work. Building a multi-threaded scanner from scratch helped me understand how TCP handshakes, UDP datagrams, socket timeouts, and concurrency work at a low level using nothing but Python's standard library.

---

## ⚖️ Legal Disclaimer

This tool is created strictly for **educational purposes** and **authorized security testing**. Only scan IP addresses, domains, and networks that you own or have **explicit, written permission** to test. Unauthorized port scanning may violate local and international laws (such as India's Information Technology Act, 2000, the CFAA, and the Computer Misuse Act). The author assumes no responsibility for any misuse or damage caused by this program.

---

## 📄 License

No license specified yet.