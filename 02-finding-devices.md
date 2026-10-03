# Page 2: Finding Nearby Devices — LAN Discovery

[← Previous: The Big Picture](./01-big-picture.md) | [Back to Index](./00-index.md) | [Next: Pairing & Security →](./03-pairing-and-security.md)

---

## The Problem: How do devices find each other?

When you open the app on your phone, how does it know where your Android TV is located?

Without a central Internet cloud server, devices on the same Wi-Fi network need a way to **announce themselves** and **look for each other**.

---

## 📢 The Analogy: The Living Room Announcement

Imagine a crowded living room:

1. As soon as the **Android TV** app opens, it calls out to the room:  
   *"Hello everyone! I am 'Living Room TV' and I can receive clipboard text on port 43824!"*
2. When your **Phone** opens its app, it listens to the room:  
   *"Is there any Clipboard Sharer TV in the house?"*
3. The TV replies immediately, and your phone adds "Living Room TV" to its list of available devices!

```text
  [Android TV]                                       [Phone / PC]
       │                                                  │
       │─── "I am Living Room TV (_clipboard._tcp)" ─────►│
       │                                                  │ (Adds TV to list)
       │◄── "I see you! Let's connect." ──────────────────┤
```

---

## 🛠️ How It Works Technically: mDNS / DNS-SD

In computer networking, this automatic discovery process is called **mDNS** (Multicast DNS) or **DNS-SD** (Domain Name System Service Discovery).

You might already use mDNS every day without knowing it:
- Apple AirPlay & Bonjour
- Google Chromecast discovery
- Wireless Printer discovery

### The Service Name: `_clipboard._tcp`
Clipboard Sharer uses a specific digital label called `_clipboard._tcp`.

When the Android TV starts advertising, it broadcasts extra details inside a small packet called **TXT Records**:

```json
{
  "id": "tv-livingroom-99",
  "name": "Living Room TV",
  "type": "android_tv",
  "version": "1"
}
```

### What happens when the TV turns off?
When you turn off your TV or exit the app, the TV sends a "Goodbye" signal on the network. Your phone immediately notices this and removes the TV from the list of available devices!

---

[← Previous: The Big Picture](./01-big-picture.md) | [Back to Index](./00-index.md) | [Next: Pairing & Security →](./03-pairing-and-security.md)
