# NETWORKWALKS - WK3 - PASSWORD CRACKING WITH JTR & networkwalks tools

**Week 3 – Password Cracking of 3 Encrypted PDF Files**

## 1. Project Overview

As part of my Ethical Hacking Internship at Networkwalks Academy, I worked on this Week 3 project to understand password security and the mechanics of password cracking. 

The objective was to perform a controlled password recovery attack on **three password-protected PDF files** using multiple tools and approaches. This exercise demonstrates why using strong, complex passwords is critical, as weak passwords can be easily cracked.

## 2. Project Objectives

- Understand how password hashes are extracted from encrypted files.
- Use John the Ripper to perform dictionary attacks.
- Explore alternative web-based methods (Networkwalks Custom Tool).
- Understand the importance of password complexity in cybersecurity.

## 3. Tools Used

- **Kali Linux** (Operating System)
- **pdf2john** (Tool to extract hashes from PDFs)
- **John the Ripper (JTR)** (Password cracking tool)
- **Networkwalks Custom Cracking Tool** (Web-based tool)
- **rockyou.txt** (Wordlist used for the dictionary attack)

## 4. Methodology & Steps

To avoid a single point of failure, I used different approaches for the 3 files:

### 4.1. Hash Extraction
First, I used the `pdf2john` tool in Kali Linux to extract the password hashes from the target PDF files. The outputs were saved into text files (e.g., `hash1.txt`, `hash2.txt`).
- **Command:** `pdf2john "My Locked PDF1.pdf" > hash.txt`

### 4.2. Cracking File 1 (John the Ripper)
I used John the Ripper with the `rockyou.txt` wordlist to crack the first file's hash.
- **Command:** `john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt`
- **Result:** Recovered Password: `good-luck`.
- **Evidence:**

![John the Ripper Cracking Process](passwordcrack2.png)

### 4.3. Cracking File 2 & 3 (Networkwalks Tool)
For the remaining files, I used the Networkwalks custom password cracking tool. The tool successfully cracked the hashes using its built-in logic.
- **Result:** Recovered Password (Example): `1qaz2wsx`.
- **Evidence:**

![Networkwalks Tool Cracking Process](crackpass2inNWT.png)

### 4.4. Verification
Using the recovered passwords, I was able to successfully open all 3 encrypted PDF files and view their contents (Congratulations message).
- **Evidence:**

![PDF Opened Successfully](pdf_opened.png)

## 5. Conclusion

This project demonstrated the real-world impact of weak passwords. By leveraging automated tools (both command-line like JTR and web-based like the Networkwalks tool), weak passwords can be cracked in seconds. This highlights the critical need for organizations to enforce strong password policies and use multi-factor authentication (MFA).

---
*Created by: warda ismail
*Batch: B084 - Networkwalks Cybersecurity Internship*
