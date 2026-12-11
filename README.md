# Task 2: Analyze a Phishing Email Sample

## Objective
Identify phishing characteristics in a suspicious email sample.

## Tools Used
- Notepad (to view the raw `.eml` file)
- MXToolbox Email Header Analyzer

## Email Sample
I analyzed a training phishing email that impersonates a bank. All domains use the reserved `.example` TLD and the IPs come from documentation ranges, so nothing in it is live or harmful.

- Subject: URGENT: Your Account Has Been Suspended - Immediate Action Required !!
- Claimed sender: `support@securetrustbank.example`
- Attachment: `Account_Statement.pdf.exe`

## Steps Performed
1. Opened `phishing_email.eml` in Notepad to view the raw headers and body
2. Compared the `From`, `Reply-To` and `Return-Path` fields for spoofing
3. Pasted the headers into MXToolbox to check SPF, DKIM and DMARC
4. Traced the `Received` headers to find the real origin of the email
5. Compared each link's visible text with its real `href` destination
6. Checked the attachment name, the language and the spelling

## Results
11 phishing indicators found. Verdict: **Phishing**.

| Area | Field / Item | Value | Finding |
|---|---|---|---|
| Sender | From | `support@securetrustbank.example` | Pretends to be the bank |
| Sender | Reply-To | `securetrust.helpdesk2025@freemail-box.example` | Replies go to free webmail |
| Sender | Return-Path | `bounce-7731@mailer-srv41.cheap-bulkmail.example` | Sent from a bulk-mail server |
| Header | SPF / DKIM / DMARC | Fail / None / Fail | Sender not authenticated |
| Header | X-Mailer | `PHPMailer 5.2.1` | Mass-mailing script |
| Link | Visible text | `https://www.securetrustbank.example/verify` | Looks like the real bank |
| Link | Real destination | `http://securetrust-verify-account.example/login.php` | Look-alike domain, no HTTPS |
| Link | Unsubscribe | `http://bit.ly.example/3xYz9Q` | URL shortener hides destination |
| Attachment | File name | `Account_Statement.pdf.exe` | Executable disguised as a PDF |
| Language | Body text | "URGENT", "within 24 hours", "legal action" | Urgency and threats |
| Language | Greeting / spelling | "Dear Valued Costumer", temporarly, informations, freezed | Generic greeting, many errors |

## Risk Analysis
| Indicator | Risk | Explanation | Mitigation |
|---|---|---|---|
| Spoofed sender / Reply-To | High | Pretends to be the bank; replies go to the attacker | Check the real address, not just the display name |
| SPF / DKIM / DMARC fail | High | Proves the email did not come from the bank's servers | Mail servers should reject or quarantine failed mail |
| Mismatched link | High | Leads to a fake login page that steals credentials | Hover over links before clicking; type the bank URL manually |
| `.pdf.exe` attachment | High | Opening it would run malware | Never open unexpected attachments; show file extensions in Windows |
| URL shortener | Medium | Hides where the link really goes | Expand short links with a URL checker before visiting |
| Urgency and threats | Medium | Pressures the victim to act without thinking | Stop and verify through the bank's official phone or website |
| Generic greeting / spelling errors | Low | Signs of mass, careless phishing | Treat unpersonalised, error-filled emails with suspicion |

## Header Analysis Observation
Tool used: MXToolbox Email Header Analyzer

- All five checks failed: DMARC Compliant (no DMARC record found), SPF Alignment, SPF Authenticated, DKIM Alignment and DKIM Authenticated.
- The relay path was `localhost [198.51.100.23]` → `mailer-srv41.cheap-bulkmail.example [203.0.113.47]` → `mx.recipient-mail.example`. The email never passed through a bank mail server.
- MXToolbox showed a received delay of 1803 seconds, but the header timestamps (21:44:19 UTC and 03:14:22 IST) are only about 3 seconds apart. The extra 30 minutes looks like the tool misreading the +05:30 time-zone offset.

## Screenshots
| File | Shows |
|---|---|
| `mxtoolbox_result.png` | DMARC, SPF and DKIM results from MXToolbox |
| `mxtoolbox_hops.png` | Relay hops showing the real origin of the email |

## Files
- `phishing_email.eml`: the phishing email sample analyzed
- `mxtoolbox_result.png`, `mxtoolbox_hops.png`: header analysis screenshots

## Key Learnings
- How to read raw email headers and spot a spoofed sender
- How SPF, DKIM and DMARC verify a sender, and what a failure means
- How to find a link's real destination and spot a disguised attachment
- Phishing relies on urgency, fear and authority to make victims act without thinking
