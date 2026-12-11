# phishing-email-analysis
Cyber Security Internship Task 2: Analysis of a phishing email sample, covering sender spoofing, header analysis (SPF/DKIM/DMARC with MXToolbox), suspicious links, malicious attachment and social engineering tactics.
Task 2: Phishing Email Analysis
Cyber Security Internship · Elevate Labs
Objective
Find the phishing characteristics in a suspicious email sample and report them.
Tools used (all free)
Tool	Purpose
Saved email file (`phishing_email.eml`)	The email sample being analysed
Text editor / email client (Thunderbird)	Viewing the raw source and headers
MXToolbox Email Header Analyzer	Online header analysis
Google Admin Toolbox Messageheader	Second online header analyzer for cross-checking
Repository structure
```
phishing-email-analysis/
├── README.md               ← this report
├── phishing_email.eml      ← the phishing email sample
├── mxtoolbox_result.png    ← MXToolbox header analysis result
└── mxtoolbox_hops.png      ← MXToolbox relay (hops) table
```
> **Safety note:** The sample is a training email. All domains use the reserved `.example`
> TLD and IPs are from documentation ranges (203.0.113.0/24, 198.51.100.0/24), so no link
> resolves. The attachment contains a harmless text placeholder, not malware.
---
Steps followed
Got a sample. Saved a phishing email that impersonates a bank ("SecureTrust Bank") as a `.eml` file.
Checked the sender address. Compared `From`, `Reply-To`, `Return-Path` and `Message-ID`.
Analysed the headers. Pasted the full header into MXToolbox and Google Messageheader, and read the SPF/DKIM/DMARC results and the `Received` chain.
Inspected links and attachments. Compared each link's visible text with its real `href`, and checked the attachment's file name and type.
Read the body for pressure tactics. Looked for urgency, threats and fear.
Checked for mismatched URLs. Hovering over the link (or viewing the source) shows where it really goes.
Checked spelling and grammar.
Summarised the findings (below).
---
Phishing indicators found
1. Sender spoofing
Field	Value	Problem
From	`support@securetrustbank.example`	Pretends to be the bank
Reply-To	`securetrust.helpdesk2025@freemail-box.example`	Replies go to a free webmail account, not the bank
Return-Path	`bounce-7731@mailer-srv41.cheap-bulkmail.example`	Bounces go to a bulk-mail server
Message-ID	`...@mailer-srv41.cheap-bulkmail.example`	The message was created on the bulk-mail server, not the bank's
Conclusion: the display name and From address are forged. The real sender is a bulk-mail server.
2. Header discrepancies (from the header analyzers)
MXToolbox result: every authentication check failed: DMARC (no DMARC record found), SPF alignment, SPF authenticated, DKIM alignment and DKIM authenticated.
![MXToolbox header analysis result](mxtoolbox_result.png)
Relay path: the email went from `localhost [198.51.100.23]` to `mailer-srv41.cheap-bulkmail.example [203.0.113.47]` and then to the recipient's server. It never passed through a bank mail server.
![MXToolbox relay hops](mxtoolbox_hops.png)
> **Note:** MXToolbox reported a received delay of 1803 seconds. Comparing the two timestamps by hand (21:44:19 UTC and 03:14:22 IST, which is 21:44:22 UTC) gives a gap of only about 3 seconds. The extra 30 minutes looks like the tool misreading the +05:30 time-zone offset.
Check	Result	Meaning
SPF	fail	IP 203.0.113.47 is not allowed to send mail for securetrustbank.example
DKIM	none	The message is not digitally signed. A real bank signs its mail.
DMARC	fail	The From domain is not aligned with an authenticated domain
Received chain	`localhost [198.51.100.23]` → `cheap-bulkmail.example [203.0.113.47]`	Never passes through a bank mail server
X-Mailer	`PHPMailer 5.2.1`	Old PHP mass-mailing script that spammers often use
X-Priority	`1 (Highest)`	Set to look urgent
Timestamp	Sent at 03:14 IST	Sent at an odd hour, typical of bulk campaigns
3. Suspicious links (mismatched URLs)
Visible text	Real destination	Problem
`https://www.securetrustbank.example/verify`	`http://securetrust-verify-account.example/login.php?id=rahul.sharma`	Look-alike domain, plain HTTP, personalised tracking ID
`click here` (unsubscribe)	`http://bit.ly.example/3xYz9Q`	URL shortener hides the destination
Logo image	`http://securetrust-verify-account.example/img/logo.png`	Loads from the phishing domain. It works as a tracking pixel that confirms you opened the mail.
4. Malicious attachment
`Account_Statement.pdf.exe`: a double extension. Windows hides known extensions by default, so the user sees `Account_Statement.pdf`, but the file is an executable.
MIME type is `application/octet-stream`, not `application/pdf`.
5. Urgent or threatening language
Subject: "URGENT: Your Account Has Been Suspended - Immediate Action Required !!"
"within 24 hours", "permanently closed", "funds will be frozen", "legal action"
Uses fear (losing money), urgency (a deadline) and authority (Security Department, legal threat).
6. Spelling and grammar errors
Error	Correct
Costumer	Customer
you're account	your account
temporarly	temporarily
informations	information
freezed	frozen
Departmant	Department
Also: a generic greeting ("Dear Valued Customer") instead of the customer's name, and excessive punctuation ("!!").
---
Summary
#	Indicator	Category
1	Reply-To goes to free webmail	Spoofing
2	Return-Path and Message-ID from a bulk-mail server	Spoofing
3	SPF fail	Header
4	No DKIM signature	Header
5	DMARC fail	Header
6	Sent with PHPMailer from an unknown host	Header
7	Link text and real URL do not match (look-alike domain, HTTP)	Links
8	URL shortener	Links
9	`.pdf.exe` double-extension attachment	Attachment
10	24-hour deadline, account suspension and legal threats	Social engineering
11	Generic greeting	Social engineering
12	Six spelling and grammar errors	Language
Verdict: PHISHING (high confidence). The email is a credential-harvesting and malware-delivery attempt that impersonates a bank.
Recommended actions
Don't click links, open the attachment or reply.
Report it with the mail client's "Report phishing" button and forward it to the bank's official abuse address.
Delete the email. Block the sender and the domain `securetrust-verify-account.example`.
If anyone clicked, change their password at once, enable MFA, scan the device and tell the bank and the IT team.
---
Interview questions
1. What is phishing?
A social-engineering attack in which an attacker poses as a trusted party (a bank, a colleague, a delivery company) through email, SMS (smishing) or phone (vishing). The aim is to trick people into revealing credentials or financial data, or into installing malware.
2. How to identify a phishing email?
Look for a mismatched or look-alike sender address, a Reply-To that differs from From, SPF/DKIM/DMARC failures, links whose real URL differs from the visible text, unexpected attachments (especially `.exe`, `.zip`, `.html`, macro documents, double extensions), urgent or threatening language, generic greetings, spelling errors and requests for passwords, OTPs or payment.
3. What is email spoofing?
Forging the sender information (the `From` header or display name) so an email appears to come from someone else. It works because SMTP does not verify the sender by default. SPF, DKIM and DMARC exist to detect and block it.
4. Why are phishing emails dangerous?
They lead to stolen credentials, financial fraud, malware and ransomware infections, account takeover and data breaches. One click can give an attacker a foothold in a whole organisation. They target people rather than technology, which makes them effective even against well-patched systems.
5. How can you verify the sender's authenticity?
Check the real address, not just the display name, and compare it with Reply-To and Return-Path.
Check the SPF, DKIM and DMARC results in the `Authentication-Results` header.
Trace the `Received` chain for the true origin IP and look it up (WHOIS, reputation).
Contact the organisation through a channel you already know (official website or phone number), never through the contact details in the email.
6. What tools can analyze email headers?
MXToolbox Email Header Analyzer, Google Admin Toolbox Messageheader, Microsoft Message Header Analyzer, mailheader.org, the "Show original / View source" option in Gmail or Outlook, and Thunderbird. For URLs and files: VirusTotal, URLScan.io and PhishTank. For automation: Python's `email` library.
7. What actions should be taken on suspected phishing emails?
Don't click, download or reply. Report it to the IT/security team or with the "Report phishing" button. Forward it to the impersonated organisation's abuse address. Delete it and block the sender. If you have interacted with it: change passwords, enable MFA, disconnect and scan the device, and alert the bank or IT team.
8. How do attackers use social engineering in phishing?
They exploit human psychology:
urgency ("within 24 hours")
fear ("account suspended", "legal action")
authority (posing as a bank, the CEO or IT)
curiosity or greed (prizes, refunds)
trust (copied logos, look-alike domains)
helpfulness (fake colleague requests)
The goal is to make the victim act quickly without thinking.
---
Key concepts
Phishing · Email spoofing · Header analysis (SPF/DKIM/DMARC, Received chain) · Social engineering · Threat detection
Outcome
I learned how to spot phishing tactics by checking the sender, headers, links, attachments and language, and how to confirm sender spoofing with a free online header analyzer.
