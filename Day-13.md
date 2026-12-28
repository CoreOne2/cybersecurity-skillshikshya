# Day 13

```text
FTK Imager
Digital Forensics Imaging Tool by Access Data (like creating a virtual pendrive)

-> Acquire and preview digital evidence , Lightweight / UI Friendly , View fiels without altering originals , support multiple evidece formats

Features : Disk imaging , Preview Files , File Recovery , Image Mounting , Hash Generation

Supported image formats 
( RAW dd - bit by bit / E01 EnCase - compressed / AFF - support compressed & bit by bit / SMART - split image format )

Why matters : Data Integrity , Legal Investigations , Incident Response , Chain of Custody

Process for operating FTK Imager :

Create Disk Image

Physical Drive

Choose USB Device & Finish

Add RAW & next

Case number / Evidence number / Unique Description / Examiner / Notes fill up random

Image Destination Folder / Image Filename  fill up , fragment 0 and create / start

Add evidence item

image file select& next , choose it and finish

open every path

Syntax : 
1.sudo apt install foremost -y ( install )
2.foremost -i 001 file -o folder name ( read the 001 file and then create folder acc to the file type )
3.thunar ( launching file / folder created )
```

## Screenshots

![Foremost syntax](Foremost%20syntax.png)

![FTK file search](FTK%20file%20search.png)

![thunar syntax](thunar%20syntax.png)

![image folder creation](image%20folder%20creation.png)

![image folder](image%20folder.png)

![txt ftk](txt%20ftk.png)

![evidence dashboard](evidence%20dashboard.png)
