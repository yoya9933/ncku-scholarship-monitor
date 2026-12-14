<div align="center">

# 成大獎學金公告監測 · NCKU Scholarship Monitor

**零依賴的 Node.js 自動監測腳本 — 定期抓取成大校內 9 個獎學金與補助公告來源，依關鍵字篩選分類、CSV 去重追蹤並產出 Markdown 狀態報告**

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=flat-square&logo=node.js&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-0ea5e9?style=flat-square)
![Output](https://img.shields.io/badge/Output-CSV%20%2B%20Markdown-6366f1?style=flat-square)
![Encoding](https://img.shields.io/badge/Charset-UTF--8%20%2F%20Big5-f59e0b?style=flat-square)

</div>

---

## 核心功能

- **多來源公告自動抓取**：涵蓋成大官網 All Notices、生輔組、成大獎學金系統、KUAP 公告平台、水利系官網、工學院公告及袁福國學長獎助學金子頁共 9 個官方來源。
- **智慧編碼與連結解析**：自動偵測 `UTF-8`／`Big5` 網頁編碼並擷取頁面連結與標題。
- **雙層關鍵字篩選與標記**：先以核心獎補助關鍵字過濾公告，再自動標記是否涉及「專題／研究／競賽／論文」等申請條件。
- **去重追蹤與狀態報告**：自動以 URL 去重更新 `scholarship_watch.csv`，並於 `monitor_results/` 產出帶時間戳記的 Markdown 報告；單一來源連線失敗時詳實記錄 HTTP 狀態與錯誤訊息，不中斷其餘來源檢查。

---

## 專案結構

```text
ncku-scholarship-monitor/
├── monitor_scholarships.js   # 主監測腳本（零外部依賴，使用原生 fetch）
├── monitor_sources.md        # 監控來源清單、關鍵字與分類規則說明
├── scholarship_watch.csv     # URL 去重後的可申請／追蹤獎學金清單
├── application_ideas.md      # 各筆獎學金的申請想法與專題成果包裝策略
└── monitor_results/          # 每次執行自動產生的 Markdown 掃描報告
```

---

## 快速開始

環境需求：**Node.js >= 18**（使用內建 `fetch`，無須安裝任何第三方套件）。

```bash
node monitor_scholarships.js
```

執行後主控台會即時顯示每個來源的抓取狀態（`OK`／`FAIL`），並自動寫入最新報告至 `monitor_results/` 及更新 `scholarship_watch.csv`。

---

## 判斷與分類規則

### 1. 核心篩選關鍵字
連結標題或網址包含下列任一詞彙即納入篩選：

```text
獎學金 · 獎助學金 · 助學金 · 補助 · scholarship · grant · subsidy
```

### 2. 專題／研究／成果條件標記
若標題同時符合下列詞彙，會在輸出報告與追蹤表中的「是否要求專題／研究／成果」欄位自動標記：

```text
專題 · 成果 · 研究 · 競賽 · 論文 · project · research · competition · thesis
```

---

## 報告與追蹤工作流

1. **來源狀態判讀**：每次監控產生的 Markdown 報告會逐一列出 9 個來源的抓取狀態；若某來源異常，報告會載明「狀態：失敗」、HTTP 狀態碼與錯誤訊息，其餘來源照常完成。
2. **新公告辨識**：`scholarship_watch.csv` 以連結 URL 作為鍵值去重，新發現的獎學金公告會自動附加至追蹤清單。
3. **申請策略整理**：搭配 [`application_ideas.md`](./application_ideas.md) 記錄各筆獎學金的申請切入點與專題成果包裝方向，完整來源清單請見 [`monitor_sources.md`](./monitor_sources.md)。

---

## 作者

Sean — [作品集](https://yoya9933.page)
