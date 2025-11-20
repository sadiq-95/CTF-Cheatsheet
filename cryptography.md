
# Project Title

A brief description of what this project does and who it's for

# Modern Cryptography

A practical cheatsheet explaining modern cryptographic algorithms, how they work, how they fail, and how to identify and exploit common weaknesses in CTF challenges.

## Overview

Modern cryptography focuses on secure, mathematically grounded systems.  
Unlike classic ciphers, these are designed to resist brute forcing and pattern attacks.  
However, CTF challenges often rely on mistakes, misconfigurations, small keys, or incomplete implementations rather than breaking the algorithm itself.

This section explains symmetric encryption, asymmetric encryption, hashing, digital signatures, and common vulnerabilities.

## Symmetric Encryption

### Description
Uses one key for both encryption and decryption.  
Fast, suitable for large data.

### Common Algorithms
- AES (recommended)
- DES (outdated)
- Triple DES (legacy)
- Blowfish
- ChaCha20

### Modes of Operation
- ECB (insecure; patterns leak)
- CBC (secure if IV is random)
- CFB, OFB (stream-like)
- GCM (authenticated encryption)

### Identifying Symmetric Encryption Problems in CTFs
- Plaintext leaks in ECB mode
- Reused IV in CBC or GCM
- Extremely small keys
- Hardcoded keys in source code
- Encryption without authentication (leads to tampering)

### Useful Commands
AES decrypt with OpenSSL:
openssl enc -aes-256-cbc -d -in file.enc -out out.txt -k password


## Asymmetric Encryption

### Description
Uses two keys:
- Public key (encrypt or verify)
- Private key (decrypt or sign)

### Common Algorithms
- RSA
- ECC (Elliptic Curve Cryptography)

### Common RSA Weaknesses in CTFs
- Small key size (less than 1024 bits)
- Shared factors between keys
- Reused primes
- Low exponent attacks (e = 3)
- Leaked partial key information
- Incorrect padding usage

### Detecting RSA
You will usually see a file such as:
- public.pem
- private.pem
- key.pub

Or data labeled:
- n (modulus)
- e (public exponent)
- d (private exponent)

Crack RSA modulus if small:


python3 - << EOF
from sympy import factorint
n = <number_here>
print(factorint(n))
EOF


Recover private key if factors are found.

## Hashing

### Description
One-way cryptographic function.  
Output is fixed length regardless of input.

### Common Hashing Algorithms
- MD5 (broken)
- SHA1 (broken)
- SHA256 (standard)
- SHA3 (modern)

### Hashing Use Cases in CTFs
- Password hashes
- Integrity checks
- Fingerprinting

### How to Identify Hashes
MD5 = 32 hex chars  
SHA1 = 40 hex chars  
SHA256 = 64 hex chars  

Example MD5:


5d41402abc4b2a76b9719d911017c592


### Breaking Hashes
Use dictionary or brute-force attacks with tools like Hashcat or John the Ripper.

Example:


hashcat -m 0 hash.txt wordlist.txt


## Digital Signatures

### Description
Provides authenticity and integrity.  
Signed with private key, verified using public key.

Used in:
- PDFs
- JWT tokens
- Software signing

### CTF Weaknesses
- Reused nonce in ECDSA
- Incorrect implementation
- Ability to modify data without invalidating signature
- Public key leakage

Example ECDSA reused nonce:
If two signatures use the same “k”, private key can be recovered.

## Random Number Generation (RNG)

### Description
Good crypto requires secure randomness.  
Poor randomness breaks security.

### Common Issues in CTFs
- Predictable PRNG seeds
- Timestamp as seed
- Linear Congruential Generators (LCG)
- Reused IVs or nonces

Identify weak RNG by:
- Repeated patterns
- Identical IVs
- Predictable sequences

## Encryption and Hash Tooling

### Useful Commands

Encrypt using OpenSSL:


openssl enc -aes-256-cbc -in file.txt -out file.enc -k password


Check hash:


sha256sum file


Break password-protected zip:


fcrackzip -u -D -p wordlist.txt encrypted.zip


Calculate MD5:


md5sum file


## How to Approach Modern Crypto Challenges

1. Determine whether it is symmetric, asymmetric, or hashing.
2. Extract all given values (n, e, d, ciphertext, IV, etc.).
3. Look for known weaknesses:
   - Small RSA modulus
   - Reused IV or nonce
   - ECB mode
   - Hardcoded password
   - Wrong hash used
4. Use the appropriate tool (OpenSSL, CyberChef, Hashcat, Python).
5. Validate the output to see if it resembles the flag format.

## Practical Tips

- AES in ECB mode always leaks patterns.
- RSA with small or reused primes is easily broken.
- Hashes cannot be reversed, but can be cracked with wordlists.
- Always check encryption parameters such as IV, mode, padding.
- Look for keys hidden in the challenge source code.
- CyberChef is useful for quick experiments.