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
