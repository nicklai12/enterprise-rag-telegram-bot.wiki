# Tracking Issue 使用慣例（issue 當索引，細節留在原處）

> 背景：tracking issue #1 在每個 phase 都貼上完整測試輸出、驗證表格與假設清單，留言越來越長、難以翻閱。本文記錄改善後的慣例。

## 核心原則：讓 issue 變成「索引」，細節留在它該在的地方

| 內容 | 應該放哪 |
|---|---|
| Phase 狀態總覽（誰做了、PR 編號、合併了沒） | **tracking issue 的內文**（原地編輯，單一真相來源） |
| 驗證輸出、測試結果、設計假設 | PR 描述 + `docs/evidence_report_phaseXX.md` |
| 需要來回討論的設計抉擇 | PR review comment 或 Discussion，收斂後只把結論更新回 issue 內文 |
| 每個 phase 的事件通知 | issue 留言，**一則一行**就好 |

## 具體作法

### 1. issue 內文是活的看板

issue 內文可無限次編輯。每個 phase 完成時**編輯內文打勾**，而不是再貼一長串留言：

```markdown
## 總進度
- [x] Phase 0 契約與骨架 — PR #2 ✅ 已合併
- [x] Phase 1a doc_classifier — PR #3 ✅ 已合併
- [ ] Phase 2c embedder
```

### 2. 留言只留事件、不留內容

- 完成請審核：一行「Phase 2c 完成，PR #7，假設見 PR 描述」
- 合併確認：一行「PR #7 已合併（commit xxx）」
- 完整測試輸出、比較表不重複貼上——證據報告裡已經有

### 3. 討論跟追蹤分離

需要來回討論的設計議題放 PR review 或 Discussion；tracking issue 只記錄「結論是什麼」。

### 4. 只留一個看板真相來源

`docs/dev_board.md`（repo 內）與 tracking issue（GitHub 上）內容重複、各自維護容易漂移。擇一為主：

- 以 issue 內文為主：每個 phase 更新時同步編輯，dev_board 移除或改為連結。
- 或以 dev_board 為主：issue 內文只放連結。

## 反例（本專案實際發生過）

Phase 2b 的 issue 留言貼了 6 項測試逐一 PASSED、chunk_size 對照表、schema 驗證輸出——這些內容在 `docs/evidence_report_phase2b.md` 與 PR #5 描述中已存在，貼進 issue 只是多一份要維護的副本。改善後同樣資訊只需一行：「Phase 2b 完成，PR #5，驗證與假設見證據報告」。
