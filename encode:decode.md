# Encoding and Classic Encryption

A complete introductory cheatsheet explaining how to recognize, decode, and solve encoding and classic cipher challenges in Capture The Flag (CTF) competitions.

## Overview

Most CTF flags are hidden behind simple encoding or classic encryption.  
These transformations are reversible if you detect the pattern.  
This section helps you identify, decode, and break these techniques step by step.  
(Information based on the reference document)

## Core Concepts

### Encoding
A reversible format transformation.  
Examples: Base64, Hex, Binary.

### Encryption
Reversible only if you know the key.  
Examples: Caesar, Vigenere, XOR.

### Hashing
One-way and not reversible.  
Examples: MD5, SHA256.

### Obfuscation
Intentionally unclear text without real security.

## How to Recognize Encodings

### Base64
- Uses A-Z, a-z, 0-9, +, /
- Often ends with = or ==
- Example: U29tZXRoaW5nX2hlcmU=

### Hex
- Uses digits 0-9 and letters A-F
- Often grouped in pairs
- Example: 48656c6c6f

### Binary
- Only 0s and 1s
- Usually grouped in 8-bit chunks

### ROT or Caesar
- Looks like shifted English
- Punctuation unchanged

### Vigenere
- Alphabet-only ciphertext
- More random than Caesar

### XOR
- Looks random
- Patterns appear if the key is one byte long

## Basic Workflow for Solving

### Step 1: Try Base64
echo "encoded" | base64 -d

### Step 2: Try Hex


echo "48656c6c6f" | xxd -r -p

### Step 3: Try ROT13


echo "ciphertext" | tr 'A-Za-z' 'N-ZA-Mn-za-m'

### Step 4: Try XOR
Use CyberChef or a brute-force single-byte XOR script.

### Step 5: Check for multiple layers
Many challenges combine several encodings.

## Common Tools

- CyberChef
- dCode
- base64 command
- xxd
- tr
- strings
- Python scripts

## Decoding Methods

### Base64


echo "..." | base64 -d


### Hex


echo "..." | xxd -r -p


### Binary
Use CyberChef or convert with Python.

### ROT / Caesar
Try ROT13 or all 25 possible shifts.

### Vigenere
Use online solvers and test likely keys.

### XOR
Test all single-byte keys or derive key from known plaintext.

## Multi-layer Encodings

Typical sequence:
hex -> base64 -> rot13 -> xor

Always decode the most obvious layer first and continue until readable text appears.

## Practical Tips

- If it ends with =, try Base64.
- If it is only numbers and A-F, try Hex.
- If it looks like shifted English, try ROT.
- If it looks random, try XOR.
- Do not assume only one layer.
- Always check if the final output matches the flag format
