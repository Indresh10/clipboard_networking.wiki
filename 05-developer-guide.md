# Page 5: Developer Guide — How to Use the Code

[← Previous: Messages & Receipts](04-messages-and-protocol) | [🏠 Back to Home](Home)

---

## Developer Quick Start Guide

This page explains how developers can integrate the `clipboard_networking` package into the Flutter app screens.

---

## 💻 1. Android TV Receiver Integration (`spec-2-android-tv.md`)

Use `ClipboardSharerReceiver` inside the TV UI or IME state manager.

```dart
import 'package:clipboard_networking/clipboard_networking.dart';

class TvNetworkingController {
  late final ClipboardSharerReceiver _receiver;

  Future<void> initTvService() async {
    // 1. Create the receiver facade
    _receiver = ClipboardSharerReceiver(
      deviceId: 'tv-livingroom-01',
      deviceName: 'Living Room Android TV',
    );

    // 2. Start the WebSocket server & mDNS broadcasting
    final boundPort = await _receiver.start();
    print('TV Receiver running on port $boundPort');

    // 3. Listen to incoming clipboard items
    _receiver.incomingClipboardStream.listen((ClipboardItem item) {
      print('Received text: ${item.text} from ${item.sourceDeviceId}');
      
      // CALL NATIVE IME TO COMMIT TEXT INTO TV TEXT FIELD:
      // MethodChannel('clipboard_sharer/ime').invokeMethod('commitText', {'text': item.text});
    });
  }

  // 4. Called when user opens the "Pair New Device" TV screen
  Future<PairingPayload> showPairingScreen() async {
    final payload = await _receiver.startPairing();
    
    print('Render QR code with data: ${payload.toQrString()}');
    print('Render 6-digit PIN on TV screen: ${payload.pinCode}');
    
    return payload;
  }

  // 5. Cleanup when TV app closes
  void dispose() {
    _receiver.dispose();
  }
}
```

---

## 📱 2. Mobile App Integration (`spec-3-mobile-apps.md`)

Use `ClipboardSharerClient` inside the Android/iOS Flutter app.

```dart
import 'package:clipboard_networking/clipboard_networking.dart';

class MobileNetworkingController {
  late final ClipboardSharerClient _client;

  void initMobileClient() {
    _client = ClipboardSharerClient(
      deviceId: 'phone-pixel8-id',
      deviceName: 'Pixel 8 Phone',
      deviceType: DeviceType.android,
    );
  }

  // Called when camera scans the QR code from the Android TV screen
  Future<bool> handleQrCodeScan(String scannedQrText) async {
    final payload = PairingPayload.tryFromQrString(scannedQrText);
    if (payload == null) {
      print('Invalid QR code scanned');
      return false;
    }

    // Pair with the TV over local Wi-Fi
    final result = await _client.pairWithQr(payload);
    if (result.success) {
      print('Successfully paired with TV: ${result.pairedDevice?.name}');
      return true;
    } else {
      print('Pairing failed: ${result.errorMessage}');
      return false;
    }
  }

  // Called when user taps "Send Clipboard to TV"
  Future<bool> sendCurrentClipboard(String text, {bool isSensitive = false}) async {
    try {
      final success = await _client.sendText(text, sensitive: isSensitive);
      print('Clipboard sent successfully!');
      return success;
    } catch (e) {
      print('Failed to send clipboard: $e');
      return false;
    }
  }
}
```

---

## 🖥️ 3. Windows Desktop Integration (`spec-4-windows-desktop.md`)

Use `ClipboardSharerClient` to discover TVs and pair via 6-digit PIN.

```dart
import 'package:clipboard_networking/clipboard_networking.dart';

class DesktopNetworkingController {
  late final ClipboardSharerClient _client;

  void initDesktopClient() {
    _client = ClipboardSharerClient(
      deviceId: 'win-workstation-id',
      deviceName: 'Windows Desktop PC',
      deviceType: DeviceType.windows,
    );

    // 1. Listen for TVs discovered on the LAN
    _client.discoveredDevicesStream.listen((List<Device> discoveredTvs) {
      print('Available TVs on Wi-Fi: $discoveredTvs');
    });

    // Start mDNS scanner
    _client.startDiscovery();
  }

  // 2. Called when Windows user selects a TV and enters the 6-digit PIN
  Future<bool> pairWithTv(Device selectedTv, String pinFromUser) async {
    final result = await _client.pairWithPin(selectedTv, pinFromUser);
    return result.success;
  }

  // 3. Called automatically by Windows native clipboard watcher when text changes
  Future<void> onWindowsClipboardChanged(String newText) async {
    if (_client.connectionState.isConnected) {
      await _client.sendText(newText);
    }
  }
}
```

---

## 🧪 4. Testing & Verification

All code is fully tested with unit and integration test suites:

```bash
# Run static analysis
fvm dart analyze

# Run unit & integration tests
fvm flutter test
```

### Key Test Files:
- [`test/models_test.dart`](https://github.com/Indresh10/clipboard_networking/blob/main/test/models_test.dart): Data structures & JSON conversions.
- [`test/protocol_test.dart`](https://github.com/Indresh10/clipboard_networking/blob/main/test/protocol_test.dart): Envelope serialization & message types.
- [`test/pairing_test.dart`](https://github.com/Indresh10/clipboard_networking/blob/main/test/pairing_test.dart): PIN validation & session expiry.
- [`test/websocket_transport_test.dart`](https://github.com/Indresh10/clipboard_networking/blob/main/test/websocket_transport_test.dart): Real loopback WebSocket communication.
- [`test/clipboard_services_test.dart`](https://github.com/Indresh10/clipboard_networking/blob/main/test/clipboard_services_test.dart): End-to-end QR & PIN flows.

---

[← Previous: Messages & Receipts](04-messages-and-protocol) | [🏠 Back to Home](Home)
