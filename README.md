#  HTTP vs HTTPS Credential Capture (Wireshark)

## Overview

This project demonstrates how login credentials can be intercepted over HTTP and why HTTPS prevents this.

Using Wireshark, network traffic was captured and analyzed to compare credential exposure in both protocols.

---

## What I Did

* Captured HTTP login traffic on wireshark
* Extracted authentication header
* Decoded credentials from Base64 on Kali linux
* Captured HTTPS traffic for comparison

Test platform: httpbin

---

##  Key Findings

### 🔓 HTTP (Insecure)

* Credentials visible in packets
* Encoded using Base64 (not secure)
* Successfully decoded into plaintext

```
Authorization: Basic S2V2d2U6S2V2d2Unc1Bhc3N3b3JkMTIzNA==
→ Kevwe:Kevwe’sPassword1234
```

---

### 🔐 HTTPS (Secure)

* Traffic captured but encrypted
* Only TLS data visible
* Credentials could NOT be recovered

---

##  Comparison

| HTTP                | HTTPS                 |
| ------------------- | --------------------- |
| No encryption       | TLS encryption        |
| Credentials exposed | Credentials protected |
| High risk           | Low risk              |

---

## ⚠️ Security Insight

An attacker on the same network (e.g., public Wi-Fi) can intercept HTTP traffic and recover credentials easily.

HTTPS prevents this by encrypting data, making intercepted packets unreadable.

---

##  Mitigation

* Enforce HTTPS
* Use HSTS
* Avoid plaintext credential transmission
* Use VPNs on untrusted networks

---

##  Conclusion

HTTP exposes sensitive data, while HTTPS secures it through encryption.
This project demonstrates why secure communication protocols are essential in modern networks.
