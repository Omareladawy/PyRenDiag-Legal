# PyRenDiag Privacy Policy

_Effective date: 2026-12-11_

PyRenDiag is proprietary vehicle diagnostic software powered by the open-source PyRen3 engine (LGPLv3+) supporting standard OBD-II and user-imported diagnostic archives. This policy explains, in plain language, what the app does with your data.

## Summary

**PyRenDiag itself makes zero network requests, collects zero telemetry, ads, or analytics, and operates no developer servers.**

- No analytics, no advertising, no crash-reporting SDKs, no user accounts, and no developer-operated servers.
- All diagnostic processing happens locally on your device.
- Optional one-time **Pro** lifetime unlocks are processed exclusively by **Google Play Billing**; PyRenDiag receives only local purchase entitlement status from Google Play Services and never accesses payment card details or billing credentials.

## Optional In-App Purchase (Google Play Billing)

- PyRenDiag offers an optional one-time lifetime **Pro** unlock (`pyrendiag_pro_lifetime`) handled entirely by **Google Play Billing**.
- Google Play Services and the bundled Google Play Billing Library handle payment processing, receipts, restore requests, **purchase history**, and **technical billing diagnostics** under Google's own privacy policy and terms of service.
- PyRenDiag itself makes zero network requests; it only reads the local entitlement state returned by Google Play Billing and stores a simple boolean flag (`pro_entitlement_cached`) in local private preferences so unlocked Pro tools continue working offline in garages without cellular reception. When Google Play Billing is reachable, PyRenDiag re-verifies ownership automatically.
- PyRenDiag never receives, sees, or stores your payment card details, billing address, or financial credentials.

## Data stored on your device

The following files are created by the app and stay **strictly local on your device**, in the app's private storage:

| Data | Location | Purpose |
|------|----------|---------|
| TX/RX hex communication logs (rotating, capped in size) | `files/logs/` | Troubleshooting adapter communication |
| Pre-clear DTC snapshots (JSON: timestamp, VIN if reported by the vehicle, battery voltage, stored/pending or ECU fault codes; capped to newest 50 files) | `files/backups/` | Safety record saved automatically before fault codes are cleared |
| User-imported diagnostic database archive (optional) | App-private diagnostic archive storage | Local offline ECU definition lookup when imported by the user |
| Cached ECU scan list, pinned parameters, and optional read-only ECU dumps | `files/pyren_work/` | Faster re-opening of detected ECUs and offline dump replay |
| Exported vehicle health reports (PDF) | `files/reports/` | User-initiated report sharing via Android's share sheet |
| App preferences (theme, language, Easy/Pro mode, last paired adapter name/MAC, offline Pro entitlement cache flag) | `files/preferences.properties` | Remembering your display, session, and offline Pro unlock settings locally |

- These files are never uploaded, synced, or shared automatically by PyRenDiag; logs, backups, and PDF health reports are only shared when you explicitly tap Share or Save.
- They are **excluded from Android Auto Backup (cloud backup) and from device-to-device transfer**.
- You can delete logs with **Clear Logs**, remove an imported archive in Extended ECU Diagnostics, or delete all app data by clearing storage or uninstalling the app.

## Permissions

- **Bluetooth "Nearby devices" (`BLUETOOTH_CONNECT`)** is requested solely to communicate with the **paired OBD-II adapter that you select**. On Android 11 and earlier, the legacy `BLUETOOTH` / `BLUETOOTH_ADMIN` permissions are used for the same purpose.
- **Google Play Billing (`com.android.vending.BILLING`, `android.permission.INTERNET`, and `android.permission.ACCESS_NETWORK_STATE`)** are merged automatically by the bundled Google Play Billing Library solely so Google Play Services can process and restore the optional one-time Pro unlock and transmit technical billing diagnostics and purchase history under Google's Privacy Policy. PyRenDiag's own code makes zero network requests and communicates with no developer servers.
- PyRenDiag does **not** scan for nearby devices and does **not** request Location, contacts, camera, microphone, or storage permissions.

## Vehicle data

Data read from your vehicle (live parameters, fault codes, VIN) is displayed on screen and processed only on your device. PyRenDiag does not transmit vehicle data anywhere.

## Children

The app does not knowingly collect any information from anyone, including children.

## Affiliation

PyRenDiag is an independent diagnostic tool and is not affiliated with, endorsed by, or sponsored by any vehicle manufacturer or OEM diagnostic tool vendor.

## Changes to this policy

If this policy changes, the updated version will be published at <https://github.com/Omareladawy/PyRenDiag-Legal/blob/main/PRIVACY_POLICY.md> with a new effective date.

## Contact

- Email: [oeladawy@protonmail.com](mailto:oeladawy@protonmail.com)
- Legal & Privacy Policy: <https://github.com/Omareladawy/PyRenDiag-Legal/blob/main/PRIVACY_POLICY.md>
