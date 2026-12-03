# hash_cracker

> ## ⚠️ Responsible use
> This tool is provided for **education, research, and authorized security testing only**. Use it **only** on systems, networks, and accounts you own or have explicit written permission to test. Unauthorized use may be illegal. You are responsible for complying with all applicable laws; the author assumes no liability for misuse.


# 🔓 Hash Cracker (MD5/SHA1)

A brute-force/dictionary-style hash cracker written in Python.  
Feed it a hash and a wordlist — it'll try every word until it finds a match.

---

## 🧠 Why?

To understand the weaknesses of outdated hashing algorithms and how attackers might crack weak passwords.

---

## 🚀 Features

- Supports MD5 and SHA1 hashes
- Uses a local wordlist (e.g., `rockyou.txt`)
- Clear feedback on match or failure
- Easy to extend to SHA256, SHA512, etc.

---

## 🛠️ Requirements

Python 3+

---

## 🧪 Usage

```bash
python hash_cracker.py
