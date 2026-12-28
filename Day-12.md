# Day 12

```text
Steganography : the practice of hiding secret information inside an ordinary file, message, or object so that its presence goes unnoticed.
( You take a cover medium—like a photo, audio clip, video, or text—and embed payload data inside it. )

How :
1. Covert Data Hiding ( embed secret inside normal files like images , audio , video without altering appearance )

2. Undetectable Communication ( required standard analysis tools )

3. Security through Obscurity ( conceals at a point provoding additional layer of security )

Application / Use case 

Secure Communication : Allows journalists, whistleblowers, or everyday users to exchange sensitive messages inside ordinary files (like social media photos or emails) without drawing attention or triggering censorship blocks.

Digital Watermark : Embeds invisible copyright notices, creator IDs, or tracking tags inside images, audio, and video files.

Military Intelligence : Enables covert field reporting and classified data transfer where even knowing a message was sent would compromise an operation.

Malicious Use : Attackers hide malicious code, ransomware payloads, or Command-and-Control (C2) instructions inside innocent-looking images, PDFs, or web ads.

Encryption : file can be readable with pass key 

Syntax Used ( Stgehide / Stegeseek )

Stegehide : Extract hidden data from various file format / (steghide embed -cf cover.jpg -ef secret.txt)
Stegeseek : automated detection and cracking tools that use password disctionaries to find and extract hidden data from steganographic files / (steghide extract -sf cover.jpg)
```

## Screenshots

![install steghide](install%20steghide.png)

![text cat](text%20cat.png)

![phrase image](phrase%20image.png)

![rm text](rm%20text.png)

![extract img](extract%20img.png)

![inside text file](inside%20text%20file.png)

![install stegseek](install%20stegseek.png)

![passphrase found](passphrase%20found.png)
