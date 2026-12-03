
# Lab 6: Scanning — Lab B: Metasploit Port Scanning Report

| | |
|---|---|
| **Name** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Class / Group** | L01-B03 |
| **Student ID** | 52215226113 |

## 1. Objective

The purpose of this lab is to use Metasploit's built-in SYN port scanning module (`auxiliary/scanner/portscan/syn`) against the same external target used in [Lab A](../labA/README.md) (`scanme.nmap.org`), and to compare the results against the earlier Nmap scans.

## 2. Opening Metasploit

Metasploit Framework was launched from a Kali Linux terminal.

```
sudo msfconsole
```

![Figure 1: Metasploit banner and msf6 prompt](evidence/fig01-msfconsole-banner.png)
*Figure 1: Metasploit banner and msf6 prompt*

### Step 1: Search for the portscan modules

```
search portscan
```

![Figure 2: Module search results](evidence/fig02-search-portscan.png)
*Figure 2: Module search results*

**Findings / Interpretation:** The search returned several port-scanning auxiliary modules. For this lab, the required module was `auxiliary/scanner/portscan/syn` (TCP SYN Port Scanner), listed as module #6.

### Step 2: Select the SYN port scanning module

```
use auxiliary/scanner/portscan/syn
```

![Figure 3: Module loaded, prompt changes to the portscan/syn module](evidence/fig03-use-portscan-syn-module.png)
*Figure 3: Module loaded — the prompt changes to `msf auxiliary(scanner/portscan/syn)`*

**Findings / Interpretation:** The prompt has changed, confirming that the SYN scan module is active and ready for configuration.

### Step 3: Set the target host (RHOSTS)

```
set RHOSTS scanme.nmap.org
```

![Figure 4: RHOSTS confirmed set](evidence/fig04-set-rhosts.png)
*Figure 4: RHOSTS confirmed set*

**Findings / Interpretation:** RHOSTS was set to `scanme.nmap.org`, the same target used for the Nmap scans in Lab A, making it easier to compare results between the two tools.

### Step 4: Set the port range (PORTS)

```
set PORTS 1-1000
```

![Figure 5: PORTS confirmed set](evidence/fig05-set-ports-1-1000.png)
*Figure 5: PORTS confirmed set*

**Findings / Interpretation:** PORTS was set to 1-1000 to match the port range used in the Nmap `-p 1-1000` scan, keeping the comparison consistent.

### Step 5: Set THREADS

```
set THREADS 20
```

![Figure 6: THREADS confirmed set](evidence/fig06-set-threads-20.png)
*Figure 6: THREADS confirmed set*

**Findings / Interpretation:** THREADS was set to 20, allowing the module to check multiple ports at once and complete the scan faster than it would with a single thread.

## 3. Running the SYN Port Scan

### Step 6: Run the scan

```
run
```

![Figure 7: Scan output, run twice on PORTS 1-100 for consistency](evidence/fig07-run-scan-port22-only.png)
*Figure 7: Scan output, run twice on PORTS 1-100 for consistency*

**Findings / Interpretation:** Across the 1-100 port range, the scan consistently reported only port 22/tcp (SSH) as open, even when repeated. By comparison, the Nmap scan of the same range in Lab A detected both 22/tcp and 80/tcp as open, so the results differ from Nmap's.

### Step 7: Isolate port 80 to verify

```
set PORTS 80
run
```

![Figure 8: Port 80 scanned on its own](evidence/fig08-run-scan-port80-isolated.png)
*Figure 8: Port 80 scanned on its own*

**Findings / Interpretation:** When port 80 was scanned by itself (PORTS=80 only), Metasploit correctly identified it as open. This confirms that port 80 is genuinely open and reachable; it was simply missed when scanned alongside 99 other ports in a single batch, most likely because a SYN-ACK response was dropped or delayed on this network-unstable target.

## 4. Comparison with Nmap (Lab A)

**Findings / Interpretation:** Is it the same as the result in Nmap? No, not when scanning the full 1-100 range in one pass. Nmap consistently detected ports 22 (SSH) and 80 (HTTP) as open on `scanme.nmap.org`, while Metasploit's SYN scanner module reported only port 22 with the same settings, missing port 80 across repeated runs. However, when port 80 was scanned on its own, Metasploit detected it as open, confirming that the port itself was not the problem. This suggests the difference lies in each tool's internal timing and retry behaviour, rather than in the scanning technique: Nmap's SYN scan uses more adaptive retransmission logic, while Metasploit's simpler module (THREADS=20, default 500ms TIMEOUT) appears more likely to miss a response from an already unstable target. The same target showed packet loss and duplicate replies during earlier ping tests (see [Lab A](../labA/README.md), Figure 8). This demonstrates that even tools using the same underlying scan type (TCP SYN) can produce results with different levels of completeness — a practical reason to cross-check vulnerability assessment findings with more than one scanning tool.

## 5. Tools Used

Metasploit Framework (`auxiliary/scanner/portscan/syn`) — Kali Linux — `scanme.nmap.org` (authorized external target)
