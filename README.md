# MateriaRadar · 原料海巡雷達 公開更新通道

最新版 **0.3.23（2026-11-29 安全更新）**，提供完整 Windows x64 安裝檔、可攜包、資料庫、八份同快照 Excel，以及 Mac 本機製作套件。

- [下載最新版](https://github.com/applehitmyhead-svg/MateriaRadar-Updates/releases/latest)
- [Windows 完整版安裝檔](https://github.com/applehitmyhead-svg/MateriaRadar-Updates/releases/latest/download/MateriaRadar-0.3.23-windows-x64-setup.exe)
- [版本資訊 latest.json](https://github.com/applehitmyhead-svg/MateriaRadar-Updates/releases/latest/download/latest.json)
- [完整程式碼與 MIT 授權](https://github.com/applehitmyhead-svg/MateriaRadar)
- [第三方資料與圖資條款](https://github.com/applehitmyhead-svg/MateriaRadar/blob/main/THIRD_PARTY_NOTICES.md)

下載和程式內更新不需 GitHub 登入或權杖。設定按「檢查最新版本」即可下載並驗證更新；升級保留使用者資料庫、設定及 Excel 輸出。安裝包不強制覆蓋使用者已存在的資料庫。Windows 尚無程式碼簽章，可能顯示 SmartScreen 提示。

本版內含 **536,990 筆報價與修訂**，資料快照 **713634**，最近成功取得來源資料為 **2026-11-29 11:35（台灣時間）**。此時間不代表每項商品都有同日報價。七本產業明細與價格總表均由相同快照產生；Excel 副本位於安裝目錄的 Excel 資料夾。原始網頁回應及私人執行日誌不隨資料庫發送。

介面支援繁中、英文、日文、韓文。供應商目錄含 893 家生產商、1,665 筆廠區關聯、國家篩選與可縮放地圖；未核實欄位維持標示，不以名次排序。Mac 套件是供在 macOS 15 以上、原生 Apple Silicon 或 Intel 環境製作 DMG 使用，目前沒有原生 Mac 驗收結果。

本次更新 Pillow、certifi 與建置用 setuptools，保留公開網路 80／443、DNS／轉址檢查、下載解析上限及日誌遮罩。[安全政策與回報](https://github.com/applehitmyhead-svg/MateriaRadar/blob/main/SECURITY.md)。

## 發行與保留原則

此 Repo 是唯一的安裝檔來源；原始碼 Repo 的新版 Release 只提供下載連結，避免重複存放大型檔案。保留最新發行與一版歷史回復資料，淘汰較舊重複資產。歷史版本不是安全更新建議版本。

`tools/generate_manifest.py` 使用標準函式庫，從已通過驗證的資產產生 `latest.json`，核對 SHA-256、版本與建置資訊。先上傳全部檔案至草稿 Release，校驗後才發布；不可混用不同建置的清單或雜湊。

```text
python tools/generate_manifest.py --release-dir path/to/verified-release
```

通道工具以 MIT 開放；上游價格、資料庫內容、圖資及第三方套件不因此重新授權為 MIT。
