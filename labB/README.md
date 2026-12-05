
# Lab 6: Scanning - Lab B: Metasploit Port Scanning Report

| | |
|---|---|
| **Name** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Class / Group** | L01-B03 |
| **Student ID** | 52215226113 |

## 1. Objective

The goal here is to use Metasploit's built-in SYN port scanning module (`auxiliary/scanner/portscan/syn`) against the same external target from [Lab A](../labA/README.md) (`scanme.nmap.org`), and compare the results against the earlier Nmap scans.

## 2. Opening Metasploit

I launched Metasploit Framework from a Kali Linux terminal.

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

**Findings:** The search returned several port-scanning modules. For this lab, I needed `auxiliary/scanner/portscan/syn` (TCP SYN Port Scanner), listed as module #6.

### Step 2: Select the SYN port scanning module

```
use auxiliary/scanner/portscan/syn
```

![Figure 3: Module loaded, prompt changes to the portscan/syn module](evidence/fig03-use-portscan-syn-module.png)
*Figure 3: Module loaded - the prompt changes to `msf auxiliary(scanner/portscan/syn)`*

**Findings:** The prompt changed, confirming the SYN scan module is active and ready to configure.

### Step 3: Set the target host (RHOSTS)

```
set RHOSTS scanme.nmap.org
```

![Figure 4: RHOSTS confirmed set](evidence/fig04-set-rhosts.png)
*Figure 4: RHOSTS confirmed set*

**Findings:** RHOSTS is now `scanme.nmap.org`, the same target used for Nmap in Lab A, so it's easy to compare results between the two tools.

### Step 4: Set the port range (PORTS)

```
set PORTS 1-1000
```

![Figure 5: PORTS confirmed set](evidence/fig05-set-ports-1-1000.png)
*Figure 5: PORTS confirmed set*

**Findings:** PORTS is set to 1-1000, matching the range used in Lab A's `-p 1-1000` Nmap scan, to keep the comparison consistent.

### Step 5: Set THREADS

```
set THREADS 20
```

![Figure 6: THREADS confirmed set](evidence/fig06-set-threads-20.png)
*Figure 6: THREADS confirmed set*

**Findings:** THREADS is set to 20, so the module can check multiple ports at once and finish faster than running single-threaded.

## 3. Running the SYN Port Scan

### Step 6: Run the scan

```
run
```

![Figure 7: Scan output, run twice on PORTS 1-100 for consistency](evidence/fig07-run-scan-port22-only.png)
*Figure 7: Scan output, run twice on PORTS 1-100 for consistency*

**Findings:** Scanning the 1-100 range, the result was the same every time - only port 22/tcp (SSH) showed up as open, even on repeat runs. In Lab A, Nmap found both 22/tcp and 80/tcp open on the same range, so the results here don't match Nmap's.

### Step 7: Isolate port 80 to verify

```
set PORTS 80
run
```

![Figure 8: Port 80 scanned on its own](evidence/fig08-run-scan-port80-isolated.png)
*Figure 8: Port 80 scanned on its own*

**Findings:** Scanning port 80 by itself (PORTS=80 only), Metasploit correctly found it open. So port 80 really is open and reachable - it just got missed when scanned alongside 99 other ports at once, most likely because a SYN-ACK reply was dropped or delayed somewhere on this unstable target.

## 4. Comparison with Nmap (Lab A)

**Is it the same as Nmap's result?** No, not when scanning the full 1-100 range in one pass. Nmap consistently found both 22 (SSH) and 80 (HTTP) open on `scanme.nmap.org`, while Metasploit's SYN scanner only found port 22 under the same settings, missing port 80 on repeated runs. But scanning port 80 alone confirmed it was genuinely open, so the port itself wasn't the problem. This points to a difference in each tool's internal timing and retry behaviour rather than the scanning technique itself - Nmap's SYN scan uses more adaptive retransmission logic, while Metasploit's simpler module (THREADS=20, default 500ms TIMEOUT) seems more likely to miss a reply from an already unstable target. The same target showed packet loss and duplicate replies during earlier ping tests (see [Lab A](../labA/README.md), Figure 8). This shows that even two tools using the same scan technique (TCP SYN) can give results with different levels of completeness - a good reason to double-check vulnerability findings with more than one scanning tool.

## 5. Tools Used

Metasploit Framework (`auxiliary/scanner/portscan/syn`) - Kali Linux - `scanme.nmap.org` (authorized external target)
