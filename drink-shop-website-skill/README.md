# 飲料店網站 Skill

給 Codex 使用的可重複使用 Skill，附上一套可直接開啟的「青沐茶所」一頁式網站範本。

## 功能

- 飲料店品牌首頁、菜單分類、品牌故事與門市資訊
- 手機與電腦響應式版面、手機折疊選單
- 單一 HTML 檔案，無 npm 安裝需求
- 引導代理依品牌資料客製化，並以環境提供的工具協助部署

## 安裝

將本儲存庫的 `skills/drink-shop-website` 整個資料夾複製到 Codex 的個人 skills 目錄（通常為 `~/.codex/skills/`，若設定 CODEX_HOME 則為該目錄下的 `skills/`）。依執行環境重新載入 skills 或開啟新對話。

也可以把本 GitHub 儲存庫網址及 `skills/drink-shop-website` 路徑交給 Codex 的 skill-installer 安裝。

## 使用範例

```text
使用 $drink-shop-website，幫「山間茶室」做一頁式網站。
主色是墨綠與白，主打烏龍鮮奶茶，先使用示範菜單。
包含手機與電腦版面，完成後協助上線。
```

```text
使用 $drink-shop-website，把範本改成我們店的品牌。
以下是店名、菜單、門市與 LINE 訂購網址：……
```

## 查看原始 Demo

直接以瀏覽器開啟 `skills/drink-shop-website/assets/starter/index.html`。
內附內容全部是示範資料，不代表真實店家資訊。範本的 CSS 飲品插畫不需要外部素材。

## 儲存庫結構

```text
skills/drink-shop-website/
├── SKILL.md
└── assets/starter/index.html
```

Skill 本身不提供主機、網域、付款或訂單後台。部署需要執行環境提供相應工具與權限。套件不含原 Demo 的網站識別、Git 設定或帳號憑證。

## 上傳 GitHub

將本資料夾內容上傳到你的 GitHub 儲存庫根目錄，保留 `skills/drink-shop-website/` 的結構即可。此套件不會自動建立儲存庫或上傳。
