# Camera Bluetooth GPS Menu Guide (Sony Alpha · Canon EOS R · Nikon Z)

An open, verified reference of **exact official camera menu paths** for real-time Bluetooth GPS geotagging across **45 Sony, Canon, and Nikon mirrorless cameras** in **10 languages**.

Every menu string in this repository and in [`data/official-menus.json`](data/official-menus.json) is verified directly against official manufacturer documentation ([Sony Help Guide](https://helpguide.sony.net/), [Canon Online Manuals](https://cam.start.canon/), [Nikon Online Manuals](https://onlinemanual.nikonimglib.com/)).

- **Full searchable web guide (10 languages):** [https://shutterpin.sinsa.cc/en/cameras/](https://shutterpin.sinsa.cc/en/cameras/)
- **Machine-readable datasets:** [`data/cameras.json`](data/cameras.json) · [`data/official-menus.json`](data/official-menus.json)
- **Troubleshooting checklist:** [https://shutterpin.sinsa.cc/en/troubleshooting/](https://shutterpin.sinsa.cc/en/troubleshooting/)
- **Last verified:** 2026-12-25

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

## Verified Camera Matrix (45 Models)

### Sony (20 models)

| Model | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|
| [Sony α7 IV (ILCE-7M4)](https://shutterpin.sinsa.cc/en/cameras/sony-a7-iv/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7C II (ILCE-7CM2)](https://shutterpin.sinsa.cc/en/cameras/sony-a7c-ii/) | `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7CR (ILCE-7CR)](https://shutterpin.sinsa.cc/en/cameras/sony-a7cr/) | `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7R V (ILCE-7RM5)](https://shutterpin.sinsa.cc/en/cameras/sony-a7r-v/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7 V (ILCE-7M5)](https://shutterpin.sinsa.cc/en/cameras/sony-a7-v/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α6700 (ILCE-6700)](https://shutterpin.sinsa.cc/en/cameras/sony-a6700/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony ZV-E10 II (ZV-E10M2)](https://shutterpin.sinsa.cc/en/cameras/sony-zv-e10-ii/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony ZV-E1](https://shutterpin.sinsa.cc/en/cameras/sony-zv-e1/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α1 (ILCE-1)](https://shutterpin.sinsa.cc/en/cameras/sony-a1/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α9 III (ILCE-9M3)](https://shutterpin.sinsa.cc/en/cameras/sony-a9-iii/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony FX3 (ILME-FX3)](https://shutterpin.sinsa.cc/en/cameras/sony-fx3/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony FX30 (ILME-FX30)](https://shutterpin.sinsa.cc/en/cameras/sony-fx30/) | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7 III (ILCE-7M3)](https://shutterpin.sinsa.cc/en/cameras/sony-a7-iii/) | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7C (ILCE-7C)](https://shutterpin.sinsa.cc/en/cameras/sony-a7c/) | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7R IV (ILCE-7RM4)](https://shutterpin.sinsa.cc/en/cameras/sony-a7r-iv/) | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α7R III (ILCE-7RM3)](https://shutterpin.sinsa.cc/en/cameras/sony-a7r-iii/) | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α6600 (ILCE-6600)](https://shutterpin.sinsa.cc/en/cameras/sony-a6600/) | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α6400 (ILCE-6400)](https://shutterpin.sinsa.cc/en/cameras/sony-a6400/) | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony α6100 (ILCE-6100)](https://shutterpin.sinsa.cc/en/cameras/sony-a6100/) | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| [Sony ZV-E10](https://shutterpin.sinsa.cc/en/cameras/sony-zv-e10/) | `MENU → (Network) → [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |

### Canon (11 models)

| Model | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|
| [Canon EOS R6 Mark III](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r6-mark-iii/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R6 Mark II](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r6-mark-ii/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R5 Mark II](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r5-mark-ii/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Camera Connect] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | [Camera Connect] step + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R1](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r1/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Camera Connect] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | [Camera Connect] step + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R5](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r5/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R6](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r6/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R8](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r8/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS RP](https://shutterpin.sinsa.cc/en/cameras/canon-eos-rp/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R7](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r7/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R10](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r10/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| [Canon EOS R50](https://shutterpin.sinsa.cc/en/cameras/canon-eos-r50/) | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |

### Nikon (14 models)

| Model | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|
| [Nikon Z8](https://shutterpin.sinsa.cc/en/cameras/nikon-z8/) | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z9](https://shutterpin.sinsa.cc/en/cameras/nikon-z9/) | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z6III](https://shutterpin.sinsa.cc/en/cameras/nikon-z6iii/) | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Zf](https://shutterpin.sinsa.cc/en/cameras/nikon-zf/) | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z50 II](https://shutterpin.sinsa.cc/en/cameras/nikon-z50-ii/) | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z5 II](https://shutterpin.sinsa.cc/en/cameras/nikon-z5-ii/) | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; avoid [Wireless remote (ML-L7) options] |
| [Nikon Z6 II](https://shutterpin.sinsa.cc/en/cameras/nikon-z6-ii/) | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z7 II](https://shutterpin.sinsa.cc/en/cameras/nikon-z7-ii/) | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z6](https://shutterpin.sinsa.cc/en/cameras/nikon-z6/) | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z7](https://shutterpin.sinsa.cc/en/cameras/nikon-z7/) | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z5](https://shutterpin.sinsa.cc/en/cameras/nikon-z5/) | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z30](https://shutterpin.sinsa.cc/en/cameras/nikon-z30/) | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Z50](https://shutterpin.sinsa.cc/en/cameras/nikon-z50/) | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |
| [Nikon Zfc](https://shutterpin.sinsa.cc/en/cameras/nikon-zfc/) | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu (no Network menu); [Airplane mode] Off |

---

## Official Menu Guides in 10 Languages

| Language | Markdown Reference | Web Camera Hub | Troubleshooting |
|---|---|---|---|
| English (`en`) | [docs/en.md](docs/en.md) | [https://shutterpin.sinsa.cc/en/cameras/](https://shutterpin.sinsa.cc/en/cameras/) | [https://shutterpin.sinsa.cc/en/troubleshooting/](https://shutterpin.sinsa.cc/en/troubleshooting/) |
| 한국어 (`ko`) | [docs/ko.md](docs/ko.md) | [https://shutterpin.sinsa.cc/ko/cameras/](https://shutterpin.sinsa.cc/ko/cameras/) | [https://shutterpin.sinsa.cc/ko/troubleshooting/](https://shutterpin.sinsa.cc/ko/troubleshooting/) |
| 日本語 (`ja`) | [docs/ja.md](docs/ja.md) | [https://shutterpin.sinsa.cc/ja/cameras/](https://shutterpin.sinsa.cc/ja/cameras/) | [https://shutterpin.sinsa.cc/ja/troubleshooting/](https://shutterpin.sinsa.cc/ja/troubleshooting/) |
| Deutsch (`de`) | [docs/de.md](docs/de.md) | [https://shutterpin.sinsa.cc/de/cameras/](https://shutterpin.sinsa.cc/de/cameras/) | [https://shutterpin.sinsa.cc/de/troubleshooting/](https://shutterpin.sinsa.cc/de/troubleshooting/) |
| Français (`fr`) | [docs/fr.md](docs/fr.md) | [https://shutterpin.sinsa.cc/fr/cameras/](https://shutterpin.sinsa.cc/fr/cameras/) | [https://shutterpin.sinsa.cc/fr/troubleshooting/](https://shutterpin.sinsa.cc/fr/troubleshooting/) |
| Español (`es`) | [docs/es.md](docs/es.md) | [https://shutterpin.sinsa.cc/es/cameras/](https://shutterpin.sinsa.cc/es/cameras/) | [https://shutterpin.sinsa.cc/es/troubleshooting/](https://shutterpin.sinsa.cc/es/troubleshooting/) |
| Italiano (`it`) | [docs/it.md](docs/it.md) | [https://shutterpin.sinsa.cc/it/cameras/](https://shutterpin.sinsa.cc/it/cameras/) | [https://shutterpin.sinsa.cc/it/troubleshooting/](https://shutterpin.sinsa.cc/it/troubleshooting/) |
| Português (`pt-BR`) | [docs/pt.md](docs/pt.md) | [https://shutterpin.sinsa.cc/pt/cameras/](https://shutterpin.sinsa.cc/pt/cameras/) | [https://shutterpin.sinsa.cc/pt/troubleshooting/](https://shutterpin.sinsa.cc/pt/troubleshooting/) |
| 简体中文 (`zh-Hans`) | [docs/zh-hans.md](docs/zh-hans.md) | [https://shutterpin.sinsa.cc/zh-hans/cameras/](https://shutterpin.sinsa.cc/zh-hans/cameras/) | [https://shutterpin.sinsa.cc/zh-hans/troubleshooting/](https://shutterpin.sinsa.cc/zh-hans/troubleshooting/) |
| 繁體中文 (`zh-Hant`) | [docs/zh-hant.md](docs/zh-hant.md) | [https://shutterpin.sinsa.cc/zh-hant/cameras/](https://shutterpin.sinsa.cc/zh-hant/cameras/) | [https://shutterpin.sinsa.cc/zh-hant/troubleshooting/](https://shutterpin.sinsa.cc/zh-hant/troubleshooting/) |

---

## Companion Apps & Workflow Comparisons

Manufacturer apps (Sony Creators' App, Canon Camera Connect, Nikon SnapBridge) are free and remain essential for firmware updates and full remote Live View. If you want a focused Bluetooth GPS workflow across brands — or need a replacement now that **Geotag Photos Pro** is winding down — see our objective comparisons:

- [ShutterPin vs Sony Creators' App](https://shutterpin.sinsa.cc/en/vs/sony-creators-app/)
- [ShutterPin vs Canon Camera Connect](https://shutterpin.sinsa.cc/en/vs/canon-camera-connect/)
- [ShutterPin vs Nikon SnapBridge](https://shutterpin.sinsa.cc/en/vs/nikon-snapbridge/)
- [Geotag Photos Pro Alternative (Real-Time Bluetooth + GPX)](https://shutterpin.sinsa.cc/en/vs/geotag-photos-pro/)
- [Phone Bluetooth GPS vs External Camera GPS Receiver / Logger](https://shutterpin.sinsa.cc/en/vs/gps-logger/)
- [Apple Watch Standalone Camera GPS Guide](https://shutterpin.sinsa.cc/en/apple-watch/)
- [Wi-Fi Photo & RAW Transfer Guide (Supported Cameras)](https://shutterpin.sinsa.cc/en/photo-transfer/)

---

## About & License

Maintained by **[Sinsa Bridge](https://sinsabridge.com/)**, developer of **[ShutterPin](https://shutterpin.sinsa.cc/en/)** ([App Store](https://apps.apple.com/app/id6798633245) · [Google Play](https://play.google.com/store/apps/details?id=cc.sinsa.shutterpin)) — a cross-brand Bluetooth GPS geotagging app for Sony, Canon, and Nikon with standalone Apple Watch GPS, Nikon power-off detection, backup GPX export, and Wi-Fi photo/RAW transfer on supported cameras (7-day free trial with no sign-up or auto-charge; location data never leaves your device).

- Documentation: CC-BY-4.0
- JSON datasets (`data/*.json`): MIT License
- Pull requests correcting or adding official camera menu paths (with official manual URL citation) are welcome.
- *Not affiliated with Sony Corporation, Canon Inc., or Nikon Corporation. All trademarks belong to their respective owners.*
