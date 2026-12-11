# phishing-email-analysis
Cyber Security Internship Task 2: Analysis of a phishing email sample, covering sender spoofing, header analysis (SPF/DKIM/DMARC with MXToolbox), suspicious links, malicious attachment and social engineering tactics.
Task 2: Phishing Email Analysis
Cyber Security Internship · Elevate Labs
Objective
Identify phishing characteristics in a suspicious email sample.
Tools Used
Notepad (to view the raw `.eml` file)
MXToolbox Email Header Analyzer
Files
File	Description
`phishing_email.eml`	Phishing email sample (fake bank alert, safe training sample)
`mxtoolbox_result.png`	Header analysis result
`mxtoolbox_hops.png`	Email relay path
What I Did
Opened the email sample and read the sender details and headers.
Pasted the headers into MXToolbox to check SPF, DKIM and DMARC.
Compared each link's visible text with its real destination.
Checked the attachment, the language and the spelling.
Header Analysis
![MXToolbox Result](mxtoolbox_result.png)
![Email Hops](mxtoolbox_hops.png)
SPF, DKIM and DMARC all failed. The email came from a bulk-mail server, not from the bank.
Phishing Indicators Found
#	Indicator	Evidence
1	Spoofed sender	From: `support@securetrustbank.example`, but Return-Path is `cheap-bulkmail.example`
2	Different Reply-To	Replies go to a free webmail address
3	Authentication failed	SPF fail, DKIM none, DMARC fail
4	Mass-mailing tool	`X-Mailer: PHPMailer 5.2.1`
5	Mismatched link	Shows `securetrustbank.example/verify`, goes to `securetrust-verify-account.example/login.php`
6	Insecure link	Real link uses HTTP, not HTTPS
7	Hidden short URL	`bit.ly` link in the "unsubscribe" text
8	Malicious attachment	`Account_Statement.pdf.exe` has a double extension and is really an executable
9	Urgent / threatening tone	"URGENT", "within 24 hours", "legal action"
10	Generic greeting	"Dear Valued Costumer"
11	Spelling errors	Costumer, temporarly, informations, freezed, Departmant
Verdict
Phishing. The email impersonates a bank to steal login details and deliver malware.
Outcome
Learned to spot phishing emails by checking the sender, headers, links, attachments and language.
