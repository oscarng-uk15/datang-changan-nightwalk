# Ticket #33 Stage 01 isometric 2.5D grid 對位 + 地面影 + 沈孤舟眨眼拆分
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v23 (da-tang-zhen-yao-si-chang-an-ye-xing live)
- 完成後 Space 版本：v25
- 驗收版本（Reviewer/Tester 鎖定）：v25（tester 鎖定，2026-12-30T13:02:59.542Z）
- 改動範圍：檔案 game/src/stages/stageTypes.ts、game/src/stages/stageLoader.ts、game/public/stages/stage01.json、game/src/scenes/BattleScene.ts、client/src/App.tsx、game/src/main.ts、game/tests/core-checks.ts、game/scripts/validate-data.mjs、game/README.md；功能 stage01-battle、isometric-grid、stage-loader、ground-shadow、unit-depth、space-battle-view、stage-data-validation
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-11
- 開 Ticket 時間：2026-12-30T11:37:44.244Z；入目前欄位時間：2026-12-30T13:04:06.371Z
- Stage 時間：開 Ticket 2026-12-30T11:37:44.244Z；Development 排隊 2026-12-30T11:52:28.226Z；Development 開始 2026-12-30T12:26:34.853Z；驗收鎖定 2026-12-30T13:02:59.542Z（tester）；入 Done 2026-12-30T13:04:06.371Z
- 改動檔案：game/src/stages/stageTypes.ts、game/src/stages/stageLoader.ts、game/public/stages/stage01.json、game/src/scenes/BattleScene.ts、client/src/App.tsx、game/src/main.ts、game/tests/core-checks.ts、game/scripts/validate-data.mjs、game/README.md
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer，排喺進行中/排隊中遊戲 Ticket（#31 眨眼、#32 主頁）之後按 pull system 次序，唔並行。

用戶要求（2026-12-30，原文要點）：Update Stage 01 map loading, 2.5D isometric grid alignment, and Shen Guzhou's idle blink logic. Keep src/core/ platform-agnostic, strictly grid coordinates (col,row) only。

同既有 Ticket 關係（避免重複/衝突）：
- #28 已做 stageTypes/stageLoader + 12x9 配置 + 夜市背景（orthographic）。本 Ticket 係升級：gridToWorld/worldToGrid 支援 projection isometric。唔好重寫 loader，喺 #28 成果上擴充。
- #31 已包沈孤舟+白璃眨眼拆分同移動節奏。如果 #31 已完成，本 Ticket 眨眼部分只驗證符合下面參數，唔重複實作；未完成就按本 Ticket 參數做，#31 唔好再重做同一部分（Developer 開工先 check 現況並喺 deliverable 講明）。
- 用戶今次俾嘅 spawns/terrain 位置取代之前 placeholder 位置（沈(2,5) 白(2,3) 崔 Turn2 (1,4) 等，見下 JSON）；玩法規則不變。

1. Stage Loader & 2.5D Isometric Grid：
- 玩法不變：12x9、6 敵（惑心妖卒x4+殘符胡巫+玄印咒使）、崔明軒 Turn2 增援、玄印咒使殘血撤退判勝、沈/白陣亡判敗。
- stageTypes.ts/stageLoader.ts：gridToWorld/worldToGrid 支援 projection: isometric（tileWidth/tileHeight/originX/originY/optional skewX），StageData 同 JSON/Tiled 解耦（未來 Tiled adapter 輸出同一 shape 唔改 BattleScene/core）。Orthographic 路徑保留唔好整爛。
- 背景 public/backgrounds/stage01_night_market.jpg 喺 grid 之後，cover 成個 12x9 可玩區，唔裁走右邊敵軍區。注意：#28 背景檔可能係 .png，用戶今次寫 .jpg——Developer 核實實際資產檔名，JSON image 路徑同實際檔案一致，唔好指向不存在檔案；如需改名/轉格式講明，圖內容唔改。
- 每個單位 sprite 腳下加 subtle 地面影橢圓，錨定 (0.5,0.92)，depth 按 row/world y 排序（2.5D 遮擋正確）。
- spawns/reinforcements unitId 必須對應 src/data/units.json 現有 entries，唔好發明 dummy enemy IDs。用戶 JSON 寫 huoxin_yao_01..04/canfu_huwu/xuanyin_zhoushi——Developer 核實 units.json 實際 ID：如現有 ID 不同，用現有 ID 並喺 deliverable 列明對照；如敵人根本未入 units.json，Designer/Developer 要講明點處理（用現有 stage enemy 定義對應），唔靜靜雞新增假單位數據。

2. 沈孤舟眨眼拆分（同 #31 協調，見上）：idle breathing loop 移除眨眼 frame，唔好每 1 秒眨；one-shot blink 約 120-180ms，隨機 cooldown 3500-6000ms；walk/attack/hit/ko 期間暫停 blink timer，返 idle 唔即刻眨。白璃同樣處理已喺 #31，唔好整爛。

3. 目標 public/stages/stage01.json（用戶提供，照用；unitId 對照同背景副檔名按上面核實調整並講明）：
id stage01，title 第01話：上元夜行，background image backgrounds/stage01_night_market.jpg foreground null，grid cols12 rows9 projection isometric tileWidth96 tileHeight48 originX640 originY165 skewX0（note: Adjust originX/originY/tileWidth/tileHeight to lock onto the central stone plaza——即係參數可喺 JSON 微調對位，唔改 code；Developer 要實睇對位中央石廣場，微調後記錄最終值）。
terrain: blocked 攤檔(4,0)(6,0)(9,6)(10,6)、blocked 燈架(5,0)、cover 石燈籠(3,6)(8,6) defBonus1、hazard 妖氣(1,1)(10,2) damagePerTurn2。Cover/hazard 效果跟 core 現有語意，冇語意就喺 spec 定義，唔好只畫 marker 冇效果；blocked 移動/尋路不可穿越。
spawns: shen_guzhou ally(2,5)right、bai_li ally(2,3)right、huoxin_yao_01 enemy(7,2)left、huoxin_yao_02 enemy(8,4)left、huoxin_yao_03 enemy(7,6)left、huoxin_yao_04 enemy(9,3)left、canfu_huwu enemy(9,5)left、xuanyin_zhoushi enemy(10,4)left。
reinforcements: turn2 cui_mingxuan ally(1,4)right。
objectives: win xuanyin_zhoushi_retreat、lose shen_or_bai_ko。

驗收：typecheck+build exit0 交實際 output；Stage01 isometric grid 對位中央石廣場、背景 cover 唔裁右邊敵區、單位腳錨定+地面影+depth 排序正確、blocked 不可穿越、崔 Turn2 登場、咒使撤退判勝、沈/白陣亡判敗；沈孤舟 idle 唔每秒眨、blink 隨機 3.5-6 秒；src/core/ 無改動、core 只用 (col,row)；Space client 同 Phaser 一致。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #33 Designer Spec — Stage 01 isometric 2.5D grid 對位 + 地面影 + 沈孤舟眨眼拆分

## 0. 範圍與協調（Developer 開工前必讀）

- **目標 Space**：reuse 既有 `da-tang-zhen-yao-si-chang-an-ye-xing`，**唔建 duplicate**（new 模式 workaround，`createdSpaceSlug` 留空）。紀錄 repo：`oscarng-uk15/datang-changan-nightwalk`。
- **排隊**：同一 Space 一次一個 Developer；本 Ticket 排喺進行中／排隊中遊戲 Ticket（#31 眨眼、#32 主頁）之後按 pull system 次序，唔並行。唔開 scheduled task；Developer 完成後主 agent 即 publish 派 Reviewer。
- **同 #28 關係**：#28 已做 `stageTypes`/`stageLoader` + 12x9 配置 + 夜市背景（orthographic）。本 Ticket 係**擴充**：`gridToWorld`/`worldToGrid` 新增 `projection: isometric` 支援，唔重寫 loader，orthographic 路徑保留唔整爛。
- **同 #31 關係**：#31 已包沈孤舟＋白璃眨眼拆分同移動節奏。Developer 開工先 check 現況並喺 deliverable 講明：若 #31 已完成，本 Ticket 眨眼部分**只驗證**符合 §5 參數，唔重複實作；若未完成，按 §5 參數做，#31 唔好再重做同一部分。白璃眨眼唔好整爛。
- **位置取代**：用戶今次 spawns/terrain 位置（§6）取代之前 placeholder 位置；玩法規則不變。
- **架構紅線**：`src/core/` platform-agnostic、**零改動**，core 只用 grid 座標 `(col,row)`；所有 projection／像素換算只存在於 stageTypes/stageLoader/BattleScene 等 presentation 層。

## 1. 需求總覽

1. Stage 01 map loading 升級為 2.5D isometric grid，對位背景中央石廣場。
2. 每個單位 sprite 腳下加 subtle 地面影橢圓，depth 按 row/world y 排序，2.5D 遮擋正確。
3. 沈孤舟 idle 眨眼由 breathing loop 拆出做 one-shot 隨機眨眼（§5）。
4. 玩法不變：12x9、6 敵（惑心妖卒×4＋殘符胡巫＋玄印咒使）、崔明軒 Turn 2 增援、玄印咒使殘血撤退判勝、沈／白陣亡判敗。

## 2. 畫面（BattleScene）

- **層次（由後至前）**：背景圖 → terrain marker／移動範圍 highlight → 地面影 → 單位 sprite（按 row/world y 排序，row 大者喺前遮擋 row 小者；同 row 以 col 做穩定 tiebreak）。
- **背景**：`public/backgrounds/stage01_night_market.jpg`（副檔名按 §7 核實）喺 grid 之後，cover 成個 12x9 可玩區，**唔裁走右邊敵軍區**（col 9–10 敵軍 spawn 必須完整可見喺 canvas 內）。
- **Grid 對位**：isometric 菱形 grid 鎖定背景中央石廣場；參數只喺 JSON 微調（§6 note），唔改 code 對位。Developer 要實睇對位並記錄最終 `originX/originY/tileWidth/tileHeight`。
- **單位錨定**：sprite anchor `(0.5, 0.92)`，腳位落在所屬 tile 中心嘅 world 座標。
- **地面影**：每個單位腳下一個橢圓影，中心同腳位重合，寬約 48–64px（tileWidth 96 時）、高約 14–18px、黑色 alpha 0.25–0.35；shadow depth = 該單位 depth 減一小 epsilon（永遠喺自己 sprite 之下、其他較後單位之下按同一排序規則）。單位移動時影跟隨腳位同步移動；KO／撤退移除單位時影一併移除。
- **Terrain marker**：blocked／cover／hazard 須有可辨識視覺標示（沿用 #28 既有 marker 風格即可），且必須有實際效果（§4），唔可以只畫 marker。

## 3. 操作流程（User Flows）

1. **進入 Stage 01**：玩家由既有流程（Title/Prep）入 Battle → loader 讀 `public/stages/stage01.json` → 驗證（§7）→ 以 isometric projection 渲染背景、grid、terrain、8 個初始單位（沈、白＋6 敵）→ 進入 Turn 1 玩家回合。
2. **選單位／移動**：點擊（或觸控）以 `worldToGrid` 將像素換算返 `(col,row)` 揀格；移動範圍同尋路只用 `(col,row)` 同 terrain 語意（§4），blocked 格不可穿越、不可停留；移動動畫期間 sprite＋地面影沿 world 座標插值，depth 隨 row 即時更新。
3. **戰鬥**：攻擊／受擊／KO 沿用既有 core 規則；cover 防禦加成、hazard 傷害按 §4 生效；玄印咒使殘血撤退即判勝；沈或白 KO 即判敗（沿用既有結算流程）。
4. **Turn 2 增援**：Turn 2 開始崔明軒喺 `(1,4)` 登場（朝右），帶地面影、depth 正確，即可行動（沿用既有增援語意）。
5. **Idle 眨眼**：沈孤舟 idle 時 breathing loop 持續，眨眼按 §5 隨機 one-shot；walk/attack/hit/ko 期間唔眨。

## 4. Terrain 語意（效果必須真實生效）

| type | 位置 | 語意 |
|---|---|---|
| blocked（攤檔） | (4,0) (6,0) (9,6) (10,6) | 移動／尋路不可穿越、不可停留、不可 spawn |
| blocked（燈架） | (5,0) | 同上 |
| cover（石燈籠） | (3,6) (8,6)，`defBonus: 1` | 防守方企喺 cover 格受擊時防禦 +1（跟 core 現有語意；core 無現成 hook 時喺 scene/adapter 層將修正餵入既有計算輸入，**唔改 `src/core/`**；若無法喺唔改 core 下實現，escalate 講明，唔可靜靜雞只畫 marker） |
| hazard（妖氣） | (1,1) (10,2)，`damagePerTurn: 2` | 單位喺所屬陣營回合開始時企喺 hazard 格，扣 2 HP（每回合一次，入格當下唔即扣，避免雙重觸發）；可致 KO 並觸發勝負判定。若 core 現有語意不同，跟 core 並喺 deliverable 講明 |

## 5. 沈孤舟眨眼拆分

- Idle breathing loop **移除眨眼 frame**，唔好每 1 秒眨。
- 眨眼係 one-shot：持續約 **120–180ms**；眨完後隨機 cooldown **3500–6000ms**（均勻隨機）先再眨。
- walk/attack/hit/ko 期間**暫停／取消 blink timer**，唔出眨眼 frame；返 idle 時重新排一個完整隨機 cooldown，**唔即刻眨**。
- 白璃同樣處理已喺 #31，本 Ticket 只驗證唔回歸。

## 6. Data Contracts

### 6.1 StageData（stageTypes.ts，JSON/Tiled 解耦）

`StageData` 同 JSON 來源格式解耦：未來 Tiled adapter 輸出同一 shape，BattleScene/core 唔使改。Grid config 為 discriminated union：

```ts
type GridConfig =
  | { cols: number; rows: number; projection: 'orthographic'; tileWidth: number; tileHeight: number; originX: number; originY: number }
  | { cols: number; rows: number; projection: 'isometric'; tileWidth: number; tileHeight: number; originX: number; originY: number; skewX?: number };
```

Isometric 換算（tile 中心為基準，`skewX` 預設 0）：

```
gridToWorld(col,row):
  x = originX + (col - row) * (tileWidth / 2) + (skewX ?? 0) * row
  y = originY + (col + row) * (tileHeight / 2)
worldToGrid(x,y): 上式線性逆運算得 fractional (col,row)，round 至最近整數格；
  超出 0<=col<cols、0<=row<rows 回傳 null（唔 clamp 扮有效格）
```

Orthographic 路徑公式維持 #28 現況不變。`StageData` 其餘欄位：`id, title, background: { image: string, foreground: string | null }, terrain[], spawns[], reinforcements[], objectives`；terrain entry 含 `col,row,type` 及可選 `defBonus/damagePerTurn/label`；spawn/reinforcement entry 含 `unitId, faction: 'ally'|'enemy', col, row, facing: 'left'|'right'`（reinforcement 另加 `turn`）。

### 6.2 目標 `public/stages/stage01.json`（用戶提供，照用）

- `id: "stage01"`，`title: "第01話：上元夜行"`
- `background: { image: "backgrounds/stage01_night_market.jpg", foreground: null }`（副檔名按 §7 核實調整）
- `grid: { cols: 12, rows: 9, projection: "isometric", tileWidth: 96, tileHeight: 48, originX: 640, originY: 165, skewX: 0 }`，note：Adjust originX/originY/tileWidth/tileHeight to lock onto the central stone plaza——參數可喺 JSON 微調對位，唔改 code；微調後記錄最終值。
- terrain：見 §4 表。
- spawns：`shen_guzhou` ally (2,5) right；`bai_li` ally (2,3) right；`huoxin_yao_01` enemy (7,2) left；`huoxin_yao_02` enemy (8,4) left；`huoxin_yao_03` enemy (7,6) left；`huoxin_yao_04` enemy (9,3) left；`canfu_huwu` enemy (9,5) left；`xuanyin_zhoushi` enemy (10,4) left。
- reinforcements：turn 2 `cui_mingxuan` ally (1,4) right。
- objectives：`win: "xuanyin_zhoushi_retreat"`，`lose: "shen_or_bai_ko"`。

## 7. 資料核實要求（Developer deliverable 必須交代）

1. **unitId 對照**：spawns/reinforcements 嘅 unitId 必須對應 `src/data/units.json` 現有 entries，唔好發明 dummy enemy IDs。用戶 JSON 寫 `huoxin_yao_01..04/canfu_huwu/xuanyin_zhoushi`——核實實際 ID：如現有 ID 不同，用現有 ID 並列明對照表；如敵人根本未入 units.json，講明點處理（用現有 stage enemy 定義對應），唔靜靜雞新增假單位數據。
2. **背景檔名**：#28 背景檔可能係 `.png`，用戶今次寫 `.jpg`——核實實際資產檔名，JSON `image` 路徑同實際檔案一致，唔指向不存在檔案；如需改名／轉格式講明，圖內容唔改。
3. **#31 現況**：講明眨眼係「已完成只驗證」定「本 Ticket 實作」。
4. **最終 grid 參數**：實睇對位中央石廣場後記錄最終值（同用戶提供值有差異要講明原因）。

## 8. States

- **Loading**：stage JSON／背景／sprite 載入期間顯示既有 loading 呈現，唔出半成品戰場；載入完成先入 Turn 1。
- **Empty**：JSON 存在但 spawns 為空或缺主角 spawn，視為資料錯誤（入 Error），唔開一場冇單位嘅戰鬥。
- **Error**：JSON fetch/parse 失敗、unknown unitId、背景檔不存在、spawn/terrain 越界或同格重疊、spawn 落 blocked 格——顯示可見錯誤訊息（唔白畫面、唔 partial 開戰），console/log 記錄具體原因，唔自動 retry loop。
- **Permission-denied**：遊戲內無權限分級；若 Space／資產存取被拒（403 等），顯示存取被拒訊息並停喺安全畫面，唔繞過、唔無限重試。

## 9. Acceptance Criteria（逐條可測）

1. `npm run typecheck` 同 build exit 0，Developer 交實際 output。
2. **換算正確**：12x9 共 108 格 `worldToGrid(gridToWorld(col,row))` round-trip 全部還原原格；canvas 外像素回傳 null；orthographic 既有換算回歸測試／手測不變。
3. **對位**：截圖／實睇證明 isometric grid 鎖定中央石廣場，全部 108 格喺 canvas 內，右邊敵軍區（col 9–10 spawns）完整可見、背景 cover 唔裁切。
4. **錨定＋影＋depth**：每個單位腳位（anchor 0.5,0.92）落 tile 中心、腳下有橢圓影；row 較大單位遮擋 row 較小單位（以重疊站位實測），移動跨 row 時遮擋即時正確，影跟隨移動。
5. **Spawns 準確**：8 個初始單位位置／陣營／朝向同 §6.2 一致；unitId 全部對應 units.json 現有 entries（附對照表），無 dummy ID。
6. **Blocked**：(4,0)(6,0)(9,6)(10,6)(5,0) 尋路不可穿越、移動範圍唔包、不可停留（實測至少一條被擋路徑）。
7. **Cover**：企 (3,6)/(8,6) 受擊同企普通格相比，傷害反映 defBonus 1（同攻擊者同條件對照實測或 unit check）。
8. **Hazard**：單位喺所屬回合開始企 (1,1)/(10,2) 扣 exactly 2 HP，入格當下唔扣，離開後唔再扣。
9. **勝負／增援**：崔明軒 Turn 2 喺 (1,4) 登場；玄印咒使殘血撤退判勝；沈或白 KO 判敗（三者各實測一次）。
10. **眨眼**：沈孤舟 idle 觀察 ≥30 秒（或 timer log）：唔每秒眨、每次眨眼 120–180ms、間隔隨機 3.5–6 秒；walk/attack/hit/ko 期間唔眨，返 idle 唔即刻眨；白璃眨眼無回歸。
11. **Core 紅線**：`src/core/` diff 為空，core 只用 `(col,row)`；Space client 同 Phaser 讀同一份 stage01.json／core，表現一致。
12. **錯誤狀態**：故意指向不存在背景／unknown unitId 時出可見錯誤、唔開戰（驗證後還原正確資料）。
13. Developer deliverable 含：spaceVersionBefore/After、changedFiles、affectedAreas、§7 四項交代、typecheck/build 實際 output。

## 10. Out of Scope

唔改玩法規則／數值平衡、唔加新單位／新關卡、唔做 Tiled adapter 本體（只預留 shape）、唔改背景圖內容、唔郁白璃眨眼參數、唔開 scheduled task。
## Developer 開發紀錄
# Ticket #33 Developer Deliverable — Stage 01 isometric 2.5D grid + 地面影 + 沈孤舟眨眼驗證

目標 Space：reuse 既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（唔建 duplicate，`createdSpaceSlug` 留空）。spaceVersionBefore = **v23**（live）；spaceVersionAfter = v23 未 publish，等主 agent publish（見 escalation，blockedKind=publish_pending）。

## §7 四項交代

1. **unitId 對照**：`src/data/units.json` 只有主角 roster 1–10（shen_guzhou/bai_li/cui_mingxuan 等），敵人唔喺 units.json，係 core 既有 stage enemy 定義（`ENEMY_TEMPLATES`）。用戶 JSON 嘅 `huoxin_yao_01..04` 用作 **instanceId**，unitId 對應現有 `huoxin_yaozu`（惑心妖卒 x4）；`canfu_huwu`、`xuanyin_zhoushi` 本身就係現有 unitId，直接用。無新增 dummy 單位數據。Loader 亦支援用戶 authoring 形狀（`faction`、flat reinforcement、string objectives `xuanyin_zhoushi_retreat`/`shen_or_bai_ko`），normalize 到同一 StageData。
2. **背景檔名**：實際資產係 `game/public/backgrounds/stage01_night_market.png`（2688x1512 PNG），唔係 .jpg。JSON `background.image` 用返 `.png`，無改名/轉格式，圖內容無改。指向不存在背景（如 .jpg）而家 loader 直接 throw StageDataError，UI 出錯誤面板唔開戰（spec §8/AC12，有 test）。
3. **#31 眨眼現況**：#31 已 Done 並 archive，本 Ticket **只驗證唔重複實作**。沈孤舟 sheet config：cooldown 3500–6000ms、duration 150ms（120–180 內）、idle breathing frames 不含眨眼 frame；walk/attack/hit/ko 暫停、返 idle 重新排完整 cooldown（既有 BlinkController 語意）。`test:blink` 84 checks PASS。注意：白璃 sheet 無 blink block（眨眼未 opt-in、靜默停用），本 Ticket 無改佢參數、無回歸；如要白璃都眨需另開 Ticket 補 sheet 數據。
4. **最終 grid 參數**：用戶提供 96x48 origin(640,165) 實睇菱形伸入屋頂/欄杆（x 208..1216、y 141..645）；按 JSON note 微調為 **tileWidth 80、tileHeight 40、originX 588、originY 210、skewX 0**，菱形 x 228..1068、y 190..610，置中鎖定中央石廣場、避開 Phaser HUD bands/side panels、右邊敵軍區（col 9–10）完整可見。只改 JSON 參數，code 無 hardcode 對位。合成圖實睇確認（背景+菱形+terrain+spawns+影）。

## 改動 mapping（file → acceptance criterion）

- `game/src/stages/stageTypes.ts` — GridConfig discriminated union（orthographic | isometric + optional skewX），StageData 同 JSON/Tiled 解耦（AC2/AC11）。
- `game/src/stages/stageLoader.ts` — gridToWorld/worldToGrid isometric（公式跟 spec，skew 線性逆運算、round 最近格、界外 null 唔 clamp）、orthographic 路徑保留；新增共享 `tileCorners`/`unitDepth`/`groundShadowSize`；normalize 支援 isometric + 用戶 authoring 形狀；背景不存在 throw、objectives 引用單位必須有 spawn（缺主角 throw）（AC2/AC4/AC12）。
- `game/public/stages/stage01.json` — 12x9 isometric、title 第01話：上元夜行、terrain（blocked 攤檔 (4,0)(6,0)(9,6)(10,6)、燈架 (5,0)；cover 石燈籠 (3,6)(8,6) defBonus1；hazard 妖氣 (1,1)(10,2) damagePerTurn2）、spawns 沈(2,5)白(2,3)+6 敵新位置、崔 Turn2 (1,4)、objectives 咒使撤退判勝（保留既有 defeat_all 次要勝利 + rewards，玩法不變）/沈白陣亡判敗（AC3/AC5/AC9）。
- `game/src/scenes/BattleScene.ts` — 菱形 tile 渲染（tileCorners Graphics）、scene-level pointer 經 worldToGrid 揀格（HUD bands 排除）、每單位地面影橢圓 52x15 黑 alpha0.3（sprite 單位影跟 walk tween、KO/移除一併 destroy；token 單位同樣有影）、depth 用 unitDepth（world-y = col+row 排序，影 depth-0.5、HP bar +200）、sprite anchor (0.5, sheet defaultAnchor.y=0.92) 腳落 tile 中心（AC3/AC4）。
- `client/src/App.tsx` — Space client 同步：tile button clip-path 菱形 hit area + SVG 菱形描邊、地面影 div（跟 visualPos transition）、zIndex 用 unitDepth（AC4/AC11，Space 同 Phaser 同一份 stage01.json/core）。
- `game/src/main.ts` — canvas comment 更新 12x9 isometric。
- `game/tests/core-checks.ts` — 更新舊 10x7 期望到新地圖（保留原意圖）+ 新增：108 格 round-trip、orthographic 回歸、skew round-trip、用戶形狀 normalize、.jpg 背景 throw、缺主角 throw、blocked 繞路 cost5、cover 48→41、hazard -2/回合、崔 (1,4) + fallback (1,3)、depth/shadow/corners（AC2/AC4/AC6/AC7/AC8/AC9/AC12）。
- `game/scripts/validate-data.mjs`、`game/README.md` — 同步新 grid/terrain/spawns/背景錯誤語意文件。

## Terrain 語意（跟 core 現有語意，src/core 零改動）

- blocked：移動/尋路不可穿越、不可停留（core gridManager；test 繞路證明）。
- cover defBonus1：core 語意係受擊傷害 x0.85（clamp(1-0.15*defBonus)），唔係 flat DEF+1；in-battle 對照 48→41 已測。
- hazard damagePerTurn2：所屬陣營階段開始扣 exactly 2，入格當下唔扣，可致 KO/boss 撤退（core 既有；test 覆蓋玩家/敵方/boss）。
- `src/core/` diff 為空（sha256 前後一致驗證），core 只用 (col,row)。

## 本地驗證實際 output

```
$ cd game && bun run typecheck        -> exit 0
$ bun run test:core                   -> core-checks: 146 checks PASS
$ bun run test:blink                  -> blink-checks: 84 checks PASS
$ bun run validate:data               -> validate:data PASS ... stage01.json, stage01_night_market.png (2688x1512)
$ bun run build (vite)                -> built in 7.30s, exit 0 (chunk size warning only)
$ cd .. && bun run typecheck          -> exit 0 (client + server)
CORE_UNCHANGED (sha256 diff empty)
```

註：game/ 無 node_modules，本地 `bun install` 後驗證（node_modules/dist 係 gitignored，唔入 changedFiles；bun.lock 已移除）。未做真機/瀏覽器截圖，grid 對位以背景合成圖實睇 + 幾何 extents 證明，留 Reviewer/Tester 喺 publish 後實測。
## Reviewer 報告（APPROVED）
# Ticket #33 Reviewer — APPROVED（鎖定 v25，generation 1）

審查範圍：v23→v25 diff（`client/src/App.tsx`、`game/public/stages/stage01.json`、`game/scripts/validate-data.mjs`、`game/src/main.ts`、`game/src/scenes/BattleScene.ts`、`game/src/stages/stageLoader.ts`、`game/src/stages/stageTypes.ts`、`game/tests/core-checks.ts`），對照 Designer spec §0–§10 / AC1–AC13。只俾意見，無改 code。

## 結論

**APPROVED — zero blockers, zero majors。** 以下 4 項 minor 唔阻入 Testing，建議 Tester 實測時留意、之後 Ticket 跟進。

## 獨立驗證（Reviewer 實跑，非只睇 Developer 報告）

- `game: bun run test:core` → **146 checks PASS**（含 108/108 isometric round-trip、skew round-trip、orthographic 回歸、blocked 繞路 cost 5、cover 48→41、hazard 每回合 -2、崔 (1,4) + fallback (1,3)、.jpg 背景 throw、缺主角 throw、user-shape normalize）。
- `game: bun run test:blink` → **84 checks PASS**（沈孤舟 idle frames [0,1,3,1] 無眨眼 frame、blink 3500/6000/150ms、離 idle 取消、返 idle 唔即刻眨）。
- `game: bun run typecheck` exit 0；root `bun run typecheck`（client+server）exit 0；`bun run validate:data` PASS。
- `src/core/` v23 vs v25 `diff -rq` 為空 — core 零改動、只用 (col,row)（AC11）。
- 幾何自算：grid 80x40 origin(588,210) 菱形 extents x 228..1068、y 190..610，全部喺 1280x720 canvas 內、右邊敵區 col 9–10（(10,4) centre 828,490）完整可見；背景合成圖（cover 1280x720 + 菱形 overlay）實睇鎖定中央石廣場（AC3）。Shadow 52x15、alpha 0.3，喺 spec 48–64 / 14–18 / 0.25–0.35 範圍內。
- 公式核對：`stageLoader.ts:43-86` gridToWorld/worldToGrid 跟 spec §6.1，skew 線性逆運算正確（denom=tileWidth-skew，|skewX|<tileWidth 有驗證 `stageLoader.ts:272-276`），界外回 null 唔 clamp；`tileCorners`（:90-113）sheared diamond 頂點推導正確；orthographic 路徑保留原公式。
- §7 四項交代齊全且屬實：unitId 對照（huoxin_yao_01..04 = instanceId → 現有 `huoxin_yaozu` template，canfu_huwu/xuanyin_zhoushi 為現有 ID，無 dummy 數據）、背景實際 .png（JSON 路徑一致、指向 .jpg 會 throw 出錯誤面板，AC12）、#31 已完成只驗證、最終 grid 參數 80/40/588/210 有記錄兼只改 JSON。
- Terrain 語意真實生效（跟 core 現有語意，spec §4 容許）：blocked 不可穿越/停留、cover defBonus1 = 受擊 x0.85（48→41 in-battle 對照）、hazard 陣營階段開始扣 exactly 2、入格唔即扣。勝負/增援（崔 Turn2、咒使 ≤30% 撤退判勝、沈/白 KO 判敗、defeat_all 次要勝利保留屬玩法不變）均有 test 覆蓋。
- Space client 同 Phaser 共用同一 `loadStage`/stage01.json/core；App 菱形 clip-path + SVG outline + shadow div + unitDepth zIndex 同 BattleScene 一致（AC11）。錯誤狀態：loader throw → 兩邊都有可見錯誤面板、唔 partial 開戰（`BattleScene.ts:107-112`、`App.tsx:135-148`）。

## Findings（minor，唔阻 APPROVED）

1. **Minor — shadow depth 唔係 epsilon**：`game/src/scenes/BattleScene.ts:351,530,699`、`client/src/App.tsx:931` 用 `unitDepth-0.5`，而相鄰格 depth 步距係 1（`stageLoader.ts:121-125`），即前排單位嘅影會壓喺後一格單位 sprite 之上，spec §2 寫「減一小 epsilon」。風險：重疊站位時前影輕微暗化後排單位腳部，純視覺。建議：改 -0.05（App zIndex 乘數相應調大保精度）或喺 spec 備註接受 0.5。
2. **Minor — Phaser pointer HUD 排除區 hardcode**：`BattleScene.ts:382` `y<168||y>=640||x<152||x>=1128`。現參數 board（y190..610、x228..1068）完全喺區內無問題；但 spec §6.2 話對位參數可只改 JSON 微調，日後 origin/tile 調出呢個框，Phaser 嗰邊格會點唔到而 Space client 點到，兩邊不一致。建議：排除區由 HUD layout 常數或 grid extents 推導，並加註解。另 pointerdown handler（:393-400）喺 busy/loading/midLine 時仍 show tooltip（onCell 本身有 guard），對話框按鈕點擊會同時彈 tooltip，屬小瑕疵。
3. **Minor — 白璃眨眼實際未 opt-in**：`game/public/sprites/bai_li_sheet.json` 無 blink block（眨眼靜默停用），同 spec §5「白璃同樣處理已喺 #31」嘅假設有出入。Developer 已如實交代、本 Ticket §10 明確唔郁白璃參數，故唔係本 Ticket blocker；但 AC10「白璃眨眼無回歸」實際係「無眨眼亦無回歸」。建議另開 Ticket 補白璃 sheet blink 數據（如用戶想要白璃眨眼）。
4. **Minor — deliverable 與 publish tree 小出入**：Developer changedFiles 列 `game/README.md`，live source 確有更新，但 v25 publish tree 無此檔（非 runtime source）。無功能影響，僅記錄完整性；之後申報 changedFiles 宜註明非 publish 檔案。

## 架構 / 安全

Projection 數學只存在 stageLoader，BattleScene/App 只消費 gridToWorld/tileCorners/unitDepth/groundShadowSize，符合 §0 紅線；GridConfig discriminated union 為 Tiled adapter 預留 shape。Loader 對外部 JSON 全面驗證（型別、越界、重疊、blocked spawn、objectives 引用必須有 spawn、未知 projection/objective throw），無新增網絡/權限面，無安全疑慮。unitDepth 以 col+row（world y）排序係正確 2.5D 語意，同 row 時 col 較大喺前，符合 spec 意圖。

## Resolution conditions

無 blocker 需解決，可入 Testing。Tester 建議重點實測：publish 後真機截圖對位（AC3）、重疊站位遮擋+影跟隨（AC4）、沈孤舟 idle ≥30 秒眨眼間隔（AC10）。
## Tester 測試結果（PASS）
# Ticket #33 Tester Report — PASS（鎖定 v25，generation 2）

獨立驗證（非只睇 Developer/Reviewer 報告）。先確認版本：`space-versions/.../live` = `v25`，v25 tree 同 working tree 8 個改動檔案逐一 `cmp` 全部 SAME。只測試，冇改 code（build 喺 /tmp 副本跑，驗完已清）。

## Executed commands / actual results

```
$ cd game && bun run test:core      -> core-checks: 146 checks PASS, exit 0
$ bun run test:blink                -> blink-checks: 84 checks PASS, exit 0
$ bun run validate:data             -> validate:data PASS ... public/stages/stage01.json,
                                       public/backgrounds/stage01_night_market.png (2688x1512), exit 0
$ bun run typecheck (game)          -> exit 0
$ bun run typecheck (root client+server) -> exit 0
$ cp -r game /tmp/t33-game && bun run build (vite, 副本)
                                    -> 38 modules, built in 6.94s, exit 0（chunk-size warning only）
$ diff -rq v23/tree/game/src/core v25/tree/game/src/core -> CORE_IDENTICAL（空 diff）
$ diff -rq v23/tree v25/tree -> source 改動正係申報嘅 8 檔（App.tsx/stage01.json/
  validate-data.mjs/main.ts/BattleScene.ts/stageLoader.ts/stageTypes.ts/core-checks.ts）+ build artifacts
```

## 逐項 AC（pass/fail + 證據）

1. **typecheck+build — PASS**：上面四條 exit 0 實跑 output。
2. **換算 — PASS**：test:core `isometric round-trip 108/108`、`skewed isometric round-trip 108/108`、orthographic centre/foot/inverse unchanged、界外 null（唔 clamp）。我另用 Python 獨立重算：roundtrip 108/108。
3. **對位/背景 cover — PASS**：獨立幾何：菱形 extents x 228..1068、y 190..610，全部喺 1280x720 內；咒使 (10,4) centre (828,490)、妖卒04 (9,3) (828,450) 右邊敵區完整可見。合成圖實睇（背景 cover 1280x720 中心裁 + 108 菱形 + terrain + spawns + 影橢圓）：grid 鎖定中央石廣場/街道，右邊敵區唔裁切。v25 preview.png 實睇主頁正常渲染。最終參數 80/40/588/210 只喺 JSON。
4. **錨定+影+depth — PASS（minor 見下）**：`BattleScene.ts:334 setOrigin(0.5, sheet.defaultAnchor.y)`，sheet defaultAnchor.y=0.92，腳落 tile 中心（沈 (468,350)、白 (548,310) test 證明）；影橢圓 52x15 黑 alpha 0.3（spec 48–64/14–18/0.25–0.35 內，`groundShadowSize` test PASS），walk tween 同步移動（:684-699）、KO/移除一併 destroy（:366）；depth `unitDepth=100+(col+row)+col*0.01` world-y 排序，test `larger row/world-y renders in front` PASS；Space client App.tsx 同步 clip-path 菱形 + shadow div + unitDepth zIndex。
5. **Spawns — PASS**：test:core normalized spawns 逐一吻合 spec §6.2（沈(2,5)/白(2,3) east、6 敵 west 新位置）；`huoxin_yao_01..04` 為 instanceId → 現有 `huoxin_yaozu`，`canfu_huwu`/`xuanyin_zhoushi` 現有 ID，無 dummy、無 demon_wisp。
6. **Blocked — PASS**：reachable 排除 (4,0)/(5,0)/(6,0)；去 (11,6) 繞路 cost 5；moveUnit 入 blocked 失敗出 notice；spawn 落 blocked throw。
7. **Cover — PASS**：in-battle 石燈籠 (8,6) 傷害 48→41（core 語意 defBonus1 = x0.85，spec §4 容許跟 core）；plain/defBonus0 對照 48 不變。
8. **Hazard — PASS**：企 hazard 階段開始前唔扣（240）、玩家階段開始 -2（238）、第二回合再 -2（236）、敵方 -2、boss 跌至 78 觸發撤退判勝；每 tick 一行 log。
9. **勝負/增援 — PASS**：崔 Turn1 唔在場、Turn2 (1,4) 登場兼 exactly once、fallback (1,3)；咒使 ≤30% 撤退判勝（含 counterattack/killed/hazard 三路徑）；沈 KO defeat 且優先過同 exchange 撤退；defeat_all 次要勝利、崔死唔判敗。
10. **眨眼 — PASS（白璃 minor 見下）**：test:blink 84 PASS — 沈 idle [0,1,3,1] 無眨眼 frame、blink 3500/6000/150ms（120–180 內）、1000 samples 全在 [3500,6000)、離 idle 取消、返 idle 唔即刻眨、mid-blink cancel、KO 唔眨、dispose/reset 無 timer 洩漏、invalid config 靜默停用。Timer 層面以 fake-clock 證明，勁過 30 秒目測。
11. **Core 紅線 — PASS**：v23 vs v25 `game/src/core` diff 為空（實跑）；projection 數學只喺 stageLoader，App/BattleScene 共用同一 loadStage/stage01.json/core。
12. **錯誤狀態 — PASS**：.jpg 不存在背景 throw StageDataError、缺主角 spawn throw、unknown unitId/projection、越界/重疊/duplicate instanceId/terrain 全 throw 並指名；BattleScene init catch → stageError 面板、App startBattle catch → battleError 面板，唔 partial 開戰（code 實睇）。
13. **Deliverable 完整 — PASS**：§7 四項（unitId 對照/.png 背景/#31 只驗證/最終 grid 參數）齊全且同實測吻合。

## Edge / regression / integration 額外覆蓋

- 用戶 authoring 形狀（faction/flat reinforcement/string objectives）normalize PASS；originX +16 只改 JSON 即移腳位 +16px（對位唔改 code 證明）。
- 回歸：core-checks 全套 146 含舊玩法（傷害/被動/羈絆/存檔 v1 拒絕/prep/裝備/結算 idempotent/移動取消）全 PASS；orthographic 路徑不變。
- 版面：App 以 1280x720 design-space 百分比定位（App.tsx:762），桌面/手機同比例縮放；Phaser canvas 1280x720 cover。未做真機觸控實測，以幾何+合成圖+preview 證明。

## Minor（唔阻 PASS，建議跟進，同 Reviewer 一致）

1. Shadow depth 用 `unitDepth-0.5` 而非 epsilon，前排影可能輕微壓後排腳部（純視覺）。
2. Phaser pointer HUD 排除區 hardcode（BattleScene.ts:382），日後 JSON 對位調出框外會同 Space client 不一致。
3. 白璃 sheet 無 blink block、眨眼未 opt-in（無回歸但亦無眨眼）；要白璃眨眼需另開 Ticket 補 sheet 數據。

**結論：PASS。** 全部 AC 有 observed outputs 證明，零 blocker。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish 目標 Space da-tang-zhen-yao-si-chang-an-ye-xing（reuse 既有 Space，唔建 duplicate，createdSpaceSlug 按 spec 留空）。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=33、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles/affectedAreas 同本交回一致、publishedBy），觸發重疊偵測，然後先派 Reviewer。Developer 交回但未 publish 唔會觸發任何標記。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
