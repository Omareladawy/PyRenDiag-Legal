# PyRenDiag Privacy Policy

_Effective date: 2026-12-09_

PyRenDiag is a free, open-source (GNU GPLv3) vehicle diagnostic app supporting standard OBD-II and user-imported diagnostic archives. This policy explains, in plain language, what the app does with your data.

## Summary

**PyRenDiag collects, transmits, and shares zero user data.**

- No analytics, no advertising, no crash-reporting services, and no third-party SDKs.
- No user accounts and no servers operated by the developer.
- The app does not request the `INTERNET` permission and does not send any data over the network.

## Data stored on your device

The following files are created by the app and stay **strictly local on your device**, in the app's private storage:

| Data | Location | Purpose |
|------|----------|---------|
| TX/RX hex communication logs (rotating, capped in size) | `files/logs/` | Troubleshooting adapter communication |
| Pre-clear DTC snapshots (JSON: timestamp, VIN if reported by the vehicle, battery voltage, stored/pending or ECU fault codes; capped to newest 50 files) | `files/backups/` | Safety record saved automatically before fault codes are cleared |
| User-imported diagnostic database archive (optional) | App-private diagnostic archive storage | Local offline ECU definition lookup when imported by the user |
| Cached ECU scan list, pinned parameters, and optional read-only ECU dumps | `files/pyren_work/` | Faster re-opening of detected ECUs and offline dump replay |
| Exported vehicle health reports (PDF) | `files/reports/` | User-initiated report sharing via Android's share sheet |
| App preferences (theme, language, Easy/Pro mode, last paired adapter name/MAC) | `files/preferences.properties` | Remembering your display and session settings locally |

- These files are never uploaded, synced, or shared automatically by PyRenDiag; logs, backups, and PDF health reports are only shared when you explicitly tap Share.
- They are **excluded from Android Auto Backup (cloud backup) and from device-to-device transfer**.
- You can delete logs with **Clear Logs**, remove an imported archive in Extended ECU Diagnostics, or delete all app data by clearing storage or uninstalling the app.

## Permissions

- **Bluetooth "Nearby devices" (`BLUETOOTH_CONNECT`)** is requested solely to communicate with the **paired OBD-II adapter that you select**. On Android 11 and earlier, the legacy `BLUETOOTH` / `BLUETOOTH_ADMIN` permissions are used for the same purpose.
- PyRenDiag does **not** scan for nearby devices and does **not** request Location, contacts, camera, microphone, or storage permissions.

## Vehicle data

Data read from your vehicle (live parameters, fault codes, VIN) is displayed on screen and processed only on your device. The app does not transmit it anywhere.

## Children

The app does not knowingly collect any information from anyone, including children.

## Affiliation

PyRenDiag is an independent open-source tool and is not affiliated with, endorsed by, or sponsored by any vehicle manufacturer or OEM diagnostic tool vendor.

## Changes to this policy

If this policy changes, the updated version will be published in this repository with a new effective date.

## Contact

- Email: [oeladawy@protonmail.com](mailto:oeladawy@protonmail.com)
- GitHub Issues: <https://github.com/Omareladawy/PyRenDiag/issues>
