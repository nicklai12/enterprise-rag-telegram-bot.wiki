# 多 Session 並行開發的建議作法（worktree + branch 紀律）

> 本文記錄 Phase 2a/2b 並行開發時踩到的實際問題與改善建議，供後續各 Phase 的 session 參考。

## 背景：我們踩到什麼問題

Phase 2a（parser.py）與 Phase 2b（chunker.py）由兩個 session 從同一個 base commit 平行開發，使用**共享 working directory** 的方式，結果：

1. **工作目錄被切走**：一個 session 執行 `git checkout` 切換分支時，另一個 session 的 HEAD 跟著變動，untracked 檔案變成「憑空出現」。
2. **untracked 檔案互相阻擋**：切回分支時，Git 拒絕覆蓋另一個 session 留下的同名 untracked 檔案，需要先逐一比對內容、刪除後才能切換。
3. **平行修改同一檔案產生衝突**：兩個分支都更新了 `docs/dev_board.md` 的狀態列，PR 合併時必須人工解衝突。

## 建議作法：git worktree + 並行紀律

### 1. 每個 phase 一個 worktree + 一個 branch

同一個 repo、共享 object store，但每個 session 有獨立的工作目錄與獨立 HEAD，可真正同時在不同分支上工作：

```bash
git worktree add ../rag-phase2c -b phase2c-embedder origin/main
git worktree add ../rag-phase3a -b phase3a-indexer origin/main
```

在 Claude Code 中也可以直接對 agent 說「在 worktree 中工作」，會使用內建的 worktree 隔離機制。

### 2. 檔案所有權切分（worktree 只解決一半）

worktree 解決了 working directory 的問題，但 **git 層面的衝突要靠紀律**：

- 每個 session **只改自己的程式碼、測試、證據報告**（`docs/evidence_report_phaseXX.md`）。
- **`docs/dev_board.md` 是全 repo 的共享檔**，最容易衝突。建議由「最後合併的人」或「整合用 session」統一更新，不要在各分支搶改。
- 分支生命週期要短：從最新的 `origin/main` 開 branch → 開 PR → 審核 → 合併 → 刪 branch。PR 越小、存活越短，衝突機率越低。
- 事先約定合併衝突由誰負責 rebase／解衝突，避免兩邊同時搶著解。

### 3. 依依賴關係決定能不能並行

| 關係 | 例子 | 建議 |
|---|---|---|
| 無依賴 | Phase 0 / 1a / 1b | 可放心並行（worktree） |
| 弱依賴（可容忍對方不存在） | 2a parser ↔ 2b chunker（chunker 對 parser manifest「存在才讀」） | 可並行，但介面慣例要先講好 |
| 強依賴（資料流上下游） | 2c embedder → 3a indexer → 3b verify | **串行**，或等上游合併後再開下游 |

## 本專案的建議排程

- **可並行**：無依賴的基礎 phase。
- **半並行**：弱依賴組合（如 2a/2b、3a/3c），worktree + 檔案所有權切分 + 短 PR。
- **必串行**：embedder → indexer → verify_index 資料流，以及 Phase 6 端到端驗收。

## 參考

- Phase 2b 證據報告：`docs/evidence_report_phase2b.md`（含本次衝突的實際處理記錄）
- Git worktree 文件：https://git-scm.com/docs/git-worktree
