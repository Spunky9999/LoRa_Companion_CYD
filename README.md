# LoRa_Companion_CYD
Create a ESP32E 3.5"LoRa MeshCore Companion
    • Automatic Scanning & Reconnection: Continuously scans for devices advertising the MeshCore Nordic UART Service (6E400001-B5A3-F393-E0A9-E50E24DCCA9E), connects automatically, and resumes scanning if the link drops or fails.
    • BLE Pairing & Bonding: Uses NimBLE 2.x security (BOND, MITM, SC) with keyboard-only I/O capabilities.
    • On-Screen & Serial PIN Entry: Displays a full-screen 0–9 touch keypad (CLR and OK buttons) whenever the Heltec V4 requests a pairing passkey, while also accepting PIN input over the Serial Monitor (115200 baud).
    • MeshCore App Handshake: Automatically sends CMD_APP_START (0x01) with the CYD-3.5 identifier after pairing and subscribes to BLE notifications.
2. Messaging & Routing
    • Channel & Direct Message Cycling: Tapping MODE:... cycles through Channels 0, 1, and 2, followed by configured Direct Message contacts (Node1, Node2 matched by their 6-byte public-key prefixes).
    • Automatic Incoming Message Sync: Listens for incoming channel messages (0x08), V3 contact direct messages (0x10), and waiting-message push notifications (0x83 / 0x07), automatically requesting queued messages via CMD_SYNC_NEXT_MSG (0x0A).
    • Manual Message Sync: Includes a dedicated SYNC MSGS button to manually pull pending messages from the companion radio.
    • Thread-Safe Display Updates: Buffers incoming BLE packets in the notify callback and renders them safely inside loop() to avoid SPI/TFT conflicts.
    • 20-Line Persistent Chat History: Stores the last 20 sent and received messages in a circular RAM buffer (historyBuf) and replays them whenever the main screen redraws (after sending a message, waking the screen, or completing PIN pairing).
3. On-Screen Touch Keyboard
    • Two Keyboard Layers: Supports a full lowercase QWERTY layout (ALPHA_ROWS) and a toggleable numbers/punctuation layer (SYM_ROWS) via the 123 / ABC key.
    • Editing & Action Controls: Includes BACK (backspace), SPACE, CHAT (return to log view without sending), SEND (transmits up to 120 characters to the active channel or DM target), and a live top draft bar showing the active target and last 30 characters typed.
4. Battery Monitoring & Power Management
    • Live Header Battery Readout: Samples the configured battery ADC pin (GPIO 34 by default) 16 times per 10-second interval, applies the voltage divider ratio (2.0), converts 3.30V–4.20V to a percentage, and displays BATT xx% in the top-right header.
    • Color-Coded Low-Battery Alerts: Changes the header battery text to yellow at or below 25%, red at or below 10%, and logs a one-time low-battery warning on the main screen when dropping to 15% or lower.
    • 1-Minute Screen Timeout & Auto-Wake: Turns off the display backlight (TFT_BL, default GPIO 27) after 60 seconds of inactivity while keeping BLE active in the background, waking automatically on any screen tap (consuming the wake tap so it doesn't trigger a button), incoming message, or PIN prompt.
