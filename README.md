# Project 1 – Secure Password Manager

## 1. Description
This project implements the core of a **secure password manager** that stores passwords as key–value pairs and safely exports data to disk.

The goal is not only encryption, but also protection against **storage-level attacks** such as data swapping and rollback.

---

## 2. Objectives
- Manage passwords using key–value abstraction
- Protect access with a master password
- Ensure:
  - Confidentiality
  - Integrity
  - Tamper detection

---

## 3. Threat Model
The attacker can:
- Read the entire storage file
- Modify stored data
- Roll back the storage to an old version

The attacker **does not know the master password**.

---

## 4. Cryptographic Techniques
- PBKDF2-HMAC-SHA256 – key derivation from master password
- AES-256-GCM – authenticated encryption
- HMAC-SHA256 – domain hashing and sub-key derivation
- SHA-256 – checksum for rollback detection

---

## 5. Keychain Architecture
The keychain consists of:
- Data (serializable):
  - kvs: HMAC(domain) → ciphertext
  - salt
- Secrets (in-memory only):
  - masterBits
  - aesKey
  - domainKey

Secrets are **never serialized**.

---

## 6. Workflow
- init(password)
- set(domain, password)
- get(domain)
- dump()
- load()

---

## 7. Attack Resistance
- Swap attacks prevented via AES-GCM AAD
- Rollback attacks detected using SHA-256 checksum

---

## 8. How to Run
```bash
npm install
npm test