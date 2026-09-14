# enterprise-rag-telegram-bot Wiki

企業 RAG 知識庫 + Telegram Bot 專案的開發共識與協作規範。

需求與設計的唯一來源是 repo 內的 `spec.md` 與 `system-map.md`，本 Wiki 只記錄**協作慣例與開發建議**。

## 頁面導覽

- [[多Session並行開發建議]] — worktree + branch 紀律，避免平行 session 互相踩踏
- [[Tracking-Issue使用慣例]] — tracking issue 當索引、細節留在 PR / 證據報告的留言慣例
- [[除錯案例-Chroma-Cloud-每請求300筆上限]] — 額度誤判的完整回顧：per-request 上限、靜默截斷、分頁與分批
