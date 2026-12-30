# Crypto

A ransomware proof of concept in C++ and x86 Assembly. I built it to understand how ransomware encrypts files at a low level.

> **For education and research only.** Run it only inside a virtual machine that you own. It overwrites the files it is pointed at. I am not responsible for any misuse. No compiled files are included.

## How it works

```mermaid
graph LR
    A[C++: find the files] --> B[C++: load a file into memory]
    B --> C[Assembly: XOR the buffer]
    C --> D[C++: write the file back]
```

| File | Role |
|---|---|
| `main.cpp` | Walks the target directory, loads each file, calls the Assembly function and writes the result back |
| `crypto.asm` | XORs the buffer 8 bytes at a time, then handles the last bytes one by one |
| `makefile` | Builds both parts and links them |

XOR is symmetric, so running it again with the same key restores the files.

## Design choices

- **C++ for files, Assembly for encryption.** I first tried to handle files in Assembly too, but C++ was more reliable for that part.
- **XOR instead of real cryptography.** The goal was to study the process, not to make strong encryption.
- **User-level rights only.** It does not try to gain more permissions, so it cannot damage protected system files.

## What I learned

- How C++ and Assembly call each other
- How a file is changed in memory and written back
- Why backups matter: files that a normal user can edit can be encrypted without admin rights

[Watch the demo](Demonstration.mp4)

## Built with

C++17, NASM and Boost.Filesystem, on Linux
