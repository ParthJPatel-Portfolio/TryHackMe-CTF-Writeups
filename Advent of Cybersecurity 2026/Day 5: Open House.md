# TryHackMe – Advent of Cyber 2026: Day 5 – Open House

**Room:** [Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)  
**Category:** Open Source Intelligence (OSINT)  
**Platform:** TryHackMe  

## 1. Overview

This room explored **Open Source Intelligence (OSINT)** and how publicly available information can be collected and combined to build detailed profiles of individuals and organizations.

Through an investigation of the fictional Wareville Gazette, I explored how attackers can gather information without exploiting systems or stealing credentials. The investigation demonstrated how publicly accessible staff information, website directories, document metadata, and reused usernames can be leveraged to create convincing, targeted phishing campaigns.

## 2. Objectives

- Understand OSINT and its role in reconnaissance.
- Identify publicly accessible website directories and unlinked pages.
- Examine document metadata to uncover potentially sensitive information.
- Investigate usernames to identify associated accounts and individuals.
- Understand how publicly available information can support social engineering and phishing attacks.

## 3. Investigation & Methodology

### Step 1: Exploring Publicly Available Information

I started by examining the Wareville Gazette website hosted on the target machine.

I navigated through its publicly accessible pages, particularly the **Our Team** section, which contained employee names, job titles, and email addresses.

Website Front Page:
<img width="956" height="872" alt="image" src="https://github.com/user-attachments/assets/0e2e937e-b53b-4737-ab0c-0910f1e49a15" />

Our Team Page:
<img width="927" height="682" alt="image" src="https://github.com/user-attachments/assets/40bea3a3-ab39-48c0-8311-0bfbd0fd757a" />

**Key takeaway:** Public-facing organizational information can help attackers identify employees and understand organizational structures.

### Step 2: Discovering Unlinked Directories with robots.txt

Next, I examined the website's `robots.txt` file.

```bash
http://MACHINE_IP/robots.txt
```

The file contained directory paths that search engine crawlers were instructed not to index.

By inspecting the `Disallow` entries and manually navigating to the relevant directory, I discovered a page that was not linked from the main website.

**Screenshot: robots.txt File**

<img width="755" height="222" alt="image" src="https://github.com/user-attachments/assets/dd9255b4-e626-40fd-8c56-74dd51362dd9" />


**Key takeaway:** `robots.txt` is not an access control mechanism. Disallowing a directory from search engine indexing does not prevent someone from accessing it directly.

### Step 3: Extracting PDF Metadata with ExifTool

After discovering the unlinked page, I downloaded an annual report in PDF format.

I used ExifTool to inspect the document's metadata:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

The metadata revealed information such as:

- File name and document type
- Creation date
- Document creator and producer
- Author information

One particularly important field was the **Author** attribute, which contained a username associated with the document's creator.

**Screenshot: PDF Document**

<img width="957" height="747" alt="image" src="https://github.com/user-attachments/assets/c64d999a-03d1-46d9-93a6-cdfd7a4df416" />

<img width="956" height="870" alt="image" src="https://github.com/user-attachments/assets/fd15294e-a1c0-4f43-93c1-387d8042e1d9" />


**Screenshot: ExifTool Metadata Output**

<img width="812" height="560" alt="image" src="https://github.com/user-attachments/assets/1bbb8180-db3e-48c0-8008-e5eb6afc1c09" />

**Key takeaway:** Documents can expose information that is not visible in their actual contents. Metadata should be reviewed before publishing files publicly.

### Step 4: Username Enumeration and Correlation

With the username obtained from the PDF metadata, I investigated its presence elsewhere on the Gazette website.

The username was associated with an employee profile containing additional identifying information, including a real name, job title and email.

**Screenshot: Username Investigation**

<img width="842" height="47" alt="image" src="https://github.com/user-attachments/assets/9e29590f-8b17-44fe-8b06-cb73ad8aeb7b" />

## 4. Security Takeaways

This exercise demonstrated how seemingly harmless pieces of publicly available information can be combined to create a detailed profile of an individual.

Key security lessons:

1. **Limit information exposure:** Avoid publishing unnecessary employee details, contact information, and personal information.
2. **Review document metadata:** Remove sensitive metadata before sharing documents externally.
3. **Secure website directories:** Never rely on `robots.txt` to protect sensitive pages or resources. Implement proper authentication and access controls.

## 5. What I Learned

Completing this room strengthened my understanding of OSINT-based reconnaissance and how attackers gather intelligence before attempting to compromise an organization.

I gained practical experience with website enumeration, PDF metadata analysis, and username investigation. More importantly, I learned how individual pieces of publicly available information can be correlated to support social engineering and targeted phishing campaigns.

**The biggest takeaway:** Information does not need to be stolen to become a security risk. Sometimes, attackers simply need to know where to look.

---

**Room:** [TryHackMe – Open House | Advent of Cyber 2026](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)

**Skills Practiced:** OSINT, Reconnaissance, Website Enumeration, Metadata Analysis, ExifTool
