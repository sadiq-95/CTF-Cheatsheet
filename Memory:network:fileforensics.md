
# Project Title

A brief description of what this project does and who it's for

# Memory, Network, and Filesystem Forensics

A practical cheatsheet for analyzing memory dumps, packet captures, and filesystem images in Capture The Flag (CTF) competitions.  
This section explains essential tools, commands, and workflows used to extract information, recover artifacts, and locate flags in forensic-style challenges.

## Overview

Forensics challenges focus on recovering hidden, deleted, or leaked information from:
- RAM memory dumps
- Network packet captures (PCAP files)
- Filesystem images
- Disk partitions or virtual machine images

Flags often appear in:
- Process memory
- Network traffic
- Deleted files
- Unallocated space
- System logs

The goal is to inspect the data using forensic tools and extract meaningful evidence.

---

# Memory Forensics

## Key Tool: Volatility

Volatility is the standard tool for RAM analysis.

### Identify the memory profile
volatility -f memory.dump imageinfo


### List running processes


volatility -f memory.dump pstree
volatility -f memory.dump pslist


### Find suspicious commands


volatility -f memory.dump cmdline


### View open network connections


volatility -f memory.dump netscan


### Dump process memory


volatility -f memory.dump memdump -p <PID> -D output/


### Extract browser history, passwords, or text


volatility -f memory.dump strings


### Search directly for the flag
Use strings and grep:


strings memory.dump | grep -i flag


## Memory Artefacts to Check

- Browser history
- Clipboard content
- Shell commands
- Malware processes
- Encryption keys in RAM
- Credentials in plaintext
- Recently opened files

---

# Network Forensics

## Key Tool: Wireshark

### Opening the PCAP
Load the file into Wireshark:


wireshark capture.pcap


### Follow TCP streams
Right-click packet → Follow → TCP Stream  
Used to extract:
- Downloaded files  
- Credentials  
- Text conversations  
- Flags in cleartext

### Filter for common protocols
HTTP:


http


DNS:


dns


FTP:


ftp


TELNET:


telnet


### Extract files from PCAP
Export HTTP Objects:
File → Export Objects → HTTP

### Identify suspicious activities
Look for:
- base64-encoded data
- hidden HTTP parameters
- file uploads or downloads
- unencrypted credentials
- strange DNS queries

### Search for flags


tcp contains "flag"


## Command-Line Network Tools

Use tshark for fast extraction:


tshark -r capture.pcap


Extract all HTTP requests:


tshark -r capture.pcap -Y http -T fields -e http.request.uri


Extract all files:


tshark -r capture.pcap --export-objects http,output/


---

# Filesystem Forensics

## Key Tools
- Autopsy  
- Sleuth Kit (TSK)  
- strings  
- exiftool  
- fdisk  
- mount  
- foremost  
- bulk_extracter  

## Inspect Disk Images

### View partitions


fdisk -l disk.img


### Mount filesystem


sudo mount -o loop,ro disk.img /mnt/disk


### List files including hidden ones


ls -al


### Search for the flag


grep -R "flag" /mnt/disk


### Recover deleted files


foremost -i disk.img -o output/


### Extract strings for hints


strings disk.img | grep -i flag


### Inspect superblocks and metadata


fsstat disk.img
istat disk.img <inode>


---

# Common Forensic Challenge Types

### 1. Memory Dump Challenges
Extract:
- Malware processes  
- Shell history  
- Encryption keys  
- Credentials  
- Clipboard data  

### 2. PCAP Network Challenges
Recover:
- HTTP traffic  
- Downloads  
- DNS exfiltration  
- Credentials  
- Plaintext messages  

### 3. Disk Image Challenges
Recover:
- Deleted directories  
- Hidden partitions  
- Temporary files  
- Logs and configuration files  

---

# Workflow Summary

1. Identify the file type (memory, PCAP, disk image).
2. Use the correct primary tool (Volatility, Wireshark, Autopsy).
3. Extract processes, connections, and artifacts.
4. Search directly for the flag.
5. Recover deleted or hidden data.
6. Analyze metadata, timestamps, and logs.
7. Export and inspect any embedded files.

---

# Practical Tips

- Memory dumps almost always contain credentials or key material.  
- In PCAPs, always follow TCP streams.  
- DNS traffic often hides encoded messages.  
- Deleted files may still contain the flag.  
- Always try `strings` on forensic files.  
- If a file won't mount, mount individual partitions manually.  
- Look at timestamps and logs for behavioral clues.  