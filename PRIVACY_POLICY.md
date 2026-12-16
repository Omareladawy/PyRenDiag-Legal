# PyRenDiag Privacy Policy

_Effective date: 2026-12-15_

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
| Multi-vehicle profile registry (profile names, optional linked VINs, optional notes, platform metadata) and per-vehicle cached ECU scan lists, pinned items, and optional read-only offline ECU snapshots | `files/profiles/profiles.json` and `files/profiles/<id>/pyren_work/` | Keeping each vehicle's diagnostic data separate and supporting automatic VIN profile matching and offline replay |
| Shared database-derived ECU definition caches | `files/pyren_cache/` | Faster opening of ECU definitions across vehicle profiles |
| Temporary portable offline ECU dump export archives (`.zip`, capped retention) | `cache/dump_exports/` | User-initiated sharing of portable offline dump backups via Android's share sheet |
| Exported vehicle health reports (PDF) | `files/reports/` | User-initiated report sharing via Android's share sheet |
| App preferences (theme, language, Easy/Pro mode, last paired adapter name/MAC, offline Pro entitlement cache flag) | `files/preferences.properties` | Remembering your display, session, and offline Pro unlock settings locally |

- These files are never uploaded, synced, or shared automatically by PyRenDiag; logs, backups, PDF health reports, and portable `.zip` offline dump backups are only saved (via Android Storage Access Framework or Downloads) or shared when you explicitly tap Save or Share.
- When exporting a portable `.zip` offline ECU dump backup, including the profile's VIN in `manifest.json` metadata is **off by default** (opt-in); raw ECU snapshot responses inside `dumps/` are kept unmodified so offline replay remains accurate.
- They are **excluded from Android Auto Backup (cloud backup) and from device-to-device transfer**.
- You can delete logs with **Clear Logs**, delete individual vehicle profiles, remove an imported archive in Extended ECU Diagnostics, or delete all app data by clearing storage or uninstalling the app.

## User-initiated external handoffs (Ask AI, Web Search & Translate)

- **Ask AI & Web Search:** When you explicitly tap **Ask AI** on a fault card, PyRenDiag prepares a local diagnostic prompt preview with your vehicle's VIN structurally excluded and scrubbed before you choose an action. Nothing is transmitted automatically—text is only passed to an external app via Android's share sheet (`ACTION_SEND`), copied to the system clipboard, or opened as a search URL in your installed web browser (`ACTION_VIEW`) when you tap the corresponding button.
- **Tap-to-Translate:** Optional translation invokes an installed external translator app (or copies text to the clipboard) only when you explicitly tap it.
- Any data you choose to share with a third-party app or browser is governed by that third party's privacy policy.

## Permissions

- **Bluetooth "Nearby devices" (`BLUETOOTH_CONNECT`)** is requested solely to communicate with the **paired OBD-II adapter that you select**. On Android 11 and earlier, the legacy `BLUETOOTH` / `BLUETOOTH_ADMIN` permissions are used for the same purpose.
- **Google Play Billing (`com.android.vending.BILLING`, `android.permission.INTERNET`, and `android.permission.ACCESS_NETWORK_STATE`)** are merged automatically by the bundled Google Play Billing Library solely so Google Play Services can process and restore the optional one-time Pro unlock and transmit technical billing diagnostics and purchase history under Google's Privacy Policy. PyRenDiag's own code makes zero network requests and communicates with no developer servers.
- PyRenDiag does **not** scan for nearby devices and does **not** request Location, contacts, camera, microphone, or storage permissions.

## Vehicle data

Data read from your vehicle (live parameters, fault codes, VIN) is displayed on screen and processed only on your device. PyRenDiag does not transmit vehicle data anywhere unless you explicitly export or share it.

## Children

The app does not knowingly collect any information from anyone, including children.

## Affiliation

PyRenDiag is an independent diagnostic tool and is not affiliated with, endorsed by, or sponsored by any vehicle manufacturer or OEM diagnostic tool vendor.

## Changes to this policy

If this policy changes, the updated version will be published at <https://github.com/Omareladawy/PyRenDiag-Legal/blob/main/PRIVACY_POLICY.md> with a new effective date.

## Contact

- Email: [oeladawy@protonmail.com](mailto:oeladawy@protonmail.com)
- Legal & Privacy Policy: <https://github.com/Omareladawy/PyRenDiag-Legal/blob/main/PRIVACY_POLICY.md>
