# Ticket #37 修正 Stage 01 Isometric 棋盤網格對齊（stage01.json + Phaser 渲染層統一生成）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v33 (da-tang-zhen-yao-si-chang-an-ye-xing live before edit)
- 完成後 Space 版本：v35
- 驗收版本（Reviewer/Tester 鎖定）：v35（tester 鎖定，2026-12-30T16:01:54.971Z）
- 改動範圍：檔案 game/public/backgrounds/stage01_night_market.jpg、game/public/backgrounds/stage01_night_market.png、game/public/stages/stage01.json、game/src/stages/stageTypes.ts、game/src/stages/stageLoader.ts、game/src/scenes/BattleScene.ts、client/src/App.tsx、game/tests/core-checks.ts、game/scripts/validate-data.mjs、game/README.md；功能 stage01-battle、isometric-grid、stage-loader、stage01-background、obstacle-depth、unit-depth、space-battle-view、stage-data-validation、tooltip-labels
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-15
- 開 Ticket 時間：2026-12-30T13:58:14.800Z；入目前欄位時間：2026-12-30T16:03:00.211Z
- Stage 時間：開 Ticket 2026-12-30T13:58:14.800Z；Development 排隊 2026-12-30T13:58:53.994Z；Development 開始 2026-12-30T14:43:23.833Z；驗收鎖定 2026-12-30T16:01:54.971Z（tester）；入 Done 2026-12-30T16:03:00.211Z
- 改動檔案：game/public/backgrounds/stage01_night_market.jpg、game/public/backgrounds/stage01_night_market.png、game/public/stages/stage01.json、game/src/stages/stageTypes.ts、game/src/stages/stageLoader.ts、game/src/scenes/BattleScene.ts、client/src/App.tsx、game/tests/core-checks.ts、game/scripts/validate-data.mjs、game/README.md
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。排隊：同一 Space 一次一個 Developer，跟 board pull system 次序（#34 Review、#35、#36 在前），唔並行改同一 Space。src/core/ platform-agnostic，只用 grid coordinates (col,row)。畫面橫向 landscape。

用戶指示（2026-12-30）：修正第 01 關《上元夜行》Isometric 棋盤網格，唔好再用圖片重繪方式硬改格仔，改由 stage01.json + Phaser 3 渲染層統一生成。

1. 格仔與投影修正：嚴格跟隨 stages/stage01.json 嘅 12×9 Isometric 菱形網格座標（cartToIso / isoToCart），所有格子邊線平行、間距一致，唔好歪斜或穿插建築／圍欄。敵我單位、障礙物（攤檔、燈架、石燈籠）同「妖氣」格必須精準對齊各自 (col,row) 中心點，唔好半格偏移或重疊。

2. 清除舊圖殘留文字／標籤：移除之前預覽圖殘留嘅簡體／占位字（例如「或」「殘」「玄」等紅色圓圈標籤）。地形與單位標籤改由 UI／Tooltip 層動態顯示，底圖保持乾淨。注意：唔好用圖片重繪／inpainting 硬改底圖；如殘留字係底圖本身一部分，要喺 spec 講明邊個資產有問題同乾淨底圖來源（Drive tang_demon_bureau_changan_night/backgrounds/），唔准靜靜雞重繪。

3. 單位站位與 Depth Sorting：沈孤舟（Drive /tang_demon_bureau_changan_night/sprites/shen_guzhou_sheet.png）與白璃（Drive /tang_demon_bureau_changan_night/sprites/bai_li_sheet.png）按各自格仔做 depth sorting（y 軸／isoDepth），腳底踩實格心。敵方陣容（惑心妖卒、殘符胡巫、玄印咒使）按 stage01.json 座標生成，唔好硬寫死喺圖片上。素材由 Drive 按 file name 拎（用戶已連接 Drive，folder tang_demon_bureau_changan_night），唔郁 Drive 上傳。

4. 資料來源核對：Designer/Developer 要核對本機 game/public/stages/stage01.json 同 Drive stages/stage01.json 是否一致（12×9、spawns、terrain、objectives）；如有衝突，以用戶今次指示（12×9、現有劇情機制：崔明軒 Turn 2 登場、玄印咒使低 HP 撤退判勝、沈／白陣亡判敗）為準並喺交回列明差異，唔准發明或 backfill 缺失數據。現有 #33 isometric 參數（tile 80×40、origin 588,210）如需調整，喺 JSON 微調並講明改咗咩、點解。

驗收輸出（Developer 交回必須包含）：(a) 改咗邊啲檔案清單（例如 stage01.json、stageLoader.ts、BattleScene.ts，逐個列晒）；(b) 簡短 debug 檢查清單同結果：格數 12×9、點擊格子回傳 (col,row) 是否吻合（抽查四角+中心格）、高亮範圍有冇出界、單位腳底對齊格心、depth sorting 前後排遮擋正確、底圖無殘留標籤字。typecheck+build exit 0 交實際 output；Phaser 同 Space client 兩邊一致。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #37 Designer Spec — 修正 Stage 01 Isometric 棋盤網格對齊（stage01.json + Phaser 渲染層統一生成）

## 0. 範圍與硬約束

- **目標 Space**：reuse 既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（大唐鎮妖司：長安夜行）。本 Ticket 為 new 模式 workaround，**唔建 duplicate Space，`createdSpaceSlug` 留空**。紀錄 repo snapshot：`oscarng-uk15/datang-changan-nightwalk`。
- **排隊**：同一 Space 一次只派一個 Developer，跟 board pull system 次序（#34 Review、#35、#36 在前），唔並行改同一 Space。本 spec 交回後直接入 Development／Design ready queue 按 priority 排隊，唔使等設計批准，spec 唔使重做。
- **核心原則（用戶 2026-12-30 指示）**：第 01 關《上元夜行》棋盤由 `stage01.json` + Phaser 3 渲染層統一生成。**禁止**用圖片重繪／inpainting 硬改格仔或底圖；禁止將格線、單位、障礙物、標籤硬寫死喺圖片上。
- **架構**：`src/core/` 保持 platform-agnostic，只用 grid coordinates `(col,row)`，唔 import Phaser／DOM／像素座標。所有 iso 投影、depth、點擊反算只存在於渲染層（`BattleScene.ts`／stage loader 一類）。Phaser 版同 Space client 兩邊用同一份 JSON／core，結果一致。
- **畫面**：橫向 landscape（16:9 類 canvas），棋盤闊過高，UI 面板放側邊；portrait 只可 letterbox／提示旋轉，唔可拉伸變形格仔。
- **素材來源**：由 Google Drive folder `tang_demon_bureau_changan_night` 按 file name 取（用戶已連接 Drive），唔郁 Drive 上傳／改名。沈孤舟 `sprites/shen_guzhou_sheet.png`、白璃 `sprites/bai_li_sheet.png`；乾淨底圖來源 `backgrounds/`。
- **唔發明數據**：partial／缺失資料唔 backfill；缺值標 null/TODO 並喺交回列明，唔靜靜雞填數。

## 1. 需求摘要

1. **格仔與投影**：嚴格跟 `stages/stage01.json` 嘅 **12×9** isometric 菱形網格（`cartToIso`／`isoToCart`）。所有格邊平行、間距一致，唔歪斜、唔穿插建築／圍欄。敵我單位、障礙物（攤檔、燈架、石燈籠）、「妖氣」格精準對齊各自 `(col,row)` 中心，唔半格偏移、唔重疊錯位。
2. **清除殘留文字／標籤**：移除預覽圖殘留簡體／占位字（如「或」「殘」「玄」紅色圓圈標籤）。地形與單位標籤改由 UI／Tooltip 層動態顯示，底圖保持乾淨。如殘留字係底圖資產本身一部分，Developer 必須喺交回講明邊個資產有問題、改用 Drive `backgrounds/` 邊個乾淨底圖；**唔准 inpainting／重繪底圖**。
3. **站位與 Depth Sorting**：沈孤舟、白璃按格做 depth sorting（y 軸／`isoDepth`），腳底踩實格心。敵方（惑心妖卒、殘符胡巫、玄印咒使）按 `stage01.json` 座標生成。
4. **資料核對**：核對本機 `game/public/stages/stage01.json` 同 Drive `stages/stage01.json` 是否一致（12×9、spawns、terrain、objectives）。衝突時以用戶今次指示為準：**12×9、崔明軒 Turn 2 登場、玄印咒使低 HP 撤退判勝、沈／白陣亡判敗**，並喺交回逐項列明差異。現有 #33 iso 參數 **tile 80×40、origin (588,210)** 為起點；如需調整，只喺 JSON 微調並講明改咗咩、點解。

## 2. 畫面（BattleScene，landscape）

- **層次（由底至頂）**：(1) 乾淨底圖（cover，唔含格線／標籤／單位）；(2) 地形格填色（妖氣格、掩護格等，菱形 polygon）；(3) 格線（統一生成嘅菱形邊線）；(4) 移動／攻擊高亮；(5) 障礙物 + 單位（同一 depth-sort 容器，按 `isoDepth` 排序）；(6) UI／Tooltip 層（單位名、地形名、HP 等動態文字，永遠喺最頂，唔烘焙入底圖）。
- **格線**：每格一個菱形，四頂點由格心 ± (tileW/2,0)、(0,tileH/2) 計算；相鄰格共邊重合，唔出現雙線、縫隙或穿插建築／圍欄嘅斜線。格線顏色／alpha 由渲染層常數控制，唔寫入 JSON 逐格。
- **單位**：sprite 腳底（foot anchor）對齊格心；選中／hover 時格高亮 + Tooltip 顯示名稱／地形，唔喺 sprite 或底圖上加永久標籤字。
- **障礙物**：攤檔／燈架／石燈籠以其 `(col,row)` 格心為錨（footprint 底邊中心對齊格心），同單位一齊 depth-sort，前排遮後排自然。
- **妖氣格**：菱形填色／半透明 overlay 精準覆蓋該格菱形，唔溢出鄰格。

## 3. 操作流程（User Flows）

1. **入關**：Boot 載入 `stage01.json` + sprite sheets + 乾淨底圖 → 驗證通過 → BattleScene 按 JSON 生成 12×9 格、terrain、spawns → 顯示棋盤（沈、白、敵方、障礙物各就其格）。
2. **Hover／點擊格**：指標位置經 `isoToCart` 反算 `(col,row)` → 喺界內則高亮該菱形 + Tooltip 顯示地形／佔據單位；界外唔高亮、唔回傳座標。
3. **選單位／移動範圍**：點選我方單位 → core 以 `(col,row)` 計移動／攻擊範圍 → 渲染層逐格畫高亮菱形（只畫界內格）→ 點目標格移動，sprite 沿格心移動，停定後腳底對齊新格心，depth 即時更新。
4. **劇情機制（不變）**：Turn 2 崔明軒登場（按 JSON reinforcement 座標生成）；玄印咒使低 HP 撤退判勝；沈或白陣亡判敗。此 Ticket 只修對齊／生成方式，唔改機制數值。
5. **縮放／視窗變化**：canvas 按 landscape 等比縮放，格仔比例（tileW:tileH = 2:1）不變，點擊反算用同一組參數，唔出現縮放後偏移。

## 4. States

- **Loading**：JSON／底圖／sprite 載入中顯示載入提示；未完成前唔畫半成品棋盤、唔接受點擊。
- **Empty**：`stage01.json` 缺失或 spawns/terrain 為空 → 顯示明確錯誤訊息（缺邊個檔案／欄位），唔生成假棋盤、唔發明座標。
- **Error**：JSON parse 失敗、grid 尺寸唔係 12×9、座標出界／重疊、未知 terrain/unit id → 停喺錯誤畫面並列出違規項（邊個 `(col,row)`／id），console 同步 log；唔靜默修正或 backfill。
- **Permission-denied／資產取不到**：Drive 資產（底圖／sprite sheet）取唔到或無權限 → 顯示邊個 file name 取唔到；單位可用明確 placeholder 框 + UI 名稱標籤頂替以便繼續驗證格位，但底圖唔可用含殘留標籤嘅舊圖頂替，唔可 inpainting 修圖。交回必須列明缺邊個資產。
- **Normal**：上述皆通過先入可玩狀態。

## 5. Data Contracts

### 5.1 `stage01.json`（單一真相來源；本機 `game/public/stages/stage01.json` 與 Drive `stages/stage01.json` 核對後統一）

```jsonc
{
  "id": "stage01",
  "grid": { "cols": 12, "rows": 9 },              // 固定 12×9
  "iso": { "tileWidth": 80, "tileHeight": 40,     // #33 起點；改動須喺交回說明
           "originX": 588, "originY": 210 },      // (0,0) 格心像素座標
  "background": "<Drive backgrounds/ 乾淨底圖 file name>",
  "terrain": [ { "col": 0, "row": 0, "type": "miasma|cover|blocked|plain" } ], // 只列非 plain；妖氣=miasma
  "obstacles": [ { "id": "stall|lamp_stand|stone_lantern", "col": 0, "row": 0 } ],
  "spawns": {
    "player": [ { "unitId": "shen_guzhou|bai_li", "col": 0, "row": 0 } ],
    "enemy":  [ { "unitId": "huoxin_yaozu|canfu_huwu|xuanyin_zhoushi", "col": 0, "row": 0 } ],
    "reinforcements": [ { "unitId": "cui_mingxuan", "col": 0, "row": 0, "turn": 2 } ]
  },
  "objectives": { "win": "xuanyin_low_hp_retreat", "lose": "shen_or_bai_defeated" }
}
```

- 上面 `col/row: 0` 只係 schema 示意；實際座標以核對後嘅 JSON 為準，Developer 唔可照抄示意值，唔可發明缺失座標。欄位名如與現有 loader 已有命名不同，以現有命名為準並喺交回對照說明，唔為改名而改名。
- 所有 `(col,row)` 必須 `0 ≤ col < 12`、`0 ≤ row < 9`、整數；同一格唔可同時有兩個單位／單位+blocked 障礙物。
- JSON 只存 grid 座標同 iso 參數；唔存逐單位像素座標、唔存標籤文字位置。

### 5.2 投影公式（渲染層唯一實作，`cartToIso`／`isoToCart` 互逆）

- `cartToIso(col,row) = { x: originX + (col - row) * tileWidth/2, y: originY + (col + row) * tileHeight/2 }`（格心）。
- `isoToCart(x,y)`：`dx=(x-originX)/(tileWidth/2)`、`dy=(y-originY)/(tileHeight/2)`；`col=round((dx+dy)/2)`、`row=round((dy-dx)/2)`；結果出界（col∉[0,12) 或 row∉[0,9)）視為界外，唔 clamp 入界內。
- 菱形頂點：格心 +(0,-tileHeight/2)、(+tileWidth/2,0)、(0,+tileHeight/2)、(-tileWidth/2,0)。
- `isoDepth(col,row) = col + row`（或等價 y 軸排序）；障礙物與單位同容器按 `isoDepth` 升序排，同值時以 row、再 col 穩定排序；UI/Tooltip 永遠最高層，唔參與排序。
- 腳底對齊：sprite foot anchor（現有 sheet anchor 如 0.5/0.92 沿用，調整須說明）嘅落點 = 格心；障礙物 footprint 底邊中心 = 格心。

### 5.3 Core 邊界

- `src/core/` 只收／回 `(col,row)`、terrain type、unitId；唔知 tile 像素、origin、depth、Phaser 物件。
- Loader（`stageLoader.ts` 一類）負責讀 JSON、驗證（尺寸／出界／重疊／未知 id）、交 core 用嘅 grid 數據 + 渲染層用嘅 iso 參數。

## 6. Acceptance Criteria（逐條 testable）

1. **格數**：載入 Stage 01 後生成恰好 **108 格（12×9）**；debug 輸出 `cols=12, rows=9`，格線邊互相平行、間距一致（相鄰格心 Δx=±40、Δy=20，以 tile 80×40 計；如改參數，Δ 與新 tileW/2、tileH/2 吻合）。
2. **點擊反算**：抽查四角 (0,0)、(11,0)、(0,8)、(11,8) 同中心格 (5,4) 或 (6,4)：點格心回傳 `(col,row)` 與預期完全吻合；點棋盤外（四邊外側）回傳界外／無高亮，唔 clamp。
3. **高亮唔出界**：任一單位移動／攻擊高亮只包含 `0≤col<12、0≤row<9` 嘅格；貼邊單位（如角格）高亮唔畫出棋盤外菱形。
4. **腳底對齊格心**：沈孤舟、白璃、全部敵方、障礙物（攤檔／燈架／石燈籠）foot anchor 與其 `(col,row)` 格心誤差 ≤2px（canvas 設計解像度計）；無半格偏移、無兩單位重疊同一格心。妖氣格 overlay 菱形與該格菱形頂點重合（誤差 ≤1px）。
5. **Depth sorting**：前排（`col+row` 較大）單位／障礙物遮擋後排；單位移動跨行後遮擋關係即時正確更新；Tooltip/UI 永遠喺最頂唔被遮。
6. **底圖乾淨**：畫面無「或」「殘」「玄」等殘留簡體／占位紅圈標籤；地形／單位名稱只出現喺 UI/Tooltip 層。交回列明所用底圖 file name（Drive `backgrounds/`）；如舊底圖含殘留字，列明資產名同已換乾淨來源，確認無 inpainting／重繪。
7. **資料一致性**：交回附本機 vs Drive `stage01.json` 核對結果（12×9、spawns、terrain、objectives 逐項一致／差異清單）；衝突處跟用戶指示（12×9、崔明軒 Turn 2、玄印低 HP 撤退判勝、沈／白陣亡判敗），無發明／backfill 數據。iso 參數如偏離 tile 80×40／origin (588,210)，列明新值、改喺邊個 JSON 欄位、點解。
8. **生成方式**：格線、單位、障礙物、妖氣格全部由 JSON 座標經 `cartToIso` 生成；改 JSON 任一 spawn 座標（測試時）畫面位置隨之移動，證明無硬寫死喺圖片／代碼像素座標。`src/core/` 無 Phaser／像素座標 import（grep 證據）。
9. **機制不回歸**：崔明軒 Turn 2 登場、玄印咒使低 HP 撤退判勝、沈／白陣亡判敗照常觸發；landscape 顯示唔拉伸。
10. **Build**：`typecheck` + `build` exit 0，交回附實際 output；Phaser 版與 Space client 兩邊棋盤（格數、站位、對齊）一致。

## 7. Developer 交回要求（必須包含）

- (a) **改咗邊啲檔案清單**，逐個列晒（例如 `stage01.json`、`stageLoader.ts`、`BattleScene.ts`），連 `changedFiles`／`affectedAreas`／Space 版本前後。
- (b) **Debug 檢查清單同結果**：格數 12×9、點擊回傳抽查（四角+中心）、高亮出界檢查、腳底對齊格心、depth sorting 前後遮擋、底圖無殘留標籤字 — 逐項 pass/fail + 證據（數值／截圖說明／log）。
- (c) 本機 vs Drive `stage01.json` 差異清單（如有）、iso 參數改動說明（如有）、底圖資產說明（file name、舊圖問題如有）。
- 完成後主 agent 即 publish 派 Reviewer；唔開 scheduled task。Ticket 入 Done 後自動 batch backup 去 GitHub，成功後 archive 移除（全流程冇人手 gate）。

## 8. Out of Scope

- 唔改戰鬥數值／AI／劇情文本；唔做其他關卡；唔重繪／inpainting 任何圖片；唔郁 Drive 資產；唔建新 Space。
## Developer 開發紀錄
# Ticket #37 Developer — Stage 01 isometric grid alignment (stage01.json + render layer)

Target Space reused: `da-tang-zhen-yao-si-chang-an-ye-xing` (no duplicate created, `createdSpaceSlug` left empty per spec). Version before: **v33** (live at start, verified `space-versions/.../live` = v33 and working tree identical to v33 tree for all touched files). Version after: unpublished, awaiting main-agent publish (see escalation). Landscape 1280x720 unchanged; `src/core/` untouched (diff vs v33 empty, no Phaser/DOM/pixel imports — grep verified), grid coordinates only.

## What was actually wrong (found, not assumed)

1. The 「惑／殘／玄」 red-circle labels were **not** in the background image: both renderers drew a permanent name-character token (`unit.name[0]`) for every unit without a sprite sheet, plus permanent terrain text （攤檔／燈架／石燈籠·掩／妖氣） on tiles. Removed in both renderers; names now live only in tooltip/HUD/notice.
2. Obstacles （攤檔／燈架／石燈籠） were only dark/green tile fills with text — no standing object, no depth sorting with units. Now generated vector shapes from JSON, depth-sorted in the same layer as units.
3. The old local background `stage01_night_market.png` (2688x1512) had baked-in signboard/banner text. Drive `tang_demon_bureau_changan_night/backgrounds/stage01_night_market.jpg` (1344x756) is the same scene/framing with blank signs — swapped to that clean asset verbatim (md5 `a4c03c8b78ca1ac1bd9b8463aaaac4ce`, matches Drive; no inpainting/redrawing of any image, Drive not modified). Old `.png` deleted so there is one background source.
4. Placeholder token footprint sat ~20px below tile centre; now bottom exactly on tile centre. Ground-shadow depth was `unitDepth-0.5` (#33 minor: front shadow could darken back unit) — now epsilon `groundShadowDepth` (-0.05). Space client z-index scale made foreground (500) and tooltip (1000) sit *below* units (~1000-1190)/HP (~3000); rescaled to exact depth ordering. Client hover had tooltip but no tile highlight polygon; added. Phaser pointerdown showed tooltip during busy/loading/dialogue; guarded.

## Changed files -> acceptance criteria

- `game/public/backgrounds/stage01_night_market.jpg` (new, Drive clean asset) + `game/public/backgrounds/stage01_night_market.png` (deleted) — AC6 clean background, no residual/baked label text, no inpainting.
- `game/public/stages/stage01.json` — AC1/4/6/7/8: `background.image` -> `.jpg`; added machine `terrain[].obstacle` (`stall` x4, `lamp_stand` x1, `stone_lantern` x2; hazard has none) so renderers generate obstacles from JSON; `label` kept tooltip-only. Grid params **unchanged**: 12x9, tile 80x40, origin (588,210), skewX 0 (see Drive diff below). Spawns/terrain/objectives/reinforcement unchanged.
- `game/src/stages/stageTypes.ts` — AC4/5/8: `StageObstacleKind`, `StageTerrain.obstacle`, label documented tooltip-only.
- `game/src/stages/stageLoader.ts` — AC1/2/4/5/8: spec names `cartToIso`/`isoToCart`/`isoDepth` over the single existing projection; `obstacleDepth` (same-tile unit in front of its lantern, front obstacle covers back unit), `groundShadowDepth` epsilon, `gridExtents`; obstacle-kind validation (unknown kind throws with field path); background registry -> `.jpg`.
- `game/src/scenes/BattleScene.ts` (Phaser) — AC1-6/9: terrain text removed; `drawObstacles()` vector stall/lamp-stand/stone-lantern, footprint bottom-centre = tile centre, `obstacleDepth`; generic diamond marker (no name char) foot-aligned; shadow epsilon; hover diamond + tooltip (999) unchanged on top; debug `console.info` grid/extents line; pointer guard fix. Sprite foot anchor (0.5,0.92) on tile centre unchanged for 沈孤舟/白璃/崔明軒.
- `client/src/App.tsx` (Space client, same JSON/loader/core) — AC1-6/9/10: same label removal, obstacle SVG shapes, generic marker, hover polygon, `depthZ` x100 exact ordering (shadow < obstacle < unit < HP < foreground 50000 < tooltip/dialogue 99900, loading 90000), legend text updated, sprite fallback label is now generic ◆.
- `game/tests/core-checks.ts` — AC1-5/7/8 debug checks (below), background-extension test flipped to `.jpg`.
- `game/scripts/validate-data.mjs` — AC6/7: validates `.jpg` JPEG 1344x756 (SOF parse) and terrain obstacle kinds.
- `game/README.md` — stage-data docs (clean Drive background, obstacle field, tooltip-only labels, 176 checks). Note: README is not in the publish tree (as in #33).

## Debug checklist (all PASS, `game/tests/core-checks.ts` T37 checks)

- Grid count: 12x9 = **108 tiles**; extents x 228..1068, y 190..610 inside 1280x720. Adjacent centre steps (+40,+20)/(-40,+20) = (±tileW/2, tileH/2) — edges parallel, spacing even.
- Click round-trip `cartToIso`->`isoToCart`: (0,0)=(588,210), (11,0)=(1028,430), (0,8)=(268,370), (11,8)=(708,590), centre (5,4)=(628,390) — all exact. Clicks above/below/left/right of board return null (no clamp). Full 108/108 round-trip still passes.
- Highlights in bounds: every unit's `movementFor` range and corner probes at (0,0)/(11,8) stay within 0<=col<12, 0<=row<9 (core BFS bounds; renderers only draw core tiles).
- Foot alignment: all 8 spawn feet = tile centres, no overlapping centres; 沈 (468,350), 白 (548,310); JSON spawn move test (2,5)->(3,5) moves foot to (508,370), proving positions come from JSON, not the image/code. Hazard (1,1) diamond vertices exact [(588,230),(628,250),(588,270),(548,250)].
- Depth sorting: same-tile unit > its stone lantern > back-tile unit; front unit > back obstacle; shadow epsilon between own and back unit — numeric checks PASS, both renderers use the same helpers.
- Background clean: Drive `.jpg` inspected visually (blank signboards, no grid/labels/units baked in); composite overlay evidence at `~/workspace/ticket-37-evidence/stage01-grid-overlay-check.png` (background cover + 108 diamonds + terrain/obstacle/spawn markers, schematic shapes) shows board locked on central plaza, no label text. Grep: no permanent label draws (`name[0]`/tile-label text) remain in either renderer.
- Mechanics unregressed (existing checks): 崔明軒 Turn 2 (1,4) exactly once + fallback, 玄印咒使 <=30% HP retreat = victory, 沈/白 KO = defeat (priority over retreat), defeat-all secondary win, cover/hazard/blocked semantics.

## Local vs Drive `stage01.json` reconciliation (AC7)

Drive `stages/stage01.json` read via connected Drive (not modified). **Consistent**: 12x9 isometric; all spawn coordinates （沈 2,5 / 白 2,3 / 妖卒 7,2 8,4 7,6 9,3 / 殘符胡巫 9,5 / 玄印咒使 10,4); 崔明軒 Turn 2 (1,4); identical terrain set; win/lose semantics. **Differences, resolved per user instruction + #33 tuning, no invented data**: (1) Drive grid tile 96x48 origin (640,165) vs local 80x40 origin (588,210) — kept local #33 values (spec starting point; Drive 96x48 board would span x ~184..1096/y ~141..621, over HUD bands/buildings); (2) Drive background `.jpg` — adopted (clean asset, above); (3) Drive enemy `unitId: huoxin_yao_01..04` vs local `instanceId` + shared template `huoxin_yaozu` — kept local (loader also normalizes the Drive authoring shape, tested); (4) Drive string objectives `xuanyin_zhoushi_retreat`/`shen_or_bai_ko` vs local structured conditions + rewards — kept local structured form (same semantics, hpRatio 0.3). Sprites: 沈孤舟 sheet PNG md5 matches Drive; 白璃 PNG and both sheet JSONs differ from Drive because later Tickets (#31/#33/#35/#36 blink/new sheets) superseded them locally — not overwritten. No missing data was backfilled.

## Build / test actual output

```
$ cd game && bun run test:core        -> core-checks: 176 checks PASS (was 146), exit 0
$ bun run test:blink                  -> blink-checks: 113 checks PASS, exit 0
$ bun run validate:data               -> validate:data PASS ... public/backgrounds/stage01_night_market.jpg (1344x756), exit 0
$ (copy) npm install && npm run typecheck -> tsc --noEmit, exit 0
$ (copy) npm run build                -> vite v5.4.21, 39 modules, dist/assets/stage01_night_market-aFb7eCYP.jpg 918.52 kB, built in 7.79s, exit 0 (chunk-size warning only)
$ cd .. && bun run typecheck          -> client+server tsc, exit 0
```

(Game typecheck/build run in a /tmp copy because `game/node_modules` is not installed in the Space tree; in-tree `bun run typecheck` in game/ fails only on missing vite/client types, pre-existing environment issue. Space root build not run — publish is the main agent's step.) Phaser and Space client share the same `stage01.json`/`loadStage`/core, so grid count, spawns and alignment are identical by construction and covered by the same checks. No scheduled task created; Drive untouched.

## Handoff

Blocked only on publish (`blockedKind=publish_pending`): main agent publishes, immediately calls `recordPublish` (ticketId=37, targetSpaceSlug=`da-tang-zhen-yao-si-chang-an-ye-xing`, new live version, declared changedFiles/affectedAreas), then dispatches Reviewer. Overlap with #36 Review (v33) is expected to flag #36 for revalidation.
## Reviewer 報告（APPROVED）
# Ticket #37 Reviewer — APPROVED（鎖定版本 v35）

審查範圍：目標 Space `da-tang-zhen-yao-si-chang-an-ye-xing` v33（開發前）→ v35（鎖定驗收版本）source diff，逐檔對照 Designer spec §0–§8／AC1–AC10。Source diff 與 Developer 申報 changedFiles 吻合（`game/README.md` 不在 publish tree，Developer 已申報）；`src/core/` 無改動。Reviewer 親自重跑：`game` `bun run test:core` → **176 checks PASS**；`bun run validate:data` → **PASS**（含 `stage01_night_market.jpg (1344x756)`）。底圖親自目視：招牌空白、無格線／標籤／單位烘焙，md5 `a4c03c8b78ca1ac1bd9b8463aaaac4ce` 與 Drive 證據檔一致，無 inpainting 痕跡需質疑。

## Findings（按 severity）

### Blocker
- 無。

### Major
- 無。

### Minor（非阻擋，建議下個觸及 depth／渲染嘅 Ticket 順手修）

1. **Ground-shadow depth 註解／不變量與實際數值矛盾，同格石燈籠底座會被 shadow 壓暗**
   - 位置：`game/src/stages/stageLoader.ts:161-166`（註解稱 shadow「never above a back-tile unit」）、`client/src/App.tsx:784-787,822-824` 同 `game/src/scenes/BattleScene.ts:51-53`（寫 `groundShadowDepth < obstacleDepth`）、`game/tests/core-checks.ts:600-602`（斷言 shadow **above** back unit）。
   - 風險：`groundShadowDepth = unitDepth - 0.05` 實際大於同格 `obstacleDepth = unitDepth - 0.25`，亦大於後排單位（差約 0.95），所以三處註解講錯排序；視覺上單位企喺 cover 石燈籠格時，半透明 shadow ellipse 會畫喺燈籠底座之上輕微壓暗。AC5 嘅單位／障礙物前後遮擋本身正確，故非阻擋。
   - 建議方向：二選一並令註解／測試一致——(a) 將 offset 改到 obstacle 與後排單位之間（例如 `-0.4`：同格 shadow < obstacle、仍 > 後排單位），或 (b) 明文記錄現排序係刻意（地面平面 painter's order）並修正三處註解。

2. **殘留舊 `-0.5` shadow 註解**
   - 位置：`game/src/stages/stageLoader.ts:124-125`、`game/src/scenes/BattleScene.ts:38,95`。
   - 風險：純文件誤導，後續維護者會以為 shadow 仍係 `unitDepth-0.5`。
   - 建議方向：改寫為引用 `groundShadowDepth()`，唔再寫死數值。

3. **障礙物／通用標記幾何喺兩個 renderer 各寫一份且有細微差異**
   - 位置：`game/src/scenes/BattleScene.ts:472-518`（stall 有支柱、ground ellipse 以格心為中心向下延伸，`fillEllipse(x, y, …)`）vs `client/src/App.tsx:946-989`（SVG `viewBox="-40 -68 80 68"` 會裁走 ellipse 格心以下部分、stall 無支柱）；通用標記直徑 Phaser 48px（`BattleScene.ts:601`）vs client 52px（`App.tsx:1025`）。
   - 風險：腳底／footprint 對齊格心兩邊一致（AC4／AC10 核心要求滿足），差異只係視覺細節；但日後改形狀要改兩處，易再漂移。
   - 建議方向：將形狀尺寸抽成共享常數表（例如 `stageLoader` 旁嘅 obstacle shape spec），兩邊只負責畫法。

4. **Loader 未限制 obstacle kind 與 terrain type 嘅配搭**
   - 位置：`game/src/stages/stageLoader.ts:363-371` 只驗 kind 係三個合法值之一，唔驗 `stall/lamp_stand` 須配 `blocked`、`stone_lantern` 須配 `cover`、hazard 唔應有 obstacle。
   - 風險：現有 JSON 配搭正確且 `validate-data.mjs` 鎖死 terrain 集合，所以無現行缺陷；只係未來改 JSON 時打錯配搭唔會即時報錯。
   - 建議方向：喺 loader 加 cross-field 驗證並附 field path，唔好靠 validate script 兜底。

## Spec 逐項核對（AC1–AC10）

- **AC1 格數／平行間距**：`stage01.json:8-17` 12×9、tile 80×40、origin (588,210)、skewX 0 未改；T37 檢查步距 (+40,+20)/(−40,+20)、extents x228..1068 y190..610、108 格全 PASS。
- **AC2 點擊反算**：`cartToIso/isoToCart`（`stageLoader.ts:138-147`）係既有單一投影嘅 spec 名稱，唔係第二套公式；四角 (0,0)/(11,0)/(0,8)/(11,8) + 中心 (5,4) round-trip 精確，四邊外回 null 唔 clamp，測試覆蓋。
- **AC3 高亮唔出界**：core BFS bounds + T37 全單位 movement range／兩角 probe 檢查 PASS；渲染層只畫 core 回傳格。
- **AC4 腳底對齊**：sprite anchor (0.5,0.92) 落點格心未改；通用標記改為底邊貼格心（Phaser 圓心 = 格心−24、client `translate(-50%,-100%)`），消除舊約 20px 半格偏移；障礙物 footprint 底邊中心 = 格心；妖氣 (1,1) 菱形頂點精確；JSON spawn 移動測試證明位置源自 JSON。
- **AC5 Depth sorting**：`obstacleDepth`（同格單位喺燈籠前、前排障礙物遮後排單位）、`isoDepth` 排序、client `depthZ` ×100 令 epsilon 排序喺 CSS 精確成立，foreground 50000／tooltip・dialogue 99900 喺 HP（~30000）之上，修正舊 z-index 倒置；Phaser tooltip 999／HUD 1000 喺最頂。Shadow 細節見 Minor 1。
- **AC6 底圖乾淨／無殘留字**：兩 renderer 移除 `unit.name[0]` 永久字牌同地形永久文字（grep 無殘留繪製點，`label` 只剩 tooltip／notice）；舊含烘焙招牌字 `.png` 刪除，換 Drive `backgrounds/stage01_night_market.jpg` 原檔；無 inpainting、Drive 未郁。
- **AC7 資料一致性**：Developer 交回逐項列明本機 vs Drive 差異（tile/origin 保留 #33 值、unitId/instanceId 形狀、objectives 結構化形狀、背景採 Drive .jpg），衝突處跟用戶指示（12×9、崔明軒 Turn 2 (1,4)、玄印 hpRatio 0.3 撤退判勝、沈／白陣亡判敗），無發明／backfill；iso 參數無偏離。
- **AC8 生成方式／core 邊界**：格線、單位、障礙物（`terrain[].obstacle` 機器欄位，label 只作 tooltip）、妖氣格全由 JSON 座標經共享 loader 生成；`src/core/` diff 為空、無 Phaser／像素 import。
- **AC9 機制不回歸**：spawns／terrain 座標／objectives／reinforcement 喺 diff 中未改（只加 `obstacle` 欄位同背景路徑）；Turn 2 登場、撤退判勝、陣亡判敗既有檢查仍 PASS；landscape 1280×720 不變。Phaser `pointerdown` 加 loading/busy/midLine guard 同既有 `onCell` guard 一致，無截斷對話推進（對話按鈕獨立）。
- **AC10 Build／兩邊一致**：Developer 附 typecheck+build exit 0 實際 output；兩 renderer 共用同一 `stage01.json`／`loadStage`／core，格數、站位、對齊由同一檢查覆蓋；Reviewer 重跑 core 176 + validate:data 均 PASS。

## 安全／架構

- 無新增外部輸入、網絡請求或 HTML 注入面；JSON 經 loader 全面驗證（座標界限、重疊、未知 obstacle kind 附 field path 拋錯），React 文字走 JSX escaping。
- 架構 fit 良好：投影／depth 只存在渲染層共享 loader，core 維持 grid coordinates；spec 名稱以 alias 落地而非複製公式，避免雙實作漂移。
- 範圍紀律：reuse 既有 Space、無 duplicate、無 scheduled task、無改戰鬥數值／AI／劇情。

## 結論

**APPROVED** — zero blockers、zero majors；4 項 minor 均非阻擋（文件一致性、形狀幾何共享、loader cross-field 驗證），建議留待下個觸及相關檔案嘅 Ticket 順手處理，唔需要為此退回 Development。Ticket 可入 Testing，Tester 請按 AC1–AC10 喺 v35 實測（尤其四角+中心點擊、底圖無殘留字、前後排遮擋）。
## Tester 測試結果（PASS）
# Ticket #37 Tester — PASS（鎖定 v35，verificationGeneration=2）

## 測試環境／方法
- 確認 `space-versions/da-tang-zhen-yao-si-chang-an-ye-xing/live` = `v35`；將 v35 tree 複製到 `/tmp/t37-v35` 實測（工作樹已有後續改動，未用工作樹結果冒充 v35）。只測試，無改 code。
- 除既有 test suite，另寫獨立探針 `/tmp/t37-probe.ts` 直接 import v35 `stageLoader.ts`（`loadStage/cartToIso/isoToCart/tileCorners/isoDepth/obstacleDepth/groundShadowDepth/unitDepth`）做邊界檢查；底圖親自目視。

## Executed commands／observed outputs
```
cd /tmp/t37-v35/game && bun run test:core    -> core-checks: 176 checks PASS, exit 0
cd /tmp/t37-v35/game && bun run test:blink   -> blink-checks: 113 checks PASS, exit 0
cd /tmp/t37-v35/game && bun run validate:data -> validate:data PASS ... public/backgrounds/stage01_night_market.jpg (1344x756), exit 0
bun run /tmp/t37-probe.ts                    -> PROBE ALL PASS, exit 0
cd /tmp/t37-v35 && bun run typecheck         -> client+server tsc, exit 0
cd /tmp/t37-v35/game && npm install && npm run typecheck -> tsc --noEmit, exit 0
cd /tmp/t37-v35/game && npm run build        -> vite v5.4.21, 39 modules, dist/assets/stage01_night_market-aFb7eCYP.jpg 918.52 kB, built in 6.75s, exit 0（只有 chunk-size warning）
md5sum game/public/backgrounds/stage01_night_market.jpg -> a4c03c8b78ca1ac1bd9b8463aaaac4ce（與 Developer/Reviewer 申報 Drive 原檔一致）
grep name[0]/charAt token draws in game/src+client/src -> no matches
grep phaser/document/window in game/src/core/ -> no matches；diff v33/tree/game/src/core v35/tree/game/src/core -> identical
```

## AC 逐項結果
- **AC1 格數／平行間距 PASS**：stage01.json 12×9、tile 80×40、origin (588,210)、skewX 0；T37 檢查 108 格、步距 (+40,+20)/(−40,+20)、extents x228..1068 y190..610（1280×720 內）全 PASS。
- **AC2 點擊反算 PASS（獨立探針）**：四角+中心格心精確回傳 — (0,0)=(588,210)、(11,0)=(1028,430)、(0,8)=(268,370)、(11,8)=(708,590)、(5,4)=(628,390)、(6,4)=(668,410)；每格四個近頂點（90% 向頂點）點擊仍回傳本格；畫面四角及棋盤上下外 (588,100)/(588,700) 等回 null，唔 clamp。外推探針顯示朝內頂點外推正確落入鄰格、朝外回 null，無假 clamp。108/108 round-trip 亦 PASS。
- **AC3 高亮唔出界 PASS**：T37 全單位 movement highlights in bounds、角格 (0,0)/(11,8) probe in bounds；core BFS bounds，渲染只畫 core 格。
- **AC4 腳底對齊 PASS**：8 spawns 腳底 = 格心且互不重疊（沈 (468,350)、白 (548,310)、妖卒 (788,390)/(748,450)/(628,470)/(828,450)、殘符胡巫 (748,490)、玄印咒使 (828,490)）；障礙物 7 個由 JSON 生成（stall×4、lamp_stand×1、stone_lantern×2），hazard 無 obstacle；妖氣 (1,1) 菱形頂點精確 [(588,230),(628,250),(588,270),(548,250)]；JSON spawn (2,5)->(3,5) 腳底移至 (508,370) 證明源自 JSON。
- **AC5 Depth sorting PASS**：獨立探針同格 unit 109.03 > stone lantern 108.78 > 後排 unit 108.02；front>back、front obstacle 遮 back unit、front unit 遮 back obstacle 全 PASS；client depthZ×100、foreground z50000、tooltip/dialogue z99900、loading z90000；Phaser tooltip depth 999、HUD 1000 喺最頂。Reviewer Minor 1 確認存在但非阻擋：shadow=108.98 > obstacle 108.78（同格石燈籠底座輕微被 shadow 壓暗、註解排序講錯），單位／障礙物遮擋本身正確，留待下個 Ticket 順手修。
- **AC6 底圖乾淨 PASS**：親自目視 v35 `stage01_night_market.jpg`（1344×756）— 招牌空白、無格線、無單位、無「或/殘/玄」紅圈或任何殘留標籤字；舊 .png 已不在 backgrounds/（只剩 homepage.jpg + .jpg）；兩 renderer 無 name-char 永久字牌，label 只喺 tooltip/HUD；無 inpainting 證據問題（md5 與 Drive 申報一致）。
- **AC7 資料一致性 PASS**：v35 JSON 與用戶指示一致（12×9、崔明軒 Turn 2 (1,4)、玄印 hpRatio 0.3 撤退判勝、沈/白陣亡判敗）；iso 參數無偏離 #33（80×40、origin 588,210）；Developer 交回已逐項列明本機 vs Drive 差異及保留理由，無發明/backfill。錯誤路徑實測（core-checks）：spawn 出界、blocked 上 spawn、重疊、duplicate instanceId/terrain、未知 projection/obstacle kind（附 field path）、舊 .png 背景、缺主角 spawn 全部正確拋錯，唔靜默修正。
- **AC8 生成方式／core 邊界 PASS**：格線/單位/障礙物/妖氣由 JSON 經共享 loader 生成（spawn 移動測試）；core v33→v35 identical、無 Phaser/DOM import。
- **AC9 機制不回歸／landscape PASS**：core-checks 涵蓋崔明軒 Turn 2 只登場一次+fallback、玄印 ≤30% 撤退判勝（含 counterattack/hazard tick 路徑）、沈/白 KO 判敗優先、defeat-all 次要勝、cover/hazard/blocked 語意，全 PASS；Phaser 1280×720 Scale.FIT、client `aspect-video` 容器，桌面/手機皆等比 landscape 唔拉伸（版面以 code+preview 核對，未做真機觸控實測）。
- **AC10 Build／兩邊一致 PASS**：game typecheck+build、root typecheck 全部 exit 0（實際 output 見上）；Phaser 與 Space client 共用同一 stage01.json/loadStage/core，同一套檢查覆蓋格數/站位/對齊；blink 113 checks PASS 無回歸。

## 結論
**PASS** — AC1–AC10 全部有 observed outputs 證明；無 blocker/major。已知非阻擋項：Reviewer 4 項 minor（shadow 註解/排序細節、舊 -0.5 註解、兩 renderer 形狀幾何細微差異、loader obstacle×terrain cross-field 驗證），建議下個觸及 depth/渲染嘅 Ticket 順手處理。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：Developer complete, blocked only on publish. Main agent: publish existing Space da-tang-zhen-yao-si-chang-an-ye-xing (reuse, do NOT create a duplicate Space; createdSpaceSlug intentionally left empty per Ticket #37 spec). Immediately after publish succeeds, call agile-development-board recordPublish with ticketId=37, targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing, newVersion=<new live version>, changedFiles and affectedAreas as declared in this result, publishedBy=<main agent>, to trigger overlap detection, then dispatch Reviewer. Note Ticket #36 is in Review locked to v33 and overlaps BattleScene.ts/App.tsx/core-checks.ts/README, so recordPublish is expected to flag #36 for revalidation on the new version — that is correct behaviour, not an error.
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
