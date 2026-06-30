# AutoSchedulingSystem

## 用途
純前端單檔自動排班系統，採 15 條排班規則（做2休2大夜輪替、A/B 班、假日保護、跨月連續性等）。v1 為基礎版，v2 加入 Excel I/O 與跨月連續性。

## 主要檔案
- `AutoSchedulingSystem.html` — v1 基礎版
- `AutoSchedulingSystem_v2.html` — v2（多 SheetJS Excel 匯入/匯出 + 跨月連續性）
- `schedule_2026-04.json` — 2026-04 排班結果與人員設定備份（內含真實同事姓名）
- `image.png` — 行事曆參考圖

## 對外可複用功能
- 15 條排班規則 JS 實作（特別是 Rule 12 大夜配額、Rule 14 假日輪替公平性、Rule 7 跨月修正）
- localStorage 班表歷史紀錄模式
- SheetJS Excel I/O（v2）
- Glassmorphism 深色 UI

## 依賴
SheetJS (xlsx)（CDN）

## 開發備註
- A/B 班基準日：2026-01-01 是 A 班
- 與 `assist-robot` / `assist-robot2` 是同一個排班問題的「純前端 vs Streamlit」兩種實作
- `schedule_2026-04.json` 是 Allen 4 月實際使用的設定備份，含真實同事姓名 — 移到公開 repo 前需評估
