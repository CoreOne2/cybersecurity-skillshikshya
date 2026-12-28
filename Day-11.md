# Day 11

```text
Digital Forensics 
Mobile Evidence / Storage media / Network Traces ( using Wireshark )

Why matters 
Preservation of Evidence: Securing devices and creating exact bit-by-bit forensic images (using write-blockers and cryptographic hashes) to prevent data alteration or contamination.

Identification & Extraction: Locating relevant storage media and systematically recovering active, hidden, or deleted files and metadata without modifying the source.

Documentation: Maintaining a strict chain-of-custody log and recording every action taken to prove the evidence's integrity and admissibility in court.

Analysis: Examining and correlating extracted artifacts—such as browser history, logs, and timestamps—to reconstruct events and draw objective conclusions.

Systematic Approach : Legal authority -> Documentation -> Acquisition -> Analysis -> Reporting 

Bitstream to Hidden Data ( hard drive & Pen drive convert into image )
1. Bitstream Imaging ( Recover delete file )
2. Hash verification ( MD5 / SHA1 )
3. Data Craving 
4. Timeline Analysis

# Hashing in Kali
MD5 : secure but not as SHA , fast
SHA : secure because of more bit , only a bit slow than MD5 

Encryption : lock a file / Hashing : take out extra character of file 

Use of MD5 / SHA Code 
String ----- ( only extract strings or hidden stuffs )
Cat ------ ( extract everything unnecessary characters ) 

ACPO Principle
Principle 1 (No Data Alteration): No action taken by law enforcement or investigators should ever change data on a device that may subsequently be relied upon in court.

Principle 2 (Competent Access): If accessing original data is unavoidable, it must only be done by a person competent to do so and able to explain the relevance and implications of their actions.

Principle 3 (Audit Trail): A complete record of all processes applied to digital evidence must be created and preserved so an independent third party can repeat them and reach the same result.

Principle 4 (Overall Responsibility): The person in charge of the investigation has overall responsibility for ensuring that the law and these principles are adhered to.
```

## Screenshots

![cyberchef](cyberchef.png)

![md5 hash](md5%20hash.png)

![sha256 hash](sha256%20hash.png)

![hash value change](hash%20value%20change.png)
