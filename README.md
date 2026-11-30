# MateriaRadar · 原料海巡雷達 公開更新通道

最新版 **0.3.24（2026-12-01 來源修復）**，提供完整 Windows x64 安裝檔、可攜包、資料庫、八份同快照 Excel，以及 Mac 本機製作套件。

- [下載最新版](https://github.com/applehitmyhead-svg/MateriaRadar-Updates/releases/latest)
- [Windows 完整版安裝檔](https://github.com/applehitmyhead-svg/MateriaRadar-Updates/releases/download/v0.3.24/MateriaRadar-0.3.24-windows-x64-setup.exe)
- [版本資訊 latest.json](https://github.com/applehitmyhead-svg/MateriaRadar-Updates/releases/latest/download/latest.json)
- [完整程式碼與 MIT 授權](https://github.com/applehitmyhead-svg/MateriaRadar)
- [本輪來源查核與未恢復項目](https://github.com/applehitmyhead-svg/MateriaRadar/blob/main/docs/development/source-repair-20261201.md)

修正生意社、卓創、Methanex、苯、甲縮醛、輕蠟、雙環戊二烯來源處理，以及海關歷史分段續跑與限流。250 條曾失敗序列中 247 條成功、3 條仍受來源限制，詳見查核紀錄；保留既有資料，不補零或以不同口徑取代。

下載和程式內更新不需 GitHub 登入或權杖。設定按「檢查最新版本」即可下載並驗證更新；升級保留使用者資料庫、設定及 Excel 輸出。安裝包不強制覆蓋使用者已存在的資料庫。Windows 尚無程式碼簽章，可能顯示 SmartScreen 提示。

本版內含 **538,205 筆報價與修訂**，資料快照 **719893**。最近成功取得來源資料為 **2026-11-30T19:16:12.797Z**，不代表每項商品都有同日報價。七本產業明細與價格總表均由相同快照產生，位於安裝目錄的 Excel 資料夾。原始網頁回應及私人執行日誌不隨資料庫發送。

介面支援繁中、英文、日文、韓文。供應商目錄含 893 家生產商、1,665 筆廠區關聯、國家篩選與可縮放地圖；未核實欄位維持標示，不以名次排序。Mac 套件供在 macOS 15 以上、原生 Apple Silicon 或 Intel 環境製作 DMG，目前沒有原生 Mac 驗收結果。

保留公開網路 80／443、DNS／轉址檢查、下載解析上限及日誌遮罩。[安全政策與回報](https://github.com/applehitmyhead-svg/MateriaRadar/blob/main/SECURITY.md)。

## 發行與保留原則

此 Repo 是安裝檔的集中來源；原始碼 Repo 的新版 Release 只提供下載連結，避免重複存放大型檔案。回復用歷史版本不代表安全更新建議版本。

`tools/generate_manifest.py` 從通過驗證的資產產生 `latest.json`，核對 SHA-256、版本與建置資訊。先上傳全部檔案至草稿 Release，校驗後才發布。

通道工具以 MIT 開放；上游價格、資料庫內容、圖資及第三方套件仍依[各來源條款](https://github.com/applehitmyhead-svg/MateriaRadar/blob/main/THIRD_PARTY_NOTICES.md)。
