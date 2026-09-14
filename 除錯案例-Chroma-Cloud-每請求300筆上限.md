# 除錯案例：Chroma Cloud「345 exceeds limit of 300」— 每請求上限，不是總用量

> 背景：2026-09-14，pipeline 的 indexer 連續被 `Quota exceeded: 'Number of records' ... current usage of 345 exceeds limit of 300` 攔截。訊息看起來像「額度用盡」，團隊一路追查殘留資料、懷疑跨 database，最後發現是**單次 upsert 請求**的筆數上限。本文記錄完整誤判路徑、正確解法與經驗法則，避免重蹈。對應 issue #25、PR #31。

## 錯誤訊息

```
indexer failed: Quota exceeded: 'Number of records' exceeded quota limit for
action 'Upsert': current usage of 345 exceeds limit of 300.
https://trychroma.com/request-quota-increase?...&quota=NumRecords&current=300&request=345
```

## 正確根因（官方文件）

[Chroma Cloud Quotas & Limits](https://docs.trychroma.com/cloud/quotas-limits)：

| 配額 | 限制 |
|---|---|
| Maximum records per write（upsert） | **300 / 每次請求** |
| Maximum records per read（get/query） | **300 / 每次請求** |
| Maximum records per collection（總量） | 5,000,000 |

關鍵解讀：

- 「current usage of 345」的 **345 = 這次 upsert 請求送出的 records 數**，不是已用量。本次 batch 中一份 PDF（`116行政院人事行政總處主管中央公教人員急難救助基金預算案.pdf`）單獨切出 345 個 chunks，`indexer.py` 一次 upsert 全送 → 被攔。
- 錯誤 URL 的 `current=300&request=345` 其實已暗示：`current` 是上限 300、`request` 是本次請求的 345——只是訊息文字寫成 "current usage"，誤導成總量解讀。
- **讀取端同樣截斷**：單次 `get`/`query` 最多回傳 300 筆。不分頁時不會報錯，而是**靜默少算**——這比寫入端更危險。

## 誤判路徑回顧

| 步驟 | 當時的推論 | 為什麼錯 |
|---|---|---|
| 1 | 「額度用盡」→ 寫 `cleanup_old_kb_runs.py` 全刪 | 刪完錯誤依舊，因為根本不是總量問題 |
| 2 | 「殘留在其他 collection」→ kb-cleanup 加 `inspect` | 該 database 只有 1 個 collection 且 0 筆 |
| 3 | 「跨 database 計額度」→ tenant 級 inspect | tenant 內根本沒有殘留；此時才回頭查官方文件 |

每一步在當時看起來都合理，因為錯誤訊息的 "current usage" 字樣強烈指向總量。**最大的線索其實是：無論怎麼刪，數字永遠固定在 345**——總量型額度刪資料後會下降；請求型數字永遠等於「這次請求送了幾筆」。

## 修復（PR #31）

| 腳本 | 修正 |
|---|---|
| `indexer.py` | upsert 每批 100 筆（`UPSERT_BATCH_SIZE`），繞過 per-write 300 上限 |
| `verify_index.py` | 稽核的 `collection.get` 改 limit/offset 分頁（每頁 250） |
| `cleanup_old_kb_runs.py` | 分組讀取同樣分頁 |

`verify_index.py` 必須一起修的原因：單一 `kb_run_id` 版本超過 300 chunks 時（本例就是 345），不分頁的 `get` 只回前 300 筆 → 數量稽核把「實際 345」誤判為「實際 300 ≠ 期望 345」而驗收失敗，且**沒有任何錯誤訊息**。

## 遺留工具（對本次問題無關，但對做法 B 有用）

- `cleanup_old_kb_runs.py` + `kb-cleanup` workflow（`dry-run` / `keep-active` / `all` / `inspect`）：做法 B 長期累積舊版本時的手動清理與盤點工具（issue #25）。
- 已知小缺口：inspect 模式的 `kb_run_id` 統計未分頁，collection >300 筆時統計會被截斷（診斷用途，暫不處理）。

## 經驗法則

1. **遇 quota 錯誤，先讀官方 quotas-limits 頁**，並仔細看錯誤 URL 的 query 參數（`quota=`、`current=`、`request=`），它們通常比訊息文字誠實。
2. **數字不動就是線索**：刪完資料額度數字仍不變 → 八成不是總量型配額。
3. **雲端 API 的讀取端也可能有 per-request 上限**，且截斷時不報錯——所有「全量讀取」都應分頁，並用「短頁即最後一頁」判斷終止。
4. 破壞性操作（全刪）一律先 `--dry-run`，且保留「無明確保留目標時拒絕全刪」的安全門檻。
