# Simple Fast Translation - 簡潔快速翻譯

[English](README.md)

一個輕量、響應式的 macOS 應用落地頁。使用純 HTML、CSS 和 JavaScript 構建，無需任何框架即可快速部署。

## 功能特點

- 🎯 響應式設計，完美適配桌面端與移動端
- 📱 一鍵翻譯，選中文字即可翻譯
- ⌨️ 快捷鍵翻譯，高效便捷
- 🖼️ 支援觸控手勢的圖片輪播
- 🌐 多語言翻譯支援
- 🔒 完全離線運行，保護隱私
- 🚀 無外部依賴，加載極速

## 技術棧

- **純 HTML5 / CSS3 / JavaScript** — 無需任何框架
- **CSS Flexbox** — 彈性佈局，適配各種螢幕尺寸
- **CSS Scroll Snap** — 原生輪播滾動效果

## 項目結構

```
.
├── web/                # 網頁前端原始碼
│   ├── index.html      # 主頁面
│   ├── privacy.html    # 隱私政策頁面
│   └── images/
│       ├── app-icon.png
│       ├── screenshot-*.jpg
│       └── *-badge.svg
├── .gitignore
├── LICENSE             # MIT 許可證
├── README.md
└── README-zh.md
```

## 快速開始

1. 克隆此倉庫：
   ```bash
   git clone <repo-url>
   ```
2. 替換 `web/images/` 中的圖片資源：
   - `app-icon.png` — 應用圖標
   - `screenshot-*.jpg` — 應用截圖
   - `*-badge.svg` — 商店下載徽章
3. 編輯 `web/index.html` 自訂內容：
   - 應用名稱與描述
   - 下載鏈接
   - 功能列表
   - 聯絡資訊
   - 頁腳信息

## 自訂指南

### 🎨 顏色主題
在 `web/index.html` 的 `<style>` 區塊中修改：
- 頁面背景：`#f8f9fa`
- 頁腳背景：`#2c3e50`
- 描述文字：`#666`

### 📐 響應式斷點
- **手機**：≤ 768px（單列佈局）
- **平板**：769px ~ 1024px（雙列輪播）
- **桌面**：≥ 1025px（三列輪播）

## 許可證

本項目採用 **MIT 許可證** — 詳見 [LICENSE](LICENSE) 文件。

## 聯絡方式

如有任何問題或建議，請通過以下方式聯絡：
- 📧 xu42.cn+simpletranslate@gmail.com
- 💬 提出 Issue