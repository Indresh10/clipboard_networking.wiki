# Clipboard Sharer — Wiki & Learning Guide

Welcome to the **Clipboard Sharer Wiki**! This documentation is written for **everyone** — whether you are a complete beginner, a non-technical learner curious about how local network sharing works, or a developer building the Flutter app.

---

## 📚 Table of Contents

1. [01. The Big Picture — How It All Works](./01-big-picture.md)
   - What is Clipboard Sharer?
   - The Real-World Analogy (Walkie-Talkies in a House)
   - Why LAN-only? (No Cloud, No Login, Maximum Privacy)
   - The Two Roles: Receivers (TV) vs Senders (Phone/PC)

2. [02. Finding Nearby Devices — LAN Discovery](./02-finding-devices.md)
   - How devices find each other without an internet server (mDNS)
   - The "TV Announcement" beacon
   - What happens when a TV turns on or goes offline

3. [03. Pairing & Security — QR Codes & 6-Digit PINs](./03-pairing-and-security.md)
   - Why pairing is necessary (Wi-Fi Security)
   - Phone Pairing: Scanning the QR Code
   - PC Pairing: Entering the 6-Digit PIN
   - The 5-Minute Timer & Single-Use Passcodes

4. [04. Sending Data — Messages & Receipts](./04-messages-and-protocol.md)
   - What inside a Network Message Envelope looks like
   - The 10 Types of Messages (Handshake, Clipboard, Delivery Receipt, Heartbeat)
   - How delivery receipts (ACK) guarantee your text arrived safely

5. [05. Developer Guide — How to Use the Code](./05-developer-guide.md)
   - Quick Start for Android TV (Receiver)
   - Quick Start for Mobile & Windows (Senders)
   - Step-by-step code walkthrough with simple comments

---

## 🧭 Navigation Quick Map

```text
               ┌───────────────────────────────┐
               │    01. The Big Picture        │
               └───────────────┬───────────────┘
                               │
               ┌───────────────▼───────────────┐
               │    02. Finding Nearby Devices │
               └───────────────┬───────────────┘
                               │
               ┌───────────────▼───────────────┐
               │    03. Pairing & Security     │
               └───────────────┬───────────────┘
                               │
               ┌───────────────▼───────────────┐
               │    04. Messages & Receipts    │
               └───────────────┬───────────────┘
                               │
               ┌───────────────▼───────────────┐
               │    05. Developer Guide        │
               └───────────────────────────────┘
```

👉 **Ready to begin? Start here with [Page 1: The Big Picture](./01-big-picture.md)!**
