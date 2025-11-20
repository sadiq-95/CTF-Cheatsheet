
# Project Title

A brief description of what this project does and who it's for

# Reverse Engineering

A practical cheatsheet for analyzing compiled programs, understanding program logic without source code, and extracting hidden values or flags in Capture The Flag (CTF) competitions.  
This section focuses on inspecting binaries, reading disassembly, identifying key functions, and recovering hardcoded data.

## Overview

Reverse engineering challenges require examining executable files to discover how they work.  
The goal is usually to find:
- Hardcoded keys
- Password checks
- Hidden strings
- Flag validation logic
- Input conditions

To solve these challenges, you analyze control flow, identify comparisons, and reconstruct the logic used to verify the flag.

---

# Common Tools

### Ghidra
Free and powerful decompiler.

### IDA Free
Fast and reliable disassembly.

### Radare2
Advanced command-line reversing toolkit.

### strings
Extract readable text.

### ltrace / strace
Trace function calls and system calls.

### gdb
Debug binaries step-by-step.

---

# First Steps for Any Binary

### Step 1: Identify file type
file binary


### Step 2: Check for readable strings


strings binary | less


### Step 3: Run the binary


./binary


Observe:
- Prompts
- Errors
- Crashes
- Output

### Step 4: Use ltrace (if dynamically linked)


ltrace ./binary


### Step 5: Load into a decompiler (Ghidra/IDA)
Inspect:
- main function
- string comparisons
- branches and conditions
- suspicious functions

---

# Analyzing the Main Function

Locate the `main` function and look for:
- strcmp
- memcmp
- strncmp
- custom comparison loops
- arithmetic operations on user input
- character-by-character validation

Example pattern:


if (input[i] != correct[i]) return 0;


This reveals:
- flag length
- required characters

---

# Common Reverse Engineering Techniques

### Identify Hardcoded Flags or Keys
Search inside decompiled code for:
- cleartext strings
- encoded constants
- XOR patterns
- unusual byte arrays

### Track Input Validation Logic
Often implemented as:
- loops
- condition checks
- arithmetic transformations
- hash functions

### Patch the Binary
Using a hex editor or disassembler:
- Replace conditional checks
- Force successful execution paths

Example (NOP a jump):


90 90 90


### Dump Memory During Execution
Use gdb:


gdb ./binary
run
info registers
x/s $rax


### Use Breakpoints


break *0x400abc
continue


---

# Common CTF Reverse Engineering Patterns

### Simple Password Check
The binary compares input to a fixed string.

### Arithmetic-Based Check
Transforms user input mathematically:
- addition
- subtraction
- XOR
- rotation

Reverse the operations to obtain the flag.

### Encoded Flag
Binary stores:
- Hex array
- XORed bytes
- Base64-like custom strings

Decode manually or write a Python script.

### Stateful Programs
Flags generated after:
- correct sequence of inputs
- reaching a hidden function
- navigating a menu

### Anti-debug or Anti-reversing Tricks
Possible but simple:
- meaningless junk code
- misleading variable names
- extra functions that do nothing

---

# Python Scripting Tips for RE

### Extract Obfuscated Constants


data = [0x41, 0x42, 0x43]
print("".join(chr(x) for x in data))


### XOR-decode arrays


data = [72, 77, 80]
key = 5
print("".join(chr(x ^ key) for x in data))


### Reverse arithmetic checks


result = []
for x in encoded:
result.append(chr((x - 3) % 256))
print("".join(result))


---

# Debugging Workflow

### Basic gdb usage
Run:


gdb ./binary


Set breakpoints:


break main


Inspect memory:


x/20xw $rsp


Step through instructions:


stepi
nexti


---

# Identifying Compiler Clues

- `_Z` prefix indicates C++ (mangled names)
- `sub_401000` patterns indicate compiler-generated functions
- `__libc_start_main` is typical entry point
- Large amounts of strcmp or memcmp = flag checking

---

# Checklist for Reverse Engineering Challenges

1. Run `file`, `strings`, and inspect initial output.  
2. Test basic inputs to observe behavior.  
3. Load the binary in Ghidra or IDA.  
4. Locate `main` and follow function calls.  
5. Identify comparisons or transformations.  
6. Recreate logic in Python if necessary.  
7. Extract or reconstruct the flag.  
8. Patch the binary if it is easier than reversing logic.  
9. Validate final output.

---

# Practical Tips

- Always check for strings first; many binaries contain the flag in plain text.  
- If the binary checks input character-by-character, reconstruct the flag from conditions.  
- Most CTF binaries use simple logic; focus on the main function.  
- Use decompiled view, not raw assembly, unless needed.  
- If logic is too complex, use dynamic debugging with gdb.  
- When stuck, patch out validation and force success.  