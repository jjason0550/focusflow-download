# FocusFlow AI - Public Web/PWA Starter

此 Repository 目前包含依照對話中提供的 PWA 設定整理的公開入口網站範本。

## 目前檔案
- `index.html`：入口頁
- `manifest.json`：PWA 設定
- `sw.js`：Service Worker 快取
- `icons/icon.svg`：應用程式圖示

## 重要限制
這不是 FocusFlow AI 完整系統，也不是 Android APK。目前尚未提供 React/Vite 前端、Node/Express 後端、Python AI pipeline、資料庫設定與 Android/Capacitor 專案，因此不能由目前片段還原完整系統或產生具備原系統功能的 APK。

## 啟用 GitHub Pages
1. 開啟 Repository 的 **Settings → Pages**。
2. 在 **Build and deployment** 選擇 **Deploy from a branch**。
3. Branch 選 `main`，資料夾選 `/ (root)`，按 Save。
4. 等待部署完成後，使用 Pages 顯示的網址。

## 發布前請修改
- `index.html` 的 LINE 按鈕網址，換成你自己的官方帳號連結。
- 有正式 APK 後，才將「Android APK 尚未發布」改成真正的 Release APK 下載連結。
- 請勿把 `.env`、API Key、資料庫密碼、LINE Token 上傳到公開 Repository。
