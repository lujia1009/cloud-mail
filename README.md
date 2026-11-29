
<p align="center">
    <img src="doc/demo/logo.png" width="80px" />
    <h1 align="center">Cloud Mail</h1>
    <p align="center">基於 Cloudflare 打造的簡潔響應式電子郵件服務，支援郵件寄送及附件收發 🎉</p>
    <p align="center">
        繁體中文（臺灣） | <a href="/README-en.md" style="margin-left: 5px">English</a>
    </p>
    <p align="center">
        <a href="https://github.com/maillab/cloud-mail/tree/main?tab=MIT-1-ov-file" target="_blank">
            <img src="https://img.shields.io/badge/license-MIT-green" />
        </a>
        <a href="https://github.com/maillab/cloud-mail/releases" target="_blank">
            <img src="https://img.shields.io/github/v/release/maillab/cloud-mail" alt="releases" />
        </a>
        <a href="https://github.com/maillab/cloud-mail/issues">
            <img src="https://img.shields.io/github/issues/maillab/cloud-mail" alt="issues" />
        </a>
        <a href="https://github.com/maillab/cloud-mail/stargazers" target="_blank">
            <img src="https://img.shields.io/github/stars/maillab/cloud-mail" alt="stargazers" />
        </a>
        <a href="https://github.com/maillab/cloud-mail/forks" target="_blank">
            <img src="https://img.shields.io/github/forks/maillab/cloud-mail" alt="forks" />
        </a>
    </p>
    <p align="center">
        <a href="https://trendshift.io/repositories/20459" target="_blank">
            <img src="https://trendshift.io/api/badge/repositories/20459" alt="trendshift">
        </a>
    </p>
</p>

## 專案介紹

只需要一個網域名稱，就能建立多個不同的電子郵件信箱，提供類似主流電子郵件平台的服務。

本專案支援部署至 Cloudflare Workers，能有效降低伺服器成本，讓你輕鬆架設專屬的電子郵件服務。

## 專案展示

- [線上展示](https://skymail.ink)
- [部署說明文件](https://doc.skymail.ink)

| ![](/doc/demo/demo1.png) | ![](/doc/demo/demo2.png) |
|-----------------------|-----------------------|
| ![](/doc/demo/demo3.png) | ![](/doc/demo/demo4.png) |

## 功能介紹

- **💰 低成本使用**：可部署至 Cloudflare Workers，有效降低伺服器營運成本。

- **💻 響應式設計**：採用響應式版面配置，自動適應桌面版及大多數手機瀏覽器。

- **📧 郵件寄送**：整合 Resend 郵件寄送服務，支援批次寄送郵件、內嵌圖片、附件寄送，以及查詢郵件寄送狀態。

- **🛡️ 管理員功能**：支援使用者及郵件管理，透過 RBAC 角色權限控管機制，管理功能存取權限及資源使用限制。

- **📦 附件收發**：支援郵件附件的寄送與接收，並使用 Cloudflare R2 物件儲存空間儲存及下載檔案。

- **🔔 郵件通知**：收到郵件後，可自動轉寄至 Telegram 機器人或其他電子郵件服務供應商的信箱。

- **📡 開放 API**：提供 API 介面，支援批次建立使用者，以及依多種條件查詢郵件。

- **🔢 驗證碼辨識**：整合 Workers AI，自動辨識電子郵件中的驗證碼。

- **📈 資料視覺化**：使用 ECharts 將系統資料、使用者及郵件數量成長趨勢，以圖表方式呈現。

- **🎨 個人化設定**：支援自訂網站標題、登入頁面背景及透明度。

- **🤖 人機驗證**：整合 Cloudflare Turnstile 人機驗證機制，防止機器人大量註冊帳號。

- **📜 更多功能**：持續開發中……

## 技術架構

- **部署平台**：[Cloudflare Workers](https://developers.cloudflare.com/workers/)

- **Web 框架**：[Hono](https://hono.dev/)

- **ORM 框架**：[Drizzle](https://orm.drizzle.team/)

- **前端框架**：[React](https://react.dev/)

- **UI 技術**：React + TypeScript

- **郵件寄送服務**：[Resend](https://resend.com/)

- **快取服務**：[Cloudflare KV](https://developers.cloudflare.com/kv/)

- **資料庫**：[Cloudflare D1](https://developers.cloudflare.com/d1/)

- **檔案儲存服務**：[Cloudflare R2](https://developers.cloudflare.com/r2/)

## 目錄結構

```text
cloud-mail
├── mail-worker                 # Worker 後端專案
│   ├── src
│   │   ├── api                 # API 介面層
│   │   ├── const               # 專案常數
│   │   ├── dao                 # 資料存取層
│   │   ├── email               # 郵件接收與處理
│   │   ├── entity              # 資料庫實體
│   │   ├── error               # 自訂例外處理
│   │   ├── hono                # Web 框架設定、中介軟體及全域例外處理
│   │   ├── i18n                # 多國語系支援
│   │   ├── init                # 資料庫及快取初始化
│   │   ├── model               # 回應資料封裝
│   │   ├── security            # 身分驗證與權限控管
│   │   ├── service             # 業務邏輯層
│   │   ├── template            # 訊息範本
│   │   ├── utils               # 工具函式
│   │   └── index.js            # 程式進入點
│   ├── pageckge.json           # 專案相依套件
│   └── wrangler.toml           # 專案設定檔
│
├── mail-react                  # React 前端專案
│   ├── src
│   │   ├── axios               # Axios 設定
│   │   ├── components          # 自訂元件
│   │   ├── echarts             # ECharts 元件匯入
│   │   ├── i18n                # 多國語系支援
│   │   ├── init                # 程式初始化
│   │   ├── layout              # 主要版面配置元件
│   │   ├── perm                # 權限驗證
│   │   ├── request             # API 請求介面
│   │   ├── router              # 路由設定
│   │   ├── store               # 全域狀態管理
│   │   ├── utils               # 工具函式
│   │   ├── views               # 頁面元件
│   │   ├── app.vue             # 程式進入元件
│   │   ├── main.js             # JavaScript 進入點
│   │   └── style.css           # 全域 CSS 樣式
│   ├── package.json            # 專案相依套件
└── └── env.release             # 專案設定檔
```

## 贊助支持

<a href="https://doc.skymail.ink/support.html">
    <img width="170px" src="./doc/images/support.png" alt="贊助支持">
</a>

## 授權條款

本專案採用 [MIT](LICENSE) 授權條款。

## 社群交流

[Telegram](https://t.me/cloud_mail_tg)
