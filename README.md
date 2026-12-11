🎣 Phishing Email Analysis: Dissecting a Fake Bank Alert
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Type](https://img.shields.io/badge/Type-Manual%20Analysis-blue)
A step-by-step investigation of a phishing email sample. The email's headers, links, attachment and wording are examined to show exactly what gives it away.
> Cyber Security Internship · Task 2
---
📌 Project Overview
Phishing emails pose as trusted organisations to trick people into giving away passwords or opening malware. They often look convincing at first glance, so knowing where to look matters.
This project takes one phishing email, a fake "account suspended" alert from a bank, and analyses it the way a security analyst would. Every phishing indicator found is documented with evidence from the email itself.
> **Note:** The sample is a training email. Its domains use the reserved `.example` TLD, its IPs come from documentation ranges, and the attachment is harmless placeholder text. Nothing in it is live or malicious.
---
✨ Key Features
Sender spoofing check: compares the `From`, `Reply-To`, `Return-Path` and `Message-ID` headers.
Header authentication analysis: SPF, DKIM and DMARC results, checked with MXToolbox.
Relay path tracing: follows the `Received` headers to find where the email really came from.
Link inspection: compares each link's visible text with its real destination.
Attachment check: spots a disguised executable.
Social engineering review: urgency, threats, generic greeting and spelling errors.
Evidence-based report: every finding is tied to a specific line in the email.
---
⚙️ How It Works
Step	Action	What I looked for
1	Open the raw `.eml` file in a text editor	The full headers and HTML body
2	Check the sender fields	Mismatched domains between `From`, `Reply-To` and `Return-Path`
3	Paste the headers into MXToolbox	SPF, DKIM and DMARC results; relay hops
4	Inspect every `<a href>` in the HTML	Link text that differs from the real URL; HTTP; URL shorteners
5	Check the attachment name and type	Double extensions; executable MIME types
6	Read the body text	Pressure tactics, threats, generic greeting, typos
7	Record the findings	Indicator table and verdict
---
🧰 Tools Used
Tool	Purpose
Notepad	Viewing the raw `.eml` source
MXToolbox Email Header Analyzer	SPF / DKIM / DMARC checks and relay analysis
GitHub	Hosting the report and evidence
No code, frameworks or databases were used. This is a manual analysis.
---
🗺️ Analysis Flow
```mermaid
flowchart LR
    A[📩 phishing_email.eml] --> B[Sender fields]
    A --> C[Headers]
    A --> D[Links]
    A --> E[Attachment]
    A --> F[Body text]
    C --> G[MXToolbox<br/>SPF · DKIM · DMARC]
    B --> H[🚩 Findings table]
    G --> H
    D --> H
    E --> H
    F --> H
    H --> I[🔴 Verdict: Phishing]
```
---
📁 Project Structure
```
phishing-email-analysis/
├── README.md               # Analysis report
├── phishing_email.eml      # Phishing email sample
├── mxtoolbox_result.png    # Header authentication results
└── mxtoolbox_hops.png      # Email relay path
```
---
🚀 Getting Started
1. Clone the repository
```bash
git clone https://github.com/BHAVISHYA-CYS/phishing-email-analysis.git
cd phishing-email-analysis
```
2. View the email sample. There's nothing to install: open `phishing_email.eml` in a text editor to see the raw source.
```bash
notepad phishing_email.eml     # Windows
cat phishing_email.eml         # Linux / macOS
```
> ⚠️ Open it in a text editor rather than an email client, so nothing tries to load the remote images.
---
📖 Usage Guide: Reproduce the Analysis
Open `phishing_email.eml` and copy everything above the `MIME-Version: 1.0` line.
Go to MXToolbox Email Header Analyzer, paste the headers and click Analyze Header.
Compare your results with `mxtoolbox_result.png` and `mxtoolbox_hops.png`.
Search the file for `href=` and compare each link's text with its URL.
Find the `filename=` line to check the attachment.
Compare what you find with the indicator table below.
---
🚩 Findings
#	Indicator	Evidence
1	Spoofed sender	`From: support@securetrustbank.example`, but `Return-Path` is `cheap-bulkmail.example`
2	Different Reply-To	Replies go to `freemail-box.example`
3	Authentication failed	SPF fail · DKIM none · DMARC fail
4	Bulk-mail tool	`X-Mailer: PHPMailer 5.2.1`
5	Mismatched link	Shows `securetrustbank.example/verify`, goes to `securetrust-verify-account.example/login.php`
6	No HTTPS	The real link uses `http://`
7	Hidden short URL	`bit.ly` link behind "unsubscribe"
8	Malicious attachment	`Account_Statement.pdf.exe`: an executable disguised as a PDF
9	Urgency and threats	"URGENT", "within 24 hours", "legal action"
10	Generic greeting	"Dear Valued Costumer"
11	Spelling errors	Costumer, temporarly, informations, freezed, Departmant
Verdict: 🔴 Phishing. The email impersonates a bank to steal login credentials and deliver malware.
> **Observation:** MXToolbox reported a received delay of 1803 seconds. The header timestamps (21:44:19 UTC and 03:14:22 IST) are only about 3 seconds apart, so the extra 30 minutes seems to come from the tool misreading the +05:30 time-zone offset.
---
🖼️ Screenshots
Header Authentication	Relay Path
![MXToolbox result](mxtoolbox_result.png)	![Email hops](mxtoolbox_hops.png)
<!-- Optional: add more screenshots here -->
<!-- ![Link inspection](screenshots/link_inspection.png) -->
Demo video: [Add link here]
---
🔮 Future Enhancements
Automate the checks with a Python script using the standard `email` library.
Analyse real-world samples from public phishing datasets.
Add URL reputation checks with VirusTotal or URLScan.io.
Compare against a legitimate email to show how genuine mail passes SPF, DKIM and DMARC.
---
👤 Author
Name	Role
BHAVISHYA-CYS	Analysis, documentation
---
🙏 Acknowledgements
Elevate Labs: Cyber Security Internship task
MXToolbox: free email header analyzer
RFC 7208 (SPF), RFC 6376 (DKIM) and RFC 7489 (DMARC) for the authentication standards
---
📄 License
This project is licensed under the MIT License.
