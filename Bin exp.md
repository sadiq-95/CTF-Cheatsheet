
# Project Title

A brief description of what this project does and who it's for

# Binary Exploitation

A practical cheatsheet for exploiting vulnerabilities in compiled programs, such as buffer overflows, format string exploits, and return-oriented programming (ROP), commonly found in Capture The Flag (CTF) competitions.  
This section explains essential attack techniques, debugging methods, and exploitation workflows.

## Overview

Binary exploitation challenges involve manipulating memory and control flow of a program to achieve unintended behavior.  
Typical goals include:
- Reading the flag file
- Spawning a shell
- Redirecting program execution
- Leaking memory addresses
- Overwriting return values

Exploitation is done by abusing vulnerabilities such as buffer overflows, improper input validation, or unsafe functions.

---

# Common Vulnerabilities

## 1. Buffer Overflow

Occurs when writing more data into a buffer than it can hold.

Example of vulnerable code:
gets(input); // unsafe
scanf("%s", buffer);
strcpy(buffer, input);


### Steps to exploit
1. Determine buffer size.  
2. Overwrite saved return pointer.  
3. Redirect execution to:
   - shellcode
   - system("/bin/sh")
   - one-gadget

### Identify buffer size using cyclic pattern


cyclic 200


Find offset:


cyclic -l <value_from_crash>


---

## 2. Format String Vulnerability

Occurs when user input is passed directly to printf-like functions.

Example:


printf(user_input);


### Exploitation techniques
- Leak memory:


AAAA %x %x %x


- Write to memory using %n:


%n


---

## 3. Return-Oriented Programming (ROP)

Used when execution on the stack is not allowed (NX/DEP).  
Instead of injecting shellcode, you chain small instructions ("gadgets") already present in the binary.

### Steps
1. Leak binary or libc address  
2. Calculate offsets  
3. Build ROP chain  
4. Call system("/bin/sh")  

Use:
- ROPgadget  
- rp++  

Example gadget search:


ROPgadget --binary binary


---

## 4. Stack Canary Bypass

Many binaries use stack canaries to prevent buffer overflows.

### To exploit
1. Leak the canary value using a vulnerability.  
2. Overwrite buffer while preserving the canary.  
3. Overwrite return address safely.

---

## 5. NX and PIE Protections

### NX (no shellcode on stack)
Requires ROP instead of direct shellcode.

### PIE (position-independent executable)
Addresses are randomized.  
Requires an information leak to calculate base address.

Check protections with:


checksec --file=binary


---

# Tools

- gdb  
- pwntools  
- ROPgadget  
- radare2  
- peda / gef / pwndbg  
- checksec  
- one_gadget  
- seccomp-tools  

---

# Basic Exploitation Workflow

## 1. Check Binary Protections


checksec --file=binary


Protections to note:
- RELRO
- Stack Canary
- NX
- PIE

## 2. Run the Binary


./binary


Observe behavior.

## 3. Analyze with gdb
Run:


gdb ./binary


Set breakpoints:


break main


Inspect memory:


info registers
x/200xw $rsp


## 4. Overflow the Buffer
Generate pattern:


cyclic 200


Trigger crash and get offset.

## 5. Build Exploit Script (Pwntools)
Example:


from pwn import *

p = process("./binary")

payload = b"A" * offset
payload += p64(return_addr)

p.sendline(payload)
p.interactive()


---

# Shellcode

Use msfvenom to generate shellcode:


msfvenom -p linux/x64/exec CMD="/bin/sh" -f python


Inject shellcode when stack is executable and allowed.

---

# Common Exploitation Scenarios

### Scenario 1: Simple Buffer Overflow
- No canary  
- No PIE  
- No NX  
Solution: inject shellcode and redirect RIP.

### Scenario 2: NX Enabled
- Use ROP chain to call system("/bin/sh").

### Scenario 3: PIE Enabled
- Leak address first using format string or overflow.

### Scenario 4: Canary Present
- Leak canary using format string  
- Reconstruct payload with correct canary

### Scenario 5: Full RELRO
- Can't overwrite GOT  
- Use ROP or other memory corruption

---

# Useful gdb Commands

Breakpoints:


b main


Run:


r


Step:


si
ni


Print register:


info registers


Inspect stack:


x/40xw $rsp


---

# Checklist for Binary Exploitation Challenges

1. Run checksec and notebook binary protections.
2. Identify input points.
3. Test for crashes.
4. Use cyclic patterns to find offset.
5. Discover a way to control EIP/RIP.
6. Leak memory if needed.
7. Build ROP chain or inject shellcode.
8. Write exploit script.
9. Capture the flag.

---

# Practical Tips

- Many beginner CTF binaries have no protections enabled.  
- If the program crashes, you likely control the instruction pointer.  
- Format string vulnerabilities often reveal canaries and addresses.  
- If ASLR is enabled, leak addresses first.  
- Always automate exploitation with pwntools when possible.  
- Try simplest exploit path first; most CTF binaries are intentionally straightforward.