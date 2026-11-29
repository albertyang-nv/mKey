# CFY MacroKey 巨集語言

巨集是按鍵在設定頁面設成**巨集 N** 時要做的事：一串步驟，鍵盤會由上到下依序送給電腦，就像有人在打字、
點滑鼠、按媒體鍵一樣。可以在這裡用文字撰寫，也可以在**積木**檢視中用積木組合；兩種檢視編輯的是同一個
巨集，可以互相切換。在文字檢視中，**插入**列出所有指令、媒體鍵與按鍵及其作用，可以直接挑選，不必記名稱。

這份說明是完整的：鍵盤在巨集裡能做的事全部寫在下面。內容也方便 AI 助理閱讀後幫你撰寫巨集。
指令、按鍵名稱與範例一律使用英文，與英文版說明相同。

## 快速範例

```
# 開啟記事本並寫一行字
tap win+r
wait 400
text notepad
tap enter
wait 800
text Hello from my macro!
tap enter
```

## 規則

- 一行一個指令。指令與名稱不分大小寫（`TAP Ctrl+C` = `tap ctrl+c`）。
- `#` 在行首或空白之後開始註解：`tap ctrl+s  # save`。註解保存在這個瀏覽器裡，不會存進鍵盤。
- 數字都是整數，可用十進位（`104`）或十六進位（`0x68`）。
- 步驟依序執行，每一步完成後才開始下一步；電腦需要時間的地方（開啟視窗、載入網頁）請加上 `wait`。
- 用 `hold` 按住的鍵會一直按著，直到 `keyup` 或 `release`。巨集結束時不會自動放開。
- `end` 停止讀取：之後的行都會被忽略。可以不寫。

## 指令

| 指令 | 作用 |
|---|---|
| `text <字元>` | 輸入這些字元（美式鍵盤配置），每個字元按下再放開 |
| `text "<JSON 字串>"` | 同上，用於開頭或結尾有空白、含有 `#`、`"` 或換行的文字：`text "Hi!\n"` |
| `tap <組合鍵>` | 按下按鍵或組合鍵，40 毫秒後放開：`tap ctrl+c`、`tap enter` |
| `tap <媒體鍵>` | 按下媒體鍵，40 毫秒後放開：`tap volumeup` |
| `hold <組合鍵>` | 按下並一直按住：`hold shift`、`hold ctrl+a` |
| `keyup` | 放開所有鍵盤按鍵 |
| `click [left\|right\|middle]` | 點擊滑鼠按鈕（按下、20 毫秒、放開）；沒寫就是左鍵 |
| `move <x> <y>` | 滑鼠游標移動 x、y（各為 -127..127；y 為正是往下） |
| `scroll <量>` | 轉動滾輪（-127..127；正數往上捲） |
| `wait <毫秒>` | 等待 0..65535 毫秒（1000 = 1 秒）；`delay` 相同 |
| `repeat <次數> {` ... `}` | 把括號內的行執行 1..1000 次；可以巢狀 |
| `release` | 全部放開：按鍵、滑鼠按鈕、媒體鍵 |
| `system sleep` | 讓電腦進入睡眠 |
| `media <名稱或代碼>` | 按住媒體鍵（見下方表格），直到 `media 0` 或 `release` |
| `mouse <按鈕> <x> <y> <滾輪>` | 原始滑鼠報告；按鈕 1 左鍵 + 2 右鍵 + 4 中鍵，會一直按住直到放開 |
| `key <修飾鍵> <按鍵代碼>` | 原始鍵盤報告（數字）：`key 1 6` = `hold ctrl+c`；`key 0 0` = `keyup` |
| `end` | 到此結束 |

## 組合鍵

組合鍵是用 `+` 連接修飾鍵，最後接一個按鍵：`ctrl+c`、`ctrl+shift+esc`、`win+shift+s`、`alt+f4`。
也可以只有修飾鍵：`tap win`。

| 修飾鍵 | 也可以寫成 | 數值 |
|---|---|---|
| `ctrl` | `control` | 1 |
| `shift` | | 2 |
| `alt` | `option` | 4 |
| `win` | `cmd`、`command`、`gui`、`meta`、`super` | 8 |
| `rctrl`、`rshift`、`ralt`、`rwin` | 右側的修飾鍵 | 16、32、64、128 |

在 Mac 上，`win` 是 Command 鍵，`alt` 是 Option：`tap cmd+c` 就是複製。

### 按鍵名稱

| 按鍵 | 名稱 |
|---|---|
| 字母 | `a` .. `z` |
| 數字 | `0` .. `9` |
| 功能鍵 | `f1` .. `f24` |
| 編輯 | `enter`（`return`）、`esc`（`escape`）、`backspace`、`tab`、`space`、`insert`、`delete`（`del`）、`capslock` |
| 方向與頁面 | `up`、`down`、`left`、`right`、`home`、`end`、`pageup`、`pagedown` |
| 符號 | `-` `=` `[` `]` `\` `;` `'` `,` `.` `/`，或用名稱：`minus`、`equal`、`lbracket`、`rbracket`、`backslash`、`semicolon`、`quote`、`comma`、`period`、`slash`，反引號鍵是 `grave` |
| 數字鍵盤 | `num0` .. `num9`、`numdot`、`numenter`、`numplus`、`numminus`、`numstar`、`numslash`、`numlock` |
| 其他 | `printscreen`、`scrolllock`、`pause`、`menu`（`application`） |

其他按鍵：使用它的 USB HID 用途代碼（Keyboard/Keypad 頁），例如 `tap 0x87` 或 `tap ctrl+0x87`。

### 媒體鍵

名稱搭配 `tap` 使用（按下再放開）：`tap volumeup`、`tap playpause`。代碼是鍵盤實際送出的數字：USB HID
**Consumer 頁（0x0C）**的用途代碼，下表列出十進位與十六進位。從鍵盤讀回的巨集，代碼有名稱時會顯示名稱，
所以 `media 50` 會顯示成 `media sleep`。

| 名稱 | 代碼 | 作用 |
|---|---|---|
| `volumeup` | 233 (0xE9) | 音量增加 |
| `volumedown` | 234 (0xEA) | 音量減少 |
| `mute` | 226 (0xE2) | 靜音 / 取消靜音 |
| `playpause` | 205 (0xCD) | 播放 / 暫停 |
| `play` | 176 (0xB0) | 播放 |
| `pause` | 177 (0xB1) | 暫停 |
| `stop` | 183 (0xB7) | 停止 |
| `nexttrack` | 181 (0xB5) | 下一首 |
| `prevtrack` | 182 (0xB6) | 上一首 |
| `fastforward` | 179 (0xB3) | 快轉 |
| `rewind` | 180 (0xB4) | 倒轉 |
| `record` | 178 (0xB2) | 錄製 |
| `eject` | 184 (0xB8) | 退出光碟 |
| `brightnessup` | 111 (0x6F) | 螢幕亮度增加 |
| `brightnessdown` | 112 (0x70) | 螢幕亮度降低 |
| `mediaplayer` | 387 (0x183) | 開啟媒體播放器 |
| `mail` | 394 (0x18A) | 開啟電子郵件 |
| `calculator` | 402 (0x192) | 開啟小算盤 |
| `mycomputer` | 404 (0x194) | 開啟檔案總管（本機） |
| `browser` | 406 (0x196) | 開啟網頁瀏覽器 |
| `search` | 545 (0x221) | 搜尋 |
| `browserhome` | 547 (0x223) | 瀏覽器：首頁 |
| `browserback` | 548 (0x224) | 瀏覽器：上一頁 |
| `browserforward` | 549 (0x225) | 瀏覽器：下一頁 |
| `browserstop` | 550 (0x226) | 瀏覽器：停止載入 |
| `browserrefresh` | 551 (0x227) | 瀏覽器：重新整理 |
| `bookmarks` | 554 (0x22A) | 瀏覽器：書籤 |
| `power` | 48 (0x30) | 電源鍵 |
| `sleep` | 50 (0x32) | 睡眠鍵 |

電腦或手機對哪些媒體鍵有反應，取決於它的系統：音量與播放控制幾乎到處都能用；開啟程式與瀏覽器的按鍵主要
在 Windows 與瀏覽器中有效。要讓電腦睡眠，`system sleep` 比 `tap sleep` 可靠。

其他 1 到 1023 的 Consumer 頁代碼（見 USB HID Usage Tables 的 Consumer 頁）：`media <代碼>` 按住，
`media 0` 放開，例如 `media 0x40`、`wait 40`、`media 0`。媒體鍵的 `tap` 只接受名稱，因為
`tap <數字>` 代表鍵盤按鍵代碼。

## 文字可以輸入的字元

電腦必須使用美式鍵盤配置（鍵盤送出的是按鍵位置，不是字元）。中文輸入法請先切換到英文模式。

```
a-z A-Z 0-9 space
! @ # $ % ^ & * ( ) - _ = + [ ] { } \ | ; : ' " ` ~ , . < > / ?
line break (\n = Enter)   tab (\t)
```

巨集無法輸入中文、注音、帶重音的字母、表情符號或其他文字。在引號文字中使用 JSON 跳脫字元：`\n` 換行、
`\t` Tab、`\"` 引號、`\\` 反斜線。文字開頭或結尾有空白，或在空白後面有 `#` 時，請加上引號。

## 限制

- 一個巨集最多執行 **512 個指令**。每個輸入的字元佔 3 個，`tap` 與 `click` 佔 3 個，其他指令各佔 1 個，
  `repeat` 以內部行數乘以次數計算。一個巨集大約可以放 170 個字元的文字。超過的巨集頁面會拒絕。
- 所有巨集與燈效共用鍵盤 32,256 位元組的記憶體（一個指令 2 到 6 位元組）。
- **測試巨集**會從鍵盤記憶體直接執行而不儲存；測試限制為 256 位元組。
- 巨集執行時，鍵盤不會讀取其他按鍵。很長的 `wait` 會讓鍵盤一直忙碌。
- 時間是固定的：輸入字元按下 12 毫秒、`tap` 40 毫秒、`click` 20 毫秒。需要其他時間請用 `hold`、`wait`、
  `keyup`。

## 範例

複製，再貼到另一個視窗：

```
tap ctrl+c
wait 100
tap alt+tab
wait 300
tap ctrl+v
```

擷取螢幕區域（Windows）：

```
tap win+shift+s
```

鎖定電腦（Windows）：

```
tap win+l
```

輸入電子郵件簽名：

```
text "Best regards,\nAlex Chen\n"
```

按 Shift+F10 五次，每次之間暫停：

```
repeat 5 {
  tap shift+f10
  wait 200
}
```

來回移動滑鼠，讓電腦保持喚醒：

```
repeat 20 {
  move 10 0
  wait 500
  move -10 0
  wait 500
}
```

按住左鍵拖曳：

```
mouse 1 0 0 0      # 按下左鍵
repeat 10 {
  mouse 1 10 0 0   # 按住時往右移
  wait 20
}
mouse 0 0 0 0      # 放開
```

按住 Shift 選取整行：

```
tap home
hold shift
tap end
keyup
```

靜音、等待、取消靜音：

```
tap mute
wait 5000
tap mute
```

## 積木與指令對照

| 積木 | 指令 |
|---|---|
| 輸入文字 ... | `text` |
| 按下 [修飾鍵] [按鍵] | `tap` |
| 按住 [修飾鍵] [按鍵] | `hold` |
| 放開所有按鍵 | `keyup` |
| 點擊滑鼠 ... 鍵 | `click` |
| 移動滑鼠 x y | `move` |
| 捲動 | `scroll` |
| 按下 [媒體鍵] | `tap <媒體鍵>` |
| 按住媒體代碼 ... | `media <代碼>`（`media 0` 放開） |
| 等待 ... 毫秒 | `wait` |
| 重複 ... 次 | `repeat N { }` |
| 全部放開 | `release` |
| 註解 | `# ...` |
| 按下按鍵代碼 ... 修飾鍵 ... | 使用數字按鍵的 `tap` |
| 按住按鍵代碼 ... 修飾鍵 ... | 使用數字按鍵的 `hold`，或 `key` |
| 滑鼠報告 ... | `mouse` |
| 讓電腦睡眠 | `system sleep` |

從鍵盤讀回的巨集顯示的是鍵盤儲存的步驟：輸入的文字、`tap` 與 `click` 都能辨識；`repeat` 會展開成逐行，
註解只有在這個瀏覽器存過該巨集時才會保留。

## 給 AI 助理

被要求撰寫巨集時：

1. 只回答腳本，放在一個程式碼區塊中。
2. 只使用這份說明中的指令、按鍵名稱與字元。
3. 不超過 512 個指令；重複的步驟用 `repeat`。
4. 開啟視窗或選單之後加上 `wait`（300-1000 毫秒）。
5. 用 `hold` 按住的東西都要放開（`keyup`，滑鼠按鈕用 `mouse 0 0 0 0`）。
6. 如果需求超出這個語言能做的範圍（其他鍵盤配置、中文或帶重音的字母、讀取螢幕、條件判斷），請直接說明，
   不要猜測。

## 儲存格式（參考）

鍵盤儲存的是 `[opcode, length, payload]` 紀錄：

| Opcode | Payload | 意思 |
|---|---|---|
| 0 | 無 | 結束 |
| 1 | 修飾鍵、按鍵代碼 | 鍵盤報告（一個按鍵） |
| 2 | 按鈕、x、y、滾輪（有號位元組） | 滑鼠報告 |
| 3 | 用途代碼，16 位元小端序 | Consumer（媒體）報告 |
| 4 | 毫秒，16 位元小端序 | 等待 |
| 5 | 無 | 全部放開 |
| 6 | 0x82 | 系統睡眠 |

`text` 每個字元會變成：按下 / 等待 12 / 放開；`tap` 是按下 / 等待 40 / 放開；`click` 是按鈕按下 / 等待 20 /
放開；`repeat` 會完整展開。
