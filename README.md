# Camera Bluetooth GPS Menu Guide (Sony Alpha · Canon EOS R · Nikon Z)

An open, verified reference of **exact official camera menu paths** for real-time Bluetooth GPS geotagging across **46 Sony, Canon, and Nikon mirrorless cameras** in **10 languages**.

Every menu string in this repository and in [`data/official-menus.json`](data/official-menus.json) is verified directly against official manufacturer documentation ([Sony Help Guide](https://helpguide.sony.net/), [Canon Online Manuals](https://cam.start.canon/), [Nikon Online Manuals](https://onlinemanual.nikonimglib.com/)).

- **Full searchable web guide (10 languages):** [https://shutterpin.app/en/cameras/](https://shutterpin.app/en/cameras/)
- **Machine-readable datasets:** [`data/cameras.json`](data/cameras.json) · [`data/official-menus.json`](data/official-menus.json)
- **Troubleshooting checklist:** [https://shutterpin.app/en/troubleshooting/](https://shutterpin.app/en/troubleshooting/)
- **Last verified:** 2026-12-26

---

## Why Bluetooth Camera Geotagging Breaks (The 4 Most Common Traps)

1. **Sony menu split across 3 generations:**
   - **α7 IV, α7R V, α7 V, α6700, α9 III, FX3, FX30, ZV-E10 II, ZV-E1, α1:** `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]`
   - **α7C II, α7CR:** `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` *(compact bodies move smartphone connection under PC Remote!)*
   - **α7 III, α7C, α7R IV, α7R III, α6600, α6400, α6100, ZV-E10:** `MENU → (Network) → [Bluetooth Settings] → [Pairing]` **AND** you must explicitly turn on `[Location Info. Link Set.] → [Location Info. Link] → [On]`.
   - On Sony bodies, leaving `[Bluetooth Rmt Ctrl]` **On** blocks Bluetooth location linking — set it to **Off**.
2. **Canon EOS R connects via Bluetooth but writes blank EXIF:**
   - Pairing via `[Connect to smartphone(tablet)]` alone does **not** record GPS coordinates. You must also enable `MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]`.
   - On **EOS R5 Mark II** and **EOS R1**, there is an extra `[Camera Connect]` step before `[Add a device to connect to]`.
   - Canon cameras keep only **one** Bluetooth smartphone paired at a time.
3. **Nikon Z Setup menu vs. Network menu & ML-L7 trap:**
   - **Z8, Z9, Z6III, Zf, Z50 II, Z5 II** place pairing in the **Network menu**.
   - **Z6 II, Z7 II, Z6, Z7, Z5, Z30, Z50, Zfc** have **no Network menu** — pairing lives in the **Setup menu (wrench icon)**.
   - Always start from `[Connect to smart device]`, never `[Wireless remote (ML-L7) options]` (which does not accept GPS data), and keep `[Airplane mode]` **Off**.
4. **Pairing from phone OS Bluetooth settings first:**
   - Always initiate pairing from inside your camera geotagging app while the camera's pairing screen stays open, and close competing manufacturer apps so they don't hold the BLE connection.

---

## Verified Camera Matrix (46 Models)

### Sony (21 models)

| Model (Common Search Names) | GPS Type | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|---|
| [Sony α7 IV (ILCE-7M4)](https://shutterpin.app/en/cameras/sony-a7-iv/) (Sony A7 IV, A7IV, A7M4) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7C II (ILCE-7CM2)](https://shutterpin.app/en/cameras/sony-a7c-ii/) (Sony A7C II, A7C2, A7CII) | Bluetooth GPS | `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7CR (ILCE-7CR)](https://shutterpin.app/en/cameras/sony-a7cr/) (Sony A7CR, Alpha 7CR) | Bluetooth GPS | `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7R V (ILCE-7RM5)](https://shutterpin.app/en/cameras/sony-a7r-v/) (Sony A7R V, A7RV, A7R5) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7 V (ILCE-7M5)](https://shutterpin.app/en/cameras/sony-a7-v/) (Sony A7 V, A7V, A7M5) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α6700 (ILCE-6700)](https://shutterpin.app/en/cameras/sony-a6700/) (Sony A6700, Alpha 6700) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony ZV-E10 II (ZV-E10M2)](https://shutterpin.app/en/cameras/sony-zv-e10-ii/) (Sony ZV-E10 Mark II, ZVE10 II, ZVE10M2) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony ZV-E1](https://shutterpin.app/en/cameras/sony-zv-e1/) (Sony ZVE1) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α1 (ILCE-1)](https://shutterpin.app/en/cameras/sony-a1/) (Sony A1, Alpha 1) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α1 II (ILCE-1M2)](https://shutterpin.app/en/cameras/sony-a1-ii/) (Sony A1 II, A1M2, Alpha 1 II) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α9 III (ILCE-9M3)](https://shutterpin.app/en/cameras/sony-a9-iii/) (Sony A9 III, A9III, A9M3) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony FX3 (ILME-FX3)](https://shutterpin.app/en/cameras/sony-fx3/) (Sony FX3) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony FX30 (ILME-FX30)](https://shutterpin.app/en/cameras/sony-fx30/) (Sony FX30) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7 III (ILCE-7M3)](https://shutterpin.app/en/cameras/sony-a7-iii/) (Sony A7 III, A7III, A7M3) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7C (ILCE-7C)](https://shutterpin.app/en/cameras/sony-a7c/) (Sony A7C, Alpha 7C) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7R IV (ILCE-7RM4)](https://shutterpin.app/en/cameras/sony-a7r-iv/) (Sony A7R IV, A7RIV, A7R4) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7R III (ILCE-7RM3)](https://shutterpin.app/en/cameras/sony-a7r-iii/) (Sony A7R III, A7RIII, A7R3) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α6600 (ILCE-6600)](https://shutterpin.app/en/cameras/sony-a6600/) (Sony A6600, Alpha 6600) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α6400 (ILCE-6400)](https://shutterpin.app/en/cameras/sony-a6400/) (Sony A6400, Alpha 6400) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α6100 (ILCE-6100)](https://shutterpin.app/en/cameras/sony-a6100/) (Sony A6100, Alpha 6100) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony ZV-E10](https://shutterpin.app/en/cameras/sony-zv-e10/) (Sony ZVE10) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |

### Canon (11 models)

| Model (Common Search Names) | GPS Type | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|---|
| [Canon EOS R6 Mark III](https://shutterpin.app/en/cameras/canon-eos-r6-mark-iii/) (Canon R6 Mark III, R6 Mark 3, R6 III) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R6 Mark II](https://shutterpin.app/en/cameras/canon-eos-r6-mark-ii/) (Canon R6 Mark II, R6 Mark 2, R6 II) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R5 Mark II](https://shutterpin.app/en/cameras/canon-eos-r5-mark-ii/) (Canon R5 Mark II, R5 Mark 2, R5 II) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Camera Connect] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | [Camera Connect] step + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R1](https://shutterpin.app/en/cameras/canon-eos-r1/) (Canon R1) | Built-in GNSS + BLE | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Camera Connect] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | [Camera Connect] step + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R5](https://shutterpin.app/en/cameras/canon-eos-r5/) (Canon R5) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R6](https://shutterpin.app/en/cameras/canon-eos-r6/) (Canon R6) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R8](https://shutterpin.app/en/cameras/canon-eos-r8/) (Canon R8) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS RP](https://shutterpin.app/en/cameras/canon-eos-rp/) (Canon RP) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R7](https://shutterpin.app/en/cameras/canon-eos-r7/) (Canon R7) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R10](https://shutterpin.app/en/cameras/canon-eos-r10/) (Canon R10) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R50](https://shutterpin.app/en/cameras/canon-eos-r50/) (Canon R50) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |

### Nikon (14 models)

| Model (Common Search Names) | GPS Type | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|---|
| [Nikon Z8](https://shutterpin.app/en/cameras/nikon-z8/) (Nikon Z 8) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z9](https://shutterpin.app/en/cameras/nikon-z9/) (Nikon Z 9) | Built-in GNSS + BLE | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z6III](https://shutterpin.app/en/cameras/nikon-z6iii/) (Nikon Z6 III, Z6 3, Z6M3) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Zf](https://shutterpin.app/en/cameras/nikon-zf/) (Nikon Z f) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z50 II](https://shutterpin.app/en/cameras/nikon-z50-ii/) (Nikon Z50II, Z50 2) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z5 II](https://shutterpin.app/en/cameras/nikon-z5-ii/) (Nikon Z5II, Z5 2) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z6 II](https://shutterpin.app/en/cameras/nikon-z6-ii/) (Nikon Z6II, Z6 2) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z7 II](https://shutterpin.app/en/cameras/nikon-z7-ii/) (Nikon Z7II, Z7 2) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z6](https://shutterpin.app/en/cameras/nikon-z6/) (Nikon Z 6) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z7](https://shutterpin.app/en/cameras/nikon-z7/) (Nikon Z 7) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z5](https://shutterpin.app/en/cameras/nikon-z5/) (Nikon Z 5) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z30](https://shutterpin.app/en/cameras/nikon-z30/) (Nikon Z 30) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z50](https://shutterpin.app/en/cameras/nikon-z50/) (Nikon Z 50) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Zfc](https://shutterpin.app/en/cameras/nikon-zfc/) (Nikon Z fc) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |

---

## Official Menu Guides in 11 Languages

| Language | Markdown Reference | Brand Hub (Sony) | Camera Hub | Built-In GPS Guide |
|---|---|---|---|---|
| English (`en`) | [docs/en.md](docs/en.md) | [https://shutterpin.app/en/sony-gps/](https://shutterpin.app/en/sony-gps/) | [https://shutterpin.app/en/cameras/](https://shutterpin.app/en/cameras/) | [https://shutterpin.app/en/which-cameras-have-gps/](https://shutterpin.app/en/which-cameras-have-gps/) |
| 한국어 (`ko`) | [docs/ko.md](docs/ko.md) | [https://shutterpin.app/ko/sony-gps/](https://shutterpin.app/ko/sony-gps/) | [https://shutterpin.app/ko/cameras/](https://shutterpin.app/ko/cameras/) | [https://shutterpin.app/ko/which-cameras-have-gps/](https://shutterpin.app/ko/which-cameras-have-gps/) |
| 日本語 (`ja`) | [docs/ja.md](docs/ja.md) | [https://shutterpin.app/ja/sony-gps/](https://shutterpin.app/ja/sony-gps/) | [https://shutterpin.app/ja/cameras/](https://shutterpin.app/ja/cameras/) | [https://shutterpin.app/ja/which-cameras-have-gps/](https://shutterpin.app/ja/which-cameras-have-gps/) |
| Deutsch (`de`) | [docs/de.md](docs/de.md) | [https://shutterpin.app/de/sony-gps/](https://shutterpin.app/de/sony-gps/) | [https://shutterpin.app/de/cameras/](https://shutterpin.app/de/cameras/) | [https://shutterpin.app/de/which-cameras-have-gps/](https://shutterpin.app/de/which-cameras-have-gps/) |
| Français (`fr`) | [docs/fr.md](docs/fr.md) | [https://shutterpin.app/fr/sony-gps/](https://shutterpin.app/fr/sony-gps/) | [https://shutterpin.app/fr/cameras/](https://shutterpin.app/fr/cameras/) | [https://shutterpin.app/fr/which-cameras-have-gps/](https://shutterpin.app/fr/which-cameras-have-gps/) |
| Español (`es`) | [docs/es.md](docs/es.md) | [https://shutterpin.app/es/sony-gps/](https://shutterpin.app/es/sony-gps/) | [https://shutterpin.app/es/cameras/](https://shutterpin.app/es/cameras/) | [https://shutterpin.app/es/which-cameras-have-gps/](https://shutterpin.app/es/which-cameras-have-gps/) |
| Italiano (`it`) | [docs/it.md](docs/it.md) | [https://shutterpin.app/it/sony-gps/](https://shutterpin.app/it/sony-gps/) | [https://shutterpin.app/it/cameras/](https://shutterpin.app/it/cameras/) | [https://shutterpin.app/it/which-cameras-have-gps/](https://shutterpin.app/it/which-cameras-have-gps/) |
| Português (`pt-BR`) | [docs/pt.md](docs/pt.md) | [https://shutterpin.app/pt/sony-gps/](https://shutterpin.app/pt/sony-gps/) | [https://shutterpin.app/pt/cameras/](https://shutterpin.app/pt/cameras/) | [https://shutterpin.app/pt/which-cameras-have-gps/](https://shutterpin.app/pt/which-cameras-have-gps/) |
| 简体中文 (`zh-Hans`) | [docs/zh-hans.md](docs/zh-hans.md) | [https://shutterpin.app/zh-hans/sony-gps/](https://shutterpin.app/zh-hans/sony-gps/) | [https://shutterpin.app/zh-hans/cameras/](https://shutterpin.app/zh-hans/cameras/) | [https://shutterpin.app/zh-hans/which-cameras-have-gps/](https://shutterpin.app/zh-hans/which-cameras-have-gps/) |
| 繁體中文 (`zh-Hant`) | [docs/zh-hant.md](docs/zh-hant.md) | [https://shutterpin.app/zh-hant/sony-gps/](https://shutterpin.app/zh-hant/sony-gps/) | [https://shutterpin.app/zh-hant/cameras/](https://shutterpin.app/zh-hant/cameras/) | [https://shutterpin.app/zh-hant/which-cameras-have-gps/](https://shutterpin.app/zh-hant/which-cameras-have-gps/) |
| Русский (`ru`) | [docs/ru.md](docs/ru.md) | [https://shutterpin.app/ru/sony-gps/](https://shutterpin.app/ru/sony-gps/) | [https://shutterpin.app/ru/](https://shutterpin.app/ru/) | [https://shutterpin.app/ru/which-cameras-have-gps/](https://shutterpin.app/ru/which-cameras-have-gps/) |

---

## Companion Apps, Brand Hubs & Workflow Comparisons

Manufacturer apps (Sony Creators' App, Sony Imaging Edge Mobile, Canon Camera Connect, Nikon SnapBridge) are free and remain essential for firmware updates and full remote Live View. If you want a focused Bluetooth GPS workflow across brands — or need a replacement now that **Geotag Photos Pro** is winding down — see our objective guides & comparisons:

- [Sony Camera GPS App & Setup Hub (A7 IV / A7M4 / A7C II / A6700 / A7 III)](https://shutterpin.app/en/sony-gps/)
- [Canon EOS R Camera GPS Hub (No GP-E2 Module Required)](https://shutterpin.app/en/canon-gps/)
- [Nikon Z Camera GPS Hub & SnapBridge Alternative](https://shutterpin.app/en/nikon-gps/)
- [Which Sony, Canon & Nikon Cameras Have Built-In GPS? (2026)](https://shutterpin.app/en/which-cameras-have-gps/)
- [GPX Track Logging & Post-Shoot Photo Geotagging](https://shutterpin.app/en/gpx-geotagging/)
- [ShutterPin vs Sony Creators' App](https://shutterpin.app/en/vs/sony-creators-app/)
- [ShutterPin vs Sony Imaging Edge Mobile (α7 III / α6400 / α7C)](https://shutterpin.app/en/vs/imaging-edge-mobile/)
- [ShutterPin vs Canon Camera Connect](https://shutterpin.app/en/vs/canon-camera-connect/)
- [ShutterPin vs Nikon SnapBridge](https://shutterpin.app/en/vs/nikon-snapbridge/)
- [Geotag Photos Pro Alternative (Real-Time Bluetooth + GPX)](https://shutterpin.app/en/vs/geotag-photos-pro/)
- [Phone Bluetooth GPS vs External Camera GPS Receiver / Logger](https://shutterpin.app/en/vs/gps-logger/)
- [Apple Watch Standalone Camera GPS Guide](https://shutterpin.app/en/apple-watch/)
- [Wi-Fi Photo & RAW Transfer Guide (Supported Cameras)](https://shutterpin.app/en/photo-transfer/)

---

## About & License

Maintained by **[Sinsa Bridge](https://sinsabridge.com/)**, developer of **[ShutterPin](https://shutterpin.app/en/)** ([App Store](https://apps.apple.com/app/id6798633245) · [Google Play](https://play.google.com/store/apps/details?id=cc.sinsa.shutterpin)) — a cross-brand Bluetooth GPS geotagging app for Sony, Canon, and Nikon with standalone Apple Watch GPS, Nikon power-off detection, backup GPX export, and Wi-Fi photo/RAW transfer on supported cameras (7-day free trial with no sign-up or auto-charge; location data never leaves your device).

- Documentation: CC-BY-4.0
- JSON datasets (`data/*.json`): MIT License
- Pull requests correcting or adding official camera menu paths (with official manual URL citation) are welcome.
- *Not affiliated with Sony Corporation, Canon Inc., or Nikon Corporation. All trademarks belong to their respective owners.*
