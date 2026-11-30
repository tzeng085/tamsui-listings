# 淡水好房輕鬆找 物件資料

App 網址：https://yarrow-mountain-flame-fair.grok.me（2026-11-30 起；舊網址 https://dream-zippy-bay-ocean.grok.me 為舊版）

每天中午自動從永慶房仲網公開資料更新新北市淡水區物件（僅基本資料與物件連結）。

## 檔案
- `listings.json`：物件清單。每筆含 `firstSeen`（首次／重新上架日期 YYYY-MM-DD；2026-10-20 為資料庫起始日，代表當天或更早已在架）、`priceChangedAt`（最近一次改價日期，有改過價才有）、`lastPrice`（改價前價格）。
- `today.json`：當日更新摘要（`date`、`count`、`addedCount`、`priceDropCount`、`priceRaiseCount`、`removedCount`、`added[]`、`priceDrops[]`（含 `oldPrice`/`newPrice`）、`priceRaises[]`）。
