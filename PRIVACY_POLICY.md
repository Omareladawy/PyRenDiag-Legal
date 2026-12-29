# PyRenDiag Privacy Policy

_Effective date: 2026-12-26_

PyRenDiag is proprietary vehicle diagnostic software powered by the open-source PyRen3 engine (LGPLv3+) supporting standard OBD-II and user-imported diagnostic archives. This policy explains, in plain language, what the app does with your data.

## Summary

**PyRenDiag itself makes zero internet or developer-server requests, collects zero telemetry, ads, or analytics, and operates no developer servers.**

- No analytics, no advertising, no crash-reporting SDKs, no user accounts, and no developer-operated servers.
- All diagnostic processing happens locally on your device. Local network traffic is used strictly to communicate directly with a user-selected Wi-Fi OBD-II adapter on your local Wi-Fi network (for example `192.168.0.10:35000`).
- Optional **Google Cloud Auto-Backup** is **OFF by default** and only backs up a sanitized staging archive via Android's built-in Auto Backup system when you explicitly turn it on.
- Optional one-time **Pro** lifetime unlocks are processed exclusively by **Google Play Billing**, and optional Google Play rating prompts use **Google Play In-App Review** (`com.google.android.play:review`). PyRenDiag receives only local purchase entitlement status from Google Play Services and never accesses payment card details, billing credentials, or your Play Store review content.

## Optional Google Play Services (In-App Purchase & In-App Review)

- **Google Play Billing (`com.android.billingclient:billing-ktx`):** PyRenDiag offers an optional one-time lifetime **Pro** unlock (`pyrendiag_pro_lifetime`) handled entirely by **Google Play Billing**. Google Play Services and the bundled Google Play Billing Library handle payment processing, receipts, restore requests, **purchase history**, and **technical billing diagnostics** under Google's own privacy policy and terms of service. PyRenDiag itself makes zero cloud or developer-server requests; it only reads the local entitlement state returned by Google Play Billing and stores a simple boolean flag (`pro_entitlement_cached`) in local private preferences so unlocked Pro tools continue working offline in garages without cellular reception. When Google Play Billing is reachable, PyRenDiag re-verifies ownership automatically. PyRenDiag never receives, sees, or stores your payment card details, billing address, or financial credentials.
- **Google Play In-App Review (`com.google.android.play:review`):** After qualifying completed real diagnostic sessions or PDF health report exports (subject to a cooldown window and never in Demo Mode or during errors), PyRenDiag may invoke the standard **Google Play In-App Review** API so you can optionally rate the app without leaving it. You can also open the Play Store listing manually via **Settings → Rate PyRenDiag on Google Play**. Google Play Services handles the review interface and submission under Google's Privacy Policy; PyRenDiag never receives your rating, review text, or Google account identity.

## Data stored on your device

The following files are created by the app and stay **strictly local on your device**, in the app's private storage:

| Data | Location | Purpose |
|------|----------|---------|
| TX/RX hex communication logs (rotating, capped in size) | `files/logs/` | Troubleshooting adapter communication |
| Pre-clear DTC snapshots (`dtc_backup_*.json`, capped to newest 50 files) and pre-write service reset / safe configuration snapshots (`write_backup_*.json`, capped to newest 50 files: timestamp, ECU info, authorized frames, before/after readback values, voltage, adapter tier, outcome) | `files/backups/` | Safety record saved automatically before clearing fault codes or executing guarded service resets / safe configurations |
| User-imported diagnostic database archive (optional) | App-private diagnostic archive storage (`files/clip_db/`) | Local offline ECU definition lookup when imported by the user |
| Multi-vehicle profile registry (profile names, optional linked VINs, optional notes, platform metadata) and per-vehicle cached ECU scan lists, pinned items, and optional read-only offline ECU snapshots (capped to newest 2 per ECU) | `files/profiles/profiles.json` and `files/profiles/<id>/pyren_work/` | Keeping each vehicle's diagnostic data separate and supporting automatic VIN profile matching and offline replay |
| Shared database-derived ECU definition caches | `files/pyren_cache/` | Faster opening of ECU definitions across vehicle profiles |
| Temporary portable offline ECU dump export archives (`.zip`, capped retention) | `cache/dump_exports/` | User-initiated sharing of portable offline dump backups via Android's share sheet |
| Exported vehicle health reports (PDF) | `files/reports/` | User-initiated report sharing via Android's share sheet |
| App preferences (theme, language, Easy/Pro mode, last paired Bluetooth Classic and BLE adapter name/address, Wi-Fi adapter IP/port, USB serial baud-rate preference, offline Pro entitlement cache flag, opt-in cloud backup preference, service-write opt-in, and local non-identifying in-app review cooldown counters) | `files/preferences.properties` | Remembering your display, session, backup consent, review cooldown, and offline Pro unlock settings locally |

- Logs, pre-clear backups, PDF health reports, portable `.zip` offline dump backups, and offline full backups (`.zip`) are only saved (via Android Storage Access Framework or Downloads) or shared when you explicitly tap Save, Export, or Share.
- When exporting a portable `.zip` offline ECU dump backup, including the profile's VIN in `manifest.json` metadata is **off by default** (opt-in); raw ECU snapshot responses inside `dumps/` are kept unmodified so offline replay remains accurate.
- You can delete logs with **Clear Logs**, delete individual vehicle profiles, remove an imported archive in Extended ECU Diagnostics, or delete all app data by clearing storage or uninstalling the app.

## Optional Backup & Restore (Offline `.zip` & Opt-In Android Auto Backup)

- **Default OFF:** Automatic cloud backup is **disabled by default**. When disabled, PyRenDiag backs up **0 bytes** to Google Cloud.
- **Opt-In Google Cloud Auto-Backup:** If you explicitly enable **Google Cloud Auto-Backup** in the Setup Wizard or **Settings → Backup & Restore**, PyRenDiag packages a single sanitized staging archive (`files/cloud_backup/pending_cloud_backup.zip`) containing your UI/diagnostic preferences, vehicle profiles (including any saved VINs you linked to profiles), saved ECU lists, pinned items, and pruned offline ECU dumps (capped to the newest 2 per ECU). Android Auto Backup uploads this staging archive end-to-end encrypted (on devices with lock-screen encryption) to your private Google Account backup storage over Wi-Fi while idle, governed by Google's Privacy Policy.
- **Strictly Excluded from All Backups (Offline & Cloud):** User-imported PyRen3 `.zip` diagnostic database archives (`clip_db/`), regenerable definition caches (`pyren_cache/`), and exported PDF reports (`reports/`) are never backed up. Within `preferences.properties`, the following device-local keys (`ALWAYS_STRIPPED_PREF_KEYS`) are always stripped from **both** offline `.zip` and Google Cloud backups: `pro_entitlement_cached`, `has_completed_onboarding` (and legacy `onboarding_completed`), `google_cloud_auto_backup_enabled`, `allow_service_writes`, `completed_real_scans_count`, `completed_real_pdf_exports_count`, and `last_review_prompt_epoch_ms`.
- **Additional Exclusions for Optional Google Cloud Auto-Backup:** Raw TX/RX hex logs (`logs/`), pre-clear fault and pre-write service/config JSON backups (`backups/`), and the following device-specific adapter/hardware preference keys (`CLOUD_ONLY_STRIPPED_PREF_KEYS`) are **never** included in Google Cloud backups: `last_adapter_address`, `last_adapter_name`, `last_ble_address`, `last_ble_name` (and legacy `last_bluetooth_mac`), and `adapter_atrv_health`.
- **Explicit Post-Setup Selective Restore:** On reinstall, Android restores only the staging archive without silently overwriting your app state. After you finish or skip the Setup Wizard, PyRenDiag asks whether you want to **Restore…** (with checkboxes so you can choose to restore only vehicle profiles & dumps, settings, or both), defer for **Later**, or **Discard** the pending cloud snapshot.
- **Offline Full Backup (`.zip`):** Regardless of the cloud backup toggle, you can manually export and selectively restore a local `.zip` backup via Android's Storage Access Framework at any time (with optional checkboxes for pre-clear fault backups and TX/RX hex logs).

## User-initiated external handoffs (Ask AI, Web Search, Translate & Report a Problem)

- **Ask AI & Web Search:** When you explicitly tap **Ask AI** on a fault card, PyRenDiag prepares a local diagnostic prompt preview with your vehicle's VIN structurally excluded and scrubbed before you choose an action. Nothing is transmitted automatically—text is only passed to an external app via Android's share sheet (`ACTION_SEND`), copied to the system clipboard, or opened as a search URL in your installed web browser (`ACTION_VIEW`) when you tap the corresponding button.
- **Tap-to-Translate:** Optional translation invokes an installed external translator app (or copies text to the clipboard) only when you explicitly tap it.
- **Report a Problem:** When you open **Settings → Report a Problem**, PyRenDiag prepares a local VIN-scrubbed diagnostic summary (with optional opt-in attachment of rotating TX/RX hex logs as a `.zip`, **off by default**) and hands it off strictly through your chosen email/share app or the system clipboard with zero background network calls.
- Any data you choose to share with a third-party app or browser is governed by that third party's privacy policy.

## Permissions

- **Bluetooth Classic "Nearby devices" (`BLUETOOTH_CONNECT`)** is requested solely to communicate with the **paired Classic OBD-II adapter that you select**. On Android 11 and earlier, the legacy `BLUETOOTH` / `BLUETOOTH_ADMIN` permissions are used for the same purpose.
- **Bluetooth Low Energy (BLE) Adapter Discovery & Connection (`BLUETOOTH_SCAN` with `neverForLocation` / `CompanionDeviceManager`):**
  - On **Android 12–17 (API 31–37)**, PyRenDiag requests `BLUETOOTH_SCAN` declared with the Android `neverForLocation` flag (alongside `BLUETOOTH_CONNECT`) strictly when you initiate a scan on the BLE connection tab to discover and connect to nearby BLE OBD-II adapters. PyRenDiag never derives, infers, or collects physical location from Bluetooth scan results.
  - On **Android 8–11 (API 26–30)**, PyRenDiag uses Android's built-in system **`CompanionDeviceManager`** chooser (alongside legacy `BLUETOOTH` / `BLUETOOTH_ADMIN`) so you can select a BLE OBD-II adapter without granting any Location permission.
- **Local Wi-Fi Adapter Access (`INTERNET`, `ACCESS_NETWORK_STATE`, and Android 17+ `ACCESS_LOCAL_NETWORK`)** is used to bind directly to your active local Wi-Fi network and open a local TCP socket to the **Wi-Fi OBD-II adapter IP and port that you configure** (default `192.168.0.10:35000`), even when the adapter’s Wi-Fi access point has no internet connection. PyRenDiag never reads Wi-Fi SSIDs, never scans nearby Wi-Fi networks, and never communicates with developer servers.
- **USB OTG Serial Access (Android USB Host API)** is used strictly when you explicitly connect a supported USB-to-serial OBD-II cable (FTDI, CH34x, CP210x, PL2303, or CDC-ACM) and grant per-device USB permission via Android's system dialog. PyRenDiag never registers automatic background USB launch triggers.
- **Google Play Billing & Google Play In-App Review (`com.android.vending.BILLING`, `INTERNET`, and `ACCESS_NETWORK_STATE`)** are used by Google Play Services, the bundled Google Play Billing Library, and the bundled Google Play In-App Review Library solely to process/restore the optional one-time Pro unlock (including purchase history and technical billing diagnostics) and present optional Play Store rating prompts under Google's Privacy Policy.
- **Zero Location & Zero Unrelated Permissions:** PyRenDiag does **not** request `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, contacts, camera, microphone, or storage permissions, and never collects or infers physical location. Nearby BLE discovery runs only when you explicitly initiate a scan on the BLE tab.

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
