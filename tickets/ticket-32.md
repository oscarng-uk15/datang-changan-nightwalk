# Ticket #32 主頁（Title）換新背景 + 木牌 buttons 放遊戲名下面
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 2 輪
- 開發前 Space 版本（rollback 用）：v25
- 完成後 Space 版本：v27
- 驗收版本（Reviewer/Tester 鎖定）：v27（tester 鎖定，2026-12-30T13:29:45.872Z）
- 改動範圍：檔案 game/src/scenes/TitleScene.ts；功能 title-screen、phaser-title-scene
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-12
- 開 Ticket 時間：2026-12-30T11:05:16.133Z；入目前欄位時間：2026-12-30T13:32:02.607Z
- Stage 時間：開 Ticket 2026-12-30T11:05:16.133Z；Development 排隊 2026-12-30T12:38:14.582Z；Development 開始 2026-12-30T13:01:00.844Z；驗收鎖定 2026-12-30T13:29:45.872Z（tester）；入 Done 2026-12-30T13:32:02.607Z
- 改動檔案：game/src/scenes/TitleScene.ts
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。排隊：同一 Space 一次一個 Developer，排喺 #28 地圖 loader、#31 眨眼/移動節奏之後（或 board pull system 次序），唔並行改同一 Space。

用戶上載（2026-12-30）主頁圖同 buttons，指示：「homepage 同 button, buttons 放係 game 名下面」。
來源檔（single source，唔重畫）：
- ~/workspace/user/media_library/image/homepage.jpg（2688x1512 JPEG，主頁背景，已含遊戲名《大唐鎮妖司 長安夜行》書法字喺左上、沈孤舟+白璃喺右下）
- ~/workspace/user/media_library/image/homepage_new_game_button.jpg（2048x2048，木牌「初入長安／新遊戲」）
- ~/workspace/user/media_library/image/homepage_load_button.jpg（2048x2048，木牌「重回舊憶／讀取」）
- ~/workspace/user/media_library/image/homepage_settings_button.jpg（2048x2048，木牌「整裝待發／遊戲設定」）

需求：
1. Title/主頁用 homepage.jpg 做全屏背景（cover，landscape 16:9，唔拉伸變形；portrait letterbox/rotate prompt 沿用）。背景圖已含遊戲名，唔好再疊加舊文字標題造成重複。
2. 三個木牌 buttons 垂直排列放喺遊戲名下面（即左上標題下方區域，唔遮沈孤舟/白璃同右邊建築；Designer 定確實位置/大小，唔同畫面寬度要 responsive 唔溢出）：初入長安（新遊戲）、重回舊憶（讀取/Continue）、整裝待發（遊戲設定）。
3. Button 圖係正方形白底、木牌置中：必須裁走白邊（crop 到木牌範圍）並處理白底（轉透明或裁到木牌邊緣），唔可以喺主頁顯示白色方框。裁切/去白底只做技術處理，唔改木牌圖案同字。Hover/pressed 有回饋（微亮/微縮放），disabled 狀態（無存檔時重回舊憶）要變暗且唔可撳，保留現有邏輯：新遊戲有檔先確認覆寫、無檔 Continue disabled、損壞檔 error 處理不變。
4. 整裝待發（遊戲設定）：如果現有未有設定畫面，Designer 定義最小設定 panel（例如音量/動畫速度等已有參數先好加，唔發明未有嘅系統）；如果冇任何可設定項，先做 panel shell 顯示「暫無設定」並講明，唔好撳完冇反應。
5. Phaser TitleScene 同 Space client 主頁兩邊一致，同一資產來源，唔複製第二份圖；資產放 game/public/ 合適目錄（例如 backgrounds/ 同 ui/），deliverable 講明路徑。唔改 src/core/，唔改戰鬥/Prep 流程。

驗收：typecheck+build exit 0 交實際 output；主頁背景 cover 唔變形、標題唔重複、三個木牌 buttons 喺遊戲名下面無白框、hover/disabled 正常、新遊戲/讀取流程同之前一致、設定 button 有反應；窄畫面/portrait 唔溢出唔遮人物。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #32 Designer Spec — 主頁（Title）換新背景 + 木牌 buttons 放遊戲名下面

目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（reuse，唔建 duplicate，createdSpaceSlug 留空）。排隊：同一 Space 一次一個 Developer，排喺 #28、#31 之後（或 board pull system 次序），唔並行。唔改 `game/src/core/`，唔改戰鬥／Prep／Dialogue 流程，唔開 scheduled task。

## 1. 現況核實（Designer 已查 code，Developer 唔使重查）

- Space client：`client/src/App.tsx`，screen 狀態機 boot→title→dialogue→prep→battle→result。Title 現為置中文字按鈕「新遊戲 New Game」「繼續 Continue（…）」，頁頂另有「鎮」seal + `<h1>大唐鎮妖司／長安夜行</h1>` + 「第 1 話 · Stage 01 上元夜市」副題（所有 screen 共用 header）。
- Phaser：`game/src/scenes/TitleScene.ts`，1280×720 design space（`game/src/main.ts`，Scale FIT + autoCenter，portrait letterbox + `game/index.html`「請橫置裝置」hint），但 TitleScene 用 `centerLegacyScene()` 以 960×600 舊 layout 置中，文字標題 + 文字按鈕。BootScene 無 preload，現時無任何圖片資產載入 Title。
- 存檔邏輯（兩邊一致，必須原樣保留）：新遊戲有存檔先彈覆寫確認（「已有存檔，開始新遊戲會覆寫現有進度。確定？」確定覆寫／取消）；無存檔 Continue disabled 並標示「尚無存檔」；有存檔標示「Stage {nextStageId} 準備」；檢查中標示「檢查存檔中…」（client）；損壞存檔顯示 saveError panel（刪除存檔並新遊戲／回標題）；`adapter.persistenceWarning`（儲存不可用）同 persist 寫入錯誤訊息照常顯示。Phaser 另有 Enter 鍵 Continue。
- 設定系統：全 repo 無音量／BGM／SFX／動畫速度等可設定參數（已 grep 確認；`animDurationMs` 係固定常數，唔係設定項）。故「整裝待發」本輪做 panel shell（見 §5），唔發明新系統。
- 資產先例：client 以 import 方式用 `game/public/` 同一份資產（`client/src/spriteView.tsx` import `../../game/public/sprites/*.png`），bundler 出 hashed asset；Phaser 用 public 路徑載入。沿用此模式，唔複製第二份圖。
- 來源圖實測：`homepage.jpg` 2688×1512（16:9，遊戲名書法字約佔 x 8%–51%、y 9%–45%；沈孤舟＋白璃約 x 60%–84%、y 55%–87%；右邊建築 x ≥79%）。三張 button 圖 2048×2048 白底（四角純白 255,255,255），木牌非白範圍（threshold <245 實測 bbox）：新遊戲 (144,689)–(1903,1359) 即 1759×670（aspect 2.63）；讀取 (225,721)–(1822,1327) 即 1597×606（2.64）；設定 (153,667)–(1894,1383) 即 1741×716（2.43）。木牌四角花紋有凹位，bbox 內四角仍有白色三角，單靠裁切會留白角，必須去白底轉透明。

## 2. 資產處理（技術處理 only，唔重畫、唔改圖案同字）

產出路徑（唯一來源，兩邊共用）：

| 產出檔 | 來源 | 處理 |
|---|---|---|
| `game/public/backgrounds/homepage.jpg` | `~/workspace/user/media_library/image/homepage.jpg` | 原檔複製，唔裁切、唔改色（2688×1512） |
| `game/public/ui/btn_new_game.png` | `homepage_new_game_button.jpg` | 裁至木牌 bbox + 去白底轉 alpha，輸出 PNG |
| `game/public/ui/btn_load.png` | `homepage_load_button.jpg` | 同上 |
| `game/public/ui/btn_settings.png` | `homepage_settings_button.jpg` | 同上 |

去白底規格：只將「與圖片邊界連通嘅近白像素」（如 min(R,G,B) ≥ 242）轉透明（flood-fill from border 或等效方法），木牌內部金字高光唔受影響；邊緣 feather／alpha ramp 1–2px，避免白邊光暈；可等比縮至寬 ≤960px（顯示寬約 282px@1280 design，960 足夠 2x 以上），唔拉伸、唔改 aspect。Developer deliverable 要記錄實際用嘅處理指令／script 同三個產出檔尺寸，方便重現。

## 3. 畫面設計（兩邊一致）

### 3.1 舞台（stage）
- Title 係一個 16:9 舞台，背景圖 cover 填滿舞台（舞台本身 16:9，實際零裁切、零變形）。
- Space client：`screen === "title"` 時全屏舞台，寬 = `min(100vw, 177.78vh)`、高 = 寬 × 9/16，水平垂直置中；舞台外（letterbox）用現有 `--bg` #10131c。Title 時隱藏共用 header（「鎮」seal、h1、副題），避免同背景圖遊戲名重複；其他 screen header 原樣不變。Boot screen 不變。
- Phaser：TitleScene 改用全 1280×720 座標（唔再 `centerLegacyScene`；其他 scene 不受影響），背景圖 displaySize 1280×720 置中。注意 `main.ts` `pixelArt: true` 係 nearest-neighbour，背景同木牌 texture 必須 setFilter LINEAR，否則縮放起格／鋸齒。
- Portrait：沿用 letterbox + rotate prompt（Phaser 沿用 index.html hint；client portrait 時舞台下方顯示「請橫置裝置以獲得最佳戰棋視野」同色 hint），唔拉伸、唔裁切遊戲名或人物。

### 3.2 木牌 buttons 位置／大小（遊戲名下面）
以舞台百分比定位（兩邊同一組數字；Phaser 1280×720 換算附後）：

- 三個 button 垂直排列，次序：初入長安（新遊戲）→ 重回舊憶（讀取）→ 整裝待發（遊戲設定）。
- 左邊緣 x = 舞台寬 6.5%（Phaser 83px）；寬 = 舞台寬 22%（282px），高按各圖 aspect 自動（約 107／107／116px）；button 間距 = 舞台高 1.7%（約 12px）。
- 第一個 button 頂邊 y = 舞台高 48.5%（約 349px，即遊戲名書法字下方）；三個總高連間距約 354px，底邊約 y 97.6% 以內，唔溢出舞台。
- 右邊緣約 x 28.5%，遠離人物區（x ≥60%）同右邊建築（x ≥79%），唔遮沈孤舟／白璃。
- 「重回舊憶」下方加一行小字 caption（舞台高約 1.9% 字級、--dim 色、左對齊同 button 左邊緣）：檢查中「檢查存檔中…」／無存檔「尚無存檔」／有存檔「Stage {nextStageId} 準備」。caption 唔推郁其他 button（預留喺間距內或 overlay，Developer 揀一種但三個 button 位置唔可因 caption 內容跳動）。
- 移除舊文字標題同「Stage 01 上元夜市」副題（Title 限定；Prep 等其他畫面不變）。

### 3.3 Button 狀態回饋
- Normal：原圖。Hover（pointer over／鍵盤 focus）：brightness 約 1.12 + scale 1.03，過渡約 120ms；client 另加 gold focus-visible outline（鍵盤可見）。Pressed：scale 0.97。
- Disabled（只限重回舊憶：檢查中或無存檔）：brightness 約 0.55 + grayscale 約 60%，無 hover／pressed 回饋，唔可撳（client 用原生 `disabled`；Phaser 唔 setInteractive 或 disableInteractive），cursor 唔係 pointer。
- 無障礙：client 每個 button 有 aria-label「初入長安（新遊戲）」「重回舊憶（讀取）」「整裝待發（遊戲設定）」，圖 alt=""（裝飾，label 已表意）；Tab 次序同視覺次序一致，Enter／Space 觸發。Phaser 保留 Enter = Continue（有存檔時）。

### 3.4 覆寫確認／損壞存檔／警告（沿用現有文案同邏輯，換呈現位置）
- 覆寫確認、saveError panel：以半透明深色 panel overlay 喺舞台中央（唔遮死三個 button 亦可，modal 性質：panel 開啟時 button 唔可撳），文案同按鈕（確定覆寫／取消；刪除存檔並新遊戲／回標題）同現有一字不改。
- `persistenceWarning`／persist 錯誤：舞台頂部 banner overlay 顯示，唔推郁 button 位置。

## 4. User flows

1. 入 Title（boot 完成）→ 背景 + 三木牌顯示；存檔檢查中重回舊憶 disabled + caption「檢查存檔中…」，檢查完成按結果更新（有檔可撳 + Stage caption；無檔 disabled +「尚無存檔」）。
2. 初入長安：無存檔 → 直接新遊戲入序幕（現有 startNewGame）；有存檔 → 覆寫確認 panel → 確定覆寫入序幕／取消返 Title（button 狀態不變）。
3. 重回舊憶（有存檔）→ 入 Prep（stageId = nextStageId，現有 continueGame 邏輯）。
4. 整裝待發 → 開設定 panel（§5）→ 關閉返 Title，存檔同 button 狀態不變。
5. 損壞存檔 → saveError panel（現有）→ 刪除存檔並新遊戲／回標題。
6. 由 Prep／Result「返回標題」→ 返 Title，背景／button／存檔狀態正確刷新（例如打完 Stage 01 後 caption 顯示 Stage 02）。

## 5. 設定 panel（最小 shell）

現有無任何可設定參數，故 panel 只顯示：標題「整裝待發（遊戲設定）」、內文「暫無設定」、關閉按鈕「關閉」。唔加音量／速度等未有系統嘅假控件。Panel 係 modal overlay（半透明深色底 + panel 框，風格跟現有 panel：--surface 底、--border 邊、--gold 標題）；撳關閉、撳 panel 外（client）或 Esc（client）關閉，focus 返「整裝待發」button。Phaser 同等：overlay + 暫無設定 + 關閉 button。日後有真參數先另開 Ticket 加控件。

## 6. States

- Loading：Phaser TitleScene preload 背景 + 三木牌，載入期間顯示「載入中…」文字（沿用 DIM 風格）；client 圖未載入時舞台底色 #10131c，button 位置預留（aspect-ratio 固定）唔跳版。存檔檢查中狀態見 §4.1。
- Empty：無存檔 → 重回舊憶 disabled +「尚無存檔」（唔係錯誤，唔彈 panel）。
- Error：損壞存檔 → §3.4 panel；資產載入失敗（圖 404／解碼失敗）→ fallback 返現有文字版 Title（文字標題 + 文字按鈕 + 深色底），功能齊全，唔可以白畫面或死 button；console 記錄失敗資產路徑。
- Permission-denied：儲存不可用（persistenceWarning）→ 頂部 banner，遊戲照常可玩（in-memory 存檔，現有行為）；設定 panel 無權限概念，任何狀態可開。

## 7. Data contracts

- 無新增 server action、無 DB schema 變更、無 SaveData 欄位變更；`adapter.saveAdapter.load()/save()/clear()` 介面不變。
- 資產 contract：§2 四個路徑係唯一來源；client 由 `../../game/public/...` import（跟 spriteView 先例），Phaser 以 `backgrounds/homepage.jpg`、`ui/btn_*.png` 相對 public 路徑 preload；repo 內唔出現第二份相同圖（dist/build 產物除外）。
- Button 語意 mapping 固定：btn_new_game = 新遊戲（startNewGame／覆寫確認）、btn_load = Continue（continueGame）、btn_settings = 設定 panel。

## 8. Acceptance criteria（逐條 testable）

- AC1 資產：`game/public/backgrounds/homepage.jpg` 存在且 2688×1512；`game/public/ui/btn_new_game.png`、`btn_load.png`、`btn_settings.png` 存在、帶 alpha channel、四角像素 alpha=0、aspect 與 §1 實測 bbox aspect 相差 ≤1%；全 repo（dist 除外）每張圖只有一份。
- AC2 背景：1280×720 同 1920×1080 截圖，背景填滿舞台、遊戲名完整可見、無變形（圖 aspect 保持 16:9）、畫面上只有一份遊戲名（無舊 h1／文字標題疊加）。
- AC3 Button 位置：1280×720 截圖量度，三 button 垂直排列於左下區，頂邊 ≥ 舞台高 46%、底邊 ≤ 98%、右邊緣 ≤ 舞台寬 32%，沈孤舟／白璃同右邊建築完整可見無遮擋；三 button 無白色方框／白角（button 邊緣外係背景圖）。
- AC4 Responsive：800×600（4:3）同 390×844（portrait）截圖，舞台 letterbox 置中、無溢出無橫向捲軸、遊戲名同人物唔被裁切，portrait 有 rotate hint；844×390（landscape 手機）三 button 全部可見可撳（高 ≥32px）。
- AC5 狀態回饋：hover 任一可用 button 有可見微亮／微放大，pressed 有微縮小；無存檔時重回舊憶明顯變暗、撳唔到（點擊無反應、Tab 跳過或 disabled）、caption「尚無存檔」；有存檔時 caption 顯示正確 Stage。
- AC6 流程不變：無存檔撳初入長安直接入序幕；有存檔撳初入長安先出覆寫確認，取消返 Title 且存檔不變，確定先覆寫；有存檔撳重回舊憶入對應 Stage Prep；損壞存檔出 saveError panel，刪除並新遊戲／回標題照常。
- AC7 設定：撳整裝待發開 panel 顯示「暫無設定」，關閉（按鈕／Esc／撳外面）返 Title，存檔同 button 狀態不變；panel 內無假控件。
- AC8 兩邊一致：Phaser TitleScene 同 Space client 主頁背景、button 次序／位置比例／狀態行為一致（各一張 1280×720 截圖對照）；Phaser 背景同木牌無 nearest-neighbour 起格。
- AC9 Fallback：模擬資產載入失敗（改名或 block 圖檔）時 Title 顯示文字版 fallback 且新遊戲／Continue 仍可用，唔白畫面。
- AC10 無回歸：`game/src/core/` 無改動（diff 為空）；Prep／Battle／Result／Dialogue 畫面同流程不變；typecheck + build exit 0，Developer deliverable 附實際 output。

## 9. Out of scope

唔加新設定項／音效系統、唔改存檔格式、唔改其他 scene 版面、唔做 PWA manifest、唔重畫或修飾來源圖（去白底／裁切／等比縮放除外）。
## Developer 開發紀錄
# Ticket #32 Developer Deliverable — 第 2 輪（Tester FAIL 修正）

## 背景
Tester 鎖定 v23 FAIL，唯一 blocker：Phaser TitleScene 三塊木牌左邊被裁約 58px（AC3/AC8），根因 `makePlaque()` image 無 setOrigin，預設 (0.5,0.5) 以 container x=83 為中心。開始時 live 已去到 **v25**（spaceVersionBefore=v25），核實 v25 tree 仍有同一 bug，喺 v25 基礎上修正。Client 側 AC1–AC7、AC9、AC10 上輪已 PASS，今輪唔郁。

## 改動（1 個檔案）
| 檔案 | 改動 | 對應 AC |
|---|---|---|
| `game/src/scenes/TitleScene.ts`（makePlaque，line 134–135） | image 加 `.setOrigin(0, 0.5)`，令 container origin 真係木牌左中心（同原註解一致）；木牌左邊緣 = x=83px（6.5%）、右邊緣 365px（28.5%），hover/pressed container scale 以左邊緣為錨，唔再左移半牌寬被裁 | AC3、AC8（連帶 AC5 spec 座標 hover/點擊） |

無改 `game/src/core/`、無改 client、資產、存檔邏輯、Prep/Battle/Dialogue。Reviewer 5 項 minor（caption 字級等）屬 polish、今輪按 Tester 結論只修 blocker，未郁。

## 本地驗證（實際 output）
- Game typecheck（先 `npm ci` 補 node_modules，gitignored）：`npm run typecheck` → **exit 0**（tsc --noEmit 無 error）
- Game build：`npm run build` → **exit 0**，`✓ 38 modules transformed`、`✓ built in 6.71s`（只有既有 chunk size warning）
- Space root typecheck：`bun run typecheck` → **exit 0**
- Diff 對 live v25 tree：只有 `game/src/scenes/TitleScene.ts` 一個檔案內容唔同（其餘差異係 tree 打包排除項／gitignored node_modules、dist）
- Phaser 實測（serve 新 build 嘅 `game/dist/`，headless Chromium 1280×720，截圖 `~/workspace/t32-round2-evidence/phaser-title-1280-fixed.png`）：三塊木牌完整顯示喺遊戲名下面，「初入長安／重回舊憶／整裝待發」首字完整、無白框、唔遮沈孤舟/白璃同右邊建築；無存檔時重回舊憶變暗 + caption「尚無存檔」
- Spec 中心座標互動（上輪 FAIL 嘅座標）：hover (224,403) 幀有變化 ✓；撳設定 (224,645) 開 panel ✓；Esc 關閉 ✓；撳新遊戲 (224,403) 離開 Title 入序幕 ✓

## 版本／publish
spaceVersionBefore=v25；改動喺工作樹，未 publish（spaceVersionAfter=pending publish，live 仍 v25）。等主 agent publish 後 recordPublish 再派 Reviewer（見 escalation）。
## Reviewer 報告（APPROVED）
# Ticket #32 Reviewer — 第 2 輪（鎖定 v27，generation 3）

## 結論：APPROVED（zero blockers）

今輪只審 Tester FAIL 嘅唯一 blocker 修正（Phaser 木牌左邊被裁）同其 regression 面；client 側 AC1–AC7／AC9／AC10 上輪已 PASS 且今輪無改動，唔重開。

## 核實方法
- 讀 live tree `game/src/scenes/TitleScene.ts` 全文同共享 layout `game/src/ui/titleLayout.ts`，對照 Designer spec §3.2 座標逐項計數。
- 睇 Developer 證據截圖 `~/workspace/t32-round2-evidence/phaser-title-1280-fixed.png`（1280×720）並放大裁切 caption／設定木牌交界。
- 確認 `game/src/core/` 檔案 mtime 全部早於今輪（無改動），資產仍係 `game/public/backgrounds/homepage.jpg` + `game/public/ui/btn_*.png` 單一來源。

## Blocker 修正核實（AC3／AC8）
- `TitleScene.ts:134-135`：`makePlaque()` image 加 `.setOrigin(0, 0.5)`，container 喺 `(x, top + h/2)`，註解（line 136-137）同實際行為一致——container origin 真係木牌左中心。根因（預設 origin 0.5,0.5 以 x=83 為中心、左移半牌寬被裁）已消除，唔係靠改座標掩蓋。
- 幾何對 spec：左邊緣 = 0.065×1280 = 83.2px（6.5%）；寬 = 0.22×1280 = 281.6px；右邊緣 = 364.8px（28.5% ≤ AC3 嘅 32% 上限），遠離人物區（x≥60%）同右邊建築（x≥79%）。第一塊頂邊 = 0.485×720 = 349.2px（48.5% ≥ AC3 嘅 46% 下限）；三塊高約 107／107／115px + 12.2px 間距，底邊約 702.9px（97.6% ≤ 98%），唔溢出舞台。
- 截圖佐證：三塊木牌完整顯示喺遊戲名下面，「初入長安／重回舊憶／整裝待發」首字完整、無白框／白角、唔遮沈孤舟／白璃同右邊建築；無存檔時重回舊憶變暗 + caption「尚無存檔」。
- Disabled 木牌行同一 `makePlaque()` 路徑（line 142-147），一併修正、無 interactive，符合 spec §3.3。
- Hover／pressed container scale（1.03／0.97，line 148-161）而家以左邊緣為錨：hover 右邊緣只外擴約 8.4px（仍 ≤29.2% 舞台寬），垂直外擴約 1.6px，12px 間距內唔會同相鄰木牌重疊；同 client 左錨行為一致（AC8）。`setInteractive({pixelPerfect:true})` 喺 setOrigin 之後先呼叫，hit area 跟新 origin，Developer spec 中心座標（224,403）／（224,645）hover、開設定、Esc、新遊戲入序幕實測全過，與 code 路徑吻合。

## Regression／架構／安全
- 今輪 diff 只係 `game/src/scenes/TitleScene.ts` 一行 origin 修正；無改 `game/src/core/`、client、資產、存檔邏輯（覆寫確認／Continue disabled／損壞存檔 panel／Enter Continue／設定 shell 全部原路徑，line 90-127、190-265 未郁）、Prep／Battle／Dialogue。AC10 無回歸風險。
- 無新增輸入面、無 server action／schema／SaveData 變更，無安全問題。
- Developer 交咗實際 output：game typecheck exit 0、game build exit 0（38 modules）、Space root typecheck exit 0，符合 AC10 要求。

## Minor（non-blocking，唔阻 APPROVED，留待日後 polish Ticket）
1. `TitleScene.ts:126` caption 字級 11px，細過 spec §3.2 嘅舞台高約 1.9%（≈13.7px）；caption 坐喺 load 同 settings 之間 12.2px 間距內（captionY = load 底邊 +1px，line 122-124），字底貼近 settings 木牌頂邊。截圖可讀、唔推郁 button 位置，屬上輪已記錄嘅 polish 項；日後可加大間距或微調 captionY，唔好為咗佢改三塊木牌固定 tops。

## 判定
Zero blockers、zero major；唯一 minor 係既有 polish 唔影響 AC3／AC5／AC8 通過。APPROVED，可入 Testing 以 v27 重驗 AC3／AC8（連帶 AC5 座標互動）。
## Tester 測試結果（PASS）
# Ticket #32 Tester — 第 2 輪（鎖定 v27，generation 4）

## 結論：PASS

上輪唯一 blocker（Phaser 三塊木牌左邊被裁約 58px）已修正並實測通過；client 側無回歸。全部結論有 observed outputs。

## 測試方法（獨立驗證，唔用 Developer 證據）

- 對象：鎖定版本 v27 嘅 tree snapshot（`space-versions/da-tang-zhen-yao-si-chang-an-ye-xing/v27/tree`，live marker = v27），複製去 `/tmp/t32v27` 測試，唔改任何 source。工作樹有未 publish 嘅後續改動，今輪無用嚟做結論。
- 資產／幾何：Python PIL 量度尺寸、alpha、重複 hash、layout 幾何。
- Build：`npm ci` 後 game `npm run typecheck`、`npm run build`；Space root `bun run typecheck`。
- 行為：headless Chromium（playwright-core）serve v27 game build（`game/dist`）同 client build（`.space-build`），1280×720 截圖 + spec 中心座標互動 + client responsive 檢查。證據：`~/workspace/t32-v27-tester-evidence/`（phaser-title.png、phaser-hover/settings/after-esc/after-newgame/fallback.png、client-*.png、test.mjs）。

## Executed commands / actual results

1. 資產（PIL）：`homepage.jpg (2688,1512) aspect 1.7778`；`btn_new_game.png (960,366) RGBA aspect 2.623`、`btn_load.png (960,364) RGBA 2.6374`、`btn_settings.png (960,392) RGBA 2.449`；三圖四角 alpha 全 `[0,0,0,0]`；tree 內重複 hash 只係 `.space-build*` build 產物，source 每圖一份。
2. 幾何（titleLayout 常數計）：left=83.2px（6.5%）、w=281.6、right=364.8（28.5%）、tops/heights=[(349.2,107.4),(468.8,106.8),(587.8,115.0)]、bottom=702.8（97.6%）、centre x=224.0。
3. `game npm run typecheck` → exit 0；`game npm run build` → exit 0，`✓ built in 6.72s`（只有既有 chunk size warning）；root `bun run typecheck` → exit 0。
4. `diff -rq v27/game/src/core v25/game/src/core` → 無差異（core identical v25→v27）。
5. Headless 互動 script：**18/18 PASS**（明細見下）。
6. 像素分析 phaser-title.png（1280×720）：三塊木牌 bbox 內 near-white 像素 0/30174、0/30174、0/32430（0.00%，無白框／白角）；x=90（左邊緣內）三個 y 中心都係木牌深色像素，左邊無裁切。

## 逐項 AC 結果

- **AC1 資產 PASS**：四檔路徑、尺寸、alpha、aspect（對 spec bbox 2.63/2.64/2.43 相差 ≤1%）、單一來源如上。
- **AC2 背景 PASS**：Phaser 1280×720 截圖背景填滿、遊戲名書法字完整、只有一份遊戲名、無舊文字標題疊加；client 同版面（boxes 見 AC3）。
- **AC3 Button 位置 PASS（今輪 blocker）**：`TitleScene.ts:135 setOrigin(0,0.5)`，截圖三木牌完整喺遊戲名下面，「初入長安／重回舊憶／整裝待發」首字完整、無白框（像素 0% near-white）、右邊緣 28.5% ≤32%、頂 48.5% ≥46%、底 97.6% ≤98%，沈孤舟／白璃同右邊建築完整無遮。Client boxes `[[83,349,282,107],[83,469,282,107],[83,588,282,115]]` 同 Phaser 一致。
- **AC4 Responsive PASS**：client 800×600、390×844 portrait（boxes 全入 viewport、scrollW=390 無橫向溢出、有「請橫置裝置」hint）、844×390 landscape（plaque 高 58/58/62 ≥32px）全 PASS。
- **AC5 狀態回饋 PASS**：Phaser hover spec 中心 (224,403) 幀有變化；無存檔重回舊憶變暗、撳中心 (224,522) 幀完全不變（disabled no-op）；caption「尚無存檔」可見。Client load disabled=true、其餘 enabled、caption 存在。
- **AC6 流程 PASS**：Phaser 撳新遊戲中心 (224,403) 離開 Title 入序幕（上輪 FAIL 座標今輪通）；存檔邏輯 code 路徑未改（今輪 diff 只係 origin 一行，core 無改動）。覆寫確認／損壞存檔／Continue 上輪已 PASS 且今輪無改動，無重開。
- **AC7 設定 PASS**：Phaser 撳 (224,645) 開 panel、Esc 關閉；client panel 顯示「暫無設定」、無 input/select 假控件、Esc 關閉。
- **AC8 兩邊一致 PASS**：Phaser 同 client 1280×720 背景、次序、位置（83/349/282 同一組數字）、disabled 行為一致；`setFilter(LINEAR)` 喺 TitleScene:97，截圖無 nearest-neighbour 起格。
- **AC9 Fallback PASS**：block `backgrounds/homepage.jpg` 後 Phaser 顯示文字版 Title（大唐鎮妖司：長安夜行／新遊戲 New Game／繼續 Continue（尚無存檔）／整裝待發），唔白畫面（phaser-fallback.png）。
- **AC10 無回歸 PASS**：core diff 空；game typecheck/build + root typecheck 全 exit 0（實際 output 如上）；Prep/Battle/Dialogue 未改。

## Minor（non-blocking，沿用 Reviewer 記錄）

Phaser caption 字級 11px 細過 spec 約 13.7px，坐喺 load/settings 間距內；截圖可讀、唔推郁 button，唔影響 AC3/AC5/AC8。留待日後 polish。

## 判定

18/18 自動檢查 PASS + 截圖／像素實測 + build exit 0。**PASS**，可入 Done。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish：目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing（reuse，唔建 duplicate，createdSpaceSlug 留空）。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=32、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=["game/src/scenes/TitleScene.ts"]、affectedAreas=["title-screen","phaser-title-scene"]、publishedBy），觸發重疊偵測（review／testing 緊嘅 Ticket 重疊會標記需重驗），然後先派 Reviewer。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
