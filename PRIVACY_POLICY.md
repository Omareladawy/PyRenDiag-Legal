# PyRenDiag Privacy Policy

_Effective date: 2026-12-16_

PyRenDiag is proprietary vehicle diagnostic software powered by the open-source PyRen3 engine (LGPLv3+) supporting standard OBD-II and user-imported diagnostic archives. This policy explains, in plain language, what the app does with your data.

## Summary

**PyRenDiag itself makes zero network requests, collects zero telemetry, ads, or analytics, and operates no developer servers.**

- No analytics, no advertising, no crash-reporting SDKs, no user accounts, and no developer-operated servers.
- All diagnostic processing happens locally on your device.
- Optional **Google Cloud Auto-Backup** is **OFF by default** and only backs up a sanitized staging archive via Android's built-in Auto Backup system when you explicitly turn it on.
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
| User-imported diagnostic database archive (optional) | App-private diagnostic archive storage (`files/clip_db/`) | Local offline ECU definition lookup when imported by the user |
| Multi-vehicle profile registry (profile names, optional linked VINs, optional notes, platform metadata) and per-vehicle cached ECU scan lists, pinned items, and optional read-only offline ECU snapshots (capped to newest 2 per ECU) | `files/profiles/profiles.json` and `files/profiles/<id>/pyren_work/` | Keeping each vehicle's diagnostic data separate and supporting automatic VIN profile matching and offline replay |
| Shared database-derived ECU definition caches | `files/pyren_cache/` | Faster opening of ECU definitions across vehicle profiles |
| Temporary portable offline ECU dump export archives (`.zip`, capped retention) | `cache/dump_exports/` | User-initiated sharing of portable offline dump backups via Android's share sheet |
| Exported vehicle health reports (PDF) | `files/reports/` | User-initiated report sharing via Android's share sheet |
| App preferences (theme, language, Easy/Pro mode, last paired adapter name/MAC, offline Pro entitlement cache flag, opt-in cloud backup preference) | `files/preferences.properties` | Remembering your display, session, backup consent, and offline Pro unlock settings locally |

- Logs, pre-clear backups, PDF health reports, portable `.zip` offline dump backups, and offline full backups (`.zip`) are only saved (via Android Storage Access Framework or Downloads) or shared when you explicitly tap Save, Export, or Share.
- When exporting a portable `.zip` offline ECU dump backup, including the profile's VIN in `manifest.json` metadata is **off by default** (opt-in); raw ECU snapshot responses inside `dumps/` are kept unmodified so offline replay remains accurate.
- You can delete logs with **Clear Logs**, delete individual vehicle profiles, remove an imported archive in Extended ECU Diagnostics, or delete all app data by clearing storage or uninstalling the app.

## Optional Backup & Restore (Offline `.zip` & Opt-In Android Auto Backup)

- **Default OFF:** Automatic cloud backup is **disabled by default**. When disabled, PyRenDiag backs up **0 bytes** to Google Cloud.
- **Opt-In Google Cloud Auto-Backup:** If you explicitly enable **Google Cloud Auto-Backup** in the Setup Wizard or **Settings → Backup & Restore**, PyRenDiag packages a single sanitized staging archive (`files/cloud_backup/pending_cloud_backup.zip`) containing your UI/diagnostic preferences, vehicle profiles (including any saved VINs you linked to profiles), saved ECU lists, pinned items, and pruned offline ECU dumps (capped to the newest 2 per ECU). Android Auto Backup uploads this staging archive end-to-end encrypted (on devices with lock-screen encryption) to your private Google Account backup storage over Wi-Fi while idle, governed by Google's Privacy Policy.
- **Strictly Excluded from Cloud Backups:** User-imported PyRen3 `.zip` diagnostic database archives (`clip_db/`), regenerable definition caches (`pyren_cache/`), raw TX/RX hex logs (`logs/`), pre-clear fault JSON backups (`backups/`), exported PDF reports (`reports/`), your offline Pro entitlement cache flag, onboarding status, cloud-backup consent preference, and device-specific paired Bluetooth adapter MAC/name are **never** included in Google Cloud backups.
- **Explicit Post-Setup Selective Restore:** On reinstall, Android restores only the staging archive without silently overwriting your app state. After you finish or skip the Setup Wizard, PyRenDiag asks whether you want to **Restore…** (with checkboxes so you can choose to restore only vehicle profiles & dumps, settings, or both), defer for **Later**, or **Discard** the pending cloud snapshot.
- **Offline Full Backup (`.zip`):** Regardless of the cloud backup toggle, you can manually export and selectively restore a local `.zip` backup via Android's Storage Access Framework at any time (with optional checkboxes for pre-clear fault backups and TX/RX hex logs).

## User-initiated external handoffs (Ask AI, Web Search & Translate)

- **Ask AI & Web Search:** When you explicitly tap **Ask AI** on a fault card, PyRenDiag prepares a local diagnostic prompt preview with your vehicle's VIN structurally excluded and scrubbed before you choose an action. Nothing is transmitted automatically—text is only passed to an external app via Android's share sheet (`ACTION_SEND`), copied to the system clipboard, or opened as a search URL in your installed web browser (`ACTION_VIEW`) when you tap the corresponding button.
- **Tap-to-Translate:** Optional translation invokes an installed external translator app (or copies text to the clipboard) only when you explicitly tap it.
- Any data you choose to share with a third-party app or browser is governed by that third party's privacy policy.

## Permissions

- **Bluetooth "Nearby devices" (`BLUETOOTH_CONNECT`)** is requested solely to communicate with the **paired OBD-II adapter that you select**. On Android 11 and earlier, the legacy `BLUETOOTH` / `BLUETOOTH_ADMIN` permissions are used for the same purpose.
- **Google Play Billing (`com.android.vending.BILLING`, `android.permission.INTERNET`, and `android.permission.ACCESS_NETWORK_STATE`)** are merged automatically by the bundled Google Play Billing Library solely so Google Play Services can process and restore the optional one-time Pro unlock and transmit technical billing diagnostics and purchase history under Google's Privacy Policy. PyRenDiag's own code makes zero network requests and communicates with no developer servers.
- PyRenDiag does **not** scan for nearby devices and does **not** request Location, contacts, camera, microphone, or storage permissions.

## Vehicle data

Data read from your vehicle (live parameters, fault codes, VIN) is displayed on screen and processed only on your device. PyRenDiag does not transmit vehicle data anywhere unless you explicitly export, share, or enable Android's opt-in Auto Backup for your own Google Account.

## Children

The app does not knowingly collect any information from anyone, including children.

## Affiliation

PyRenDiag is an independent diagnostic tool and is not affiliated with, endorsed by, or sponsored by any vehicle manufacturer or OEM diagnostic tool vendor.

## Changes to this policy

If this policy changes, the updated version will be published at <https://github.com/Omareladawy/PyRenDiag-Legal/blob/main/PRIVACY_POLICY.md> with a new effective date.

## Contact

- Email: [oeladawy@protonmail.com](mailto:oeladawy@protonmail.com)
- Legal & Privacy Policy: <https://github.com/Omareladawy/PyRenDiag-Legal/blob/main/PRIVACY_POLICY.md>
