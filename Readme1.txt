📌 Why This Repository Exists

There is no dedicated public dataset explicitly labeled as:
	•	Forced Browsing
	•	Directory Enumeration
	•	Path Discovery

However, the behavior exists across multiple datasets under broader categories such as:
	•	Web attacks
	•	Reconnaissance traffic
	•	Abnormal HTTP requests

This repository:
	•	Explains the tools that generate this behavior
	•	Maps them to attack phases
	•	Helps structure data for AI training

⸻

🧠 Core Concept: Forced Browsing as a Behavior

Forced Browsing is not a single attack.
It is a behavioral pattern characterized by:
	•	Repeated requests to non-linked paths
	•	Guessing common directory/file names
	•	Extension probing (.bak, .env, .zip)
	•	High ratio of 403 / 404 responses
	•	Automated request patterns

This behavior is detectable in:
	•	HTTP logs
	•	IDS datasets
	•	Recon tool outputs

⸻

🛠️ Tool Categories & Detailed Explanation

⸻

🔹 1. Brute-Force Path & Directory Discovery Tools

Tools:
	•	Dirsearch
	•	FFUF
	•	Gobuster
	•	Feroxbuster

What They Do:
These tools attempt to guess hidden directories and files by appending wordlist entries to a base URL and analyzing server responses.

Typical Output Behavior:
	•	Large volume of HTTP requests
	•	Common path names (/admin, /backup, /old)
	•	Repeated 403 / 404 status codes
	•	Non-linear navigation pattern

When Used:
	•	No sitemap available
	•	No JavaScript references
	•	Hardened or legacy targets

AI Relevance:
Ideal for training models to detect path brute-force and forced browsing behavior.

⸻

🔹 2. Crawling & JavaScript-Based Discovery Tools

Tools:
	•	Katana
	•	Hakrawler
	•	LinkFinder
	•	JSFinder

What They Do:
These tools extract endpoints from application logic, HTML, and JavaScript instead of guessing paths.

Typical Output Behavior:
	•	API routes
	•	Hidden endpoints referenced in JS
	•	SPA and dynamic paths

When Used:
	•	Modern web applications
	•	JavaScript-heavy frontends
	•	REST or GraphQL APIs

AI Relevance:
Useful for modeling intelligent endpoint discovery vs brute-force behavior.

⸻

🔹 3. Passive & Historical URL Discovery Tools

Tools:
	•	GAU (GetAllURLs)
	•	Waybackurls
	•	ParamSpider

What They Do:
Collect URLs from public archives without actively scanning the target.

Data Sources:
	•	Wayback Machine
	•	Common Crawl
	•	URLScan
	•	AlienVault OTX

Typical Output Behavior:
	•	Deprecated endpoints
	•	Old parameters
	•	Legacy paths

When Used:
	•	Early reconnaissance
	•	Stealth operations
	•	Large scopes

AI Relevance:
Represents low-noise reconnaissance behavior.

⸻

🔹 4. Parameter Discovery & Classification Tools

Tools:
	•	Arjun
	•	gf

What They Do:
	•	Discover undocumented parameters
	•	Classify URLs by vulnerability patterns (XSS, SQLi, SSRF, etc.)

AI Relevance:
Helpful for feature extraction and labeling in supervised models.

⸻

🔹 5. Validation & Live Endpoint Filtering

Tools:
	•	httpx

What It Does:
Validates which discovered URLs and paths are actually live.

Typical Output:
	•	Status codes
	•	Page titles
	•	Server headers
	•	Technology fingerprints

AI Relevance:
Used to reduce noise and improve dataset quality.

⸻

🔹 6. Automated Exposure & Misconfiguration Detection

Tools:
	•	Nuclei

What It Does:
Tests discovered paths against known misconfigurations and exposure templates.

AI Relevance:
Maps discovery behavior to real-world impact.

⸻

🔹 7. Manual & Interactive Testing Platforms

Tools:
	•	Burp Suite
	•	OWASP ZAP

What They Do:
Enable manual verification, logic testing, and access control validation.

AI Relevance:
Human-labeled ground truth for:
	•	True positives
	•	False positives
	•	Exploitability confirmation




    ///////////////////////////////////////////////////////////////////////////////////////////////////
    ///////////////////////////////////////////////////////////////////////////////////////////////////
    ///////////////////////////////////////////////////////////////////////////////////////////////////


     Explanation:
     https://github.com/maurosoria/dirsearch   ################# important all data about the tool her
     https://www.geeksforgeeks.org/linux-unix/how-to-find-hidden-web-directories-with-dirsearch/
1️⃣ Dirsearch
What is Dirsearch

Dirsearch is a directory and file brute-force enumeration tool.
It attempts to discover hidden or unlinked paths by guessing common directory and file names.

How Dirsearch Works

Takes a base URL

Appends words from a wordlist (admin, backup, config)

Sends HTTP requests

Analyzes responses using:

Status codes

Redirects

Response size

It does not crawl and does not understand application logic.

How to Use
python3 dirsearch.py -u https://target.com -e php,txt,zip,env,log

Capabilities

Finds hidden directories

Detects backup and config files

Supports extensions

Recursive scanning

How to Know There Is a Valid Path

Indicators:

Status 200, 301, 302

403 with consistent response size (restricted but exists)

Directory listing

File download triggered

🚨 Red Flag:

.env, .bak, .zip, .sql

2️⃣ FFUF
https://github.com/ffuf/ffuf      
https://www.freecodecamp.org/news/web-security-fuzz-web-applications-using-ffuf/
https://diogo-lages.github.io/posts/ffuf-Fuzzing-Guide

What is FFUF

FFUF is a high-performance web fuzzer that can fuzz:

Paths

Parameters

Headers

POST bodies

It is logic-aware, not just brute force.

How FFUF Works

Uses placeholders like FUZZ

Injects payloads dynamically

Compares responses by:

Status code

Content length

Word count

Regex

How to Use (Path Discovery)
ffuf -u https://target.com/FUZZ -w wordlist.txt -fc 404

Capabilities

Forced browsing

Access control testing

Bypass techniques

Smart filtering

How to Detect a Real Path or Vulnerability

Indicators:

Different response length

403 instead of 404

Redirect to login page

Response content change

FFUF is excellent for detecting:

IDOR paths

Admin panels

Protected APIs

3️⃣ Gobuster
https://github.com/OJ/gobuster
https://www.freecodecamp.org/news/gobuster-tutorial-find-hidden-directories-sub-domains-and-s3-buckets/
https://medium.com/@laashiv/gobuster-the-basics-tryhackme-walkthrough-f4475838bd0f
What is Gobuster

Gobuster is a fast directory brute-force tool written in Go.

How Gobuster Works

Uses wordlists

Sends concurrent HTTP requests

Identifies valid paths via responses

How to Use
gobuster dir -u https://target.com -w wordlist.txt -x php,txt,zip

Capabilities

Quick directory discovery

Simple usage

DNS and vhost modes

How to Identify Valid Paths

HTTP 200 / 301

File downloads

Error page differences

Gobuster is best for quick recon, not deep analysis.

4️⃣ Feroxbuster
https://github.com/epi052/feroxbuster
https://www.hackingarticles.in/a-detailed-guide-on-feroxbuster/
https://www.geeksforgeeks.org/linux-unix/feroxbuster-recursive-content-discovery-tool-in-kali-linux/
What is Feroxbuster

Feroxbuster is a recursive directory brute-forcer written in Rust.

How Feroxbuster Works

Discovers directories

Automatically scans inside them

Uses heuristics to avoid noise

Supports extension guessing

How to Use
feroxbuster -u https://target.com -x php,env,zip

Capabilities

Deep recursive discovery

Large-scale enumeration

Handles complex directory trees

How to Spot Real Issues

Deep nested paths

Admin folders in subdirectories

Downloadable sensitive files

5️⃣ Katana
https://github.com/projectdiscovery/katana
https://docs.projectdiscovery.io/opensource/katana/usage
https://pkg.go.dev/github.com/projectdiscovery/katana

What is Katana

Katana is an intelligent crawler designed for modern web applications.

How Katana Works

Crawls HTML

Parses JavaScript

Extracts:

API endpoints

Dynamic routes

Hidden paths

How to Use
katana -u https://target.com -d 3

Capabilities

SPA support

JS endpoint extraction

API discovery

How to Identify Valuable Paths

/api/

/internal/

/v1/, /v2/

Hidden JSON endpoints

Katana reveals real application logic, not guesses.

6️⃣ GAU (GetAllURLs)
https://github.com/lc/gau
https://bughacking.com/fetch-urls-with-getallurls-gau/
https://www.geeksforgeeks.org/linux-unix/gau-getallurls-review-tool-for-discovering-url-in-kali-linux/
What is GAU

GAU is a passive URL discovery tool.

How GAU Works

It collects URLs from:

Wayback Machine

Common Crawl

URLScan

AlienVault

No interaction with the target.

How to Use
gau --subs target.com > urls.txt

Capabilities

Finds deleted endpoints

Extracts old parameters

Stealth recon

How to Detect Interesting URLs

URLs with parameters (?id=)

Old admin paths

Deprecated APIs

Always validate with httpx.

7️⃣ httpx
https://github.com/projectdiscovery/httpx
https://www.python-httpx.org/
https://docs.projectdiscovery.io/opensource/httpx/overview
What is httpx

httpx is a URL validation and probing tool.

How httpx Works

Sends HTTP probes

Extracts:

Status code

Title

Server info

Technologies

How to Use
httpx -l urls.txt -sc -title

Why httpx Is Critical

It filters:

Dead endpoints

False positives

Noise from GAU and crawlers

8️⃣ Nuclei
https://github.com/projectdiscovery/nuclei
https://docs.projectdiscovery.io/opensource/nuclei/overview
What is Nuclei

Nuclei is a template-based vulnerability scanner.

How Nuclei Works

Uses YAML templates

Matches known vulnerability patterns

Checks for exposures

How to Use
nuclei -u https://target.com -tags exposure,files

Capabilities

Detect exposed files

Misconfigurations

Known CVEs

How to Confirm a Vulnerability

Sensitive file accessible

Config file readable

Internal service exposed

9️⃣ Burp Suite (Manual Verification)
https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic
https://www.geeksforgeeks.org/ethical-hacking/what-is-burp-suite/
https://hackerdna.com/blog/burp-suite-tutorial
Why Burp Is Mandatory

Automation finds candidates.
Burp confirms real vulnerabilities.

What You Do in Burp

Manual forced browsing

Access control testing

IDOR validation

Logic bypass testing

🔍 How to Know You Found a Real Vulnerability

A real finding usually has:

Sensitive data exposure

Unauthorized access

Business logic impact

Reproducible steps

❌ 404 alone ≠ vulnerability
✅ Access + impact = valid bug

🧠 Final Recon Logic (Important)
GAU → Katana → FFUF/Dirsearch → httpx → Nuclei → Burp


A vulnerability exists when multiple tools confirm the same path.
