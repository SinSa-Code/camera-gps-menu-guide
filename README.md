# Camera Bluetooth GPS Menu Guide (Sony Alpha · Canon EOS R · Nikon Z)

An open, non-commercial reference of **exact official camera menu paths** for real-time Bluetooth GPS geotagging across **46 Sony, Canon, and Nikon mirrorless cameras** in **11 languages** (`en, ko, ja, de, fr, es, it, pt, zh-hans, zh-hant, ru`).

Every menu string in [`data/cameras.json`](data/cameras.json) and [`data/official-menus.json`](data/official-menus.json) is verified directly against official manufacturer manuals ([Sony Help Guide](https://helpguide.sony.net/), [Canon Online Manuals](https://cam.start.canon/), [Nikon Online Manuals](https://onlinemanual.nikonimglib.com/)). *(Note: for post-2022 Sony bodies where Sony does not publish a Russian Help Guide, the `ru` field provides the matching Russian Sony UI convention alongside the official English path.)* Works identically with official apps (`Creators' App`, `Imaging Edge Mobile`, `Camera Connect`, `SnapBridge`), open-source tools like `Alpha GPS`, or custom BLE clients.

- **Machine-readable MIT JSON (46 models × 11 languages):** [`data/cameras.json`](data/cameras.json) · [`data/official-menus.json`](data/official-menus.json)
- **Last verified:** 2026-12-26

---

## Why Bluetooth Camera Geotagging Breaks (The 4 Most Common Traps)

1. **Sony menu split across 3 generations & remote conflict:**
   - **α7 IV, α7R V, α7 V, α9 III, FX3, FX30, ZV-E10 II, ZV-E1, α1, α1 II:** `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` *(Note: applies to FW 2.00+ on α1, α7 IV, α7R V, and FX30 [Ver. 1.xx used `[Smartphone Connect]`], and FW 3.00+ on FX3 [Ver. 2.00 & earlier used `[Smartphone Connect]`].)*
   - **α7C II, α7CR, α6700:** `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` *(compact & APS-C bodies move smartphone connection under PC Remote!)*
   - **α7 III, α7C, α7R IV, α7R III, α6600, α6400, α6100, ZV-E10:** `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On]`, then `[Bluetooth Settings] → [Pairing]` **AND** enable `[Loc. Info. Link Set.] → [Location Info. Link] → [On]` *(labeled `[Location Info. Link Set.]` on α7C, α7R IV, and ZV-E10)*.
   - On many Sony Alpha bodies, leaving `[Bluetooth Rmt Ctrl]` **On** pauses incoming GPS packets — set it to **Off**.
2. **Canon EOS R connects via Bluetooth but writes blank EXIF — plus 4 menu generations:**
   - **EOS R6 Mark II/III & R8:** `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to]` + `[Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]`.
   - **EOS R5 Mark II & EOS R1:** add an extra `[Camera Connect]` step before `[Add a device to connect to]`. *(Note: EOS R1 and Nikon Z9 in the matrix below — plus EOS R3 outside the matrix — also include built-in GNSS/GPS.)*
   - **EOS R5, EOS R6, EOS R7 & EOS R10:** live under `MENU → [Wireless features] → [Wi-Fi/Bluetooth connection] → [Connect to smartphone]` + `[Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone]`.
   - **EOS R50:** uses `MENU → [Wireless features] → [Connect to smartphone(tablet)] → [Add a device to connect to]` + `[Wireless features] → [GPS settings] → [GPS via mobile] → [Enable]` *(no `[Select GPS device]` menu; GP-E2 is not supported on EOS R50)*.
   - **EOS RP:** lives under the wrench tab `MENU → [Set-up (wrench)] → [Wireless communication settings] → [Wi-Fi/Bluetooth connection] → [Connect to smartphone]` *(enable GPS via smartphone in the connected app)*.
   - Canon cameras keep only **one** active Bluetooth smartphone pairing slot at a time.
3. **Nikon Z Setup menu vs. Network menu & ML-L7 trap:**
   - **Z8, Z9, Z6III, Zf, Z50 II, Z5 II** place pairing in the **Network menu**.
   - **Z6 II, Z7 II, Z6, Z7, Z5, Z30, Z50, Zfc** have **no Network menu** — pairing lives in the **Setup menu (wrench icon)**.
   - Always start from `[Connect to smart device]`, never `[Wireless remote (ML-L7) options]` (wrong GATT profile), and keep `[Airplane mode]` **Off**.
4. **Pairing from phone OS Bluetooth settings first:**
   - Always initiate pairing from inside your camera geotagging app while the camera's pairing screen stays open, and close competing manufacturer apps so they don't hold the BLE connection.

---

## Verified Camera Matrix (46 Models)

### Sony (21 models)

| Model (Common Search Names) | GPS Type | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|---|
| Sony α7 IV (ILCE-7M4) (Sony A7 IV, A7IV, A7M4) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off]; FW 2.00+ (Ver. 1.xx: [Smartphone Connect]) |
| Sony α7C II (ILCE-7CM2) (Sony A7C II, A7C2, A7CII) | Bluetooth GPS | `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| Sony α7CR (ILCE-7CR) (Sony A7CR, Alpha 7CR) | Bluetooth GPS | `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| Sony α7R V (ILCE-7RM5) (Sony A7R V, A7RV, A7R5) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off]; FW 2.00+ (Ver. 1.xx: [Smartphone Connect]) |
| Sony α7 V (ILCE-7M5) (Sony A7 V, A7V, A7M5) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| Sony α6700 (ILCE-6700) (Sony A6700, Alpha 6700) | Bluetooth GPS | `MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| Sony ZV-E10 II (ZV-E10M2) (Sony ZV-E10 Mark II, ZVE10 II, ZVE10M2) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| Sony ZV-E1 (Sony ZVE1) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| Sony α1 (ILCE-1) (Sony A1, Alpha 1) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off]; FW 2.00+ (Ver. 1.xx: [Smartphone Connect]) |
| Sony α1 II (ILCE-1M2) (Sony A1 II, A1M2, Alpha 1 II) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| Sony α9 III (ILCE-9M3) (Sony A9 III, A9III, A9M3) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off] |
| Sony FX3 (ILME-FX3) (Sony FX3) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off]; FW 3.00+ (Ver. 2.00 & earlier: [Smartphone Connect]) |
| Sony FX30 (ILME-FX30) (Sony FX30) | Bluetooth GPS | `MENU → (Network) → [Cnct./Remote Sht.] → [Smartphone Connection]` | [Bluetooth Rmt Ctrl] → [Off]; FW 2.00+ (Ver. 1.xx: [Smartphone Connect]) |
| Sony α7 III (ILCE-7M3) (Sony A7 III, A7III, A7M3) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On], then [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| Sony α7C (ILCE-7C) (Sony A7C, Alpha 7C) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On], then [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| Sony α7R IV (ILCE-7RM4) (Sony A7R IV, A7RIV, A7R4) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On], then [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| Sony α7R III (ILCE-7RM3) (Sony A7R III, A7RIII, A7R3) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On], then [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| Sony α6600 (ILCE-6600) (Sony A6600, Alpha 6600) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On], then [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| Sony α6400 (ILCE-6400) (Sony A6400, Alpha 6400) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On], then [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| Sony α6100 (ILCE-6100) (Sony A6100, Alpha 6100) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On], then [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Loc. Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |
| Sony ZV-E10 (Sony ZVE10) | Bluetooth GPS | `MENU → (Network) → [Bluetooth Settings] → [Bluetooth Function] → [On], then [Bluetooth Settings] → [Pairing] + MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]` | MENU → (Network) → [Location Info. Link Set.] → [Location Info. Link] → [On]; [Bluetooth Rmt Ctrl] → [Off] |

### Canon (11 models)

| Model (Common Search Names) | GPS Type | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|---|
| Canon EOS R6 Mark III (Canon R6 Mark III, R6 Mark 3, R6 III) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| Canon EOS R6 Mark II (Canon R6 Mark II, R6 Mark 2, R6 II) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| Canon EOS R5 Mark II (Canon R5 Mark II, R5 Mark 2, R5 II) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Camera Connect] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] (+ [Camera Connect] step) |
| Canon EOS R1 (Canon R1) | Built-in GNSS + BLE | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Camera Connect] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] (+ [Camera Connect] step) |
| Canon EOS R5 (Canon R5) | Bluetooth GPS | `MENU → [Wireless features] → [Wi-Fi/Bluetooth connection] → [Connect to smartphone] → [Add a device to connect to] + MENU → [Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| Canon EOS R6 (Canon R6) | Bluetooth GPS | `MENU → [Wireless features] → [Wi-Fi/Bluetooth connection] → [Connect to smartphone] → [Add a device to connect to] + MENU → [Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| Canon EOS R8 (Canon R8) | Bluetooth GPS | `MENU → [Communication functions] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Communication functions] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| Canon EOS RP (Canon RP) | Bluetooth GPS | `MENU → [Set-up (wrench)] → [Wireless communication settings] → [Wi-Fi/Bluetooth connection] → [Connect to smartphone]` | Setup (wrench) tab; enable GPS via smartphone in app |
| Canon EOS R7 (Canon R7) | Bluetooth GPS | `MENU → [Wireless features] → [Wi-Fi/Bluetooth connection] → [Connect to smartphone] → [Add a device to connect to] + MENU → [Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| Canon EOS R10 (Canon R10) | Bluetooth GPS | `MENU → [Wireless features] → [Wi-Fi/Bluetooth connection] → [Connect to smartphone] → [Add a device to connect to] + MENU → [Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone]` | MENU → [Wireless features] → [GPS device settings] → [Select GPS device] → [Smartphone] |
| Canon EOS R50 (Canon R50) | Bluetooth GPS | `MENU → [Wireless features] → [Connect to smartphone(tablet)] → [Add a device to connect to] + MENU → [Wireless features] → [GPS settings] → [GPS via mobile] → [Enable]` | MENU → [Wireless features] → [GPS settings] → [GPS via mobile] → [Enable] |

### Nikon (14 models)

| Model (Common Search Names) | GPS Type | Official Bluetooth GPS Menu Path (EN) | Required Setting / Watch-Out |
|---|---|---|---|
| Nikon Z8 (Nikon Z 8) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off |
| Nikon Z9 (Nikon Z 9) | Built-in GNSS + BLE | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off |
| Nikon Z6III (Nikon Z6 III, Z6 3, Z6M3) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; ≠ [Wireless remote (ML-L7) options] |
| Nikon Zf (Nikon Z f) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; ≠ [Wireless remote (ML-L7) options] |
| Nikon Z50 II (Nikon Z50II, Z50 2) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; ≠ [Wireless remote (ML-L7) options] |
| Nikon Z5 II (Nikon Z5II, Z5 2) | Bluetooth GPS | `Network menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | [Airplane mode] Off; ≠ [Wireless remote (ML-L7) options] |
| Nikon Z6 II (Nikon Z6II, Z6 2) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu → Connect to smart device; [Airplane mode] Off |
| Nikon Z7 II (Nikon Z7II, Z7 2) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu → Connect to smart device; [Airplane mode] Off |
| Nikon Z6 (Nikon Z 6) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu → Connect to smart device; [Airplane mode] Off |
| Nikon Z7 (Nikon Z 7) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu → Connect to smart device; [Airplane mode] Off |
| Nikon Z5 (Nikon Z 5) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu → Connect to smart device; [Airplane mode] Off |
| Nikon Z30 (Nikon Z 30) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu → Connect to smart device; [Airplane mode] Off |
| Nikon Z50 (Nikon Z 50) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu → Connect to smart device; [Airplane mode] Off |
| Nikon Zfc (Nikon Z fc) | Bluetooth GPS | `Setup menu → [Connect to smart device] → [Pairing (Bluetooth)] → [Start pairing] → OK` | Setup menu → Connect to smart device; [Airplane mode] Off |

---

## Localized Reference Tables (11 Languages)

| Language | Markdown Reference | JSON Support |
|---|---|---|
| English (`en`) | [docs/en.md](docs/en.md) | Included in `data/cameras.json` |
| 한국어 (`ko`) | [docs/ko.md](docs/ko.md) | Included in `data/cameras.json` |
| 日本語 (`ja`) | [docs/ja.md](docs/ja.md) | Included in `data/cameras.json` |
| Deutsch (`de`) | [docs/de.md](docs/de.md) | Included in `data/cameras.json` |
| Français (`fr`) | [docs/fr.md](docs/fr.md) | Included in `data/cameras.json` |
| Español (`es`) | [docs/es.md](docs/es.md) | Included in `data/cameras.json` |
| Italiano (`it`) | [docs/it.md](docs/it.md) | Included in `data/cameras.json` |
| Português (`pt-BR`) | [docs/pt.md](docs/pt.md) | Included in `data/cameras.json` |
| 简体中文 (`zh-Hans`) | [docs/zh-hans.md](docs/zh-hans.md) | Included in `data/cameras.json` |
| 繁體中文 (`zh-Hant`) | [docs/zh-hant.md](docs/zh-hant.md) | Included in `data/cameras.json` |
| Русский (`ru`) | [docs/ru.md](docs/ru.md) | Included in `data/cameras.json` (`ru`) |

---

## JSON Schema Example (`data/cameras.json`)

```json
{
  "slug": "sony-a7c-ii",
  "brand": "Sony",
  "model": "Sony α7C II (ILCE-7CM2)",
  "aliases": ["Sony A7C II", "A7C2", "A7CII", "Alpha 7C II"],
  "hasBuiltInGps": false,
  "menuGeneration": "sony_pcremote",
  "keyRequirementEn": "[Bluetooth Rmt Ctrl] → [Off]",
  "officialMenus": {
    "en": "MENU → (Network) → [Cnct./PC Remote] → [Smartphone Connection]",
    "ja": "MENU → （ネットワーク） → ［接続/PCリモート］ → ［スマートフォン接続］",
    "de": "MENU → (Netzwerk) → [Verb/PC-Fernb] → [Smartph.Verbindung]"
  }
}
```

---

## Free Tools, Troubleshooting & App Comparisons

- **[Free Private EXIF GPS Checker (JPG, ARW, CR3, NEF, RAF — 0-byte upload)](https://shutterpin.app/en/exif-gps-checker/)** — Inspect embedded GPS coordinates, camera model, lens & firmware 100% locally in your browser ([한국어](https://shutterpin.app/ko/exif-gps-checker/) · [日本語](https://shutterpin.app/ja/exif-gps-checker/) · [Deutsch](https://shutterpin.app/de/exif-gps-checker/)).
- **Official App GPS Disconnect Fixes**:
  - [Sony Creators' App GPS Stops Working When Phone Locks](https://shutterpin.app/en/troubleshooting/sony-creators-app-gps-stops/)
  - [Nikon SnapBridge GPS Not Working or Draining Battery (Z8 / Z6III / Zf)](https://shutterpin.app/en/troubleshooting/nikon-snapbridge-gps-not-working/)
  - [Canon Camera Connect GPS Disconnects or Grayed Out (EOS R5 / R6 II / R8)](https://shutterpin.app/en/troubleshooting/canon-camera-connect-gps-not-working/)
- **Independent Technical Comparisons**:
  - [ShutterPin vs Geotag Alpha](https://shutterpin.app/en/vs/geotag-alpha/) · [ShutterPin vs Alpha GPS](https://shutterpin.app/en/vs/alpha-gps/) · [Geotag Photos Pro Alternative](https://shutterpin.app/en/vs/geotag-photos-pro/)
  - [vs Sony Creators' App](https://shutterpin.app/en/vs/sony-creators-app/) · [vs Nikon SnapBridge](https://shutterpin.app/en/vs/nikon-snapbridge/) · [vs Canon Camera Connect](https://shutterpin.app/en/vs/canon-camera-connect/)

---

## License & Contributions

- Documentation (`README.md`, `docs/*.md`): **CC-BY-4.0**
- JSON datasets (`data/*.json`): **MIT License**
- Maintained by [SinSa-Code](https://github.com/SinSa-Code). Pull requests correcting or adding official camera menu paths (with official manufacturer Help Guide / Online Manual URL citation) are welcome.
- *Not affiliated with Sony Corporation, Canon Inc., or Nikon Corporation. All trademarks belong to their respective owners.*
