# Page 3: Pairing & Security — QR Codes & 6-Digit PINs

[← Previous: Finding Nearby Devices](./02-finding-devices.md) | [Back to Index](./00-index.md) | [Next: Messages & Receipts →](./04-messages-and-protocol.md)

---

## Why is Pairing Necessary?

Just because a device is on your Wi-Fi network doesn't mean it should automatically be allowed to send text to your TV!

For example:
- A guest visiting your home.
- An unauthorized device on a shared apartment Wi-Fi network.

To keep your TV safe, **Clipboard Sharer requires a one-time pairing process**.

---

## 📱 Mobile Pairing: Scanning the QR Code

For smartphones (Android phones and iPhones/iPads), pairing is as simple as scanning a QR code off your TV screen.

```text
[ Android TV Screen ]                       [ Smartphone ]
┌─────────────────────────┐                 ┌────────────────┐
│  Pair New Device        │                 │  Scan QR Code  │
│                         │                 │   ┌────────┐   │
│   ┌───────────────┐     │  📷 Camera      │   │  📷   │   │
│   │ █▀▀▀▀█ ▄ █▀▀▀▀█ │     │ ─────────────►│   │  (QR)  │   │
│   │ █ ██ █ █ █ ██ █ │     │ Scans Code    │   └────────┘   │
│   │ ▀▀▀▀▀▀ ▀ ▀▀▀▀▀▀ │     │               └────────────────┘
│   └───────────────┘     │                         │
│                         │                         ▼
│ 6-Digit Code: 482910    │              Pair Request Sent!
└─────────────────────────┘                         │
             │                                      │
             └─────── Exchange Auth Token ──────────┘
```

1. You click **"Pair Device"** on your TV.
2. The TV displays a **QR Code**.
3. You open the Clipboard Sharer app on your phone and point the camera at the TV.
4. Your phone reads the QR code, connects to the TV, and exchanges a secret security key.
5. The TV saves your phone in its **"Paired Devices"** list!

---

## 💻 Desktop Pairing: Entering the 6-Digit PIN

Laptops and Desktop computers usually don't have a camera to scan a QR code.

Instead, Clipboard Sharer uses a **6-Digit Passcode**:

1. The TV displays a 6-digit PIN on the screen (e.g., `482910`).
2. On your Windows PC, you select your TV from the list.
3. A popup asks: *"Enter the 6-digit code shown on your TV screen."*
4. You type `482910` and click **Pair**.
5. The TV verifies the code and completes the pairing!

---

## ⏱️ Security Rule 1: The 5-Minute Timer

The pairing code displayed on your TV is temporary. It expires after **5 minutes**.

If someone tries to use an old pairing code after 5 minutes, the TV will reject it and ask them to refresh the pairing screen.

---

## 🔑 Security Rule 2: Single-Use Passcodes

Once a phone or PC successfully pairs using a code, **that code is immediately destroyed**.

This prevents replay attacks — even if someone intercepted the PIN code, it cannot be used a second time.

---

## 🔁 Future Connections: No Need to Pair Again!

Once a device is paired:
1. The TV gives your phone/PC a unique **256-bit Authorization Token**.
2. Both devices remember this token safely in local storage.
3. Next time you copy text and tap "Send", your phone presents its saved token, and the TV accepts the text immediately without asking for a code again!

You can easily remove paired devices anytime from the TV Settings screen.

---

[← Previous: Finding Nearby Devices](./02-finding-devices.md) | [Back to Index](./00-index.md) | [Next: Messages & Receipts →](./04-messages-and-protocol.md)
