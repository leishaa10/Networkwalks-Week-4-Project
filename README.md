# Networkwalks — Week 4 Penetration Testing Project

**Cybersecurity Internship — Week 4**

This repository documents my Week 4 practical cybersecurity project as part of my internship at Networkwalks.

The project involved an authorized black-box penetration-testing exercise against the assigned target, https://medirozahospital.com, focusing on reconnaissance, web enumeration, authentication testing, PDF password cracking, and metadata analysis.

**Scope and Authorization:** Testing was restricted to the assigned target under written authorization. Activities outside the defined scope, social engineering, and denial-of-service testing were excluded.

## Objectives

- Perform reconnaissance and web enumeration.
- Identify exposed directories and authentication weaknesses.
- Test the assigned login functionality.
- Investigate patient portal access and available PDF reports.
- Extract PDF hashes and recover report passwords.
- Decrypt the assigned PDF reports.
- Examine PDF metadata for additional investigation clues.
- Document findings and remediation recommendations.

## Tools Used

- Kali Linux
- cURL
- WHOIS
- DNSRecon
- NSLookup
- WhatWeb
- wafw00f
- Nmap/Zenmap
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- John the Ripper (JTR)
- qpdf
- ExifTool
- GitHub

## Methodology

The project followed these stages:

1. Reconnaissance
2. Web and directory enumeration
3. Authentication and SQL injection testing
4. Patient portal investigation
5. PDF hash extraction and password cracking
6. PDF decryption
7. Metadata analysis
8. Risk assessment and documentation

## Module 1 — Initial Access and Web Testing

### 1. Reconnaissance

## WHOIS lookup
  <img width="750" height="322" alt="image" src="https://github.com/user-attachments/assets/0fcae334-4cf9-4f7f-88ab-73b98f8e7681" />


## DNS reconnaissance
<img width="941" height="763" alt="image" src="https://github.com/user-attachments/assets/6db43d3d-1998-4b4a-8908-87cc33ff1a18" />


## NSLookup
<img width="757" height="170" alt="image" src="https://github.com/user-attachments/assets/61b6c09d-2aa9-4124-ada5-c37ee507092c" />


## cURL requests
  <img width="802" height="158" alt="image" src="https://github.com/user-attachments/assets/a1a5f7b8-c4f8-4a95-a995-587550084071" />


## WhatWeb technology detection
<img width="886" height="237" alt="image" src="https://github.com/user-attachments/assets/a2869848-e451-4a49-a1e9-c730bc99d104" />


## wafw00f detection
  <img width="882" height="340" alt="image" src="https://github.com/user-attachments/assets/2cec13bf-7fb3-459d-b013-de91e3aa1ceb" />


### 2. Web Enumeration

## robots.txt inspection
  <img width="907" height="331" alt="image" src="https://github.com/user-attachments/assets/22fb1f65-bb35-4bbf-b58c-7da26191253a" />


## Sitemap inspection
  <img width="901" height="386" alt="image" src="https://github.com/user-attachments/assets/c4f92a4f-c241-459b-801a-4e13b833cd06" />


## Patient directory enumeration
  <img width="880" height="712" alt="image" src="https://github.com/user-attachments/assets/4e1b6d56-f47b-4a4e-8679-f7d1987d3ec4" />


## Patient reports directory inspection
<img width="875" height="712" alt="image" src="https://github.com/user-attachments/assets/6a8f0ded-c791-4d7b-b125-239aba65765c" />


## Staff directory inspection
  <img width="877" height="592" alt="image" src="https://github.com/user-attachments/assets/bb16b647-04b0-4d43-91fe-ab9058ed387d" />


## Old directory investigation
  <img width="880" height="612" alt="image" src="https://github.com/user-attachments/assets/8f550d58-f5e0-4505-aecd-b51fa909e5af" />


  <img width="955" height="611" alt="image" src="https://github.com/user-attachments/assets/053d74e9-9227-4ae6-931a-e1d81aae819f" />


## Database backup resource inspection
  <img width="942" height="860" alt="image" src="https://github.com/user-attachments/assets/fa67f617-062b-4563-9a72-452fec01304d" />


### 3. Authentication Testing

## Patient login page inspection
  <img width="872" height="740" alt="image" src="https://github.com/user-attachments/assets/2457ce2d-f9eb-4ef9-8bc3-ab2fd48a0cae" />


## Staff login page inspection
  <img width="872" height="722" alt="staff login page" src="https://github.com/user-attachments/assets/90a13098-a7c9-41bd-9b18-f256efda84ef" />


## Invalid authentication testing
  <img width="876" height="932" alt="image" src="https://github.com/user-attachments/assets/cd26fdce-de10-4731-9a20-7f9b26696c20" />

  
## SQL injection authentication bypass testing
  <img width="877" height="281" alt="image" src="https://github.com/user-attachments/assets/acdb287c-a12c-4813-a613-e26a672b6a4b" />


## Patient portal access investigation
  <img width="952" height="750" alt="image" src="https://github.com/user-attachments/assets/3b9338f0-dbd4-416c-a250-d12e614d3740" />


### 4. Patient Reports

## PDF report retrieval
  <img width="877" height="527" alt="image" src="https://github.com/user-attachments/assets/2cc0b009-e54f-4f9e-9576-854a53a9dd3f" />


## Patient lab reports inspection
  <img width="947" height="722" alt="image" src="https://github.com/user-attachments/assets/8813ec02-5d40-4f6f-bb2a-d79bfa4ce6ae" />


## Module 2 — PDF Password Cracking and Metadata Analysis

### 1. PDF Hash Extraction

## Report 1 hash extraction
  <img width="860" height="787" alt="image" src="https://github.com/user-attachments/assets/134a9922-b8f9-4ba4-9dc3-0a891dc5cb1e" />


## Report 2 hash extraction
  <img width="842" height="815" alt="image" src="https://github.com/user-attachments/assets/5661cd9c-3de8-40e5-89af-44cc67937f79" />


## Report 3 hash extraction
  <img width="835" height="892" alt="image" src="https://github.com/user-attachments/assets/ef11cf2f-7525-402e-ab31-2817b8003359" />


### 2. Password Cracking

## Report 1 password recovery
  <img width="877" height="900" alt="image" src="https://github.com/user-attachments/assets/52b30fc1-16dd-4bb0-9376-a2033acd95b0" />


## Report 2 password recovery
  <img width="892" height="896" alt="image" src="https://github.com/user-attachments/assets/2aaeac94-61de-47b5-9b05-ee7a1d03291c" />


## Report 3 password recovery
  <img width="917" height="696" alt="image" src="https://github.com/user-attachments/assets/06770461-ab38-4d97-af78-43b56a72e8d8" />


### 3. PDF Decryption

## Report 1 decryption
  <img width="916" height="722" alt="image" src="https://github.com/user-attachments/assets/bdd0af0e-2321-4050-ad07-36a1c6200eb6" />


## Report 2 decryption
  <img width="910" height="727" alt="image" src="https://github.com/user-attachments/assets/63e724b9-9ea7-4944-be1e-443bf9e953e1" />


## Report 3 decryption
  <img width="957" height="831" alt="image" src="https://github.com/user-attachments/assets/8bac0562-1414-46a2-8a6d-268053733f75" />



### 4. Metadata Analysis

## PDF metadata extraction using ExifTool
  <img width="868" height="760" alt="image" src="https://github.com/user-attachments/assets/2433528c-c2b8-4e37-a7f2-53422be577ae" />


## Findings and Risk Ratings

| ID | Finding | Risk |
|---|---|---|
| F-01 | Username enumeration | Medium |
| F-02 | SQL injection authentication bypass | Critical |
| F-03 | Patient PDF report accessibility | High |
| F-04 | Weak PDF passwords | High |
| F-05 | Sensitive PDF metadata disclosure | Medium |
| F-06 | Exposed old directory listing | To be assessed |

Risk ratings are based on the observations from the assigned project.

## Recommendations and Remediation

- **Prevent username enumeration:** Use consistent authentication error messages.
- **Fix SQL injection:** Implement parameterized queries and prepared statements.
- **Strengthen access controls:** Restrict access to confidential patient reports.
- **Improve PDF protection:** Use strong passwords and secure credential management.
- **Remove sensitive metadata:** Sanitize document metadata before publishing files.
- **Secure directory access:** Disable unnecessary directory listing.
- **Protect database backups:** Store backup files outside publicly accessible web directories.

## Executive Summary

The Week 4 assessment involved reconnaissance, web enumeration, authentication testing, SQL injection investigation, PDF password recovery, and metadata analysis.

The assessment identified potential security weaknesses related to authentication, document protection, and publicly accessible web resources.

## Conclusion

This project provided practical experience with black-box penetration testing, reconnaissance, web enumeration, authentication testing, PDF password cracking, metadata analysis, evidence collection, and remediation planning.

All work was performed within the assigned educational project scope.
