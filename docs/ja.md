# 機種別カメラGPS設定ガイド (日本語)

> 更新日: 2026-12-26 · 46 機種（ソニー・キヤノン・ニコン）公式マニュアル照合済み
> 機械可読 MIT JSON（11言語収録）: [`../data/cameras.json`](../data/cameras.json) · [`../data/official-menus.json`](../data/official-menus.json)

## 要点まとめ

ソニー・キヤノン・ニコンは世代によってスマホ接続メニューの場所が異なります（例：Sony α7C IIは［接続/PCリモート］、α7 IVは［接続/リモート撮影］、Nikon Z6 IIはセットアップメニュー、Zf・Z8・Z6IIIはネットワークメニュー）。お使いの機種を選んで正確な手順を確認してください。

## メーカー別カメラ設定ガイド (46)

| メーカー | 機種名（別表記） | GPS方式 | 公式Bluetooth GPSメニュー経路 | 必須設定・注意点 |
|---|---|---|---|---|
| Sony | Sony α7 IV (ILCE-7M4) (Sony A7 IV, A7IV, A7M4) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］（FW 2.00以降・Ver. 1.xxは［スマートフォン接続機能］） |
| Sony | Sony α7C II (ILCE-7CM2) (Sony A7C II, A7C2, A7CII) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/PCリモート］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］ |
| Sony | Sony α7CR (ILCE-7CR) (Sony A7CR, Alpha 7CR) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/PCリモート］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］ |
| Sony | Sony α7R V (ILCE-7RM5) (Sony A7R V, A7RV, A7R5) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］（FW 2.00以降・Ver. 1.xxは［スマートフォン接続機能］） |
| Sony | Sony α7 V (ILCE-7M5) (Sony A7 V, A7V, A7M5) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］ |
| Sony | Sony α6700 (ILCE-6700) (Sony A6700, Alpha 6700) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/PCリモート］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］ |
| Sony | Sony ZV-E10 II (ZV-E10M2) (Sony ZV-E10 Mark II, ZVE10 II, ZVE10M2) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］ |
| Sony | Sony ZV-E1 (Sony ZVE1) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］ |
| Sony | Sony α1 (ILCE-1) (Sony A1, Alpha 1) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］（FW 2.00以降・Ver. 1.xxは［スマートフォン接続機能］） |
| Sony | Sony α1 II (ILCE-1M2) (Sony A1 II, A1M2, Alpha 1 II) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］ |
| Sony | Sony α9 III (ILCE-9M3) (Sony A9 III, A9III, A9M3) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］ |
| Sony | Sony FX3 (ILME-FX3) (Sony FX3) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］（FW 3.00以降・Ver. 2.00以前は［スマートフォン接続機能］） |
| Sony | Sony FX30 (ILME-FX30) (Sony FX30) | Bluetooth GPS | `MENU → （ネットワーク） → ［接続/リモート撮影］ → ［スマートフォン接続］` | ［Bluetoothリモコン］→［切］（FW 2.00以降・Ver. 1.xxは［スマートフォン接続機能］） |
| Sony | Sony α7 III (ILCE-7M3) (Sony A7 III, A7III, A7M3) | Bluetooth GPS | `MENU → （ネットワーク） → ［Bluetooth設定］ → ［Bluetooth機能］ → ［入］ → ［ペアリング］ + MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］` | MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］; ［Bluetoothリモコン］→［切］ |
| Sony | Sony α7C (ILCE-7C) (Sony A7C, Alpha 7C) | Bluetooth GPS | `MENU → （ネットワーク） → ［Bluetooth設定］ → ［Bluetooth機能］ → ［入］ → ［ペアリング］ + MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］` | MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］; ［Bluetoothリモコン］→［切］ |
| Sony | Sony α7R IV (ILCE-7RM4) (Sony A7R IV, A7RIV, A7R4) | Bluetooth GPS | `MENU → （ネットワーク） → ［Bluetooth設定］ → ［Bluetooth機能］ → ［入］ → ［ペアリング］ + MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］` | MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］; ［Bluetoothリモコン］→［切］ |
| Sony | Sony α7R III (ILCE-7RM3) (Sony A7R III, A7RIII, A7R3) | Bluetooth GPS | `MENU → （ネットワーク） → ［Bluetooth設定］ → ［Bluetooth機能］ → ［入］ → ［ペアリング］ + MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］` | MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］; ［Bluetoothリモコン］→［切］ |
| Sony | Sony α6600 (ILCE-6600) (Sony A6600, Alpha 6600) | Bluetooth GPS | `MENU → （ネットワーク） → ［Bluetooth設定］ → ［Bluetooth機能］ → ［入］ → ［ペアリング］ + MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］` | MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］; ［Bluetoothリモコン］→［切］ |
| Sony | Sony α6400 (ILCE-6400) (Sony A6400, Alpha 6400) | Bluetooth GPS | `MENU → （ネットワーク） → ［Bluetooth設定］ → ［Bluetooth機能］ → ［入］ → ［ペアリング］ + MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］` | MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］; ［Bluetoothリモコン］→［切］ |
| Sony | Sony α6100 (ILCE-6100) (Sony A6100, Alpha 6100) | Bluetooth GPS | `MENU → （ネットワーク） → ［Bluetooth設定］ → ［Bluetooth機能］ → ［入］ → ［ペアリング］ + MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］` | MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］; ［Bluetoothリモコン］→［切］ |
| Sony | Sony ZV-E10 (Sony ZVE10) | Bluetooth GPS | `MENU → （ネットワーク） → ［Bluetooth設定］ → ［Bluetooth機能］ → ［入］ → ［ペアリング］ + MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］` | MENU → （ネットワーク） → ［位置情報連動設定］ → ［位置情報連動］ → ［入］; ［Bluetoothリモコン］→［切］ |
| Canon | Canon EOS R6 Mark III (Canon R6 Mark III, R6 Mark 3, R6 III) | Bluetooth GPS | `MENU → ［通信機能］タブ → ［スマートフォン(タブレット)と接続］ → ［接続機器の追加］ + MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ |
| Canon | Canon EOS R6 Mark II (Canon R6 Mark II, R6 Mark 2, R6 II) | Bluetooth GPS | `MENU → ［通信機能］タブ → ［スマートフォン(タブレット)と接続］ → ［接続機器の追加］ + MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ |
| Canon | Canon EOS R5 Mark II (Canon R5 Mark II, R5 Mark 2, R5 II) | Bluetooth GPS | `MENU → ［通信機能］タブ → ［スマートフォン(タブレット)と接続］ → ［Camera Connect］ → ［接続機器の追加］ + MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ （＋［Camera Connect］手順） |
| Canon | Canon EOS R1 (Canon R1) | 内蔵GNSS + BLE | `MENU → ［通信機能］タブ → ［スマートフォン(タブレット)と接続］ → ［Camera Connect］ → ［接続機器の追加］ + MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ （＋［Camera Connect］手順） |
| Canon | Canon EOS R5 (Canon R5) | Bluetooth GPS | `MENU → ［無線通信機能］タブ → ［Wi-Fi/Bluetooth接続］ → ［スマートフォンと接続］ → ［接続機器の追加］ + MENU → ［無線通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［無線通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ |
| Canon | Canon EOS R6 (Canon R6) | Bluetooth GPS | `MENU → ［無線通信機能］タブ → ［Wi-Fi/Bluetooth接続］ → ［スマートフォンと接続］ → ［接続機器の追加］ + MENU → ［無線通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［無線通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ |
| Canon | Canon EOS R8 (Canon R8) | Bluetooth GPS | `MENU → ［通信機能］タブ → ［スマートフォン(タブレット)と接続］ → ［接続機器の追加］ + MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ |
| Canon | Canon EOS RP (Canon RP) | Bluetooth GPS | `MENU → ［機能設定（スパナ）］タブ → ［無線通信の設定］ → ［Wi-Fi/Bluetooth接続］ → ［スマートフォンと接続］` | 機能設定（スパナ）タブ・アプリ側でスマホGPS送信を有効化 |
| Canon | Canon EOS R7 (Canon R7) | Bluetooth GPS | `MENU → ［無線通信機能］タブ → ［Wi-Fi/Bluetooth接続］ → ［スマートフォンと接続］ → ［接続機器の追加］ + MENU → ［無線通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［無線通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ |
| Canon | Canon EOS R10 (Canon R10) | Bluetooth GPS | `MENU → ［無線通信機能］タブ → ［Wi-Fi/Bluetooth接続］ → ［スマートフォンと接続］ → ［接続機器の追加］ + MENU → ［無線通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］` | MENU → ［無線通信機能］タブ → ［GPS機器の設定］ → ［GPS機器の選択］ → ［スマートフォン］ |
| Canon | Canon EOS R50 (Canon R50) | Bluetooth GPS | `MENU → ［無線通信機能］タブ → ［スマートフォン(タブレット)と接続］ → ［接続機器の追加］ + MENU → ［無線通信機能］タブ → ［GPS設定］ → ［スマホ経由GPS］ → ［する］` | MENU → ［無線通信機能］タブ → ［GPS設定］ → ［スマホ経由GPS］ → ［する］ |
| Nikon | Nikon Z8 (Nikon Z 8) | Bluetooth GPS | `ネットワークメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | ［機内モード］ オフ |
| Nikon | Nikon Z9 (Nikon Z 9) | 内蔵GNSS + BLE | `ネットワークメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | ［機内モード］ オフ |
| Nikon | Nikon Z6III (Nikon Z6 III, Z6 3, Z6M3) | Bluetooth GPS | `ネットワークメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | ［機内モード］ オフ; ≠ ［リモコン（ML-L7）設定］ |
| Nikon | Nikon Zf (Nikon Z f) | Bluetooth GPS | `ネットワークメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | ［機内モード］ オフ; ≠ ［リモコン（ML-L7）設定］ |
| Nikon | Nikon Z50 II (Nikon Z50II, Z50 2) | Bluetooth GPS | `ネットワークメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | ［機内モード］ オフ; ≠ ［リモコン（ML-L7）設定］ |
| Nikon | Nikon Z5 II (Nikon Z5II, Z5 2) | Bluetooth GPS | `ネットワークメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | ［機内モード］ オフ; ≠ ［リモコン（ML-L7）設定］ |
| Nikon | Nikon Z6 II (Nikon Z6II, Z6 2) | Bluetooth GPS | `セットアップメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | セットアップメニュー → スマートフォンと接続; ［機内モード］ オフ |
| Nikon | Nikon Z7 II (Nikon Z7II, Z7 2) | Bluetooth GPS | `セットアップメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | セットアップメニュー → スマートフォンと接続; ［機内モード］ オフ |
| Nikon | Nikon Z6 (Nikon Z 6) | Bluetooth GPS | `セットアップメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | セットアップメニュー → スマートフォンと接続; ［機内モード］ オフ |
| Nikon | Nikon Z7 (Nikon Z 7) | Bluetooth GPS | `セットアップメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | セットアップメニュー → スマートフォンと接続; ［機内モード］ オフ |
| Nikon | Nikon Z5 (Nikon Z 5) | Bluetooth GPS | `セットアップメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | セットアップメニュー → スマートフォンと接続; ［機内モード］ オフ |
| Nikon | Nikon Z30 (Nikon Z 30) | Bluetooth GPS | `セットアップメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | セットアップメニュー → スマートフォンと接続; ［機内モード］ オフ |
| Nikon | Nikon Z50 (Nikon Z 50) | Bluetooth GPS | `セットアップメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | セットアップメニュー → スマートフォンと接続; ［機内モード］ オフ |
| Nikon | Nikon Zfc (Nikon Z fc) | Bluetooth GPS | `セットアップメニュー → ［スマートフォンと接続］ → ［ペアリング（Bluetooth）］ → ［ペアリング開始］ → OK` | セットアップメニュー → スマートフォンと接続; ［機内モード］ オフ |

---

*License: CC-BY-4.0 (docs) / MIT (`data/*.json`). Official manufacturer documentation: [Sony](https://helpguide.sony.net/) · [Canon](https://cam.start.canon/) · [Nikon](https://onlinemanual.nikonimglib.com/). Not affiliated with Sony, Canon, or Nikon.*
