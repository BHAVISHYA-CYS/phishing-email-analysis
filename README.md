Task 2: Analyze a Phishing Email Sample
Objective
Identify phishing characteristics in a suspicious email sample.
Tools Used
Notepad (to view the raw `.eml` source)
MXToolbox Email Header Analyzer
Email Sample
A training phishing email that impersonates a bank ("SecureTrust Bank") with an "account suspended" alert. All domains use the reserved `.example` TLD and the IPs come from documentation ranges, so no link or server in it is real. The attachment is harmless placeholder text.
Subject: URGENT: Your Account Has Been Suspended - Immediate Action Required !!
Claimed sender: `support@securetrustbank.example`
Steps Performed
Opened `phishing_email.eml` in Notepad to view the full headers and HTML body
Compared the `From`, `Reply-To`, `Return-Path` and `Message-ID` fields for spoofing
Pasted the headers into MXToolbox and checked the SPF / DKIM / DMARC results and relay hops
Compared each link's visible text with its real `href` destination
Checked the attachment name and MIME type
Read the body for urgent or threatening language and spelling errors
Summarized the phishing indicators found
Results
Sender Analysis
Field	Value	Problem
From	`support@securetrustbank.example`	Claims to be the bank
Reply-To	`securetrust.helpdesk2025@freemail-box.example`	Replies go to a free webmail account
Return-Path	`bounce-7731@mailer-srv41.cheap-bulkmail.example`	Bounces go to a bulk-mail server
Message-ID	`...@mailer-srv41.cheap-bulkmail.example`	Created on the bulk-mail server, not the bank's
Header Analysis (MXToolbox)
Check	Result	Meaning
DMARC	Fail (no DMARC record found)	No policy protects the domain from spoofing
SPF Alignment	Fail	Sending domain doesn't match the From domain
SPF Authenticated	Fail	IP 203.0.113.47 is not allowed to send for this domain
DKIM Alignment	Fail	No matching signature
DKIM Authenticated	Fail	The message is not digitally signed
Relay path: `localhost [198.51.100.23]` → `mailer-srv41.cheap-bulkmail.example [203.0.113.47]` → `mx.recipient-mail.example`. The email never passed through a bank mail server.
Other header clues: `X-Mailer: PHPMailer 5.2.1` (a mass-mailing script) and `X-Priority: 1 (Highest)`.
Link Analysis
Visible Text	Real Destination	Problem
`https://www.securetrustbank.example/verify`	`http://securetrust-verify-account.example/login.php?id=rahul.sharma`	Look-alike domain, plain HTTP, personalised tracking ID
click here (unsubscribe)	`http://bit.ly.example/3xYz9Q`	URL shortener hides the destination
Logo image	`http://securetrust-verify-account.example/img/logo.png`	Loaded from the phishing domain; confirms the email was opened
Attachment Analysis
File Name	MIME Type	Problem
`Account_Statement.pdf.exe`	`application/octet-stream`	Double extension: Windows hides `.exe`, so the user sees `Account_Statement.pdf`
Language Analysis
Type	Examples
Urgency	"URGENT", "Immediate Action Required", "within 24 hours"
Threats	"permanently closed", "funds will be freezed", "legal action"
Generic greeting	"Dear Valued Costumer"
Spelling / grammar errors	Costumer, you're account, temporarly, informations, freezed, Departmant
Phishing Indicators Summary
#	Indicator	Category	Severity
1	Reply-To goes to free webmail	Spoofing	High
2	Return-Path and Message-ID from a bulk-mail server	Spoofing	High
3	SPF / DKIM / DMARC all failed	Header	High
4	Sent with PHPMailer from an unknown host	Header	Medium
5	Link text doesn't match the real URL	Links	High
6	URL shortener used	Links	Medium
7	`.pdf.exe` executable attachment	Attachment	High
8	24-hour deadline and legal threats	Social engineering	Medium
9	Generic greeting	Social engineering	Low
10	Multiple spelling and grammar errors	Language	Low
Verdict: Phishing. The email is a credential-harvesting and malware-delivery attempt that impersonates a bank.
Observation
MXToolbox reported a received delay of 1803 seconds. Comparing the two `Received` timestamps by hand (21:44:19 UTC and 03:14:22 IST, which is 21:44:22 UTC) gives a gap of only about 3 seconds. The extra 30 minutes appears to come from the tool misreading the +05:30 time-zone offset.
Recommended Actions
Don't click links, open the attachment or reply
Report the email using the mail client's "Report phishing" option
Delete it and block the sender domain
If anyone clicked: change the password, enable MFA and scan the device
Screenshots
File	Shows
`mxtoolbox_result.png`	DMARC / SPF / DKIM results from MXToolbox
`mxtoolbox_hops.png`	Relay hops showing the real origin of the email
![MXToolbox Result](mxtoolbox_result.png)
![Email Hops](mxtoolbox_hops.png)
Files
`phishing_email.eml`: the phishing email sample analysed
`mxtoolbox_result.png`, `mxtoolbox_hops.png`: header analysis screenshots
Key Learnings
How to read raw email headers and spot a spoofed sender
How SPF, DKIM and DMARC verify a sender, and what a failure means
How to find a hidden link destination and a disguised attachment
How attackers use urgency, fear and authority to push victims into acting quickly
