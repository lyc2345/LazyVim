# LazyVim 快速上手（依你的 config 客製）

> 依據：`~/.dotfile/nvim`（LazyVim + telescope + mini-surround + dap.core + avante）、`~/.vim/keymap.vim`、`~/.vim/shortcutmap.vim`，並對照 LazyVim 原始碼（`lazy-lock.json` 鎖定版本、`dist/windows-pack` 內的 LazyVim 原始碼）。
> 限制：沒有實際執行 nvim，以下衝突判斷是靜態分析。每一項都附驗證指令，請以 `:verbose map` 的結果為準。

---

## 0. 先看這個：你的設定有幾個會讓你學錯的地方

學習前先處理，否則照 `KEYMAPS.md` 練會卡住。

| # | 問題 | 來源 | 影響 |
|---|------|------|------|
| 1 | `<leader><space>` 被改成「刪除行尾空白」，而且在 Neovim 內會報錯 | `~/.vim/keymap.vim`: `nnoremap <leader><space> :call whitespace#strip_trailing()<CR>`，由 `keymaps.lua` 在最後 `source`。該函式在 `~/.vim/autoload`，Neovim 的 runtimepath 不含 `~/.vim`，找不到函式（先前 session 的檢查結果） | `KEYMAPS.md` 的 Day 2 / Top 10 第一項不成立，按下去只會報錯。改用 `<leader>ff` |
| 2 | `<leader>ss` 被改成 `z=`（拼字建議） | `keymap.vim`: `map <Leader>ss z=` | `KEYMAPS.md` 寫 `<leader>ss` = 目前檔案 symbols，實際會被覆蓋。同理 `<leader>sa`（本為 autocommands）、`<leader>sn`、`<leader>sp` |
| 3 | ~~`qqqq` / `wwww` / `zqq`~~ 已從 `shortcutmap.vim` 移除（強制離開類的鍵）。`zwq`（`:wq`）仍在 | `shortcutmap.vim` | 不會再因誤觸而丟掉未存檔的修改 |
| 4 | 一批 `z` 開頭的自訂鍵蓋掉內建指令 | `shortcutmap.vim`: `zb`、`zc`、`za`、`zi`、`zr`、`zs`、`zh`、`zl`、`zd...` | 內建 `zb`（捲動）、`zc/za/zo`（摺疊）失效；`zz` 因為有 `zz)` 等更長的映射，會多等一個 timeout 才執行 |
| 5 | `<leader>q`、`<leader>x`、`<leader>sn`、`<leader>n` 是「前綴被佔用」 | `keymap.vim`: `map <Leader>q :e ~/buffer<CR>`、`map <Leader>x :e ~/buffer.md<CR>`、`map <Leader>sn ]s`；`keymaps.lua`: `<leader>n+`、`<leader>n-` | session 鍵（`<leader>qq/qs…`）、Trouble（`<leader>xx…`）、noice（`<leader>sn*`）、`<leader>n`（通知歷史）都要等 `timeoutlen`，等太久會誤開 `~/buffer` |
| 6 | `nnoremap <CR> :nohl<CR>` | `shortcutmap.vim` | 全域覆蓋 normal mode 的 Enter。quickfix 視窗（`:copen`）的 Enter 跳轉可能失效；picker / Trouble 有 buffer-local 映射，不受影響 |
| 7 | ~~`<C-\>` 同時被 tmux-navigator 與 toggleterm 設定~~ 已解決：留給 tmux-navigator，toggleterm 的 `open_mapping` 已移除 | `editor.lua` / `toggleterm.lua` | 開終端機請用 `<leader>tf` / `<leader>th` / `<leader>tv` |
| 7b | ~~`<leader>gt` 是 `<leader>gta` 的前綴~~ 已解決：「所有分支」改成 `<leader>ga` | `toggleterm.lua` | `<leader>gt` 不再需要等待 |
| 8 | ~~`<leader>y` / `ze`（`ysiw`）、`<leader><leader>f/s/l/w`（easymotion）在 nvim 內無對應~~ 已處理：`ze`/`<leader>y` 在 nvim 對應 `gsaiw`，easymotion 只留給 Vim | `shortcutmap.vim` | LazyVim 的 surround 是 `gsa`，跳轉是 flash 的 `s`。這些是 Vim 時代遺留，可能沒作用 |
| 9 | `<C-w>h` / `<C-w>l` 被改成換 buffer，`<C-w>w` 變成關視窗 | `keymaps.lua` | 與所有 Vim 教學不同。看教學時視窗操作請用 `<C-h/j/k/l>` 或 `<leader>w*` |

> 另外：`<leader>1`、`<leader>2`（上/下一個 buffer）、`<leader>ba`、`<leader>bg` 等也被 keymap.vim 佔用（`<leader>1/2` = 上/下一個 buffer）。

### 已確認方向與待決定（來自先前的 session `2eb53c27…`）
- **已決定**：`<leader><space>`、`<leader>ss`、`<leader>sa` 三個鍵留給 LazyVim。做法是在 `~/.vim/keymap.vim` 用 `if !has('nvim')` 包起來，只給 vim 用。
- **已決定**：surround 在 Neovim 維持 `gsa/gsd/gsr`（改成 `ys/ds/cs` 會讓 flash 的 operator 跳轉失效）；`z` 開頭的自訂鍵維持現狀；`<C-\>` 留給 tmux-navigator（toggleterm 已拿掉 `open_mapping`，用 `<leader>tf` 等開終端機）；暫存檔從 `<leader>q/x` 改成 `<leader>bs`（`~/buffer`）、`<leader>bm`（`~/buffer.md`），Vim 與 Neovim 都載入；`qqqq/wwww/zqq` 已移除。
- **已決定**：tig 所有分支改成 `<leader>ga`；目前沒有待決定項目。
- 該 session 還指出：`nnoremap <Leader>y ysiw` 在 vim 裡本來就是壞的（`noremap` 不展開外掛 map，要用 `nmap`）。
- **已套用（未在 nvim 實測）**：`<leader><space>` 映射與 `whitespace.vim` 已刪除；拼字區塊（`<leader>ssp/sn/sp/sa/ss`）和 easymotion 已用 `if !has('nvim')` 包起來。因此第 0 節表中的 1、2 項與 `<leader>sn` 的衝突應已解除，請用下面的 `:verbose nmap` 確認。Neovim 要切換拼字檢查請用 LazyVim 的 `<leader>us`。

### 驗證（在 nvim 裡執行）
```vim
:verbose nmap <leader><space>
:verbose nmap <leader>ss
:verbose nmap <C-\>
:verbose nmap <CR>
```
`Last set from` 會告訴你最後是誰設定的。

### 建議修法（還沒動你的檔案，確認後再改）
最小改動：把 `keymap.vim` 中與 LazyVim 衝突的行包進 `if !has('nvim')`，或在 `keymaps.lua` 的 `source_if_exists` 之後加：
```lua
-- 讓 LazyVim 的鍵優先於舊 vim 設定
vim.keymap.set("n", "<leader><space>", function() LazyVim.pick("files")() end, { desc = "Find Files (Root Dir)" })
-- 若要保留刪空白，改放到 <leader>cw 之類沒用到的位置
vim.keymap.set("n", "<leader>cw", "<cmd>call whitespace#strip_trailing()<cr>", { desc = "Strip trailing whitespace" })
```
`qqqq` / `wwww` 建議直接移除。

---

## 1. 心智模型：你有三層東西要學

```
Layer 1  Vim 本體      motions / operators / text objects   ← 80% 的效率來自這裡
Layer 2  LazyVim       <Space> 選單、picker、buffer、window  ← 本教學重點
Layer 3  你的客製      toggleterm、avante、dap、舊 vim 映射
```

- **LazyVim 不是另一個編輯器**，是 `lazy.nvim`（外掛管理器）+ 一組預先設好的外掛與快捷鍵。
- **`<Space>` = leader**（`lazy.lua` 設定）。按下後停一下，`which-key` 會列出所有可用的下一步。**學不到的鍵，永遠回來按 `<Space>` 看。**
- 你的 picker 是 **Telescope**（`options.lua`: `lazyvim_picker = "telescope"` + `extras.lua` 引入 telescope extra），但 file explorer 是 **Snacks**（`<leader>e`）。

---

## 2. 你的 config 地圖（要改東西去哪找）

```
nvim/
├── init.lua                      只做一件事：require("config.lazy")
├── lua/config/
│   ├── lazy.lua                  啟動 lazy.nvim、載入 LazyVim + extras + plugins/
│   ├── extras.lua                ★ 啟用的 LazyVim extras：telescope, mini-surround, dap.core, avante
│   ├── options.lua               vim.opt 設定（縮排 2 格、相對行號、clipboard=unnamedplus…）
│   ├── keymaps.lua               自訂鍵；最後 source ~/.vim/keymap.vim 與 shortcutmap.vim
│   ├── autocmds.lua              yank 高亮、insert 時絕對行號、:ReloadConfig、:NvimUpdates*
│   └── plugin_updates.lua        開關外掛更新檢查（local.lua 為機器專屬、不進 git）
├── lua/plugins/                  每個檔案回傳「外掛 spec 表」，會與 LazyVim 預設合併
│   ├── ui.lua                    colorscheme = tokyodark
│   ├── editor.lua                snacks 設定、tmux-navigator、trouble、which-key 群組
│   ├── lang.lua                  mason 工具、LSP servers（pyright, ruff, ts_ls, lua_ls…）、treesitter
│   ├── dap.lua                   Python debug（debugpy）、dap-ui 版面
│   ├── toggleterm.lua            <leader>t* 終端機、lazygit、tig
│   └── ai.lua                    avante（provider = codex）
├── lazyvim.json                  extras 由 :LazyExtras 寫入；你的 extras 目前寫在 extras.lua，所以這裡是空的
├── KEYMAPS.md / SNACKS-EXPLORER.md   你自己的速查表（見第 0 節的修正）
```

**核心規則：** 想改 LazyVim 預設外掛的設定，就在 `lua/plugins/*.lua` 寫一個同名 spec，LazyVim 會合併，不用動原始碼。例如 `editor.lua` 對 `folke/snacks.nvim` 的 `opts` 就是這樣疊上去的。

---

## 3. 第一個 30 分鐘（建議照順序做）

用你自己的 config 當練習檔：`cd ~/.dotfile/nvim && nvim`

### 3.1 先確認環境
```
:checkhealth lazy     外掛有沒有問題
:Lazy                 外掛清單（<leader>l 也可以）  q 關閉
:Mason                LSP / formatter 安裝狀態
:LspInfo              目前 buffer 掛了哪些 LSP（<leader>cl）
```

### 3.2 導航（LazyVim 層）
| 動作 | 按鍵 | 練習 |
|------|------|------|
| 看所有可用鍵 | `<Space>`（停住） | 逐個前綴看：`f` 檔案、`s` 搜尋、`c` code、`g` git、`b` buffer、`w` window |
| 找檔案 | `<leader>ff` | 找 `lang.lua` |
| 全專案搜字串 | `<leader>/`（或 `<leader>sg`） | 搜 `pyright` |
| 最近檔案 | `<leader>fr` | |
| 切 buffer | `<leader>,` 或 `<S-h>` / `<S-l>` | |
| 檔案樹 | `<leader>e`（Snacks explorer）| 在樹中 `a` 新增、`r` 改名、`d` 刪除；小抄見 `SNACKS-EXPLORER.md` |
| 搜所有快捷鍵 | `<leader>sk` | **最重要的自學工具**，輸入關鍵字找鍵 |
| 搜 help | `<leader>sh` | 輸入 `text-objects` |
| 關 buffer | `<leader>bd` | |

Picker（Telescope）內：`<C-n>/<C-p>` 上下、`<CR>` 開、`<C-v>` 垂直開、`<C-x>` 水平開、`<Esc>` 關。

### 3.3 Vim 本體（Layer 1，每天花 5 分鐘）
這部分決定你的速度。在 `lang.lua` 練：

```
模式    i 插入   a 後插入   o 下方新行   v 選取   V 行選取   <Esc> 或 jj 回 normal
移動    w b e 單字   0 ^ $ 行首/行尾   gg G 檔首/尾   { } 段落   % 配對括號
        f, 跳到下一個逗號  ;  重複   t, 跳到逗號前
        5j 往下 5 行（你開了 relativenumber，看左邊數字直接跳）
操作    d 刪   c 改   y 複製   p 貼上   u 復原   <C-r> 重做   . 重複上一個修改
結構    verb + (i|a) + object    ciw 改單字   di" 刪引號內   dap 刪整段   yi( 複製括號內
搜尋    /foo  n N   * 搜游標下單字
```
**黃金公式：`動詞` + `範圍`**。`ci"` = change inside quotes，`dap` = delete a paragraph。多練 `.`：改一處，移到下一處按 `.`。

LazyVim 加強的：
- `s` + 兩個字元：flash 跳到畫面任意處（取代滿屏 `fx;;;`）
- `S`：用 Treesitter 選語法節點
- `gsaiw"` 加引號、`gsd"` 刪、`gsr"'` 替換 — mini.surround。`ze` 與 `<leader>y` 在 Neovim 會對應到 `gsaiw`，在 Vim 是 `ysiw`
- `gcc` 註解本行、`gc` + motion 註解一段（`gcap`）
- `<A-j>` / `<A-k>` 上下移動整行（macOS 的 Option 鍵需終端機設為 Meta，否則無效）
- `<C-s>` 存檔

#### Buffer 是什麼
**Buffer 是「記憶體裡的一份檔案內容」。** 開一個檔案，Vim 把它讀進記憶體，你編輯的是這份副本，存檔才寫回磁碟。

- 開 5 個檔案 = 5 個 buffer，畫面可以只顯示 1 個。切換 buffer 就是換你正在看的檔案，不用關掉其他的。
- Buffer 不等於 window：window 是「看 buffer 的窗口」，同一個 buffer 可以同時顯示在兩個 window。
- 常用：`<S-h>` / `<S-l>` 切上/下一個、`<leader>,` 從清單選、`<leader>bd` 關掉目前這個。

#### 巨集（macro）：錄一次，重播很多次
把一串按鍵錄進暫存器，之後一鍵重播。適合對很多行做同樣的修改。

| 步驟 | 按鍵 | 說明 |
|------|------|------|
| 開始錄 | `qs` | 存到名為 `s` 的暫存器（`s` 可換成任何字母） |
| 做你要重複的操作 | 例如 `0` `cw` `bar` `<Esc>` `A;` `<Esc>` `j` | 結尾用 `j` 移到下一行，這樣重播才會接著往下 |
| 停止錄 | `q` | 左下角的 `recording @s` 提示消失 |
| 重播一次 | `@s` | |
| 重播 N 次 | `10@s` | |
| 重播上一次 | `@@` | |

**練習**（開一個暫存檔，例如 `:e /tmp/macro.txt`）：
```
foo
foo
foo
```
游標在第一行：`qs` → `0cwbar<Esc>A;<Esc>j` → `q` → `2@s`。結果三行都變成 `bar;`。

**要點**
- 錄的時候出錯，直接按 `q` 停止，重錄一次比修正容易。
- 讓巨集結尾落在下一個要處理的位置（通常是 `j`），重播才不用再手動移動。
- 巨集內容可以用 `:reg s` 看，也可以用 `"sp` 貼出來修改。
- 重複次數太大時，巨集遇到失敗（例如找不到字）會自動停止，不會一路錯下去。

### 3.4 LSP（寫程式的核心，Python 用 pyright + ruff）
游標放在 symbol 上：

| 鍵 | 功能 |
|----|------|
| `gd` | 跳到定義（`<C-o>` 跳回，`<C-i>` 往前） |
| `gr` | 所有引用 |
| `gI` / `gy` | implementation / type definition |
| `K` | hover 文件 |
| `<leader>ca` | code action（ruff 的自動修正、import 整理） |
| `<leader>cr` | rename |
| `<leader>cf` | 格式化 |
| `]d` `[d` | 下/上一個 diagnostic；`<leader>cd` 看當行訊息 |
| `<leader>xx` | Trouble 列出整個專案 diagnostics |
| `<leader>cs` | symbols 大綱（Trouble） |

`<C-o>` / `<C-i>` 是 jumplist，配 `gd` 是閱讀程式碼的主要節奏：`gd` 進去看 → `<C-o>` 回來。

---

## 4. 七天學習計畫（修正版）

| Day | 目標 | 練習 | 通過標準 |
|-----|------|------|---------|
| 1 | which-key + 找檔案 | `<Space>` 逐個前綴；`<leader>ff`、`<leader>/`、`<leader>sk` | 不看表找到任一檔案並跳到某字串 |
| 2 | Vim 動詞 + 範圍 + 巨集 | `ciw` `di"` `dap` `yi(` `.`，各練 10 次；再練一次 `qs`…`q`…`@s`（見 3.3） | 不用方向鍵改完一段程式，並能用巨集改完三行 |
| 3 | 導航閉環 | `gd` → 看 → `<C-o>`；`gr`；`<leader>sS` workspace symbols | 追完一條 function call chain |
| 4 | 視窗與 buffer | `<leader>wv` / `<leader>ws` 分割、`<C-h/j/k/l>` 切換、`<S-h/l>`、`<leader>bd` | 左右分割對照兩個檔案 |
| 5 | 修與重構 | `<leader>ca`、`<leader>cr`、`<leader>cf`、`]d`、`<leader>xx` | 用 rename 改一個變數名，並跑 Trouble 確認無新錯誤 |
| 6 | 終端 + Git | `<leader>tf`、`<leader>gg`（lazygit）、`<leader>gb`、`<leader>gs` | 在 nvim 內完成一次 add / commit |
| 7 | 客製化 | 改一個 option（`options.lua`）、加一個 keymap、`:ReloadConfig` | 改完能解釋為什麼生效 |

**進階（之後）：** register（`"+y`、`:reg`）、`:s` 取代（`:%s/old/new/gc`）、`<leader>sw` 搜游標字、DAP debug。

---

## 5. 你的日常工作流（Flask / Celery / Python）

**讀 code**
1. `<leader>/` 搜 route 或函式名 → `<CR>` 進入
2. `gd` / `gr` 追定義與呼叫處；`<C-o>` 回來
3. `<leader>ss`（若沒被拼字檢查蓋掉；否則用 `<leader>sS`）看檔案結構

**改 code**
1. `ciw` / `ci"` 改值，`.` 重複
2. `<leader>cr` 重新命名，跨檔案同步
3. 存檔時自動格式化（`vim.g.autoformat = true`）；`<leader>uf` 可開關。格式化來源是 LSP（你有 `ruff`），`black` / `isort` / `pylint` 雖由 mason 安裝，但沒有對應的 conform / lint 設定，不會自動被呼叫
4. 想要完整 Python 支援（venv 選擇、測試）可在 `:LazyExtras` 開 `lang.python`

**Debug（dap.core + debugpy）**
`<leader>db` 設中斷點 → `<leader>dc` 執行 → `<leader>di/dO/do` step in/over/out → `<leader>du` 開 UI → `<leader>dt` 結束。
測試方法：`<leader>dPt`（只在 Python 檔有效）。

**Git / 終端**
- `<leader>gg` lazygit（root）、`<leader>gt` tig、`<leader>tf` 浮動終端、`<leader>th` 水平終端
- 終端內：`<Esc>` 或 `jk` 回 normal（浮動終端不會綁 `jk`，見 `toggleterm.lua` 的 `on_open` 只對非 float 生效）

**Session**
`<leader>qs` 還原當前目錄 session；dashboard 按 `s` / `S`。還原後會自動展開 explorer（`autocmds.lua`）。

---

## 6. 怎麼改設定（Layer 3 入門）

**改 option**（`lua/config/options.lua`）
```lua
vim.opt.scrolloff = 8
```

**加 keymap**（`lua/config/keymaps.lua`）
```lua
vim.keymap.set("n", "<leader>cw", "<cmd>%s/\\s\\+$//e<cr>", { desc = "Strip trailing whitespace" })
```
`desc` 一定要寫，它會出現在 which-key 與 `<leader>sk`。

**加外掛**（`lua/plugins/xxx.lua`）
```lua
return {
  { "tpope/vim-repeat" },              -- 新外掛
  { "folke/flash.nvim", opts = { modes = { search = { enabled = false } } } },  -- 覆寫 LazyVim 的外掛設定
}
```
儲存後重啟 nvim，lazy.nvim 自動安裝。

**加 LazyVim extra**：在 `extras.lua` 加一行 `{ import = "lazyvim.plugins.extras.lang.python" }`，或用 `:LazyExtras`。注意你目前用 `extras.lua` 管理，兩種方式不要混用，避免重複。

**重新載入**：`:ReloadConfig` 只重載 options/keymaps/autocmds；改了 plugin spec 要重啟。

---

## 7. 卡住時的排查順序

1. `<Space>` + which-key：這個前綴下有什麼
2. `<leader>sk`：搜這個鍵目前綁到什麼
3. `:verbose nmap <鍵>`：誰最後設定的（本設定最常見的是舊 vim 映射覆蓋）
4. `:checkhealth` / `:LspInfo` / `:Mason`：LSP 沒反應時
5. `:Lazy log`、`:Lazy restore`：外掛更新後壞掉時（`lazy-lock.json` 被 gitignore，所以回滾要靠 `:Lazy restore` 前先備份）
6. `:messages`：看錯誤訊息

---

## 8. 一頁速記

```
<Space>      選單          <leader>sk   搜所有鍵       <leader>l   Lazy
<leader>ff   找檔案        <leader>/    搜字串         <leader>e   檔案樹
<leader>,    切 buffer     <leader>bd   關 buffer      <leader>qs  還原 session
gd gr K      看 code       <C-o>        跳回           s           flash 跳轉
<leader>ca   code action   <leader>cr   rename         <leader>cf  格式化
<leader>xx   diagnostics   ]d [d        上/下錯誤      <leader>gg  lazygit
<leader>tf   浮動終端      <leader>db   中斷點         <C-h/j/k/l> 切視窗
```
