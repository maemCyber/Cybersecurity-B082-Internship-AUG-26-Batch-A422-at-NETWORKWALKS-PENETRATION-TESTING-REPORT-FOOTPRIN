       🔎 LAB 2 — FOOTPRINTING & RECONNAISSANCE
What We Will Do in This Task

In this lab, we will perform the footprinting and reconnaissance of the live website networkwalks.com.

We will use several reconnaissance tools across Kali Linux and Windows. Each tool reveals a different piece of information about the target. When these findings are combined, they allow us to build a structured profile of the target and better understand its publicly exposed infrastructure.

The tools we will use are:

🐧 Kali Linux
WHOIS
WhatWeb
nslookup
cURL
Wafw00f
DNSRecon
Nmap
🪟 Windows
Zenmap
🧩 OSINT & Visualization
Maltego
🎯 The Goal

The goal of this task is not simply to run commands.

For every tool, we will determine:

What information does it reveal?
Why is that information important?
What does the result tell us about the target?
How can this information be useful during the next phase?

Each result represents another piece of the puzzle.

                     NETWORKWALKS.COM
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
       DNS                 WEB               NETWORK
        │                   │                   │
   nslookup              WhatWeb             Nmap
   DNSRecon               cURL              Zenmap
        │                Wafw00f
        │                   │
        └─────────────┬─────┘
                      │
                    OSINT
                      │
                   Maltego
                      │
                      ▼
               TARGET PROFILE
🔍 Our Reconnaissance Toolkit
1. WHOIS

WHOIS will be used to gather publicly available information about the domain, including registration-related information and domain details.

2. WhatWeb

WhatWeb will help us identify technologies and components used by the target website.

3. nslookup

nslookup will allow us to examine DNS information associated with the target domain.

4. cURL

cURL will be used to inspect HTTP/HTTPS responses and understand how the web server responds to requests.

5. Wafw00f

Wafw00f will help us determine whether a Web Application Firewall (WAF) may be protecting the website.

6. DNSRecon

DNSRecon will provide additional DNS reconnaissance capabilities and help us gather more information about the target's DNS infrastructure.

7. Nmap

Nmap will be used in the authorized lab environment to identify exposed ports and services and to better understand the network attack surface.

8. Zenmap

Zenmap is the graphical interface for Nmap on Windows. It will allow us to perform and visualize Nmap scans through a graphical environment.

9. Maltego

Maltego will be used for OSINT and relationship mapping. It can help us visualize connections between domains, infrastructure, and other publicly available entities.

🧠 Why Is Reconnaissance Important?

Reconnaissance is one of the most important stages of a security assessment.

Before attempting to exploit anything, we first need to understand what we are dealing with.

Through reconnaissance, we can discover information such as:

Domain information
DNS records
IP addresses
Subdomains
Web technologies
HTTP/HTTPS behavior
Possible WAF protection
Exposed ports
Network services
Publicly available relationships and information

The more accurately we understand the target, the better we can plan the next phase of the assessment.

You cannot attack what you have not first understood.

📋 Document Every Finding

During this lab, record every relevant output carefully.

For each tool, document:

The command or technique used
The output obtained
The important information discovered
Your interpretation of the result
Why the finding may be relevant to the next phase

Screenshots should also be included when they help demonstrate the results.

Do not simply collect commands and screenshots.

Understand what each result means.

🚀 From Reconnaissance to the Next Phase

All the information collected during this lab will become the foundation for the next projects and tasks.

We will use these findings to understand the target's infrastructure, identify areas that require further investigation, and plan the next stages of our security assessment.

The process can be summarized as:

RECONNAISSANCE
       ↓
INFORMATION COLLECTION
       ↓
TARGET PROFILING
       ↓
ATTACK SURFACE IDENTIFICATION
       ↓
FURTHER ANALYSIS
       ↓
PENETRATION TESTING

The objective is therefore simple:

Understand the target before taking action against it.

⚠️ Lab Scope

All active reconnaissance and scanning activities must be performed only against systems for which explicit authorization has been provided.

For this lab, stay within the defined scope and use networkwalks.com only as permitted by the lab instructions.

🔥 Let's Begin

We now have our toolkit.

WHOIS. WhatWeb. nslookup. cURL. Wafw00f. DNSRecon. Nmap. Zenmap. Maltego.

Each tool will reveal another part of the target.

Now let's go step by step and build the complete footprint.



# 🟢 WHATWEB

| Command                                                  | Explanation                                                                                                                                                                   |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <span style="color:#2563EB">`whatweb example.com`</span> | This command analyzes the target website and identifies technologies, frameworks, web servers, CMS platforms, JavaScript libraries, and other components that may be exposed. |

### What Does WhatWeb Do?

**WhatWeb** is a web reconnaissance tool used to identify the technologies behind a website.

It can detect information such as:

* Web server technologies
* Content Management Systems (CMS)
* JavaScript frameworks and libraries
* Web application frameworks
* HTTP headers
* Cookies
* Server-related information

### Command

```text
whatweb example.com
```

The command sends a request to the website and analyzes the response to identify technologies associated with the target.

### Why Do We Use It?

Technology identification helps us understand the web environment before moving to the next stage of the assessment.

Knowing which technologies are exposed can help us determine what should be investigated further during the authorized security assessment.

> **Identify the technology before investigating the technology.**


  # 🟢 NSLOOKUP

| Command                   | Explanation                                                                                                                                |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 🔵 `nslookup example.com` | This command queries the DNS system to retrieve information associated with the domain, such as its IP address and DNS server information. |

### What Does nslookup Do?

**nslookup** is a command-line tool used to query DNS records and troubleshoot DNS-related information.

It can help identify:

* The IP address associated with a domain
* DNS servers
* Name servers
* Mail servers
* Other DNS records, depending on the query

### Command

🔵 **`nslookup example.com`**

Here, `example.com` is used as a placeholder for the authorized target.

### Why Do We Use It?

DNS information is an important part of the reconnaissance phase. It helps us understand how the domain is resolved and identify infrastructure associated with the target.

> **Before understanding the server, understand how the domain points to it.**

  
# 🟢 CURL

| Command                          | Explanation                                                                                                                     |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 🔵 `curl -I https://example.com` | This command sends an HTTP HEAD request to the website and displays the response headers without downloading the complete page. |

### What Does cURL Do?

**cURL** is a command-line tool used to communicate with web servers and inspect HTTP/HTTPS responses.

With the `-I` option, cURL requests **only the HTTP headers**.

These headers can provide information such as:

* HTTP status code
* Web server information
* Redirects
* Cookies
* Content type
* Security-related headers
* Cache information

### Command

🔵 **`curl -I https://example.com`**

Here, `example.com` is used as a placeholder for the authorized target.

### Why Do We Use It?

Inspecting HTTP headers gives us another perspective on how the web server responds to requests. Combined with the results from **WhatWeb** and the other reconnaissance tools, this helps us build a more complete profile of the target.

> **Every HTTP response can reveal another piece of the puzzle.**

 # 🟢 WAFW00F

| Command                  | Explanation                                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🔵 `wafw00f example.com` | This command analyzes the target website to determine whether it is protected by a Web Application Firewall (WAF) and, when possible, identify the WAF technology. |

### What Does Wafw00f Do?

**Wafw00f** is a reconnaissance tool designed to detect **Web Application Firewalls (WAFs)** protecting web applications.

A WAF can inspect and filter HTTP/HTTPS traffic before it reaches the web application.

Wafw00f can help identify:

* Whether a WAF is detected
* The possible WAF vendor or technology
* Characteristics of the protection identified

### Command

🔵 **`wafw00f example.com`**

Here, `example.com` is used as a placeholder for the authorized target.

### Why Do We Use It?

Knowing whether a WAF is present helps us understand the security controls surrounding the web application. This information is useful when documenting the target's defensive infrastructure and planning subsequent **authorized** testing.

> **Before testing an application, understand the protections standing in front of it.**


# 🟢 DNSRECON

| Command                      | Explanation                                                                                                                      |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 🔵 `dnsrecon -d example.com` | This command performs DNS reconnaissance against the specified domain and gathers available DNS records and related information. |

### What Does DNSRecon Do?

**DNSRecon** is a DNS reconnaissance tool used to collect and analyze information about a domain's DNS infrastructure.

It can help identify:

* A and AAAA records
* Name servers (NS)
* Mail exchange servers (MX)
* SOA records
* TXT records
* Other available DNS information

### Command

🔵 **`dnsrecon -d example.com`**

The `-d` option specifies the domain that will be analyzed.

Here, `example.com` is used as a placeholder for the authorized target.

### Why Do We Use It?

DNS reconnaissance gives us a deeper view of the infrastructure associated with a domain. By combining DNSRecon results with **nslookup** and **WHOIS**, we can build a more complete picture of the target's DNS environment.

> **DNS is more than a name-to-IP translation — it can reveal the structure behind a domain.**


# 🟢 NMAP

| Command                       | Explanation                                                                                     |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| 🔵 `nmap example.com`         | Performs a basic scan of the target and identifies common open TCP ports.                       |
| 🔵 `nmap -sV example.com`     | Detects the services running on open ports and attempts to identify their versions.             |
| 🔵 `nmap -O example.com`      | Attempts to identify the operating system of the target.                                        |
| 🔵 `nmap -sC example.com`     | Runs Nmap's default NSE scripts to gather additional information about discovered services.     |
| 🔵 `nmap -p- example.com`     | Scans all TCP ports from 1 to 65535 instead of only the most common ports.                      |
| 🔵 `nmap -sV -sC example.com` | Combines service/version detection with Nmap's default scripts for a more detailed enumeration. |

---

## What Does Nmap Do?

**Nmap (Network Mapper)** is a network discovery and security auditing tool.

It can help us identify:

* Open ports
* Running services
* Service versions
* Operating system information
* Network hosts
* Additional information through NSE scripts

---

## 1. Basic Scan

🔵 **`nmap example.com`**

This is the simplest scan. It checks common TCP ports and reports which ones appear to be open.

This gives us an initial idea of the target's exposed network services.

---

## 2. Service & Version Detection

🔵 **`nmap -sV example.com`**

The `-sV` option enables **service and version detection**.

For example, instead of simply seeing:

```text
80/tcp open
```

Nmap may identify the service running on that port and provide additional version information.

---

## 3. Operating System Detection

🔵 **`nmap -O example.com`**

The `-O` option attempts to identify the operating system of the target by analyzing characteristics of its network responses.

> OS detection is not always accurate and may require additional privileges.

---

## 4. Default NSE Scripts

🔵 **`nmap -sC example.com`**

The `-sC` option runs Nmap's **default NSE (Nmap Scripting Engine) scripts**.

These scripts can gather additional information about discovered services.

---

## 5. Full TCP Port Scan

🔵 **`nmap -p- example.com`**

The `-p-` option tells Nmap to scan **all TCP ports from 1 through 65535**.

This can reveal services running on less common ports that a basic scan might not check.

---

## 6. Detailed Enumeration

🔵 **`nmap -sV -sC example.com`**

This combines:

* Service/version detection
* Default NSE scripts

It provides a more detailed view of the services exposed by the target.

---

## 📋 What Should We Record?

For each Nmap scan, record:

* Open ports
* Protocol
* Service name
* Service version
* OS information, if detected
* Interesting NSE results
* Scan type used

Example:

| Port | State | Service | Version |
| ---: | ----- | ------- | ------- |
|   22 | open  | SSH     | —       |
|   80 | open  | HTTP    | —       |
|  443 | open  | HTTPS   | —       |

---

## ⚠️ Lab Scope

Nmap performs active network reconnaissance. Only scan **systems that are explicitly authorized within the lab scope**.

> Nmap tells us what is exposed. Our job is to understand why it is exposed.

# 🟢 ZENMAP

| Command / Action                     | Explanation                                                 |
| ------------------------------------ | ----------------------------------------------------------- |
| 🔵 **Target: `example.com`**         | Specifies the authorized target that will be analyzed.      |
| 🔵 **Profile: `Regular Scan`**       | Performs a basic Nmap scan through the graphical interface. |
| 🔵 **Profile: `Intense Scan`**       | Performs a more detailed scan using several Nmap options.   |
| 🔵 **Profile: `Intense Scan + UDP`** | Performs a broader scan that also checks UDP services.      |
| 🔵 **Profile: `Quick Scan`**         | Performs a faster scan against common ports.                |

## What Does Zenmap Do?

**Zenmap** is the official graphical interface for Nmap.

Instead of entering Nmap commands directly in a terminal, Zenmap allows us to configure and visualize scans through a graphical interface.

It can display:

* Open ports
* Detected services
* Service versions
* Scan output
* Host information
* Network topology

## 1. Regular Scan

🔵 **Target:** `example.com`
🔵 **Profile:** `Regular Scan`

This performs a basic Nmap scan and provides an initial overview of the target's exposed services.

## 2. Intense Scan

🔵 **Target:** `example.com`
🔵 **Profile:** `Intense Scan`

This profile performs a more detailed scan and collects additional information about the target.

## 3. Intense Scan + UDP

🔵 **Target:** `example.com`
🔵 **Profile:** `Intense Scan + UDP`

This profile also examines UDP services, providing a broader view of the network exposure.

## 4. Quick Scan

🔵 **Target:** `example.com`
🔵 **Profile:** `Quick Scan`

This profile is useful when we need a faster initial overview of commonly exposed ports.

## 📋 What Should We Record?

For every Zenmap scan, record:

* Target
* Scan profile
* Open ports
* Detected services
* Versions
* Interesting results
* Screenshots of the scan output

> **Zenmap gives us the graphical view; Nmap gives us the scanning engine.**

