# 🚩 CTF Writeups Collection

A collection of my CTF writeups, solvers, and competition notes — written while preparing for and competing in cybersecurity competitions. Each writeup focuses on the **thought process and methodology**, not just the final flag.

## 📂 Repository Structure

| Folder | Contents |
|---|---|
| [`HackTheBox/`](./HackTheBox) | 27 Hack The Box challenge writeups across Binary Exploitation, Reverse Engineering, Cryptography, and Misc — with solver scripts where applicable |
| [`JCC2025/`](./JCC2025) | Full writeup for **Jatim Cybersecurity Competition (JCC) 2025** — Pemuda Sintaks team |
| [`Arkavidia10/`](./Arkavidia10) | Writeup for **Arkavidia 10.0 CTF** (finalist) |
| [`OverTheWire/`](./OverTheWire) | OverTheWire (Bandit, Leviathan, etc.) walkthrough notes |

## 🧠 Hack The Box Highlights

| Category | Challenges |
|---|---|
| **Binary Exploitation** | [Exatlon](./HackTheBox/Binary-Exploitation/Exatlon/README.md), [Hubbub](./HackTheBox/Binary-Exploitation/Hubbub/README.md) |
| **Reverse Engineering** | [Bypass](./HackTheBox/Reverse-Engineering/Bypass/README.md), [BinCrypt-Breaker](./HackTheBox/Reverse-Engineering/BinCrypt-Breaker/README.md), [Wayback](./HackTheBox/Reverse-Engineering/Wayback/README.md), [Regas-Town](./HackTheBox/Reverse-Engineering/Regas-Town/README.md), [Virtually-Mad](./HackTheBox/Reverse-Engineering/Virtually-Mad/README.md) |
| **Cryptography** | [Wonky-AES](./HackTheBox/Cryptography/Wonky-AES/README.md), [Hexecution](./HackTheBox/Cryptography/Hexecution/README.md), [Noncesense-Encryption](./HackTheBox/Cryptography/Noncesense-Encryption/README.md), [Untrusted-Node](./HackTheBox/Cryptography/Untrusted-Node/README.md), [QLotto](./HackTheBox/Cryptography/QLotto/README.md), [Maze](./HackTheBox/Cryptography/Maze/README.md), and more |
| **Misc** | [Broken-Shell](./HackTheBox/Misc/Broken-Shell/README.md), [Micro-Storage](./HackTheBox/Misc/Micro-Storage/README.md), and more |

See [`HackTheBox/README.md`](./HackTheBox/README.md) for the full category index.

## 🛠️ Tools Commonly Used

- **Reversing & Debugging**: IDA Pro / Free, Ghidra, GDB + pwndbg, `strings`, `strace`, UPX
- **Web**: Burp Suite, browser DevTools, `curl`
- **Crypto**: Python (`pycryptodome`, `gmpy2`, `sympy`), CyberChef
- **Misc & Forensics**: Wireshark, `binwalk`, `exiftool`, `zsteg`, `steghide`
- **Environment**: Kali Linux / Arch Linux, Python 3

## 📝 Writeup Template

Each writeup in this repo generally follows this structure:

1. **Challenge Summary** — name, category, difficulty, and description.
2. **Recon & Analysis** — initial observations, file types, scanning results, and identified weakness.
3. **Exploitation / Solution** — step-by-step reasoning with code snippets and screenshots.
4. **Tooling** — tools used and why.
5. **Flag & Takeaways** — result and lessons learned.

> ⚠️ Flags are included for educational purposes. Please don't use these writeups to cheat on active challenges.

---

*Happy hacking!* 🚀
