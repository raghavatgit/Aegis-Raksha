<p align="center">
  <img src="./docs/header.svg" width="100%" alt="Aegis-Raksha. A wearable SOS button, with relay lights on dark hills behind it" />
</p>

<p align="center">
  <a href="#follow-an-alert"><strong>Follow an alert</strong></a> &nbsp; · &nbsp;
  <a href="#bench-setup"><strong>Bench setup</strong></a> &nbsp; · &nbsp;
  <a href="./docs/MESH_PROTOCOL.md"><strong>Mesh protocol</strong></a>
</p>

**Aegis-Raksha** explores how a wearable SOS button could reach a nearby phone when there’s no mobile service. The ESP32 sends an alert over Bluetooth Low Energy (BLE). The Flutter app can pass it to other phones, one hop at a time.

> [!WARNING]
> This is a research prototype. Never rely on it for emergency response. Test only with consenting participants, synthetic locations and isolated test accounts. The hardware can sound a buzzer and flash an LED.

## Follow an alert

Start with `triggerSosOutbound` in the [ESP32 sketch](./firmware/Raksha-IoT-Code.ino). A button press produces an event like this one, with example identifiers.

```json
{
  "event": "SOS_TRIGGERED",
  "source": "BUTTON",
  "packet_id": "00003C3C1A2B",
  "origin_device_id": "02:00:00:00:00:01",
  "timestamp": 15420
}
```

1. **Wearable.** The sketch writes the event to USB serial and sends a BLE notification. The timestamp counts milliseconds since boot. The hardware event itself carries no GPS fix.
2. **Phone.** The [device service](./mobile/lib/services/iot_device_service.dart) reads the event. The [dashboard](./mobile/lib/views/dashboard/home_dashboard_screen.dart) handles location, alert storage and forwarding.
3. **Peers.** The [mesh service](./mobile/lib/services/mesh_network_service.dart) discovers nearby phones. The app checks for duplicates and decrements the hop count before relaying. An online gateway can attempt [Firebase sync](./mobile/lib/services/firebase_sync_service.dart). A sync acknowledgment only reports an upload.

The [LoRa work](./firmware/src) is separate. The Arduino sketch above uses BLE and serial. It does not initialize a LoRa radio or provide an end-to-end LoRa relay.

## Bench setup

### Check the wearable first

Use an ESP32 development board, the ESP32 Arduino board package, Adafruit GFX and Adafruit SSD1306. Review the [hardware notes](./docs/IOT_HARDWARE_SPEC.md) and check the pin definitions in the sketch against your board. The button uses GPIO 4 with an internal pull-up. The OLED address is `0x3C`.

Open `Raksha-IoT-Code.ino` in Arduino IDE, accepting a matching sketch folder if prompted. Select the board and port, verify the sketch and upload to a test board. With phones disconnected, open the serial monitor at **115200 baud**. Look for `BLE_ADVERTISING_ACTIVE`, then check for `SOS_TRIGGERED` on a button press. The advertised name is `Raksha-IoT-SOS`.

### Build the Android companion

Use Flutter with Dart 3, JDK 17 and Android SDK 36. From the repository root, connect a physical Android test device and build the app.

```sh
cd mobile
flutter pub get
flutter run
```

Allow Bluetooth, nearby device and location access for the test. Check that the phone sees the advertised name. Use a second physical phone to test relaying. Desktop preview peers are simulated. Cloud tests need a separately configured Firebase project.

For a wired bench connection, the [Python bridge](./bridge/iot_usb_bridge.py) uses pySerial and Android Debug Bridge (ADB) on port `8888`. Close the serial monitor before opening the same port in the bridge. A [PowerShell version](./bridge/iot_usb_bridge.ps1) is also included.

Read the [app flow](./docs/APP_FLOW.md), [product requirements](./docs/PRD.md) and [technical requirements](./docs/TRD.md) for the design goals.

<p align="center">
  <a href="https://github.com/raghavatgit/NavDrishti"><img src="./docs/next.svg" width="100%" alt="Next stop: NavDrishti" /></a>
</p>

[Raghav Goyal](https://github.com/raghavatgit) · [Issues](https://github.com/raghavatgit/Aegis-Raksha/issues) · [MIT license](./LICENSE)
