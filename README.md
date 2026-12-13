# 成大獎學金監測

自動監控成大校內獎學金與補助公告來源，依關鍵字篩選、分類並產生追蹤報告，掌握申請截止時間。

**功能**：多來源公告抓取、獎學金關鍵字比對、專題/研究條件標記、可申請清單 CSV、每次監控產生 Markdown 報告。

**技術**：Node.js · 網頁抓取 · 規則分類

---


## 執行監控

```powershell
node monitor_scholarships.js
```

## 主要檔案

- `monitor_sources.md`：監控來源、關鍵字、分類規則與已確認子頁。
- `scholarship_watch.csv`：可申請或值得追蹤的獎學金/補助連結。
- `application_ideas.md`：每筆獎學金的申請想法與專題成果包裝策略。
- `monitor_results/`：每次監控產生的 Markdown 報告。

## 目前判斷規則

腳本會先抓每個來源頁面，再找出標題或網址含有下列核心詞的連結：

```text
獎學金
獎助學金
助學金
補助
scholarship
grant
subsidy
```

如果標題同時含有下列詞，會在「是否要求專題/研究/成果」欄位加上標記：

```text
專題
成果
研究
競賽
論文
project
research
competition
thesis
```

## 監控報告與狀態判讀

- **來源狀態記錄**：每次監控在 `monitor_results/` 產生 Markdown 報告，逐一記錄各來源的抓取狀態；來源回應異常時，報告載明「狀態：失敗」、HTTP 狀態碼（若有）與錯誤訊息，主控台同步輸出 `FAIL`，其餘來源照常完成檢查。
- **新連結辨識**：`scholarship_watch.csv` 以連結 URL 去重，新出現的 URL 自動新增至追蹤清單。
- **追蹤清單管理**：可申請與值得追蹤的獎學金／補助彙整於 CSV，搭配 `application_ideas.md` 記錄申請想法與成果包裝策略。

## 監控來源

- 監控來源、關鍵字、分類規則與已確認子頁彙整於 `monitor_sources.md`。
- 監控清單涵蓋成大獎學金系統入口與查詢頁、KUAP 及各單位公告頁，依核心關鍵字篩選獎學金、獎助學金、助學金與補助連結。

---

作者 Sean — 作品集 https://yoya9933.page
