# 🔐 Task 03 – Decode the Drop

### Cybersecurity Investigation | Ascent Labs Security Analyst Internship

\<p align="center">   \<img src="[https://img.shields.io/badge/Internship-Security%20Analyst-183153?style=for-the-badge](https://img.shields.io/badge/Internship-Security%20Analyst-183153?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Task-03-blue?style=for-the-badge](https://img.shields.io/badge/Task-03-blue?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Focus-Threat%20Analysis-red?style=for-the-badge](https://img.shields.io/badge/Focus-Threat%20Analysis-red?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Tool-CyberChef-orange?style=for-the-badge](https://img.shields.io/badge/Tool-CyberChef-orange?style=for-the-badge)" /> \</p>

## 📌 Project Overview

**Decode the Drop** is a hands-on cybersecurity investigation designed to explore encoded malicious content and verify the integrity of digital documents.

This assignment focuses on two important areas of security analysis:

1. **Encoded String Investigation:** Analysing and decoding five suspicious strings to uncover concealed information and understand potential attacker intentions.
2. **Document Integrity Verification:** Applying SHA-256 cryptographic hashing to examine three copies of a Semester V Computer Networks syllabus and identify possible document tampering.

The investigation demonstrates how encoding analysis, cryptographic hashing and evidence-based reasoning can help security analysts identify suspicious activity and verify digital information.

---

## 🎯 Investigation Objectives

- Identify encoding techniques used to conceal information.
- Decode suspicious strings using CyberChef.
- Recognise multiple layers of encoding.
- Interpret decoded content and understand potential malicious intent.
- Calculate SHA-256 hashes of supplied PDF documents.
- Compare document hashes against an official reference hash.
- Identify potential document modifications.
- Maintain structured investigation evidence and technical documentation.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose                                      |
| :---------------- | :------------------------------------------- |
| **CyberChef**     | Decoding strings and calculating file hashes |
| **Base64**        | Decoding encoded data                        |
| **URL Encoding**  | Analysing encoded URLs                       |
| **Hexadecimal**   | Interpreting hexadecimal-encoded data        |
| **ROT13**         | Analysing character substitution             |
| **SHA-256**       | Verifying document integrity                 |
| **PDF Reader**    | Inspecting and comparing PDF documents       |

**Primary Investigation Tool:** [CyberChef – The Cyber Swiss Army Knife](https://gchq.github.io/CyberChef/)

---

## 🔍 Part 01 – Encoded String Investigation

### Objective

Investigate five suspicious encoded strings supplied in the assignment evidence pack and uncover the information concealed within them.

### Investigation Methodology

1. Examine each encoded string.
2. Identify the possible encoding format.
3. Select the appropriate CyberChef operation.
4. Decode the string and inspect the output.
5. Check whether additional decoding layers are present.
6. Interpret the decoded information.
7. Document the findings and capture screenshots.

### Key Areas of Analysis

- Base64 decoding
- URL decoding
- Hexadecimal decoding
- ROT13 substitution
- Automatic encoding identification
- Multi-layer decoding

### Expected Deliverables

- Five decoded strings.
- Identification of encoding techniques.
- Interpretation of decoded outputs.
- Analysis of potential attacker intentions.
- Screenshots documenting the decoding process.

---

## 🧮 Part 02 – Syllabus Integrity Investigation

### Objective

Determine whether the three distributed copies of the Semester V Computer Networks syllabus are authentic or have been modified.

### Documents Under Investigation

| Document | Source          |
| :------- | :-------------- |
| Copy A   | College Website |
| Copy B   | WhatsApp Group  |
| Copy C   | Email           |

### Investigation Methodology

1. Import each PDF into CyberChef.
2. Apply the SHA2 operation with the output size configured to 256 bits.
3. Calculate and record the SHA-256 hash of each document.
4. Compare the generated hashes against the official reference hash.
5. Identify documents with matching and mismatching hashes.
6. Inspect the documents to investigate any differences.
7. Record the results and supporting evidence.

### Official Reference SHA-256

```text
e1810ee23962302444887edc581cc4dc7c26841d705b426346cbddb95b34b3d5
```

### Key Concepts

- Cryptographic hashing
- SHA-256 algorithm
- File integrity verification
- Digital document authenticity
- Hash comparison
- Document tampering detection

---

## 📁 Project Structure

```text
Task_03_Decode_the_Drop/
│
├── README.md
│
├── Task3_Encoded_Strings.txt
│
├── Task3_Syllabus_Files/
│   ├── Copy_A_from_college_website.pdf
│   ├── Copy_B_from_WhatsApp_group.pdf
│   └── Copy_C_from_email.pdf
│
├── Evidence/
│   ├── String_1_Decoding.png
│   ├── String_2_Decoding.png
│   ├── String_3_Decoding.png
│   ├── String_4_Decoding.png
│   ├── String_5_Decoding.png
│   │
│   ├── Copy_A_SHA256.png
│   ├── Copy_B_SHA256.png
│   ├── Copy_C_SHA256.png
│   │
│   └── Syllabus_Comparison.png
│
├── Task_03_Investigation_Report.pdf
│
└── Task_03_Final_Questions.pdf
```

---

## 📚 Key Learning Outcomes

This investigation provides practical exposure to:

- Understanding common data encoding techniques.
- Analysing suspicious and concealed information.
- Recognising potentially malicious commands and URLs.
- Using CyberChef for cybersecurity investigations.
- Understanding cryptographic hash functions.
- Applying SHA-256 for digital file integrity verification.
- Identifying potential document tampering.
- Collecting, organising and presenting digital evidence.
- Developing analytical and investigative thinking.

---

## 🛡️ Security Considerations

- All encoded strings are analysed strictly for educational and investigative purposes.
- Suspicious URLs and decoded commands should not be executed.
- Potentially malicious URLs should remain defanged in reports.
- Original PDF files should be preserved during hash verification.
- Hash values must be recorded accurately.
- Investigation conclusions should be supported by collected evidence.

---

## 📝 Conclusion

The **Decode the Drop** assignment combines encoded content analysis with digital document integrity verification to demonstrate two important aspects of cybersecurity investigation.

Through the use of CyberChef and SHA-256 hashing, this task explores how concealed information can be uncovered, suspicious content can be examined, and document authenticity can be assessed using cryptographic techniques.

It reinforces the importance of systematic investigation, technical analysis and evidence-based conclusions in cybersecurity.

---

\<p align="center">
&#x20; \<b>AScent LABS | SECURITY ANALYST INTERNSHIP\</b>
&#x20; \<br/>
&#x20; \<i>Learn • Investigate • Analyse • Secure\</i>
\</p>
