# FastAPI + Supabase 數字記錄 Web App

這是一個簡單的 Full-stack 應用，使用者可以輸入數字，管理員可以在後台即時看到紀錄。

## 功能特點
- **FastAPI 後端**：提供 RESTful API 與頁面渲染。
- **Supabase 資料庫**：儲存數字紀錄。
- **即時更新 (Realtime)**：管理頁面利用 Supabase Realtime Channels 實作，無需重新整理即可看到新紀錄。
- **自動標示危險**：數值 >= 55 會以紅色背景標示。

## 目錄結構
- `app/main.py`: FastAPI 入口。
- `app/templates/`: HTML 頁面 (index, admin)。
- `app/static/`: CSS 樣式。
- `sql/init.sql`: Supabase 建表與 Realtime 啟用腳本。

## 本機執行步驟
1. 安裝套件：`pip install -r requirements.txt`
2. 設定環境變數：複製 `.env.example` 為 `.env` 並填入您的 Supabase 資訊。
3. 啟動伺服器：`uvicorn app.main:app --reload`
4. 訪問 `http://127.0.0.1:8000`。

## Supabase 設定步驟
1. 建立新專案。
2. 在 **SQL Editor** 執行 `sql/init.sql` 中的內容。
3. 確保 `numbers` 資料表的 Realtime 已啟用（腳本中已包含 `ALTER PUBLICATION`）。

## Render 部署步驟
1. 在 Render 建立新的 **Web Service** 並連結 GitHub 儲存庫。
2. 選擇環境為 **Python**。
3. **Build Command**: `pip install -r requirements.txt`
4. **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
5. 在 **Environment Variables** 新增：
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `APP_ENV=production`

## 注意事項
- 本專案 `/admin` 頁面目前未實作登入保護，僅供測試使用。
- 數值驗證已在前端與後端模型層級實作。
