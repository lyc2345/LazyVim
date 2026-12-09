# Snacks Explorer

這份小抄整理 `Snacks Explorer` 最常用的操作。
鍵位依 LazyVim 鎖定版本附的 Snacks 原始碼確認；實際安裝的版本若更新過，以 explorer 內按 `?` 顯示的說明為準。

## Open

- `<leader>e`: 開關 explorer（root dir）
- `<leader>E`: 開關 explorer（cwd）
- `:lua Snacks.explorer()`
- `:lua Snacks.explorer.reveal()`: 在 explorer 裡定位目前檔案

## Navigation

- `j` / `k`: 上下移動
- `<CR>` / `l`: 開啟檔案或展開資料夾
- `<C-s>`: 水平 split 開啟檔案
- `<C-v>`: 垂直 split 開啟檔案
- `h`: 收起資料夾
- `<BS>`: 回到上一層
- `.`: 聚焦目前節點
- `Z`: 關閉所有已展開資料夾

## File Actions

- `a`: 新增檔案 / 資料夾
- `r`: 重新命名
- `d`: 刪除
- `c`: 複製
- `m`: 移動
- `o`: 用系統預設程式開啟

## Yank / Paste

- `y`: 複製選取項目
- `p`: 貼上
- `u`: 更新 / 重新整理

## Search / Tools

- `<leader>/`: 在目前項目資料夾內 grep
- `<C-t>`: 在目前項目資料夾開 terminal
- `<C-c>`: 把 tab 的工作目錄切到目前項目資料夾
- `P`: 開關預覽
- `<C-f>`: 預覽視窗往下捲動（不是 grep）

## Git / Diagnostics

- `]g` / `[g`: 下一個 / 上一個 git 變更
- `]d` / `[d`: 下一個 / 上一個 diagnostic
- `]w` / `[w`: 下一個 / 上一個 warning
- `]e` / `[e`: 下一個 / 上一個 error

## Toggles

- `H`: toggle hidden（顯示 `.env` 這類隱藏檔）
- `I`: toggle ignored（顯示被 `.gitignore` 忽略的檔案）
- `<A-f>`: toggle follow（自動跟隨目前檔案）

目前設定（`lua/plugins/editor.lua`）預設就顯示 hidden 和 ignored 檔案，`H` / `I` 是用來暫時關掉。

## Useful Lua

```lua
Snacks.explorer.open({ cwd = vim.fn.expand("%:p:h") })
```

用目前檔案所在資料夾作為 explorer 起點。

```lua
Snacks.explorer.reveal()
```

在 explorer 裡定位目前檔案。
