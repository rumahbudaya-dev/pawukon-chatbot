# Pawukon Chatbot — unduhan APK

Rilis APK aplikasi **Pawukon Chatbot**: chatbot penanggalan Jawa yang jalan
offline di Android. Fitur: weton, wuku, mangsa, kalender Jawa, dan tanya jawab
budaya dari korpus *Pawukon Jangkep* + almanak.

Repo ini hanya berisi berkas rilis (APK + metadata versi). Kode Unity tidak
dipublikasikan di sini.

## Unduhan

APK terbaru (arm64, Android 5.1+):

**https://github.com/rumahbudaya-dev/pawukon-chatbot/releases/latest/download/PawukonChatbot.apk**

Metadata versi untuk situs web:

**https://github.com/rumahbudaya-dev/pawukon-chatbot/releases/latest/download/latest.json**

## Versi terpasang

| | |
|---|---|
| Versi | 0.2.0 (versionCode 2) |
| Ukuran | 209.361.757 byte (199,7 MiB) |
| SHA-256 | `88bb0e1bdaae8d679381d6535adbeb1f296f712bc1aa3ddfb1e7688665919092` |
| ABI | arm64-v8a |
| minSdk / targetSdk | 22 / 36 |

Periksa unduhan (PowerShell):

```powershell
Get-FileHash .\PawukonChatbot.apk -Algorithm SHA256
```

Atau ambil berkas hash dari rilis: `PawukonChatbot.apk.sha256`.

## Cara pasang

1. Unduh APK dari tautan di atas.
2. Izinkan pemasangan dari sumber ini bila diminta.
3. Pasang. Bila sudah ada versi lama dengan signature sama, data tidak hilang.
4. Buka aplikasi sekali dengan internet: korpus (±26 MB) dan model (532 MB +
   126 MB) diunduh ke penyimpanan aplikasi. Setelah itu semua fitur jalan
   offline.

## Catatan

- APK ditandatangani dengan keystore rilis; jangan pasang build dari sumber
  lain di atasnya (signature berbeda → harus uninstall).
- Model dan korpus tidak dibundel di APK, jadi ukuran unduhan pertama lebih
  besar daripada berkas APK.

## Lisensi

Konten korpus mengikuti sumber aslinya. Aplikasi dan kode tidak termasuk dalam
repo ini.
