
# Project Title

A brief description of what this project does and who it's for

# File Forensics

A practical cheatsheet explaining how to analyze files, extract hidden data, inspect metadata, recover information, and identify manipulation techniques in Capture The Flag (CTF) challenges.

## Overview

File forensics challenges require examining files at a deeper level than normal users would.  
Flags may be hidden in metadata, appended data, corrupted headers, embedded files, or inside unused portions of the file.  
This section provides the essential techniques and tools needed to analyze files effectively.

## Key Concepts

### Magic Bytes
Every file type begins with a signature known as magic bytes.
Identifying them helps detect incorrect or intentionally manipulated extensions.

### Metadata
Files store information such as author, device type, timestamps, GPS coordinates, and software used to create the file.

### Steganography
A method of hiding data inside images, audio, or video files without visibly modifying the file.

### File Carving
Extracting hidden or deleted data from inside a binary by searching for known signatures.

### Corrupted or Manipulated Headers
Some files are intentionally damaged. Fixing the header can restore access to hidden data.

## First Steps for Any File

1. Identify file type  
file filename

2. View strings inside the file  


strings filename | less

3. Inspect metadata  


exiftool filename

4. Check for embedded files  


binwalk -e filename

5. Open the file in a hex editor to examine headers and anomalies.

## Tools

- file  
- strings  
- exiftool  
- binwalk  
- hex editors (HxD, hexed, bless)  
- steghide  
- zsteg  
- pngcheck  
- audacity (for audio stego)  
- qpdf or pdfid for PDF analysis  

## File Type Specific Techniques

### Images

#### Use metadata


exiftool image.jpg


#### Detect hidden data in JPEG/PNG


binwalk -e image.png


#### Validate PNG structure


pngcheck -v image.png


#### Check for LSB steganography
Use zsteg on PNG images:


zsteg image.png


Try steghide on JPEG:


steghide extract -sf image.jpg


### Audio Files

- Import into Audacity
- Switch to spectrogram view
- Look for text patterns or shapes encoded in frequencies

### PDFs

List objects inside the PDF:


pdfid filename.pdf


Extract embedded objects:


pdfdetach -saveall filename.pdf


### ZIP and Compressed Files

Repair corrupted ZIP:


zip -FF broken.zip --out fixed.zip


Extract partial or hidden archives with binwalk:


binwalk -e archive.zip


### Executables

View printable strings:


strings file


Check architecture and headers:


file file


Open binary in a disassembler if necessary.

## Steganography Techniques

### LSB Stego (Least Significant Bit)
Common in PNG and BMP.
Use:
- zsteg  
- stegsolve  
- steghide  

### Appended Data
Some files contain data appended after the normal end-of-file marker.  
Use:


binwalk -e filename


### Hidden Partitions
Occasionally found in disk images.  
Use:


fdisk -l image


## File Header Fixing

If file type is wrong or damaged:

1. Open file in a hex editor  
2. Compare header with a known good header  
3. Replace the corrupted bytes  
4. Save and re-open the file

Common signatures:
- PNG: 89 50 4E 47 0D 0A 1A 0A  
- JPEG: FF D8 FF  
- ZIP: 50 4B 03 04  

## Workflow Summary

1. Identify file type  
2. Extract readable content  
3. Inspect metadata  
4. Check for embedded files  
5. Analyze structure in a hex editor  
6. Test for steganography  
7. Recover or repair corrupted data  
8. Look for flag patterns  

## Practical Tips

- Always run file, strings, and exiftool first.  
- If the file looks normal, check for hidden data with binwalk and stego tools.  
- If metadata is empty, it may have been wiped intentionally.  
- If an image looks corrupted, fix the header.  
- Flags are often hidden at the end of the file.  
- Never trust file extensions; always check magic bytes.