# github-workflows

共用的 GitHub Actions 流程。各專案引用這裡的 workflow，修正一次就能套用到所有專案。

| workflow | 做什麼 |
|---|---|
| `required-checks` | 必要檢查「受保護路徑」「審查通過」 |
| `merge-gate` | 判斷能不能自動合併；倒數、取消、合併後通知 |
| `discord-notify` | 審核完成時發 Discord |
| `human-attention` | 新增人工介入標籤時，留言寫要做什麼並發 Discord |
| `board-sync` | 標籤變動時同步 GitHub Projects 看板 |

CI（lint、建置、測試）和專案設定都留在各專案，這裡不放。

## 怎麼引用

把 `examples/` 的檔案放進專案的 `.github/workflows/`，檔名和 `name:` 不要改（workflow 之間靠名稱互相觸發），再改 `with:` 的設定：

- `required-checks.yml` 的 `PROTECTED_PATHS`：受保護路徑，`.github/workflows/` 一定要留
- `merge-gate.yml` 的排除條件；必要檢查所在的 workflow 名稱不是 `ci` 時，也改 `on.workflow_run.workflows`

觸發時機、權限與設定寫在各專案的檔案，所以這幾項有變動時，各專案還是要改。

Secret 都放在各專案，由引用的檔案傳進來：

| Secret | 沒設時 |
|---|---|
| `DISCORD_WEBHOOK_URL` | 不發 Discord 通知 |
| `PROJECT_TOKEN` | 不同步看板 |
| `MERGE_TOKEN` | 照樣自動合併，但合併後目標分支的 CI 不會跑，issue 不會自動關閉 |

通知裡的專案名稱讀各專案的 Actions 變數 `PROJECT_NAME`。

## 版本

- 一般修正：移動 `v1` 標籤，引用 `@v1` 的專案自動套用
- 大改版（專案要跟著改，或行為會改變）：發 `v2`，`v1` 保留；各專案自己開 PR 改成 `@v2`
- 有 `v2` 之後，`v1` 只修「會誤合併」和「通知寫錯」
- 每次發版另外加一個不會移動的標籤（例如 `v1.0.0`），要固定版本或退回時使用

## 回報問題

這個 repo 不開放 Issues 與外部 PR。
