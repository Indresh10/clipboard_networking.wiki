# Page 4: Sending Data — Messages & Acknowledgments

[← Previous: Pairing & Security](./03-pairing-and-security.md) | [Back to Index](./00-index.md) | [Next: Developer Guide →](./05-developer-guide.md)

---

## What is a Network Envelope?

When devices talk to each other over Wi-Fi, they wrap every communication inside a digital **Envelope**.

Just like a postal envelope in real life, a network envelope has:
1. **Sender ID**: Who sent it (e.g. `pixel-8-id`)
2. **Timestamp**: Exact time it was sent
3. **Message ID**: A unique random number tracking this specific letter
4. **Message Type**: What kind of letter this is
5. **Payload**: The actual contents inside

---

## ✉️ The 10 Types of Messages Explained Simply

Clipboard Sharer uses 10 standard message types:

```text
┌──────────────────────────────────────────────────────────┐
│                   PROTOCOL MESSAGE TYPES                 │
├─────────────────┬────────────────────────────────────────┤
│ 1. HELLO        │ "Hi TV, I am Pixel 8!"                 │
│ 2. DEVICE_INFO  │ "Here are my capabilities"             │
│ 3. PAIR_REQUEST │ "I want to pair with code 482910"      │
│ 4. PAIR_RESPONSE│ "Pairing accepted! Here is your token" │
│ 5. PAIR_COMPLETE│ "Got the token! Pairing confirmed."    │
│ 6. CLIPBOARD    │ "Here is the copied text: hello"       │
│ 7. ACK          │ "Got it! Text received successfully."  │
│ 8. PING         │ "Are you still there, TV?"             │
│ 9. PONG         │ "Yes, I am still online!"              │
│ 10. DISCONNECT  │ "Goodbye! Closing connection."         │
└─────────────────┴────────────────────────────────────────┘
```

---

## 📬 Delivery Receipts (ACKs)

When you send a message on WhatsApp or iMessage, you see a checkmark showing that your message was delivered.

Clipboard Sharer does the exact same thing using **ACK** (Short for *Acknowledgement*):

```text
[ Smartphone ]                                      [ Android TV ]
      │                                                   │
      ├─── 1. CLIPBOARD ("https://antigravity.dev") ─────►│
      │                                                   │ (Inserts text into TV)
      │◄── 2. ACK (ackedMessageId: "msg-101") ────────────┤
      │                                                   │
   (Displays Green Checkmark ✔️)
```

1. Your phone sends the `CLIPBOARD` message.
2. The Android TV receives the text and immediately sends back an `ACK` message confirming delivery.
3. Your phone displays a green checkmark or toast notification: **"Sent to TV!"**

If your phone doesn't get an ACK within 5 seconds, it shows a friendly error message letting you know the connection dropped.

---

## 💓 Heartbeats (PING & PONG)

Wi-Fi connections can sometimes freeze or drop without warning (like entering a bad Wi-Fi spot).

To detect disconnected devices quickly, Clipboard Sharer uses **Heartbeats**:

- Every 15 seconds, the client sends a small `PING` message.
- The TV immediately responds with a `PONG` message.
- If no `PONG` is returned, the app knows the connection was lost and automatically tries to reconnect in the background!

---

[← Previous: Pairing & Security](./03-pairing-and-security.md) | [Back to Index](./00-index.md) | [Next: Developer Guide →](./05-developer-guide.md)
