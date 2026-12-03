# Lab 6: Scanning — Lab A: Nmap Scanning Report

| | |
|---|---|
| **Name** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Class / Group** | L01-B03 |
| **Student ID** | 52215226113 |

## 1. Objective

This lab provides practice using Nmap to find open ports, identify running services and their versions, compare scanning techniques, and interpret results on both a locally hosted test server and an authorised external target (`scanme.nmap.org`).

## 2. Environment Setup

A local HTTP server was started inside Kali Linux to act as a controlled scanning target before moving on to an external target.

```
sudo apt update
mkdir lab && cd lab && mkdir http-server && cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

![Figure 1: Terminal showing the server running on port 8000](evidence/fig01-local-server-setup.png)
*Figure 1: Terminal showing the local HTTP server running on port 8000*

## 3. Scanning the Local Server (Port 8000)

### Step 1: Basic Nmap scan

```
nmap -p 8000 localhost
```

![Figure 2: Port 8000 reported as open](evidence/fig02-nmap-port8000-open.png)
*Figure 2: Port 8000 reported as open*

**Findings / Interpretation:** Nmap confirms port 8000/tcp is open on localhost, identified with the generic service name "http-alt" (an alternate HTTP port). This matches the Python `http.server` started earlier, confirming the local test environment is up and reachable.

### Step 2: Service/version detection (-sV)

```
nmap -sV -p 8000 localhost
```

![Figure 3: Detected service/version banner](evidence/fig03-nmap-sV-version-detection.png)
*Figure 3: Detected service/version banner*

**Findings / Interpretation:** With `-sV`, nmap goes further than just "open" and identifies the exact service and version: "SimpleHTTPServer 0.6 (Python 3.14.8)". This is the extra detail `-sV` adds over a plain scan — it fingerprints the actual software and version running behind the port, which is what lets an attacker (or a defender) map a service to known CVEs.

### Step 3: Verbose scan (-v)

```
nmap -v -p 8000 localhost
```

![Figure 4: Extra verbose progress output](evidence/fig04-nmap-verbose-scan.png)
*Figure 4: Extra verbose progress output*

**Findings / Interpretation:** The verbose (`-v`) scan shows the same open-port result as Step 1 but also reveals the scan's internal process: DNS resolution steps, the initiation of the SYN Stealth Scan, and timing/packet statistics (1 packet sent, 2 received, 88 bytes). This extra visibility is useful for troubleshooting scans but doesn't change the final open/closed result.

### Step 4: TCP Connect scan (-sT)

```
nmap -sT -p 8000 localhost
```

![Figure 5: Full TCP connect scan result](evidence/fig05-nmap-sT-connect-scan.png)
*Figure 5: Full TCP connect scan result*

**Findings / Interpretation:** The TCP Connect (`-sT`) scan reaches the same conclusion as the default (`-sS`) scan — port 8000/tcp open, http-alt — but it completes the full TCP handshake rather than using a half-open SYN probe. On a local target like this, the speed difference was negligible (0.02s), but on a real network a full-connect scan is slower and more easily logged by the target, since it finishes the connection rather than abandoning it mid-handshake.

## 4. Scanning an External Target (scanme.nmap.org)

`scanme.nmap.org` is a server maintained by the Nmap project that explicitly permits scanning for learning purposes, so it was used as the external/public-facing target for this exercise.

### Step 5: Top 100 ports scan

```
nmap --top-ports 100 scanme.nmap.org
```

![Figure 6: Top-100-ports scan result](evidence/fig06-nmap-top100-scanme.png)
*Figure 6: Top-100-ports scan result*

**Findings / Interpretation:** The top-100 scan found only two open ports on `scanme.nmap.org`: 22/tcp (ssh) and 80/tcp (http). The remaining ports were either closed (73 ports, reset response) or filtered (a firewall/filter is dropping the probes with no response, so nmap cannot confirm open or closed). The scan took 436.8 seconds, which is slow mainly because of the many filtered ports requiring repeated retransmissions before nmap gives up on them.

### Step 6: Full range scan (ports 1-1000)

```
nmap -p 1-1000 -T4 scanme.nmap.org
```

![Figure 7: 1-1000 port range scan result](evidence/fig07-nmap-1-1000-scanme.png)
*Figure 7: 1-1000 port range scan result*

**Findings / Interpretation:** Scanning the full 1-1000 range returned the same two open ports as the top-100 scan (22/tcp ssh and 80/tcp http), confirming the service footprint is limited to SSH and HTTP and that nothing extra was hiding outside nmap's top-100 list. The scan also completed much faster this time (99.5 seconds vs 436.8 seconds) because the `-T4` timing template was added, which reduces retransmission waiting. The closed/filtered counts were proportionally higher simply because 1000 ports were checked instead of 100.

### Step 7: OS fingerprinting

```
sudo nmap -O -T4 --max-retries 1 --host-timeout 1m scanme.nmap.org
```

![Figure 8: OS detection attempt/output](evidence/fig08-nmap-O-osdetection-scanme.png)
*Figure 8: OS detection attempt/output, alongside an earlier ping test showing 50% packet loss and a duplicate reply*

**Findings / Interpretation:** OS fingerprinting did not produce a confident match. Nmap reported "No exact OS matches for host" and offered only a low-confidence guess (Device type: VoIP adapter; Running (JUST GUESSING): AT&T embedded, 85%), explicitly flagging that test conditions were non-ideal. This lines up with a prior connectivity test (`ping -c 4 scanme.nmap.org`) which showed 50% packet loss and a duplicate reply, indicating an unstable network path. Unstable/filtered paths distort the TTL and timing signatures nmap relies on for OS fingerprinting, which is a realistic limitation when scanning targets across the open internet rather than a controlled LAN.

## 5. Summary of Observations

Across the local-server exercises, the default/-sT scans confirmed which ports were reachable. The `-sV` scan added details about the exact service and version running on the port (SimpleHTTPServer 0.6 on Python 3.14.8), while `-v` revealed the scan's internal steps without changing the results. Against `scanme.nmap.org`, expanding the scan from the top 100 ports to the full 1-1000 range revealed no additional open ports, indicating that its exposed services (SSH and HTTP) are already included in nmap's common-ports list. OS fingerprinting (`-O`) was inconclusive on this target, producing only a low-confidence guess because of network instability or filtering along the path, rather than a reliable identification. Overall, the lab showed that scan reliability and the level of detail returned depend heavily on network conditions and target filtering — not just on the nmap flags used.

## 6. Tools Used

Nmap (network scanner) — Kali Linux — Python3 `http.server` (local test target) — `scanme.nmap.org` (authorized external target)
