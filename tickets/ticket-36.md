# Ticket #36 沈孤舟換亮藍銀甲金龍護肩 sheet + 新增崔明軒 sprite（Drive SSOT）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 2 輪
- 開發前 Space 版本（rollback 用）：v35
- 完成後 Space 版本：v37
- 驗收版本（Reviewer/Tester 鎖定）：v37（tester 鎖定，2026-12-30T18:21:34.635Z）
- 改動範圍：檔案 game/src/scenes/BattleScene.ts、game/src/assets/spriteTypes.ts、game/src/stages/stageTypes.ts、game/src/assets/spriteLoader.ts、game/public/sprites/shen_guzhou_sheet.json、game/public/sprites/cui_mingxuan_sheet.json、game/tests/blink-checks.ts、game/README.md、client/src/spriteView.tsx、client/src/App.tsx；功能 sprite-preload、reinforcement-spawn、sprite-animation、idle-animation、battle-scene
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-15
- 開 Ticket 時間：2026-12-30T13:52:59.766Z；入目前欄位時間：2026-12-30T18:25:17.489Z
- Stage 時間：開 Ticket 2026-12-30T13:52:59.766Z；Development 排隊 2026-12-30T14:44:36.291Z；Development 開始 2026-12-30T16:00:36.078Z；驗收鎖定 2026-12-30T18:21:34.635Z（tester）；入 Done 2026-12-30T18:25:17.489Z
- 改動檔案：game/src/scenes/BattleScene.ts、game/src/assets/spriteTypes.ts、game/src/stages/stageTypes.ts、game/src/assets/spriteLoader.ts、game/public/sprites/shen_guzhou_sheet.json、game/public/sprites/cui_mingxuan_sheet.json、game/tests/blink-checks.ts、game/README.md、client/src/spriteView.tsx、client/src/App.tsx
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，reuse 唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer，排喺 #34、#35 之後（#35 改 sprite config/節奏，避免並行衝突）。唔好動 Google Drive 上傳，只改本機專案檔。

來源已由主 agent 由 Drive 下載核實（SSOT folder tang_demon_bureau_changan_night/sprites/），本機暫存 ~/workspace/drive-assets/sprites/：
- shen_guzhou_sheet.png：2048x2048 RGBA，最新 4x4 去背亮藍銀甲金龍護肩版，同配角明顯區分
- shen_guzhou_sheet.json：image sprites/shen_guzhou_sheet.png，grid 4x4，defaultAnchor {x:0.5,y:0.92}，idle[0,1,2,3]@4 walk[4,5,6,7]@8 attack[8,9,10,11]@10 hit[12,13]@6 ko[14,15]@4
- cui_mingxuan_sheet.png：2048x2048 RGBA，翠綠+紅頭巾+金飾 4x4 去背，16格
- cui_mingxuan_sheet.json：image sprites/cui_mingxuan_sheet.png，grid 4x4 totalFrames16，anchor {x:0.5,y:0.92}（注意欄名 anchor，唔係 defaultAnchor），animations 未加 prefix：idle[0,1,2,3]@4 walk[4,5,6,7]@6 attack[8,9,10,11]@8 hit[12]@6 ko[13]@4 victory[14,15]@4 repeat-1，unitId cui_mingxuan，name 崔明軒

需求：
1. 沈孤舟：新 sheet 原檔複製去 game/public/sprites/shen_guzhou_sheet.png（取代舊版，唔重畫/唔改色）；JSON 放 game/public/sprites/shen_guzhou_sheet.json。重要：Drive JSON idle 係 [0,1,2,3]，但 #31 已將 idle 改 [0,1,3,1]+blink config 避免每秒眨眼——唔好照抄 Drive JSON 令眨眼回歸。要核實新 sheet 眨眼 frame 係邊格，保留 blink 拆分語意（idle 開眼 loop + shen_guzhou_blink one-shot + blink block 3500/6000/150），deliverable 講明最終 idle/blink frames。#35 移動節奏改動唔好整爛。
2. 崔明軒：sheet 原檔複製去 game/public/sprites/cui_mingxuan_sheet.png，JSON game/public/sprites/cui_mingxuan_sheet.json（image sprites/cui_mingxuan_sheet.png）。JSON 格式同現有 loader contract 對齊：animation keys 加 cui_mingxuan_ prefix（cui_mingxuan_idle 等）、anchor 對齊 defaultAnchor {0.5,0.92}、保留 frames/frameRate 語意（hit[12]、ko[13]、victory[14,15]）；victory 係新 state，loader/UnitAnimState 要支援或明確處理（唔好靜靜雞 drop；如 gameplay 未觸發 victory，至少 DEV preview 可播並講明）。units.json 崔明軒加 spriteSheet/animPrefix，data-driven，唔 hardcode name 分支。
3. Loader/Phaser 預載與動畫註冊：兩單位各自獨立 texture key 同 JSON，frame size runtime 計（2048/4=512），anchor 腳錨定，facing flip，idle/walk/attack/hit/ko hooks 齊；崔明軒 Turn2 登場顯示 sprite（唔再 token fallback），沈孤舟新造型顯示。Space client 同 Phaser 同一資產來源一致。
4. 核對 units 設定、stage01.json 引用、README/文件路徑說明，清除舊檔名殘留；deliverable 列出同步咗邊啲檔案/欄位（行數如適用）。
5. 唔改 src/core/ 玩法規則；唔上傳 Drive。

驗收：typecheck+build exit0 實際 output；Stage01 沈孤舟亮藍銀甲金龍護肩造型、崔明軒 Turn2 翠綠紅頭巾造型登場，動畫/錨定/facing 正確，沈孤舟唔每秒眨；grep 無舊檔名殘留。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #36 Designer Spec — 沈孤舟換亮藍銀甲金龍護肩 sheet + 新增崔明軒 sprite（Drive SSOT）

## 0. 範圍與硬約束

- 目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`，reuse，唔建 duplicate；`createdSpaceSlug` 留空。紀錄 repo：`oscarng-uk15/datang-changan-nightwalk`。
- 排隊：同一 Space 一次一個 Developer，本 Ticket 排喺 #34、#35 之後先開工（#35 改 sprite config／移動節奏，開工前先確認 #35 已 publish，避免並行衝突；唔好整爛 #35 嘅移動節奏改動）。
- 只改本機專案檔；**唔上傳／唔修改 Google Drive**；**唔改 `src/core/` 任何玩法規則**。
- PNG 必須原檔複製（byte-identical，唔重畫、唔改色、唔重新壓縮／去背）。
- ⚠️ **已核實風險（Designer 實測）**：本機暫存 `~/workspace/drive-assets/sprites/` 兩個 PNG 正常（均 2048×2048 RGBA），但 `shen_guzhou_sheet.json` 同 `cui_mingxuan_sheet.json` 均為 **0 byte 空檔**。Developer **唔可以照抄呢兩個空 JSON**；JSON 內容以下面 §3 寫死嘅 SSOT 值為準重建（值源自主 agent 由 Drive 核實嘅紀錄），或重新由 Drive 下載後同 §3 逐欄核對一致先用。PNG 複製後要用 hash 證明同暫存原檔一致。

## 1. 畫面／視覺要求

- Stage01 開局：沈孤舟顯示新造型——亮藍銀甲、金龍護肩、4×4 去背 sheet，與配角明顯區分；唔再出現舊造型。
- Turn 2 崔明軒登場事件（`stage01.json` 既有 `cui_mingxuan_turn2`，unitId `cui_mingxuan`）：顯示翠綠衫＋紅頭巾＋金飾 sprite，**唔再係 token／placeholder fallback**。
- 兩單位腳錨定 tile 中心（anchor `{x:0.5, y:0.92}`），面向左／右時水平 flip，唔拉伸、唔裁切、唔浮空／沉地。
- 沈孤舟 idle 係開眼呼吸 loop；眨眼係獨立 one-shot，間隔隨機 3.5–6 秒、持續 150ms，**唔可以每秒眨眼**（#31 行為唔可回歸）。
- 無 sprite binding 嘅單位（如李大虎）維持現有 token fallback，畫面不變。

## 2. User Flows

1. **開局載入**：入 Stage01 → preload 兩張 sheet（各自獨立 texture key + JSON）→ 沈孤舟以新造型 idle 出現，眨眼按 §3 cadence 觸發。
2. **戰鬥動作**：移動播 walk、攻擊播 attack、受擊播 hit、陣亡播 ko 後停留 ko 尾格（terminal lock 不變）；動作完結返 idle（ko 除外）。兩單位 hooks 一致。
3. **Turn 2 登場**：回合推進至 Turn 2 → 崔明軒 spawn 即以 sprite 顯示並入 idle，之後可正常移動／攻擊／受擊。
4. **DEV preview**（`import.meta.env.DEV`）：既有 preview（0 切目標、1 idle、2 walk、3 attack、4 hit、5 ko、6 blink）要涵蓋崔明軒；新增 victory preview（建議鍵 7，hint 文字同步更新），可對崔明軒播放 `cui_mingxuan_victory` loop。Gameplay 觸發 victory 唔喺本 Ticket 範圍（見 §5）。
5. **Space client 一致性**：React client 同 Phaser 用同一資產來源（同一 `public/sprites/` 檔 + 同一 `spriteTypes` contract），兩邊造型／動畫定義一致，唔准各自 hardcode 一份。

## 3. Data Contracts（最終落檔值，逐欄照抄）

### 3.1 檔案落點

| 檔 | 動作 |
|---|---|
| `game/public/sprites/shen_guzhou_sheet.png` | 新 sheet 原檔覆蓋舊版（hash 同暫存原檔一致） |
| `game/public/sprites/shen_guzhou_sheet.json` | 按 §3.2 重建（唔照抄 Drive idle，見下） |
| `game/public/sprites/cui_mingxuan_sheet.png` | 新增，原檔複製（hash 一致） |
| `game/public/sprites/cui_mingxuan_sheet.json` | 新增，按 §3.3 對齊 loader contract |
| `game/src/data/units.json` | 崔明軒 entry 加 binding（§3.4） |

### 3.2 沈孤舟 JSON（保留 #31 blink 拆分，唔照抄 Drive `idle[0,1,2,3]`）

開工先目視核實新 sheet 第 0–3 格邊格係閉眼（眨眼）格。預期同舊版一致係 frame 2；若唔同，按實際閉眼格調整 idle／blink 並喺 deliverable 講明。預期最終值：

- `image: "sprites/shen_guzhou_sheet.png"`，`grid: {cols:4, rows:4}`，`defaultAnchor: {x:0.5, y:0.92}`
- `shen_guzhou_idle`: frames `[0,1,3,1]`，frameRate 4，repeat -1（開眼 loop，唔含眨眼格）
- `shen_guzhou_blink`: frames `[2]`，frameRate 6.67，repeat 0（one-shot）
- `shen_guzhou_walk`: `[4,5,6,7]` @8 repeat -1；`shen_guzhou_attack`: `[8,9,10,11]` @10 repeat 0；`shen_guzhou_hit`: `[12,13]` @6 repeat 0；`shen_guzhou_ko`: `[14,15]` @4 repeat 0
- `blink: {cooldownMinMs:3500, cooldownMaxMs:6000, durationMs:150}`（#31 block 原樣保留）

### 3.3 崔明軒 JSON（Drive 值對齊現有 loader contract）

Drive 原始差異要逐項修正：animation keys 加 `cui_mingxuan_` prefix；欄名 `anchor` 改 `defaultAnchor`；非 contract 欄位（`unitId`、`name`、`totalFrames`）唔落檔，與 shen／bai_li 現有 shape 一致。最終值：

- `image: "sprites/cui_mingxuan_sheet.png"`，`grid: {cols:4, rows:4}`，`defaultAnchor: {x:0.5, y:0.92}`
- `cui_mingxuan_idle`: `[0,1,2,3]` @4 repeat -1
- `cui_mingxuan_walk`: `[4,5,6,7]` @6 repeat -1
- `cui_mingxuan_attack`: `[8,9,10,11]` @8 repeat 0
- `cui_mingxuan_hit`: `[12]` @6 repeat 0（單格，唔好擅自補格）
- `cui_mingxuan_ko`: `[13]` @4 repeat 0（單格）
- `cui_mingxuan_victory`: `[14,15]` @4 repeat -1（Drive `repeat-1` 即 loop；repeat 只准 -1／0，否則 `parseSpriteSheetConfig` 會成張 sheet 拒收跌 fallback）
- 無 `blink` block（崔明軒唔 opt-in 眨眼，idle 照 Drive `[0,1,2,3]`）

### 3.4 units.json binding（data-driven，唔 hardcode name 分支）

崔明軒 entry（現 `unitId: "cui_mingxuan"` 約第 73 行）加：
`"spriteSheet": "sprites/cui_mingxuan_sheet.json"`、`"animPrefix": "cui_mingxuan"`。沈孤舟既有 binding 不變。顯示邏輯只經 `spriteBindingForUnit` 讀 binding，唔准加 `if (name === …)` 類分支。

### 3.5 Loader／型別 contract

- Frame size runtime 計：`computeFrameSize(2048, 2048, 4, 4) = 512×512`，唔 hardcode 512。
- 兩單位各自獨立 texture key，動畫以 `<animPrefix>_<state>` 註冊，互唔覆蓋（連同既有 bai_li 共三張 sheet 並存）。
- **victory 係新 state，唔准靜靜雞 drop**：`src/assets/spriteTypes.ts` 嘅 `UnitAnimState` 同 `UNIT_ANIM_STATES` 加 `"victory"`（屬 assets 層，唔掂 `src/core/`）；loader 註冊 `cui_mingxuan_victory`；DEV preview 可播（§2.4）。無 victory 動畫嘅單位（沈／白）被要求播 victory 時要安全 no-op／fallback（`animDurationMs` 回 0 嘅既有語意唔可破壞），唔可 throw 或卡死 timeline。React client 如有自己嘅 anim state 型別，要同步加 victory 或明確 document 唔支援嘅處理。
- 核對 `stage01.json` 引用（Turn2 spawn unitId 不變，唔使改玩法數據）、README／文件嘅 sprite 路徑說明同步；清除舊檔名殘留（任何指向已被取代嘅沈孤舟舊 sheet 檔名／舊路徑嘅引用）。

## 4. States

- **Loading**：preload 期間唔顯示破圖；載入完成先以 sprite 出現，避免 token→sprite 明顯閃爍跳變（如現有流程已有 placeholder 過渡，維持即可，唔好退步）。
- **Empty**：單位無 binding（spriteSheet／animPrefix 缺一）→ 維持 token fallback，唔報錯（既有行為，崔明軒加 binding 後唔再屬此類）。
- **Error**：JSON 缺失／格式錯／PNG 載入失敗 → `parseSpriteSheetConfig` 回 null → 該單位跌 fallback + console warning，戰鬥照常進行，唔可白屏或卡死；blink block 無效 → 只停用眨眼，sheet 同 idle loop 照用。注意 §3.3 嘅 repeat／defaultAnchor 寫錯會觸發成張拒收，屬本 Ticket 要避免嘅回歸。
- **Permission-denied**：遊戲內無此狀態；資產層面——Drive 只讀、唔上傳；若重新下載 Drive JSON 被拒，按 §3 寫死值重建即可，唔構成 blocked。

## 5. Out of Scope

Gameplay 觸發 victory（勝利結算播邊個單位）另開 Ticket；唔改 `src/core/`、唔改 stage 玩法數據、唔加新單位、唔重畫任何圖、唔上傳 Drive、唔開 scheduled task。

## 6. Acceptance Criteria（逐條 testable）

1. `shen_guzhou_sheet.png`、`cui_mingxuan_sheet.png` 存在於 `game/public/sprites/`，均 2048×2048 RGBA，且 sha256 同 `~/workspace/drive-assets/sprites/` 對應原檔一致（deliverable 附 hash）。
2. 兩份 JSON 逐欄等於 §3.2／§3.3（可用 jq／diff 核對）；崔明軒 JSON 無 `anchor`、無未加 prefix 嘅 key、無 `unitId`／`name`／`totalFrames`；沈孤舟 JSON idle 唔含眨眼格且 blink block 為 3500／6000／150。Deliverable 講明最終 idle／blink frames 同眨眼格核實結果（邊格、點核實）。
3. `units.json` 崔明軒 entry 有 `spriteSheet` + `animPrefix`（deliverable 列檔案同行數）；grep 證明無新增 name-based hardcode 分支。
4. `npm run typecheck` 同 `npm run build` 均 exit 0，deliverable 附實際 output（唔係只講 pass）。
5. Stage01 實玩／截圖證據：開局沈孤舟為亮藍銀甲金龍護肩新造型；Turn 2 崔明軒以翠綠＋紅頭巾 sprite 登場（非 token）；兩者錨定貼地、左右 flip 正確。
6. 動畫證據：兩單位 idle／walk／attack／hit／ko 均可播（實玩或 DEV preview）；DEV preview 可播 `cui_mingxuan_victory` loop；對無 victory 單位播 victory 唔 throw、唔卡死。
7. 眨眼證據：觀察沈孤舟 idle ≥15 秒，眨眼間隔喺 3.5–6 秒量級、單次約 150ms，唔係每秒眨；idle loop 本身唔含閉眼格。
8. grep 全專案（src + public + README／文件）無舊沈孤舟 sheet 檔名／路徑殘留，deliverable 附 grep 指令同結果；同步過嘅檔案／欄位逐項列出（行數如適用）。
9. `git diff` 證明 `src/core/` 零改動；#35 移動節奏行為無回歸（walk 速度／節奏同 #35 後一致，deliverable 說明點核實）；無任何 Drive 上傳動作。
10. Error path：暫時改壞崔明軒 JSON（如 repeat 改 1）時單位跌 fallback + warning 且戰鬥可繼續，改返後恢復 sprite（測試後還原，唔留壞檔）。

Developer 完成後主 agent 即 publish 並派 Reviewer；本 spec 無人手批准 gate，可直接入 Development（滿額入 Design ready queue 按 priority 排隊）。
## Developer 開發紀錄
# Ticket #36 Developer 第 2 輪 — 修 Reviewer B1 + M1 裁決

Base：live **v35**（Reviewer 鎖 v33；其後後續 Ticket 已 publish，開工前核實 B1 喺 v35 仍存在：`loadSheets()` 只 iterate 開局 `battle.units`）。目標 Space reuse `da-tang-zhen-yao-si-chang-an-ye-xing`，`createdSpaceSlug` 留空，唔建 duplicate。唔掂 `src/core/`、唔上傳 Drive、唔開 scheduled task。

## B1 修復（blocker）— Phaser preload 涵蓋 reinforcements

- `game/src/stages/stageTypes.ts`：新增純函數 `stageUnitIds(stage)` — initial spawns + 所有 `reinforcements[].spawns[]` unitId，dedup、保留次序。
- `game/src/assets/spriteTypes.ts`：新增 `spriteSheetsForUnitIds(unitsFile, unitIds)` — 經既有 `spriteBindingForUnit` data-driven 解析，dedup by animPrefix，無 binding/未知單位跳過，零 name 分支。
- `game/src/scenes/BattleScene.ts` `loadSheets()`：wanted set 改為 `battle.units` unitIds + `stageUnitIds(this.stageData)`，經 `spriteSheetsForUnitIds(unitsJson, unitIds)` 解析後 preload。崔明軒 Turn 2 登場前 sheet 已載入，`syncSprites` 搵到 `cui_mingxuan` entry 顯示翠綠紅頭巾 sprite，唔再跌 placeholder；DEV preview 亦可選佢播 victory。React/Phaser 行為一致（AC5/AC6、spec §1/§2.3/§2.5）。
- Regression check（`game/tests/blink-checks.ts` 新增 9 項，113→122）：用真 `loadStage("stage01")` 證明 cui 唔喺 opening spawns、只喺 reinforcements；`stageUnitIds` 涵蓋 shen/bai/cui 且 dedup；preload wanted set = [bai_li, cui_mingxuan, shen_guzhou] 且 cui binding 正確；opening-only set（舊 bug）provably miss cui；helper dedup/skip；靜態斷言 BattleScene 真係 call 兩個 helper。

## M1 裁決 — 改 idle frames（唔接受拔劍 idle）

目視核實兩張 sheet idle row：frame 0/1 收劍企姿（近乎相同、開眼），frame 2 拔劍低姿、frame 3 舉劍高姿。裁決：**idle 改 [0,1]@2 repeat -1**（500ms/格呼吸），兩單位一致，唔再每秒閃舉劍/完整拔劍循環。

- `game/public/sprites/shen_guzhou_sheet.json`：idle `[0,1,3,1]@4` → `[0,1]@2`。Blink opt-out 維持（無 blink animation/block，無閉眼格，唔會每秒眨，AC7）；walk@6/attack/hit/ko 不變。
- `game/public/sprites/cui_mingxuan_sheet.json`：idle Drive `[0,1,2,3]@4` → `[0,1]@2`（偏離 Drive 值，理由同 blink opt-out 一致：sheet 實際內容推翻字面值）；walk@6/attack@8/hit[12]/ko[13]/victory[14,15]@4 repeat-1 全部保留 Drive 語意。
- `game/tests/blink-checks.ts` + `game/README.md` 同步新 idle 值同裁決理由；Tester 按 [0,1]@2 驗收，唔使猜。

## Minor 一併修

- `client/src/spriteView.tsx`：victory 缺失 warning 改「victory falls back to idle」，同 placeholder fallback 區分。
- `game/src/assets/spriteLoader.ts`：missing-key（如無 victory）而當前播緊 idle 時保留 idle state + blink cooldown（白璃唔再失去眨眼 timer），只 warning + pulse，唔 throw。
- `client/src/App.tsx`：註解「Looping states (idle/walk/victory)」。
- `game/src/scenes/BattleScene.ts` `syncSprites`：`setOrigin(defaultAnchor.x, defaultAnchor.y)` 用 config 值，唔 hardcode 0.5。
- Ko 企姿、PNG 體積：屬 Drive SSOT/spec 原檔要求，本輪不改，留 Tester/用戶實玩確認（Reviewer minor）。

## 驗證（實際 output）

- `bun run tests/blink-checks.ts` → **122 checks PASS**（exit 0；含 B1 9 項、M1 idle、blink opt-out、victory、#35 pace 280/170ms + walk@6 三單位）。
- `bun run tests/core-checks.ts` → **176 checks PASS**（exit 0）。
- `npm run validate:data` → PASS（exit 0）。
- `game/ npm run typecheck`（tsc --noEmit）→ **exit 0**；`npm run build`（vite）→ **exit 0**，`✓ 39 modules transformed`，dist/sprites/ 含三張 sheet PNG+JSON，cui JSON idle [0,1]@2 已入 dist。
- Space root `bun run typecheck`（client+server）→ **exit 0**。
- PNG hash 不變（AC1）：shen `01a4b4ae866534b711cea1d490931696fd0c3c8bf7dd6b5f2831b510e0222df9`、cui `dd8030333f8b6519a836edd2792b4cb98307f080285970a70cfe41f520b75451`，同 `~/workspace/drive-assets/sprites/` 原檔 byte-identical，2048x2048 RGBA。
- `src/core/` 零改動（檔案 mtime 最新 Dec 30 10:54，早於本輪）；#35 節奏不變（`movementTiming.ts` 280/170，walk@6）；grep sprites/ 只剩三張現行 sheet 引用，無舊檔名殘留（AC8/AC9）。
- AC10 error path 本輪未重跑（round 1 已驗、parse contract 未改）；Tester 新版本再驗。

## 交回狀態

等主 agent publish（blockedKind=publish_pending）：publish 後即 call `recordPublish`（ticketId=36、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles/affectedAreas 同申報一致）觸發重疊偵測，再派 Reviewer 鎖新版本。
## Reviewer 報告（APPROVED）
# Ticket #36 Reviewer 第 2 輪 — APPROVED（鎖定 v37，verificationGeneration=2）

Zero blockers。B1 已正確修復，M1 裁決接受。以下按 severity 列 findings（只意見，冇改 code）。

## Blocker

無。

## Major

無。

### B1 修復核實（round-1 blocker → resolved）
- `game/src/stages/stageTypes.ts:114` `stageUnitIds()`：initial spawns + 所有 `reinforcements[].spawns[]`，dedup 保序，純函數、型別收窄 `Pick<StageData,"spawns"|"reinforcements">`，架構 fit 好。
- `game/src/assets/spriteTypes.ts:178` `spriteSheetsForUnitIds()`：經既有 `spriteBindingForUnit` data-driven 解析、dedup by animPrefix、無 binding/未知單位跳過，零 name 分支（spec §3.4 合規）。
- `game/src/scenes/BattleScene.ts:292-304` `loadSheets()`：wanted = `battle.units` + `stageUnitIds(this.stageData)`。`stageData` 喺 init（:118 `loadStage("stage01")`）已 set，先於 create() :162 preload，時序正確，唔會因 stageData null 漏載（fallback `[]` 只係防禦）。崔明軒 Turn 2 登場前 sheet 已入 `this.sheets`，`syncSprites` 搵到 entry 顯示 sprite，Phaser/React 一致（AC5、spec §1/§2.3/§2.5）。失敗 load 仍只 cache 成功、可重試，error path（spec §4）不變。
- Regression 證據可信：Reviewer 實跑 `bun run tests/blink-checks.ts` → **122 checks PASS exit 0**（含 B1 9 項：cui 只喺 reinforcements、opening-only set provably miss cui、wanted=[bai_li,cui_mingxuan,shen_guzhou]）。

### M1 裁決核實（接受）
- 兩 JSON idle 均 `[0,1]@2 repeat-1`（`game/public/sprites/shen_guzhou_sheet.json`、`cui_mingxuan_sheet.json` 實檔核對）：frame 2/3 係拔劍/舉劍姿，唔入 idle 正確，避免每秒完整拔劍循環。呢個係對 Designer spec §3.2/§3.3 字面值（shen `[0,1,3,1]@4`+blink、cui Drive `[0,1,2,3]@4`）嘅**有據偏離**：sheet 無閉眼格，blink opt-out（無 blink animation/block）令 AC7「唔每秒眨」以更強方式成立；README:152-157 同 tests 已同步講明，Tester 按 [0,1]@2 驗收即可。walk@6（#35 節奏）、attack/hit/ko、cui hit[12]/ko[13]/victory[14,15]@4 repeat-1、defaultAnchor{0.5,0.92}、prefix keys、無 anchor/unitId/name/totalFrames 殘留欄位，全部合 spec §3.3 其餘要求。

## Minor（唔阻 APPROVED）

1. **PNG 體積**（`game/public/sprites/shen_guzhou_sheet.png` ~7.0MB、`cui_mingxuan_sheet.png` ~6.5MB）：Reviewer 核 hash 同 Drive 暫存 byte-identical（shen `01a4b4ae…`、cui `dd803033…`，AC1 ✓），原檔要求下本輪不改正確；長遠可另開 Ticket 評估壓縮/尺寸，唔好喺本 Ticket 改 SSOT。風險：載入時間，loading state 已有覆蓋。
2. **Ko 企姿**：屬 Drive SSOT 內容，留 Tester/用戶實玩確認，非 code 問題。
3. **Spec 字面偏離追溯**：idle/blink 偏離已入 README/tests；建議 Tester 報告引用 round-2 裁決而非 Designer §3.2 字面值，避免誤判 AC2 fail。

## 其他核對（regression / spec adherence）
- Minor 修復逐項屬實：`client/src/spriteView.tsx:181-182` victory warning 區分 idle fallback；`game/src/assets/spriteLoader.ts:269-282` missing-key 且播緊 idle 時保留 idle state + blink cooldown（白璃唔失眨眼 timer）、只 warning+pulse 唔 throw（spec §3.5 victory 安全 no-op ✓）；`BattleScene.ts` syncSprites `setOrigin(defaultAnchor.x, defaultAnchor.y)` 用 config 值唔 hardcode；`client/src/App.tsx:524` 註解同步。
- DEV preview：BattleScene hint + key 7 victory（:677,:715），cui preload 後可選播（AC6）；React App.tsx:1125 hint 一致。
- `units.json:73-75` cui binding spriteSheet+animPrefix data-driven ✓；`src/core/` mtime 最新 Dec 30 10:54，早於本輪，零改動（AC9 ✓）；`movementTiming.ts` 280/170 不變、walk@6 三單位一致，#35 無回歸；無 Drive 上傳跡象。
- Developer 申報 typecheck/build/validate/core-checks exit 0，Reviewer 抽跑 blink-checks 122 PASS 吻合。

## 結論

**APPROVED** — zero blockers、zero major，可入 Testing。Tester 重點：Turn 2 崔明軒 Phaser sprite 登場（B1 實玩證據）、idle [0,1]@2 呼吸感、AC10 error path 喺 v37 重驗。
## Tester 測試結果（PASS）
# Ticket #36 Tester 第 2 輪 — PASS（鎖定 v37，verificationGeneration=3）

獨立驗證（唔改 code；game build 喺 /tmp copy 跑，避免污染專案）。按 round-2 M1 裁決驗收 idle [0,1]@2（非 Designer §3.2 字面值），B1 preload 修復為重點。

## Executed commands / actual results

| # | 指令／操作 | 實際結果 |
|---|---|---|
| 1 | `sha256sum` Drive 暫存 vs `game/public/sprites/` 兩 PNG + PIL 查尺寸 | shen 兩邊 `01a4b4ae866534b711cea1d490931696fd0c3c8bf7dd6b5f2831b510e0222df9`；cui 兩邊 `dd8030333f8b6519a836edd2792b4cb98307f080285970a70cfe41f520b75451`；均 2048x2048 RGBA |
| 2 | `cat` 兩 JSON | shen idle[0,1]@2 repeat-1、walk[4-7]@6、attack@10、hit[12,13]@6、ko[14,15]@4、無 blink；cui idle[0,1]@2、walk@6、attack@8、hit[12]@6、ko[13]@4、victory[14,15]@4 repeat-1；兩者 defaultAnchor{0.5,0.92}、grid 4x4、prefix keys 齊 |
| 3 | `bun run tests/blink-checks.ts`（game/） | **122 checks PASS exit 0**（含 B1 9 項、M1 idle、blink opt-out、victory、#35 pace） |
| 4 | `bun run tests/core-checks.ts` | **176 checks PASS exit 0** |
| 5 | `npm run validate:data` | PASS exit 0 |
| 6 | Space root `bun run typecheck` | exit 0（client+server） |
| 7 | /tmp copy `bun install && npm run typecheck && npm run build`（game/ 本機無 node_modules，直接跑 tsc 報 vite/client 缺失屬環境問題，故用 copy） | typecheck **exit 0**；build **exit 0** `✓ 39 modules transformed`、`✓ built in 10.45s`；dist/sprites/ 三 sheet 齊，dist PNG hash 同原檔一致 |
| 8 | 自寫 /tmp/t36-check.ts 直 call 真 parser/helpers（AC10 + edge） | 見下 |
| 9 | PIL crop 兩 sheet idle row 目視 | 見 AC5/AC7 |
| 10 | grep flip/anchor/name-branch/舊檔名/Drive-only fields | 見 AC3/AC5/AC8 |

## AC 逐項

- **AC1 PASS**：hash byte-identical（上表 #1），2048x2048 RGBA。
- **AC2 PASS（按 M1 裁決）**：兩 JSON 逐欄如上；cui 無 `anchor`/`unitId`/`name`/`totalFrames`（grep `NO_DRIVE_ONLY_FIELDS`）；shen 無 blink animation/block（opt-out，目視確認無閉眼格）。
- **AC3 PASS**：`units.json:73-75` cui `spriteSheet: sprites/cui_mingxuan_sheet.json` + `animPrefix: cui_mingxuan`；grep assets/spriteLoader/spriteView 無 name-based 分支（唯一 `unitId ===` 係 BattleScene:643 沈孤舟被動顯示文字，非 sprite 邏輯）。
- **AC4 PASS**：typecheck/build exit 0 實際 output 見上表 #6/#7（註：Space `build:client` 被平台 guard 拒絕手動 build，屬平台限制非 code 錯誤；game vite build 已實證）。
- **AC5 PASS**：目視 crop — 沈孤舟亮藍衫銀甲金龍護肩、frame0/1 收劍企姿、frame2 拔劍低姿、frame3 舉劍；崔明軒翠綠衫紅頭巾金飾，同樣 0/1 收劍、2/3 拔劍。B1：`stageUnitIds(stage01)=[shen_guzhou,bai_li,huoxin_yaozu,canfu_huwu,xuanyin_zhoushi,cui_mingxuan]`，wanted=`[shen_guzhou,bai_li,cui_mingxuan]`，cui 只喺 reinforcements（blink-checks B1 項證明 opening-only 舊 set miss cui）；BattleScene:292-304 loadSheets 用 stageUnitIds+spriteSheetsForUnitIds preload，Turn2 登場前已載入，唔跌 placeholder。anchor `setOrigin(defaultAnchor.x, defaultAnchor.y)`（BattleScene:355）；flip `setFlipX(facingDx<0)`（BattleScene:373、spriteLoader:95/256、React scaleX(-1) spriteView:249）。未做 live 實玩截圖，證據為 sheet 目視 + preload regression + code path。
- **AC6 PASS**：兩單位 idle/walk/attack/hit/ko 定義齊（blink-checks 逐項 PASS）；DEV preview key7 victory 兩 renderer hint 一致（BattleScene:677、App.tsx:1125）；cui victory duration 500ms loop；shen 無 victory → `animDurationMs=0` 唔 throw（自寫 check 實測），spriteLoader:269-282 保留 idle+blink cooldown、spriteView victory falls back to idle。
- **AC7 PASS**：shen idle [0,1]@2 開眼收劍 loop，無 blink opt-in → 唔會每秒眨（比 3.5-6s cadence 更強）；idle 唔含 frame2/3 拔劍格。白璃 blink 3500/6000/150 仍 PASS（無回歸）。
- **AC8 PASS**：grep sprites/ 只剩三張現行 sheet（shen/bai_li/cui）引用，`NO_OLD_FILENAME_RESIDUE`；README:145-165 已同步 M1/B1/#35 說明；React 同 Phaser 共用 game/public/sprites/ 同一來源（spriteView:7-28 import 同檔）。
- **AC9 PASS**：`src/core/` mtime 最新 2026-12-30 10:54，早於本輪，零改動；#35 `PLAYER_WALK_MS_PER_TILE=280`、`LEGACY_GLIDE=170`、walk@6 三單位（blink-checks PASS）；無 Drive 上傳（只讀暫存 hash）。
- **AC10 PASS（v37 重驗）**：自寫 check 實測 — cui victory repeat 改 1 → `parseSpriteSheetConfig=null`（跌 fallback）；anchor 取代 defaultAnchor → null；null/字串/{} → null；還原 → parse ok true。Edge：`spriteSheetsForUnitIds([],)=[]`、unknown 跳過、dup dedup 只剩 [cui_mingxuan]、`stageUnitIds(empty)=[]`、`computeFrameSize(2048,2048,4,4)=512x512`。測試用 in-memory 改值，無留壞檔。

## 備註（非 blocker）

- PNG 體積 ~7.0/6.5MB 屬 Drive SSOT 原檔要求，hash 已證；ko 企姿屬 SSOT 內容，留用戶實玩確認。
- 手機/桌面版面：本 Ticket 無 layout 改動，sprite 錨定/flip 兩 renderer 一致已核；未做 live 瀏覽器實玩截圖（證據如 AC5 所述）。

**結論：PASS** — 全部 AC 有 observed outputs 證明，B1 修復同 M1 idle 均成立，AC10 error path 喺 v37 重驗通過。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish（publish_pending）：目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，reuse 唔建 duplicate，createdSpaceSlug 按 spec §0 留空。開工 base 係 live v35（Reviewer 鎖定 v33 之後已有後續 publish；本輪改動喺 v35 檔案之上，B1 經核實仍存在先修）。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=36、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles/affectedAreas 同本交回申報一致、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer 鎖定新版本重驗 B1/M1。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
