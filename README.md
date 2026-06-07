# 🏺 KUMO 雲品時尚選貨店

一個完整可運作的電商網站，包含前台購物流程與後台管理系統。  
使用 React 18 打造，零後端依賴，開箱即用。

---

## ✨ 功能總覽

### 🛍️ 前台（顧客端）
- **首頁**：Hero Banner、商品分類篩選、即時搜尋
- **商品瀏覽**：商品卡片列表、Hover 動效
- **商品詳情**：完整描述、庫存與銷量顯示
- **購物車**：增減數量、刪除品項、自動合計
- **結帳流程**：填寫收件資訊、付款方式選擇
- **訂單確認**：成立後顯示訂單編號與明細

### 🏪 後台管理系統（密碼：`admin123`）
- **儀表板**：總商品/訂單/待處理訂單/營業額統計、熱銷排行、最新訂單
- **商品管理**：查看、編輯（名稱/價格/庫存/描述）、刪除商品
- **新增商品**：填表後立即上架，前台即時同步
- **訂單管理**：按狀態篩選、一鍵更新訂單狀態

---

## 🚀 快速開始

### 1. Clone 專案

```bash
git clone https://github.com/你的帳號/kumo-shop.git
cd kumo-shop
```

### 2. 安裝依賴

```bash
npm install
```

### 3. 啟動開發伺服器

```bash
npm start
```

開啟瀏覽器前往 [http://localhost:3000](http://localhost:3000)

---

## 📦 部署到 GitHub Pages

### 步驟 1：安裝 gh-pages

```bash
npm install --save-dev gh-pages
```

### 步驟 2：在 `package.json` 加入以下欄位

```json
{
  "homepage": "https://你的帳號.github.io/kumo-shop",
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build"
  }
}
```

### 步驟 3：部署

```bash
npm run deploy
```

完成！網站將發布在 `https://你的帳號.github.io/kumo-shop`

---

## 🌐 部署到 Vercel（推薦，最簡單）

1. 前往 [vercel.com](https://vercel.com) 並登入
2. 點擊「New Project」→ 匯入你的 GitHub repo
3. 框架選 **Create React App**，其他保持預設
4. 點擊「Deploy」

幾分鐘後即可取得公開網址。

---

## 📁 專案結構

```
kumo-shop/
├── public/
│   └── index.html          # HTML 入口，含 Google Fonts 載入
├── src/
│   ├── index.js            # React 入口點
│   └── App.jsx             # 主要應用程式（前台 + 後台全在這）
├── .gitignore
├── package.json
└── README.md
```

---

## 🔐 後台登入

| 帳號 | 密碼 |
|------|------|
| （任意） | `admin123` |

> 提示：點擊右上角「後台管理」按鈕即可進入登入頁。

---

## 🛠️ 技術棧

- **React 18** — 前端框架
- **React Hooks** — useState、useRef 管理狀態
- **Inline Styles** — 零 CSS 依賴，樣式全部內聯
- **Google Fonts** — Noto Sans TC / Noto Serif TC

---

## 📝 注意事項

- 資料為前端 in-memory 儲存，重新整理後會恢復預設資料。
- 若需要持久化資料，可串接 Firebase、Supabase 或自行建立後端 API。
- 商業使用請自行處理金流串接（綠界、藍新等）。

---

Made with ❤️ by KUMO Team
