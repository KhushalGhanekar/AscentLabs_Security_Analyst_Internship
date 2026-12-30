Task 03 – Decode the Drop

Ascent Labs | Security Analyst Internship

Overview

Task 03, Decode the Drop, focuses on investigating suspicious encoded content and verifying the integrity of digital documents.

This assignment involves two cybersecurity investigation activities:

Encoded String Analysis: Identifying and decoding five suspicious strings extracted from a simulated malicious executable and a phishing email to understand the attacker's intended actions.

Document Integrity Verification: Using SHA-256 hashing to compare three versions of a Semester V Computer Networks syllabus and identify potential document tampering.

The objective is to develop practical skills in data decoding, threat analysis, cryptographic hashing and digital evidence verification.

Objectives

Identify different encoding techniques used to conceal suspicious information.

Decode five encoded strings using CyberChef.

Understand and document the potential intentions behind the decoded content.

Identify layered encoding techniques.

Calculate SHA-256 hashes for supplied PDF documents.

Compare calculated hashes against the officially published hash.

Identify modified or tampered documents.

Understand the differences between encoding, encryption and hashing.

Maintain clear investigation records and supporting evidence.

Tools Used

Tool

Purpose

CyberChef

Decoding encoded strings and calculating SHA-256 hashes

SHA-256

Verifying document integrity

PDF Reader

Inspecting and comparing syllabus documents

Primary tool: CyberChef

Task Breakdown

Part 1 – Encoded String Investigation

Five suspicious strings are provided in the assignment evidence pack.

The investigation involves examining and identifying the encoding techniques, applying the appropriate CyberChef operations, and analysing the resulting decoded text.

Encoding techniques covered include:

Base64

URL Encoding

Hexadecimal

ROT13

Automatic format detection using Magic

Some strings may contain multiple layers of encoding, requiring more than one decoding operation.

Deliverables:

Five decoded strings.

Identified encoding methods.

Explanation of the decoded content.

Analysis of the potential actions described by the strings.

Screenshots of CyberChef operations and outputs.

Part 2 – Syllabus Integrity Investigation

Three copies of the Semester V Computer Networks syllabus are supplied from different distribution channels:

Copy A – College Website

Copy B – WhatsApp Group

Copy C – Email

The official SHA-256 hash provided in the assignment is used as the reference for verifying document integrity.

Investigation procedure:

Load each syllabus PDF into CyberChef.

Apply the SHA2 operation with the size configured to 256 bits.

Record the generated SHA-256 hash.

Compare each hash with the official reference hash.

Identify any mismatching document.

Inspect the document to identify differences and understand the possible reason for modification.

Deliverables:

SHA-256 hash of all three PDF files.

Hash comparison results.

Identification of the genuine and potentially modified copies.

Documentation of observed document differences.

Official Reference Hash

The assignment provides the following SHA-256 hash for the genuine syllabus:

e1810ee23962302444887edc581cc4dc7c26841d705b426346cbddb95b34b3d5

This value is used as the reference during the integrity verification process.

Repository Structure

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

Note: Evidence filenames and report names are proposed organisation conventions. The original assignment files should be preserved.

Key Learning Outcomes

Through this assignment, the investigation aims to strengthen practical understanding of:

Common data encoding techniques.

Multi-layer encoding and decoding.

Suspicious content analysis.

Cryptographic hash functions.

SHA-256-based file integrity verification.

Digital document authenticity.

Evidence collection and technical documentation.

Security Considerations

All supplied strings are part of a fictional cybersecurity training exercise.

Decoding operations are performed for analysis only.

Suspicious URLs and commands must not be executed or visited.

Encoded content should remain defanged in investigation records.

Original PDF files should be preserved without modification.

Hash values should be recorded accurately.

Conclusions should be based on verifiable evidence.

Conclusion

Task 03 provides practical exposure to two important areas of cybersecurity: analysing concealed information and verifying digital file integrity.

By combining encoding analysis with cryptographic hashing, this investigation demonstrates how security analysts can examine suspicious content, identify potential threats and establish whether digital documents have been altered.
