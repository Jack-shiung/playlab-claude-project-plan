# project backup
- plan | MR  

## 備份 plans

用 `copy-plans.sh` 把 `/Users/jack/Desktop/project/plans` 的內容複製到此專案的 `plans/`。

1. 在此專案根目錄預覽會複製哪些檔案（不會寫入）：

   ```bash
   ./copy-plans.sh -n
   ```

2. 確認後執行複製：

   ```bash
   ./copy-plans.sh
   ```

需要其他路徑時，可自訂來源與目的地：

```bash
./copy-plans.sh 來源 目的地
```

### 注意事項

- 同名但內容不同的檔案會被來源版本覆蓋，請勿直接修改 `plans/` 裡的檔案。
- 來源已刪除的檔案，在 `plans/` 裡仍會保留。
- `.DS_Store` 不會複製。
