# PhishNet – Email Forensics CTF (hacktheblue)

This repository documents how I solved the **PhishNet.zip** email forensics challenge from **hacktheblue**.  
The scenario focuses on analyzing a phishing email sent to an accounting department, extracting indicators, and understanding the attacker's approach.

---

## Scenario Summary

> An accounting team receives an urgent payment request from a known vendor.  
> The email appears legitimate but contains a suspicious link and a `.zip` attachment hiding malware.  
> My task was to analyze the email headers and contents to uncover the attacker's scheme.

**Challenge file:** `PhishNet.zip` (contains `email.eml`)

---

## 🛠️ Tools Used

- **Linux terminal (Kali)**  
- **`cat`, `grep`, `less`** – for viewing and searching in the `.eml` file  
- **`base64`** – for decoding the attachment data (conceptually)  
- **`sha256sum`** – to compute the hash of the attachment (as required by the CTF)  
- (Optionally in future) **Python `email` module** – to script the parsing

---

## 🔍 Step 1 – Inspect the Raw Email

After extracting `PhishNet.zip`, I got a file called `email.eml`.

I started by viewing it in the terminal:

```bash
cat email.eml
# or, more comfortable:
less email.eml
```

I looked for three main sections:

- **Headers** – everything before the first blank line
- **Body** – HTML content of the message
- **Attachment** – base64-encoded data in a MIME part

---

## Step 2 – Analyze the Headers

The headers gave me most of the answers for the first tasks.

**Key header snippet:**

```text
Return-Path: <finance@business-finance.com>
Reply-To: <support@business-finance.com>
X-Mailer: Microsoft Outlook 16.0
X-Originating-IP: [45.67.89.10]
X-Priority: 1 (Highest)
Received-SPF: Pass (protection.outlook.com: domain of business-finance.com designates 45.67.89.10 as permitted sender)
...
Received: from mail.business-finance.com ([203.0.113.25])
    by mail.target.com (Postfix) with ESMTP id ABC123;
...
From: "Finance Dept" <finance@business-finance.com>
To: "Accounting Dept" <accounts@globalaccounting.com>
Subject: Urgent: Invoice Payment Required - Overdue Notice
Content-Type: multipart/mixed; boundary="boundary123"
```

### ✅ Task 1 – Originating IP address

**Question:** What is the originating IP address of the sender?

From the headers:

```text
X-Originating-IP: [45.67.89.10]
```

**Answer:** `45.67.89.10`

---

### ✅ Task 2 – Mail server that relayed the email before the victim

**Question:** Which mail server relayed this email before reaching the victim?

Looking at the `Received:` headers:

```text
Received: from mail.business-finance.com ([203.0.113.25])
    by mail.target.com (Postfix) with ESMTP id ABC123;
    Mon, 26 Feb 2025 10:15:00 +0000 (UTC)
```

Here, `mail.business-finance.com` ([203.0.113.25]) is the server that relayed the email just before it hit `mail.target.com`.

**Answer:** `203.0.113.25`

---

### ✅ Task 3 – Sender's email address

**Question:** What is the sender's email address?

From the `From:` header:

```text
From: "Finance Dept" <finance@business-finance.com>
```

**Answer:** `finance@business-finance.com`

---

### ✅ Task 4 – Reply-To email address

**Question:** What is the 'Reply-To' email address specified in the email?

From the header:

```text
Reply-To: <support@business-finance.com>
```

**Answer:** `support@business-finance.com`

This shows how the attacker might want replies to go to a controlled mailbox.

---

### ✅ Task 5 – SPF result

**Question:** What is the SPF (Sender Policy Framework) result for this email?

From the headers:

```text
Received-SPF: Pass (protection.outlook.com: domain of business-finance.com designates 45.67.89.10 as permitted sender)
Authentication-Results: spf=pass ...
```

**Answer:** `pass`

Even phishing emails can pass SPF if the attacker uses allowed infrastructure or a compromised system.

---

## Step 3 – Analyze the Email Body (HTML + URL)

The email is multipart with an HTML body. The relevant section:

```html
Content-Type: text/html; charset="UTF-8"
Content-Transfer-Encoding: quoted-printable

<html>
...
  <p><a href="https://secure.business-finance.com/invoice/details/view/INV2025-0987/payment">Download Invoice</a></p>
...
  <p>Best regards,<br>Finance Department<br>Business Finance Ltd.</p>
...
</html>
```

### ✅ Task 6 – Domain used in the phishing URL

**Question:** What is the domain used in the phishing URL inside the email?

From the HTML link:

```html
https://secure.business-finance.com/invoice/details/view/INV2025-0987/payment
```

The domain part is:

**Answer:** `secure.business-finance.com`

---

### ✅ Task 7 – Fake company name used in the email

**Question:** What is the fake company name used in the email?

From the signature:

```html
Best regards,<br>Finance Department<br>Business Finance Ltd.
```

**Answer:** `Business Finance Ltd.`

---

## 📎 Step 4 – Parse the Attachment (MIME Part)

Below the HTML body, there is a MIME section for the attachment:

```text
--boundary123
Content-Type: application/zip; name="Invoice_2025_Payment.zip"
Content-Disposition: attachment; filename="Invoice_2025_Payment.zip"
Content-Transfer-Encoding: base64

UEsDBBQAAAAIABh/WloXPY4qcxITALvMGQAYAAAAaW52b2ljZV9kb2N1bWVudC5wZGYuYmF0zL3ZzuzIsR18LQN+h62DPujWX0e7

--boundary123--
```

### ✅ Task 8 – Name of the attachment

**Question:** What is the name of the attachment included in the email?

From the MIME headers:

```text
name="Invoice_2025_Payment.zip"
filename="Invoice_2025_Payment.zip"
```

**Answer:** `Invoice_2025_Payment.zip`

---

## Step 5 – Decode Attachment and Get SHA-256

The attachment content is base64-encoded:

```text
UEsDBBQAAAAIABh/WloXPY4qcxITALvMGQAYAAAAaW52b2ljZV9kb2N1bWVudC5wZGYuYmF0zL3ZzuzIsR18LQN+h62DPujWX0e7
```

### Conceptual steps I followed

> **Note:** In the CTF, the hash was given by actually decoding this data and hashing the resulting ZIP. Here is how I would reproduce it.

1. **Save the base64 string into a file:**

```bash
cat > attachment.b64
UEsDBBQAAAAIABh/WloXPY4qcxITALvMGQAYAAAAaW52b2ljZV9kb2N1bWVudC5wZGYuYmF0zL3ZzuzIsR18LQN+h62DPujWX0e7
# Ctrl + D to end input
```

2. **Decode it to a ZIP file:**

```bash
base64 -d attachment.b64 > Invoice_2025_Payment.zip
```

3. **Verify the file type (optional):**

```bash
file Invoice_2025_Payment.zip
```

4. **Compute SHA-256:**

```bash
sha256sum Invoice_2025_Payment.zip
```

### ✅ Task 9 – SHA-256 of the attachment

**Answer:** `8379C41239E9AF845B2AB6C27A7509AE8804D7D73E455C800A551B22BA25BB4A`

---

##  Step 6 – Inspect Contents of the ZIP

Once the ZIP is decoded, list its contents:

```bash
unzip -l Invoice_2025_Payment.zip
```

This shows a single file inside the archive:

```text
invoice_document.pdf.bat
```

### ✅ Task 10 – Filename of the malicious file inside the ZIP

**Answer:** `invoice_document.pdf.bat`

This is a classic **double extension trick**: the file appears to be a PDF but is actually a batch script (`.bat`) that will execute commands on a Windows system.

---

## Step 7 – MITRE ATT&CK Mapping

The attack consists of:

- A malicious email with a phishing attachment
- A ZIP that contains a masqueraded executable script
- Reliance on the user to execute the malicious file

### ✅ Task 11 – MITRE ATT&CK techniques

**Key technique from the CTF solution:**

- **T1566.001** – Phishing: Spearphishing Attachment

**Other techniques that also fit this scenario conceptually:**

- **T1204.002** – User Execution: Malicious File  
  User is tricked into double-clicking `invoice_document.pdf.bat`

- **T1036.007** – Masquerading: Double File Extension  
  Script disguised as a `.pdf.bat` file to appear like a document

**CTF Answer Provided:** `T1566.001`

---

## 💡 What I Learned

From this challenge, I practiced:

1. **Reading and understanding email headers:**
   - Identifying sender, originating IP, relays, and SPF results

2. **Understanding MIME structure:**
   - `multipart/mixed`, boundaries, different content types

3. **Extracting and analyzing attachments:**
   - Base64 decoding
   - Identifying file types (ZIP)
   - Listing ZIP contents

4. **Using `sha256sum` to generate file hashes** for malware identification

5. **Recognizing social engineering patterns:**
   - Urgent "overdue invoice" theme targeting the accounting team

6. **Mapping actions to MITRE ATT&CK techniques**

---

## Future Improvements

To make this process faster and more reusable:

**Write a Python script to:**
- Parse `.eml` files
- Print headers (`From`, `Reply-To`, `Received`, `SPF`)
- Extract URLs from the HTML body
- Automatically save attachments and calculate SHA-256 hashes

This would help automate future email forensics CTFs and real-world phishing investigations.

---

##  Summary of Answers

For quick reference:

| Task | Question | Answer |
|------|----------|--------|
| 1 | Originating IP | `45.67.89.10` |
| 2 | Relaying mail server IP | `203.0.113.25` |
| 3 | Sender email | `finance@business-finance.com` |
| 4 | Reply-To email | `support@business-finance.com` |
| 5 | SPF result | `pass` |
| 6 | Phishing URL domain | `secure.business-finance.com` |
| 7 | Fake company name | `Business Finance Ltd.` |
| 8 | Attachment name | `Invoice_2025_Payment.zip` |
| 9 | SHA-256 hash (attachment) | `8379C41239E9AF845B2AB6C27A7509AE8804D7D73E455C800A551B22BA25BB4A` |
| 10 | Malicious file in ZIP | `invoice_document.pdf.bat` |
| 11 | MITRE ATT&CK technique | `T1566.001` (Phishing: Spearphishing Attachment) |

---

## License

This project is for educational purposes only.

---

##  Contributing

Feel free to open issues or submit pull requests if you have suggestions for improvements!

---

## Contact

For questions or feedback, reach out via [GitHub Issues](https://github.com/jomboi8/PhishNet/issues).