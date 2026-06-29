# 新北市噪音車管理系統 V25 Export Center

本版整合三個跳轉平台資料分類與匯出功能：

- 外勤回報平台：https://out115.zeabur.app/
- 成果查詢系統：https://noise115.zeabur.app/
- 百大熱點平台：https://ntpcnoisely.zeabur.app/login

## 新增功能

- 後台「最新匯出中心」
- 匯出全資料 Excel
- 匯出全資料 JSON
- 分類匯出：成果、百大點位、設備、陳情
- 下載三平台匯入匯出範本

## 後台

```text
/admin.html
```

## 匯出 API

```text
/api/admin/export/unified-xlsx
/api/admin/export/unified-json
/api/admin/export/template-xlsx
/api/admin/export/results-xlsx
/api/admin/export/hotspots-xlsx
/api/admin/export/equipment-xlsx
/api/admin/export/complaints-xlsx
```

## 部署

環境變數沿用 V24：

```env
ADMIN_PASSWORD=請設定後台密碼
SESSION_SECRET=請設定64字元以上隨機字串
PUBLIC_BASE_URL=https://newtaipeinoise.zeabur.app
DASHBOARD_URL=https://noise115.zeabur.app
FIELD_REPORT_URL=https://out115.zeabur.app
HOTSPOT_URL=https://ntpcnoisely.zeabur.app/login
GOOGLE_SHEET_XLSX_URL=https://docs.google.com/spreadsheets/d/<SHEET_ID>/export?format=xlsx
GSHEET_SYNC_INTERVAL_MIN=60
LINE_CHANNEL_ACCESS_TOKEN=你的LINE長期Token
LINE_CHANNEL_SECRET=你的LINE Secret
```

部署後檢查：

```text
/healthz
```

應顯示：

```json
{"ok":true,"service":"newtaipei-noise-control-system-v25-export-center"}
```
