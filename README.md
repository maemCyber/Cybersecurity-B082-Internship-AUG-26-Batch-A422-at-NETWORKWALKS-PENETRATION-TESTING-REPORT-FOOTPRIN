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

