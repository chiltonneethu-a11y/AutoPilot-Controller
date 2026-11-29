# AutoPilot — Windows 11 iPhone companion

AutoPilot is a small, open-source Windows 11 desktop wrapper around documented
`pymobiledevice3` commands. It can discover the approved USB-connected iPhone,
request app launches by bundle ID, and start the upstream browser-based live
screen viewer on iOS 27+.

## Important limitations

- Live screen video + mouse/keyboard control requires **iOS 27 or later**.
- The iPhone must be unlocked, trusted, and have Developer Mode enabled.
- The DeveloperDiskImage / developer services must be available. The first
  setup may need an internet connection to prepare the developer image.
- Windows 11 is supported by `pymobiledevice3`; Apple USB device drivers are
  still required.
- AutoPilot does **not** unlock the phone, save passcodes, bypass the lock
  screen, or defeat app restrictions. Unlock the phone yourself.
- App launch requests may fail if iOS denies developer-service access or the
  bundle ID is wrong. AutoPilot reports the actual command result.
- This is source code, not a signed installer. It has not been tested against
  your physical phone.

## Requirements

1. Windows 11 x64.
2. Python 3.11+ (Python 3.13 is a good choice for current pymobiledevice3).
3. Apple Devices app or desktop iTunes with Apple Mobile Device USB support.
4. A data-capable USB cable.
5. iOS 27+, Trust This Computer accepted, and Developer Mode enabled.
6. Chrome or Edge for the browser viewer (WebCodecs/HEVC support required).

## Install

1. Extract the ZIP to a normal writable folder.
2. Install Apple Devices from Microsoft Store, or install desktop iTunes so the
   Apple Mobile Device drivers are present.
3. Connect the iPhone, unlock it, and tap **Trust This Computer**.
4. On the iPhone, enable **Settings → Privacy & Security → Developer Mode**.
   Follow the restart/confirmation prompt on the phone.
5. Open PowerShell in the extracted `AutoPilot-Windows11` folder:

   ```powershell
   py -3 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

6. Find your iPhone UDID:

   ```powershell
   python -m pymobiledevice3 usbmux list
   ```

7. Edit `config.json` and replace `PASTE_YOUR_IPHONE_UDID_HERE` with the
   approved iPhone's exact identifier. Do not add other devices.
8. Run:

   ```powershell
   python main.py
   ```

## Using AutoPilot

- The status line monitors the approved UDID only.
- **Open live screen & control** starts `pymobiledevice3 ... display serve-web`
  and opens `http://127.0.0.1:8080/` in your browser.
- In the viewer, click/drag to tap/swipe and type into focused fields using the
  keyboard. Viewer shortcuts are documented in the upstream guide.
- Choose an app in the list and press **Launch**, or enter a bundle ID.
- AutoPilot asks for confirmation before launching an app or starting the
  viewer.
- Stop the viewer from AutoPilot or close its process.

## App bundle IDs

The sample config includes common bundle IDs. They are examples; app names and
bundle IDs can change. Use the upstream `pymobiledevice3 apps list` command to
inspect installed apps if supported by your device.

## Troubleshooting

- If no device appears, unlock the phone, reconnect the cable, accept Trust,
  and check Apple Mobile Device Service / Apple USB drivers.
- If the developer command fails, check Developer Mode and developer image
  readiness. Read the upstream `pymobiledevice3` installation and screen
  mirroring guides.
- If the viewer page is blank or refuses to start, verify iOS 27+, supported
  browser video decoding, and that no foreground app is using the camera or
  microphone.
- If app launching fails, confirm the bundle ID and read the displayed error.

## Privacy and safety

All viewer traffic is bound to the local loopback address by the upstream
default. Do not expose the viewer to your network. AutoPilot does not log
passcodes or other secrets, and it never tries to unlock the phone.
