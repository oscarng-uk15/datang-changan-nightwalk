# Ticket #28 Stage 01 data-driven map loader + 上元夜市背景圖（10x7 grid）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 2 輪
- 開發前 Space 版本（rollback 用）：v19
- 完成後 Space 版本：v21
- 驗收版本（Reviewer/Tester 鎖定）：v21（tester 鎖定，2026-12-30T12:16:06.675Z）
- 改動範圍：檔案 game/src/scenes/BattleScene.ts、client/src/App.tsx；功能 battle-scene、space-battle-view、unit-depth、battle-loading-state
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-10
- 開 Ticket 時間：2026-12-30T09:54:05.075Z；入目前欄位時間：2026-12-30T12:17:10.691Z
- Stage 時間：開 Ticket 2026-12-30T09:54:05.075Z；Development 排隊 2026-12-30T11:28:08.335Z；Development 開始 2026-12-30T11:52:25.442Z；驗收鎖定 2026-12-30T12:16:06.675Z（tester）；入 Done 2026-12-30T12:17:10.691Z
- 改動檔案：game/src/scenes/BattleScene.ts、client/src/App.tsx
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，reuse 唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。依賴：排 #25 修正/#26 沈孤舟 sprite/#27 白璃 sprite 之後 Development（同一 Space 一次一個 Developer）；Designer 可先寫 spec。src/core/ platform-agnostic，只用 grid coordinates (col,row)。畫面橫向 landscape。

來源檔：~/workspace/user/files/stage01.json（用戶 config）同 ~/workspace/user/media_library/image/stage01_night_market.jpeg（2688x1512 JPEG 背景圖）。

Reconcile 決定（主 agent 預設，用戶可改）：採用用戶 10x7 grid/背景/terrain/沈白 spawn 位置，但保留現有 Stage01 劇情機制——崔明軒 Turn2 登場、敵軍惑心妖卒x4+殘符胡巫+玄印咒使、咒使 HP<=30% 撤退判勝（或全殲）、沈/白陣亡判敗、勝利招募崔明軒+玄鳥殘印。用戶 JSON 嘅 demon_wisp_01/02 同 objectives defeat_all_enemies/all_allies_ko 唔直接取代劇情版；Designer 要將 6 敵軍+崔明軒登場位映射入 10x7 並寫入 stage01.json spawns/reinforcements（擴充 schema 要喺 stageTypes 定義清楚），title 跟現有「上元夜市」。如映射唔合理要 escalate，唔好靜靜雞刪機制。

資產/目錄（相對 game/；Space 可玩入口同一資產來源，唔複製第二份圖）：
public/backgrounds/stage01_night_market.png（由上載 JPEG 轉 PNG 保存，唔改畫面內容；另保留 .gitkeep 或講明唔需要）
public/stages/stage01.json：id stage01、title、background.image backgrounds/stage01_night_market.png、foreground optional、grid cols10 rows7 projection orthographic tileWidth96 tileHeight64 originX160 originY180、terrain blocked(2,2)(3,2)攤檔 cover(6,4)燈柱 defBonus1 hazard(5,1)妖氣 damagePerTurn2、spawns unitId/team/col/row/facing（沈1,4 right、白1,2 right，敵軍按 reconcile 映射）、objectives。Grid 參數要易喺 JSON 微調唔使改 code：格仔蓋住攤檔/石柱時調 originX/originY/tileWidth/tileHeight 或將該格設 blocked 即可，README/spec 講明。
src/stages/stageTypes.ts：StageData internal interface，同 JSON/Tiled 解耦，未來 Tiled .tmj adapter 輸出同一 shape 唔使改 BattleScene/core。
src/stages/stageLoader.ts：loadStage(stageId) 回 normalized StageData；gridToWorld(col,row,grid)、worldToGrid(x,y,grid) helpers，projection 隔離一處；背景圖缺失時 graceful placeholder（暗色長安夜市 gradient/rectangle），冇圖都玩到。

BattleScene Stage01：經 loadStage('stage01')，唔直接讀 raw JSON；背景 scaled to cover canvas，depth 喺 grid lines/terrain markers/unit sprites 之後；translucent interactive grid overlay（hover/selected/reachable highlight）；blocked tiles 移動/pathfinding 唔可穿越；spawn 用 spriteLoader+units.json，setOrigin 腳錨定 tile bottom-center，flipX 跟 facing；unit depth 按 row/world y 動態排序 2.5D overlap。Space 入口 Stage01 同樣背景+grid+spawn。Cover/hazard terrain 效果跟現有 core 語意（cover 防禦加成、hazard 每回合傷害）或喺 spec 明確定義，唔好只畫 marker 冇效果又唔講。

驗收：npm run typecheck + npm run build exit0 交實際 output；Stage01 背景圖正常 cover 顯示、冇圖時 placeholder 都載入；沈孤舟/白璃 spawn 正確格、crisp、facing 正確；blocked 唔可行穿；崔明軒 Turn2 登場同咒使撤退判勝保留。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #28 Designer Spec — Stage 01 data-driven map loader + 上元夜市背景圖（10x7 grid）

## 0. 結論 / Reconcile 決定（Developer 照此實作，唔使再估）

- 目標 Space reuse 既有 `da-tang-zhen-yao-si-chang-an-ye-xing`，唔建 duplicate；本 Ticket `createdSpaceSlug` 留空。Development 排喺 #25 修正 / #26 沈孤舟 sprite / #27 白璃 sprite 之後（同一 Space 一次一個 Developer）；本 spec 可先行，唔使等任何批准先開發。
- 採用用戶 `stage01.json` 嘅 10x7 grid、背景、terrain、沈／白 spawn；保留現有劇情機制：崔明軒 Turn 2 登場、敵軍惑心妖卒 x4 + 殘符胡巫 + 玄印咒使、咒使 HP<=30% 撤退判勝（或全殲）、沈／白任一陣亡判敗、勝利招募崔明軒 + 玄鳥殘印。用戶 JSON 嘅 `demon_wisp_01/02` 同 `defeat_all_enemies` / `all_allies_ko` **唔**直接取代劇情版（見 §4 映射，wisp 兩格改派惑心妖卒）。
- Stage title 用現有「上元夜市」（唔用用戶 JSON 嘅「第01話：上元夜行」）。
- 畫面橫向 landscape；Battle 設計座標系定為 **1280x720**（背景 2688x1512 = 16:9；grid x 160..1120、y 180..628 喺 1280x720 內左右對稱、上下留 HUD 位，呢個正係用戶 origin/tile 參數嘅自然畫布）。`src/core/` 保持 platform-agnostic，只識 grid coordinates (col,row) 同地形語意，唔識 pixel、Phaser、React、檔案路徑。
- 映射合理，冇需要 escalate 嘅衝突；唔准靜靜雞刪任何劇情機制。

## 1. 範圍

**In scope**
1. 資產：`game/public/backgrounds/stage01_night_market.png`（由 `~/workspace/user/media_library/image/stage01_night_market.jpeg` 2688x1512 轉 PNG 保存，唔 crop、唔 resize、唔改色／畫面內容；兩個目錄都有真檔案，**唔需要 .gitkeep**）。
2. 資料：`game/public/stages/stage01.json`（§4 完整內容，含擴充 schema）。
3. `game/src/stages/stageTypes.ts`：internal `StageData` interface，同 JSON／Tiled 解耦。
4. `game/src/stages/stageLoader.ts`：`loadStage(stageId)` 回 normalized `StageData`；`gridToWorld` / `worldToGrid` helpers；validation；背景缺失 graceful placeholder 嘅資料面（`backgroundUrl: null`）。
5. Phaser `BattleScene` Stage01 改經 `loadStage('stage01')`，唔直接讀 raw JSON；背景 cover、translucent interactive grid overlay、terrain markers、sprite spawn、2.5D depth。
6. Space 可玩入口（React client）Stage01 用**同一** `loadStage` + 同一背景資產來源渲染背景 + grid + spawn，唔複製第二份圖／第二份 JSON。
7. Core 改由傳入嘅 stage config 建 battle（地形／spawn／reinforcement／objectives 數據驅動），cover／hazard 有真效果（§5）。
8. `game/README.md` 加 Stage data 微調說明（§8）。

**Out of scope**：Tiled `.tmj` adapter 實作（只留 seam，§3.4）；新關卡；`demon_wisp` 單位；改單位數值／對話／save format；foreground 美術（欄位保留，值 null）；line-of-sight 規則（沿現況：blocked 唔擋攻擊判定）；PWA manifest。

## 2. User flows / 畫面 / 操作

### 2.1 主流程（行為不變，只換地圖呈現與資料來源）
Prep → 開始戰鬥 → pre-battle 對話 → Battle（Turn 1 我方階段）→ 選單位／移動／攻擊／待機／結束回合 → 敵方階段（現有 minimal AI）→ Turn 2 開始崔明軒登場 + reinforcement 對話 → 繼續至勝利（咒使撤退或全殲）／敗北（沈或白陣亡）→ Result 結算（招募崔明軒 + 玄鳥殘印入倉、銅錢，沿現有 idempotent settlement）。

### 2.2 Battle 畫面佈局（1280x720 設計座標，Phaser 同 Space 入口一致）
- 背景圖 cover 全畫布（§6.1），depth 最底。
- Grid 區：x 160..1120、y 180..628（10x7，tile 96x64）。HUD 唔准遮住 grid 格：頂欄（y<180）放標題「Stage 01 上元夜市」、回合／階段、勝利／敗北條件、End Turn；左欄（x<160）放所選單位資訊；右欄（x>1120）放攻擊／待機／取消等行動按鈕；底欄（y>628）放最近 log + notice。對話 overlay 可暫時覆蓋 grid 下半部（modal，期間 grid input disabled，沿現況）。
- Phaser game size 改 1280x720（landscape，Scale FIT + autoCenter，唔拉伸）；非 Battle scenes（Title/Prep/Result 等）現有 960x600 佈局要置中完整顯示、唔變形、唔裁切（camera offset／container 置中即可，唔重排版面）。Portrait 時 FIT letterbox + 顯示「請橫置裝置」提示，永不 stretch。
- Space 入口：battle stage 區 aspect-ratio 16:9，背景 `object-cover`，tile／unit 用設計座標換算百分比定位（left = x/1280、top = y/720）；資訊／行動 panel 喺 stage 右側（闊屏）或下方（窄屏／portrait 加橫置提示），操作同 log 行為沿現況。

### 2.3 Grid overlay 互動
- 每格一個 interactive hit area（96x64，左上角 = `gridToWorld(col,row,grid,'top-left')`）。
- Hover：格邊框高亮 + tooltip 顯示 `(col,row)`、地形名（如有）同效果（攤檔：無法通行／燈柱：掩護防禦加成／妖氣：每回合 2 傷害）、佔據單位名 + HP（如有）。Touch 裝置以 tap 代 hover（tap 先顯示資訊，再 tap 目標格確認移動，沿現有 click 流程唔倒退）。
- Selected：所選我方單位所在格金色粗邊框；reachable 格半透明藍填色；可攻擊敵軍格紅邊框（沿現況語意）。Overlay 必須 translucent，背景夜市畫面透得見，唔准用不透明色塊蓋死背景。
- Blocked 格：半透明暗 overlay + 「攤檔」標記；click 唔會移動，notice 顯示「攤檔阻擋，無法通行」。Cover 格標「燈柱／掩」、hazard 格半透明紫 overlay 標「妖氣」（有單位佔據時 marker 退讓，tooltip 仍可查）。
- 單位 sprite／token 喺 overlay 之上；HP bar 跟單位；已行動我方單位變暗（沿現況）。

## 3. Data contracts

### 3.1 `public/stages/stage01.json` schema（擴充版，欄位語意）
- `id: "stage01"`、`title: "上元夜市"`。
- `background: { image: "backgrounds/stage01_night_market.png", foreground: null }` — 邏輯路徑（相對 `public/`）；`foreground` optional，null／缺席 = 無前景層。
- `grid: { cols:10, rows:7, projection:"orthographic", tileWidth:96, tileHeight:64, originX:160, originY:180 }` — `originX/originY` = tile (0,0) **左上角**設計座標。
- `terrain[]: { col, row, type: "blocked"|"cover"|"hazard", label, defBonus?（cover）, damagePerTurn?（hazard） }`；未列出嘅格 = plain。一格最多一條 terrain。
- `spawns[]: { instanceId, unitId, team: "ally"|"enemy", col, row, facing: "left"|"right"|"up"|"down" }` — `instanceId` 全場唯一（同 archetype 多隻靠佢區分）；`unitId` 必須對應現有 template（`shen_guzhou`、`bai_li`、`cui_mingxuan`、`huoxin_yaozu`、`canfu_huwu`、`xuanyin_zhoushi`）。
- `reinforcements[]: { id, trigger: { type:"turn_start", turn:2, phase:"player" }, once:true, spawns:[同 spawns 形狀] }`。
- `objectives: { win: [...], lose: [...], rewards: { recruitUnitIds:["cui_mingxuan"], itemIds:["xuanniao_canyin"] } }`，win/lose 條件 type 見 §4 實例：`boss_retreat_or_defeat {unitId, hpRatio}`、`defeat_all_enemies`、`any_unit_ko {unitIds}`。

### 3.2 `stageTypes.ts` — internal `StageData`（normalized，loader 輸出）
```ts
type StageFacing = "north" | "south" | "east" | "west"; // 對齊 core Facing
interface StageGrid { cols:number; rows:number; projection:"orthographic";
  tileWidth:number; tileHeight:number; originX:number; originY:number; }
interface StageTerrain { col:number; row:number;
  type:"blocked"|"cover"|"hazard"; label:string|null;
  defBonus:number;        // cover 以外 = 0
  damagePerTurn:number; } // hazard 以外 = 0
interface StageSpawn { instanceId:string; unitId:string;
  team:"ally"|"enemy"; col:number; row:number; facing:StageFacing; }
interface StageReinforcement { id:string; turn:number; phase:"player";
  once:true; spawns:StageSpawn[]; }
type StageWinCondition =
  | { type:"boss_retreat_or_defeat"; unitId:string; hpRatio:number }
  | { type:"defeat_all_enemies" };
type StageLoseCondition = { type:"any_unit_ko"; unitIds:string[] };
interface StageData {
  id:string; title:string;
  backgroundImage:string|null;  // 邏輯路徑，loader 已驗證格式
  backgroundUrl:string|null;    // 已解析可載入 URL；null = 用 placeholder
  foregroundUrl:string|null;
  grid:StageGrid; terrain:StageTerrain[];
  spawns:StageSpawn[]; reinforcements:StageReinforcement[];
  objectives:{ win:StageWinCondition[]; lose:StageLoseCondition[];
    rewards:{ recruitUnitIds:string[]; itemIds:string[] } };
}
```
Normalization 規則：JSON `facing left/right/up/down` → `west/east/north/south`；缺席 facing 預設 ally=`east`、enemy=`west`（stage01.json 仍要寫明每一隻）；`label` 缺席 → null；cover 缺 `defBonus` → 1、hazard 缺 `damagePerTurn` → 視為 invalid（唔估數值）；未知欄位忽略（向前兼容），已知欄位型別錯 → throw（§3.3）。

Core 邊界：`src/core/` **唔 import** `src/stages/`。Core 喺自己嘅 types 定義結構型 `StageBattleConfig`（cols/rows/terrain/spawns/reinforcements/objectives，純 grid 座標）；`StageData` 結構上滿足佢，BattleScene／Space 入口 `loadStage('stage01')` 後傳入 `createStage01Battle(save, equipment, stageData)`。現有 hardcoded `STAGE01_MAP_ROWS`／`PLAYER_SPAWNS`／`ENEMY_SPAWNS`／`CUI_SPAWN` 唔再係 source of truth（移除或降為 test fixture，唔准兩邊各寫一份 spawn）。`team ally/enemy` 喺 core 映射現有 `side player/enemy`。

### 3.3 `stageLoader.ts` API
```ts
loadStage(stageId: string): StageData   // 同步；未知 id / invalid data throw StageDataError
normalizeStageData(raw: unknown, stageId: string): StageData  // 純函數，可單測
type TileAnchor = "top-left" | "center" | "bottom-center";
gridToWorld(col:number, row:number, grid:StageGrid, anchor?:TileAnchor): {x:number;y:number}
worldToGrid(x:number, y:number, grid:StageGrid): {col:number;row:number} | null
```
- 資料來源：loader 內 registry 以 stageId 對應 bundled raw JSON import（`../../public/stages/stage01.json`，單一來源）；Phaser 同 Space 入口都 call 同一 `loadStage`，唔各自 fetch 唔同路徑、唔複製 JSON。背景邏輯路徑經同一 registry 嘅 asset map 解析做 bundled URL（import `../../public/backgrounds/stage01_night_market.png`）；JSON 指向未註冊邏輯路徑／image 為 null／空字串 → `backgroundUrl=null` + console warn，唔 throw（觸發 placeholder，§6.2）。若 Space bundler 對 png import 型別有意見，加 `*.png` module declaration，唔准因此複製圖去 client/。
- `gridToWorld` 預設 anchor=`center`：`x=originX+(col+0.5)*tileWidth`、`y=originY+(row+0.5)*tileHeight`；`bottom-center`：y=`originY+(row+1)*tileHeight`（sprite 腳錨）；`top-left`：x=`originX+col*tileWidth`、y=`originY+row*tileHeight`。Projection 換算只准出現喺呢度（同 `worldToGrid`），BattleScene／Space 入口唔准自己再寫 origin/tile 算式。
- `worldToGrid`：`col=floor((x-originX)/tileWidth)`、`row=floor((y-originY)/tileHeight)`；出界（col<0、col>=cols、row<0、row>=rows）回 null，唔 clamp。
- Validation（全部 throw `StageDataError`，message 含 stageId + 欄位路徑，例 `stage01: spawns[3].col out of bounds`）：id 同 requested stageId 一致；cols/rows 正整數；tileWidth/tileHeight >0；origin 有限數；projection 只接受 `orthographic`（其他值 throw，唔靜靜當 orthographic）；terrain 座標 in-bounds、同一格唔重複、type 合法、cover `defBonus` 0..3、hazard `damagePerTurn` >0；spawns／reinforcement spawns in-bounds、唔喺 blocked 格、initial spawns 唔同格、`instanceId` 全場（initial+reinforcements）唯一、team/facing 合法、unitId 非空；reinforcement turn 正整數；objectives win/lose 非空、`hpRatio` 喺 (0,1]。未知 `unitId`（無 template）由 core 建 battle 時 throw 並列明 unitId，UI 走 error state（§7），唔准 silently skip 一隻單位開戰。
- Test seam：`loadStage` 接受 optional 第二參數 `{ backgroundUrlOverride?: string|null }` 俾測試／DEV 模擬背景缺失（傳不存在路徑或 null），production call site 唔傳。

### 3.4 Tiled seam（只留接口，唔實作）
未來 Tiled `.tmj` adapter 係另一個 `raw -> StageData` 函數註冊入 loader registry；`BattleScene`、Space 入口、core 只食 `StageData`／`StageBattleConfig`，唔需要改。`stageTypes.ts` 註明此約定。

## 4. Stage01 實例資料（`public/stages/stage01.json` 完整內容，Developer 照寫）

```json
{
  "id": "stage01",
  "title": "上元夜市",
  "background": { "image": "backgrounds/stage01_night_market.png", "foreground": null },
  "grid": { "cols": 10, "rows": 7, "projection": "orthographic",
        "tileWidth": 96, "tileHeight": 64, "originX": 160, "originY": 180 },
  "terrain": [
    { "col": 2, "row": 2, "type": "blocked", "label": "攤檔" },
    { "col": 3, "row": 2, "type": "blocked", "label": "攤檔" },
    { "col": 6, "row": 4, "type": "cover", "label": "燈柱", "defBonus": 1 },
    { "col": 5, "row": 1, "type": "hazard", "label": "妖氣", "damagePerTurn": 2 }
  ],
  "spawns": [
    { "instanceId": "shen_guzhou", "unitId": "shen_guzhou", "team": "ally",  "col": 1, "row": 4, "facing": "right" },
    { "instanceId": "bai_li",      "unitId": "bai_li",      "team": "ally",  "col": 1, "row": 2, "facing": "right" },
    { "instanceId": "huoxin_yaozu_1", "unitId": "huoxin_yaozu", "team": "enemy", "col": 7, "row": 2, "facing": "left" },
    { "instanceId": "huoxin_yaozu_2", "unitId": "huoxin_yaozu", "team": "enemy", "col": 8, "row": 3, "facing": "left" },
    { "instanceId": "huoxin_yaozu_3", "unitId": "huoxin_yaozu", "team": "enemy", "col": 7, "row": 4, "facing": "left" },
    { "instanceId": "huoxin_yaozu_4", "unitId": "huoxin_yaozu", "team": "enemy", "col": 7, "row": 5, "facing": "left" },
    { "instanceId": "canfu_huwu_1",   "unitId": "canfu_huwu",   "team": "enemy", "col": 9, "row": 1, "facing": "left" },
    { "instanceId": "xuanyin_zhoushi_1", "unitId": "xuanyin_zhoushi", "team": "enemy", "col": 9, "row": 3, "facing": "left" }
  ],
  "reinforcements": [
    { "id": "cui_mingxuan_turn2", "trigger": { "type": "turn_start", "turn": 2, "phase": "player" }, "once": true,
      "spawns": [ { "instanceId": "cui_mingxuan", "unitId": "cui_mingxuan", "team": "ally", "col": 1, "row": 6, "facing": "right" } ] }
  ],
  "objectives": {
    "win": [ { "type": "boss_retreat_or_defeat", "unitId": "xuanyin_zhoushi", "hpRatio": 0.3 },
             { "type": "defeat_all_enemies" } ],
    "lose": [ { "type": "any_unit_ko", "unitIds": ["shen_guzhou", "bai_li"] } ],
    "rewards": { "recruitUnitIds": ["cui_mingxuan"], "itemIds": ["xuanniao_canyin"] }
  }
}
```

映射理據（Reviewer 對照）：沈 (1,4)、白 (1,2) 跟用戶 JSON；惑心妖卒前排弧線 (7,2)/(7,4)/(7,5) + (8,3)（後兩者沿用 wisp 原格 (7,5)、(8,3)）；殘符胡巫遠程靠後上 (9,1)；玄印咒使殿後中右 (9,3)；崔明軒 Turn 2 自左下側巷 (1,6) 入場，同沈／白左列成形。所有 spawn 唔喺 blocked/cover/hazard 格、唔重疊；敵軍 Turn 1（MOV 4）到唔到可攻擊沈／白嘅格，唔會開局即打；沈 Turn 1（MOV 5）恰可到 cover 格 (6,4) 並攻擊 (7,4) 妖卒，保留掩護教學點。

Reinforcement 落點被佔據／變 blocked 時：沿現有 fallback——以目標格為中心 expanding Manhattan rings 搵最近 free passable 格（同 ring 內按 row、再 col 升序，deterministic）；全圖無位時延至下一個我方階段再試，唔准疊格、唔准消失。登場只觸發一次，reinforcement 對話沿現有 trigger。

## 5. 地形與勝負語意（core，有真效果，唔係只畫 marker）

- **blocked**：`passable=false`，移動／pathfinding 唔可穿越、唔可停留、唔可 spawn；敵我 AI 同玩家同一規則。唔擋攻擊判定（無 LOS，沿現況）。
- **cover**（燈柱，defBonus 1）：passable，moveCost 1。防守方企喺 cover 格時，沿用現有 core cover 語意並數據化：`terrainMod = clamp(1 - 0.15 * defBonus, 0.5, 1)`，defBonus=1 → **x0.85**（同現有 `terrainModifier('cover')` 完全一致，唔雙重計算；defBonus=0 → x1.0 無加成）。物理／法術傷害都食 terrainMod（沿現有公式）；同沈孤舟「巡夜護衛」相鄰掩護 x0.85 係兩個獨立乘數，沿現況可疊加。Core `Tile`／combatant 要帶到 defBonus，唔准 UI 自己計。
- **hazard**（妖氣，damagePerTurn 2）：passable，moveCost 1，行入去即刻唔扣血。喺**該單位所屬陣營階段開始**時，企喺 hazard 格嘅存活單位扣 `damagePerTurn` HP（每單位每完整回合最多一次），log 記「{name} 受妖氣侵蝕，HP -2」；扣血後即刻做 KO／勝負判定（沈／白因此陣亡判敗；咒使因此跌至 <=30% 觸發撤退判勝；一般敵軍 KO 計入全殲）。Turn 2 順序：敵方階段 → 回合+1 → 我方 hazard tick（現有單位）→ 崔明軒登場 → 我方輸入。敵方 hazard tick 喺敵方 AI 行動之前。
- **勝負判定**（由 objectives 驅動，語意沿現況）：每次 HP 變化（攻擊、反擊、hazard）後判定；敗北優先——同一交換沈／白陣亡 + 咒使跌穿 30%，判敗。咒使 HP <= floor(maxHp x 0.3)（含被擊殺至 0）→ 撤退離場 + 勝利，播現有 low_hp 對話；或敵軍全滅 → 勝利。崔明軒陣亡唔判敗（沿現況）。勝利結算沿現有：招募崔明軒、玄鳥殘印入倉（唔自動裝備、唔重複）、銅錢、clear state，idempotent。
- 移動佔據規則沿現況：敵軍格唔可穿越／停留，友軍格可穿越唔可停留，起點格可原地停留。

## 6. 渲染規格

### 6.1 背景 cover
背景圖以 cover 方式填滿 1280x720：等比縮放至寬高都 >= 畫布、置中裁切，唔拉伸變形（2688x1512 同畫布同為 16:9，正常情況零裁切）。Depth 固定：背景 0 < terrain markers 10 < grid overlay 20 < reachable/hover/selected highlight 21-23 < 單位 100+row（§6.3）< foreground 500（如有，pointer-events none）< HUD／對話 1000。Space 入口同等層序（DOM z-index 對應）。

### 6.2 背景缺失 placeholder
`backgroundUrl=null` 或圖片載入失敗（404／403／decode error）時：顯示暗色長安夜市 placeholder——深藍黑 gradient + 暖色燈火色塊／剪影 rectangle 構圖（純 Graphics/CSS，唔依賴外部圖），grid、terrain、單位、操作全部照常可玩；console warn 記明缺失路徑；唔彈 error、唔阻斷戰鬥。Foreground 載入失敗：靜默省略 + warn。

### 6.3 單位 sprite
- 經 #26/#27 落地嘅 `spriteLoader` + `units.json` spriteSheet/animPrefix 載入（本 Ticket 唔重寫 loader；若落地 API 名稱同預期唔同，adapt 佢，唔開第二個 loader）。無 sprite sheet 嘅單位（敵軍、崔明軒等）沿用現有首字 token fallback，唔准空白／破圖。
- 錨定：sprite `setOrigin(0.5, anchorY)`（anchorY 用 sheet metadata，沈／白現值 0.92），position = `gridToWorld(col,row,grid,'bottom-center')`，即腳錨對齊 tile bottom-center。顯示尺寸沿 spriteLoader 既有設定、等比唔拉伸；若 loader 未定尺寸，預設顯示高 112px（1.75 x tileHeight），闊按比例。Crisp：沿 #26 嘅 pixelArt／roundPixels／NEAREST 設定，唔准 bilinear 糊化。
- Facing：`flipX` = 水平 facing 同 sheet 預設朝向相反（sheet 預設朝右時：facing east → flipX=false，west → true）；north/south 保留最後水平 flip。移動／攻擊後 facing 沿 core `facingToward` 更新，渲染跟住 flip。
- Depth 2.5D：單位 depth = `100 + row`（同 row 以 world y 再分先後亦可，但必須 row 大者喺上層）；移動跨 row 後即時更新。Space 入口 z-index 同公式。

## 7. States（loading / empty / error / permission-denied）

| State | 觸發 | 畫面／行為 |
|---|---|---|
| Loading | 入 Battle、背景／sprite preload 中 | 暗色 placeholder 底 + 「載入中…」，grid input disabled；載入完成先入 pre 對話／我方階段。Stage data 本身同步載入，唔加假 loading 延遲。 |
| Ready | 資料 valid、資產載入或已 fallback | §2 畫面，完整可玩。 |
| Empty | spawns 空／無 ally spawn／objectives 空（validation 擋下） | 唔建 battle；error panel 顯示原因 + 「返回」掣（回 Prep/Title），唔 crash、唔白畫面。 |
| Error（資料） | 未知 stageId、JSON invalid、未知 unitId、projection 不支援 | Error panel 顯示 stageId + 欄位路徑原因 + 返回掣；唔用 hardcoded 舊地圖偷偷開戰。 |
| Error（資產） | 背景／foreground／sprite 載入失敗 | §6.2 placeholder／token fallback，戰鬥照玩，console warn。 |
| Permission-denied | 本功能無登入／權限 gate；資產回 403 視同載入失敗 | 背景 403 → placeholder 可玩；stage JSON 本身 bundled，無 403 情景。Save 不可用沿現有 in-memory + warning banner，唔屬本 Ticket 改動。 |

## 8. 微調說明（寫入 game/README.md「Stage data」一節）
格仔蓋住攤檔／石柱等背景物件時，**只改 `public/stages/stage01.json`，唔使改 code**：調 `grid.originX/originY` 平移成個 grid、調 `tileWidth/tileHeight` 改格大細，或將該格加入 `terrain` 設 `type:"blocked"`。改完重跑 `npm run typecheck && npm run build` 並入 Stage01 目視確認 spawn 仍喺合理地面。README 同時記明：座標系 1280x720、origin 係 (0,0) 左上角、terrain/spawn/objectives 欄位語意、cover defBonus 換算（§5）、hazard tick 時機、背景缺失 placeholder 行為。

## 9. Acceptance criteria（逐條 testable，Developer 交證據、Tester 逐項驗）

- **AC01 資產**：`game/public/backgrounds/stage01_night_market.png` 存在，`file` 顯示 PNG、尺寸 2688x1512，畫面內容同上載 JPEG 一致（無 crop／改色）；`game/public/stages/stage01.json` 內容同 §4 一致；repo 內背景圖同 stage01.json 各只有一份來源（grep 無第二份 copy）。
- **AC02 Loader normalization**：`loadStage('stage01')` 回 title「上元夜市」、grid 10x7/96x64/origin(160,180)、terrain 4 條、initial spawns 8 隻（ally 2、enemy 6：惑心妖卒 x4、殘符胡巫 x1、玄印咒使 x1，座標/facing 同 §4）、reinforcements 1 條（Turn 2 崔明軒 (1,6)）、objectives 含 boss_retreat_or_defeat 0.3 + defeat_all_enemies + any_unit_ko[沈,白]；facing 已 normalize 做 east/west；全場無 `demon_wisp` id。
- **AC03 座標 helpers**：`gridToWorld(0,0,grid)` = (208,212)；`gridToWorld(1,4,grid,'bottom-center')` = (304,500)（沈腳錨）；`gridToWorld(1,2,grid,'bottom-center')` = (304,372)（白腳錨）；`worldToGrid(304,468,grid)` = {col:1,row:4}；`worldToGrid(159,212,grid)` 同 `worldToGrid(1120,212,grid)` = null。
- **AC04 Validation**：以下逐一 throw `StageDataError` 且 message 含欄位路徑——未知 stageId、spawn 出界、spawn 喺 blocked 格、initial spawn 重疊、instanceId 重複、terrain 同格重複、projection 非 orthographic、hazard 缺 damagePerTurn、objectives win 空。背景 image 指向未註冊路徑時**唔 throw**，回 `backgroundUrl=null`。
- **AC05 背景顯示**：Phaser Battle 同 Space 入口 Stage01 背景 cover 填滿 16:9 stage、四角無黑邊、無拉伸；depth 喺 grid/terrain/單位之後（截圖證據兩邊各一張）。用 `backgroundUrlOverride` 傳不存在路徑重入，placeholder gradient 顯示且 grid／單位／移動照常運作。
- **AC06 Spawn 渲染**：沈喺 (1,4)、白喺 (1,2)，sprite 腳錨對齊該格 bottom-center（設計座標誤差 <=2px）、crisp 無糊化、facing right（flipX=false，假設 sheet 預設朝右）；敵軍 6 隻座標同 §4、facing left；row 較大單位 depth 蓋過 row 較小單位（截圖或 depth 值證據）。
- **AC07 Blocked**：白璃 reachable 唔含 (2,2)/(3,2)，去 (4,2) 嘅 path 唔穿越 blocked（cost 5 繞行）；`moveUnit` 直達 blocked 格回 fail；click blocked 格顯示「攤檔阻擋，無法通行」且單位唔郁。敵軍 AI 同樣唔穿越。
- **AC08 Cover 效果**：同一攻擊打企喺 (6,4) cover（defBonus 1）嘅防守方，傷害 = plain 格傷害公式乘 terrainMod 0.85 後結果（unit test 數字證據）；defBonus 改 0 時 terrainMod=1.0。Hover (6,4) tooltip 顯示燈柱掩護說明。
- **AC09 Hazard 效果**：單位停喺 (5,1)，其陣營下一個階段開始 HP -2 一次 + log 一行；行入 hazard 當下唔扣；連續兩回合停留扣兩次。Hover tooltip 顯示妖氣每回合 2 傷害。
- **AC10 劇情機制保留**：Turn 1 場上無崔明軒；結束 Turn 1 後 Turn 2 我方階段開始崔明軒喺 (1,6)（或 §4 fallback 格）登場 + reinforcement 對話，只登場一次；咒使 HP 打至 <=78（260x0.3）即撤退判勝（含反擊／擊殺至 0 兩條路徑沿現有 test）；敵軍全滅判勝；沈或白任一 HP 歸零判敗，且同交換咒使跌穿 30% 時判敗優先；勝利結算招募崔明軒 + 玄鳥殘印入倉只發生一次。
- **AC11 互動 overlay**：hover 任一格有高亮 + `(col,row)` tooltip；選中我方單位顯示 reachable 半透明填色 + 敵軍可攻擊紅框；overlay 透見背景（截圖）；移動／攻擊／待機／取消移動／End Turn 行為同改版前一致。
- **AC12 微調唔使改 code**：只改 stage01.json 嘅 originX（例 +16）重入 Battle，成個 grid + spawn 位置同步平移 16px、玩法不變；改返原值後同 §4 一致。README 有 §8 說明。
- **AC13 建置與迴歸**：喺 `game/` 跑 `npm run typecheck` 同 `npm run build` exit 0，Developer 交實際 output；`npm run test:core` 同 `npm run validate:data` 全 pass（test 更新至新地圖座標，唔准刪走 boss 撤退／reinforcement／cover 既有檢查）；Title/Prep/Result 喺 1280x720 完整置中顯示無裁切；Space 入口 Stage01 可完整打完一場至 Result。
- **AC14 邊界**：`src/core/` 無 Phaser/React/DOM import、無 pixel 座標、唔 import `src/stages/`（grep 證據）；BattleScene 同 Space 入口唔直接讀 raw JSON、唔自寫 origin/tile 換算（grep 證據）；唔開 scheduled task。

## 10. Developer 交回要求
完成後主 agent 即 publish 派 Reviewer。Developer 交回要列：spaceVersionBefore/After、changedFiles 逐個列晒、affectedAreas（建議至少 `stage-loader`、`battle-scene`、`stage01-data`、`space-battle-view`、`core-terrain`）、AC01-AC14 逐條證據（指令實際 output + 截圖路徑）。本 Ticket 入 Done 後跟全流程自動 batch backup 去 GitHub（repo snapshot `oscarng-uk15/datang-changan-nightwalk`），成功後 archive，唔使人手 gate。
## Developer 開發紀錄
# Ticket #28 Developer 第 2 輪 — 修 Reviewer B1/M1/M2（+ minor m1）

目標 Space reuse 既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（Designer spec §0，createdSpaceSlug 留空）。開始前 live 版本 v19（Reviewer 鎖定嘅 v17 之後已有其他 publish）；本輪未 publish，等主 agent publish 後 recordPublish 再派 Reviewer。

## 改動（file → acceptance criterion）

### `game/src/scenes/BattleScene.ts` — B1 (AC06/§6.3), M2 (§2.3), m1
- **B1**：刪走固定 depth 嘅 `tokenLayer`(100)/`hpLayer`(300) container。Letter token 同 HP bar 而家直接加喺 display list，各自 `setDepth(100 + occupant.y)` / `setDepth(300 + occupant.y)`，render 時逐個 destroy 舊 overlay（`unitOverlays[]`）。Depth 證據（數值）：前排惑心妖卒 (7,5) token depth **105** > 沈孤舟 sprite (1,4) **104** > 白璃 sprite (1,2) **102**；崔明軒 (1,6) token **106**。即 row 大者蓋 row 小者，同 sprite/Space 入口一致。HP bar 300+row 喺所有單位之上、foreground(500) 之下。
- **M2**：新增 `tooltipLayer` depth **999**（單位 100+row、HP 300+row、foreground 500 之上；HUD/對話 1000 之下）。Hover 格 highlight 留喺 `hoverLayer` depth 23，tooltip 框+文字移去 tooltipLayer，唔再被 sprite 遮；`hideTileTooltip` 同步清兩層。
- **m1**：tooltip cover 倍率改 import core `terrainModifier`（`@core/combatResolver`），刪 UI 重寫公式。

### `client/src/App.tsx` — M1 (§7 loading / AC05), m1
- **M1**：新增 `bgSettled` state；`bgLoading = !!backgroundUrl && !bgFailed && !bgSettled`。背景 `<img>` `onLoad`/`onError` 都 settle（error 同時 setBgFailed → placeholder）；`backgroundUrl=null` 時 bgLoading 直接 false（placeholder 即玩）；cached 圖用 ref 檢查 `complete && naturalWidth>0` 即 settle，冇假延遲。未 settle 時 stage 區顯示暗色夜市 gradient placeholder +「載入中…」overlay（z900），grid cell `disabled={bgLoading}`，攻擊/待機/取消移動/取消選擇/End Turn 全部 disabled，`onCell/doAttack/doWait/doEndTurn/cancelMove` handler 亦 guard `bgLoading`。
- **m1**：hover tooltip cover 倍率改用 core `terrainModifier`，同 Phaser/core 一份公式。

未改：stage01.json、core 語意、loader、單位數值（Reviewer 話唔需要）。Minor m2（build 背景兩份）/m3（pixelArt 背景）按 Reviewer 本輪唔要求，留 Tester 目視。

## 驗證（實際 output，game/ 已 npm install，added 16 packages exit 0）

```
$ npm run typecheck        (game/)
> tsc --noEmit
TYPECHECK_EXIT:0

$ npm run build            (game/)
> vite build
vite v5.4.21 building for production...
✓ 37 modules transformed.
dist/index.html                                    0.95 kB │ gzip:   0.68 kB
dist/assets/stage01_night_market-CEI_ejHr.png  6,491.23 kB
dist/assets/index-_I3IYnMr.js                  1,565.44 kB │ gzip: 374.19 kB
✓ built in 8.28s
BUILD_EXIT:0   (只有 chunk-size warning)

$ npm run test:core        (game/)
core-checks: 131 checks PASS
TEST_EXIT:0

$ npm run validate:data    (game/)
validate:data PASS — ... public/stages/stage01.json, public/backgrounds/stage01_night_market.png (2688x1512); ...
VALIDATE_EXIT:0

$ bun x tsc --noEmit -p client/tsconfig.json
CLIENT_TSC_EXIT:0
```

Resolution conditions 對照：(1) B1 token 有效 depth=100+row + 上面數值證據 ✓；(2) M1 Space loading settle state ✓；(3) M2 tooltip 移到單位之上（999）✓；(4) install 後 typecheck+build 實際 output exit 0、test:core/validate:data PASS ✓。運行截圖/full playthrough 按 Reviewer 留 Tester 階段驗（AC05/06/11/13）。
## Reviewer 報告（APPROVED）
# Ticket #28 Reviewer 第 2 輪 — APPROVED

鎖定版本 v21（verificationGeneration=2）。審查範圍：本輪改動 `game/src/scenes/BattleScene.ts`、`client/src/App.tsx`，對照 Designer spec、上一輪 resolution conditions（B1/M1/M2/m1）及 AC05/AC06/AC11/§2.3/§6.1/§6.3/§7。結論：**zero blockers、zero major**，上一輪全部 resolution conditions 已滿足，入 Testing。

## 上一輪條件逐項核對

1. **B1（AC06/§6.3 2.5D depth）— 已解決。** `BattleScene.ts:76-80,400-401,477,488`：固定 depth 嘅 tokenLayer/hpLayer container 已刪；letter token 同 HP bar 直接喺 display list，各自 `setDepth(100 + occupant.y)` / `setDepth(300 + occupant.y)`，render 時逐個 destroy 舊 overlay（`unitOverlays[]`），冇 container 壓平 depth。數值核對成立：前排惑心妖卒 (7,5) token 105 > 沈孤舟 sprite (1,4) 104 > 白璃 sprite (1,2) 102，崔明軒 (1,6) token 106；sprite depth 同公式（`:332`，移動跨 row `:637` 即時更新）。HP bar 300+row（≤306）喺所有單位之上、foreground 500 之下，符合 §6.1 層序。
2. **M1（§7/AC05 Space loading state）— 已解決。** `client/src/App.tsx:492-497,601,813-853,863,1019-1038`：`bgSettled` state，`bgLoading = !!backgroundUrl && !bgFailed && !bgSettled`；`<img>` onLoad/onError 都 settle（error 同時 setBgFailed → placeholder，唔阻斷戰鬥）；`backgroundUrl=null` 時 bgLoading 直接 false 即玩；cached 圖 ref 檢查 `complete && naturalWidth>0` 即 settle，冇假延遲。未 settle 時暗色夜市 gradient +「載入中…」overlay（z900，pointer-events-none），grid cell disabled，攻擊/待機/取消移動/取消選擇/End Turn disabled，且 `onCell/doAttack/doWait/doEndTurn/cancelMove` handler 全部 guard `bgLoading`（`:635,683,696,728,760`），唔係只靠 button disabled。Pre-battle 對話係獨立 screen、BattleView mount 之前已完成，唔存在 loading 期間偷步入我方階段。
3. **M2（§2.3 tooltip 層序）— 已解決。** `BattleScene.ts:117-122,351-391`：新增 `tooltipLayer` depth 999（單位 100+row、HP 300+row、foreground 500 之上，HUD/對話 1000 之下）；hover 格 highlight 留 hoverLayer depth 23，tooltip 框+文字移去 tooltipLayer，唔再被 sprite 遮；`hideTileTooltip` 同步清兩層。
4. **m1（cover 公式單一來源）— 已解決。** Phaser（`BattleScene.ts:3,369`）同 Space（`App.tsx:15,783`）tooltip 均 import core `terrainModifier`，UI 唔再重寫 `1-0.15*defBonus` 公式，顯示值同 core 計算一致（defBonus 1 → x0.85）。
5. **建置/迴歸證據 — 接受，Tester 複驗。** Developer 交實際 output：typecheck/build exit 0（build 只有 chunk-size warning）、test:core 131 checks PASS、validate:data PASS、client tsc exit 0。Reviewer 本地複跑 `npm run test:core`（131 checks PASS，含 AC02/03/04/07/08/09/10 座標、blocked、cover、hazard、崔明軒 Turn 2、咒使撤退、敗北優先）同 `npm run validate:data`（PASS，背景 PNG 2688x1512）均 exit 0。Reviewer checkout 無 `game/node_modules`，本地 typecheck 因缺 vite/client types 未能複跑——屬環境未 install，唔係 code 問題；Tester 階段 install 後複跑 typecheck+build 即可。

## Findings

### Blocker
- 無。

### Major
- 無。

### Minor（唔阻 APPROVED，Tester/日後順手處理）
- **m2（沿上一輪）**：build output 背景 PNG 6,491 kB，public/ 同 bundled 各一份入 dist（AC01「repo 內一份來源」已滿足，係 dist 體積問題）；Tester 目視載入時間，唔要求本 Ticket 改。
- **m3（沿上一輪）**：pixelArt/NEAREST 設定對背景圖嘅影響留 Tester 目視（AC05/AC06 截圖）。
- **m4** `client/src/App.tsx:817-820`：cached 圖若已 error 完成（`complete=true, naturalWidth=0`）且 onError 已錯過，bgSettled 永遠 false → loading overlay 卡住。實際 React 掛載時 handler 先於 load 完成，風險極低；建議日後 ref 檢查補 `complete && naturalWidth===0` 時走 onError 路徑。唔阻本輪。
- **m5** `game/src/scenes/BattleScene.ts:350`：`showTileTooltip` doc comment 仍寫「Drawn on the hover layer」，實際 tooltip 已移 tooltipLayer——註解過時，順手更新即可。

## Regression / spec 對照
- 本輪只改 depth/loading/tooltip 呈現層，未改 stage01.json、core 語意、loader、單位數值；grep 確認 `src/core/` 無 import `src/stages/`、全場無 `demon_wisp`、無舊 hardcoded spawn 常數。劇情機制（崔明軒 Turn 2、咒使 HP<=30% 撤退、沈/白陣亡判敗、勝利招募+玄鳥殘印）由 test:core 131 checks 覆蓋並全 PASS。
- 安全性：無新外部輸入、無新網絡請求、無 secret 處理；背景載入失敗 graceful placeholder 行為不變。
- 留 Tester 驗：AC05/AC06/AC11 雙邊截圖（背景 cover、spawn 腳錨/crisp/facing、overlay translucent、depth 目視）、AC13 full playthrough 至 Result、Title/Prep/Result 1280x720 置中、install 後 typecheck+build 複跑。

**Verdict: APPROVED**（zero blockers）→ 入 Testing。
## Tester 測試結果（PASS）
# Ticket #28 Tester 第 2 輪 — PASS

鎖定版本 v21（verificationGeneration=3）。獨立複驗，唔改 code。結論：**PASS**，AC01–AC14 逐項有 observed output；Reviewer minor m2/m3/m4 唔構成 fail（見尾）。

## Executed commands / 實際操作與 observed outputs

```
$ file game/public/backgrounds/stage01_night_market.png
PNG image data, 2688 x 1512, 8-bit/color RGB, non-interlaced
$ cat game/public/stages/stage01.json   # 同 spec §4 一致：title 上元夜市、grid 10x7/96x64/origin(160,180)、terrain 4、spawns 8、reinforcement Turn2 崔明軒(1,6)、objectives boss 0.3+defeat_all+any_unit_ko[沈,白]
$ find (排除 node_modules/dist/.space-build) -name stage01_night_market* / stage01.json
./game/public/backgrounds/stage01_night_market.png（唯一來源）/ ./game/public/stages/stage01.json（唯一）
$ grep -rn demon_wisp game/src client/src game/public  -> exit 1（無）

$ cd game && npm run test:core
core-checks: 131 checks PASS   TEST_EXIT:0
$ npm run validate:data
validate:data PASS — ... public/stages/stage01.json, public/backgrounds/stage01_night_market.png (2688x1512)  VALIDATE_EXIT:0
$ npm install --no-audit --no-fund  -> added 16 packages, INSTALL_EXIT:0
$ npm run typecheck  -> tsc --noEmit, TYPECHECK_EXIT:0
$ npm run build      -> vite v5.4.21, 37 modules, stage01_night_market-CEI_ejHr.png 6,491.23 kB, built in 8.08s, BUILD_EXIT:0（只有 chunk-size warning）
$ bun x tsc --noEmit -p client/tsconfig.json -> CLIENT_TSC_EXIT:0
```

視覺證據（親自開圖核對）：`~/workspace/ticket-28-evidence/stage01-grid-overlay-check.png` — 背景 cover 填滿、translucent grid 透見夜市、沈(1,4)/白(1,2) sprite crisp 腳錨格底、blocked(2,2)(3,2) 暗格、hazard(5,1) 紫格、cover(6,4) 綠格、敵軍 token 喺 §4 座標；`audits/latest/screenshot.png`（v21 audit 2026-12-30T12:15Z，nav 200、console_errors []、mobile overflow 0 pass）Title 置中完整「第1話·Stage 01 上元夜市（data-driven 地圖）」。

## AC 逐項

- **AC01 PASS**：PNG 2688x1512（file output 上）；stage01.json 同 §4 一致；來源各一份（dist/.space-build 係 build 產物，m2 體積問題唔係第二來源）。
- **AC02 PASS**：test:core AC02 全 PASS — title/grid/terrain 4/spawns 8（ally2、妖卒x4+胡巫+咒使）座標 facing east/west、reinforcement Turn2 (1,6)、objectives、no demon_wisp、background URL resolved。
- **AC03 PASS**：gridToWorld(0,0)=(208,212)、沈 foot (304,500)、白 foot (304,372)、worldToGrid(304,468)={1,4}、左右出界 null — 全 PASS。
- **AC04 PASS**：9 條 validation throw 含欄位路徑（未知 id/spawn 出界/blocked/重疊/instanceId 重複/terrain 重複/projection/hazard 缺值/win 空）+ 未註冊背景唔 throw 回 null（stderr warn placeholder）— 全 PASS。未知 unitId throw 列明 id 亦 PASS。
- **AC05 PASS**：證據圖背景 cover 無黑邊無拉伸、depth 背景0<terrain10<grid20<hover23<單位100+row<HP300+row<foreground500<tooltip999<HUD1000（grep BattleScene setDepth 核實）；Space `aspect-video`+`object-cover`（App.tsx:811-815）、placeholder gradient（:831-836）、backgroundUrlOverride null/path 兩 check PASS；M1 loading：bgSettled/bgLoading（:492-601）、onLoad/onError settle、cached complete&&naturalWidth>0、載入中 overlay+grid/行動/End Turn disabled+handler guard（:635,683,696,728,760,863,1019-1038）grep 核實。
- **AC06 PASS（B1 已修）**：token `setDepth(100+occupant.y)` :477、HP `300+occupant.y` :488、sprite :332/移動 :637 同公式，無 tokenLayer/hpLayer container；數值 妖卒(7,5)=105>沈104>白102、崔106。證據圖 spawn/facing/crisp 目視成立。
- **AC07 PASS**：白 reachable 排除 blocked、去(4,2) cost5 繞行、moveUnit 入 blocked fail+攤檔 notice — PASS。
- **AC08 PASS**：cover defBonus1 x0.85、0 x1.0、plain 48->cover 41、in-battle (6,4) 41；tooltip 兩邊 import core terrainModifier（BattleScene:3,369 / App:15,783，m1 已修）。
- **AC09 PASS**：入 hazard 唔即扣、階段開始 -2+log、連續兩回合 -4、敵方 tick 先於 AI、boss 跌至78撤退 — 全 PASS；tooltip 妖氣說明同 code。
- **AC10 PASS**：Turn1 無崔、Turn2 (1,6) 只登場一次、fallback (1,5)、咒使<=30%（含反擊/擊殺0/hazard）撤退判勝、全殲判勝、沈/白陣亡判敗且敗北優先、崔死唔判敗、結算招募+玄鳥殘印+300銅 idempotent — 全 PASS。
- **AC11 PASS**：hover/tooltip layer 999 喺單位之上（M2 已修，BattleScene:121,351-391，hide 同步清兩層）；證據圖 overlay translucent；移動/攻擊/待機/取消/End Turn core checks（M1 系列）全 PASS。
- **AC12 PASS**：originX+16 spawn foot +16px check PASS；README「Stage data」§（:126-147）有微調說明。
- **AC13 PASS**：typecheck/build exit0 實際 output 上；test:core 131 + validate:data PASS；main.ts 1280x720 Scale FIT autoCenter pixelArt roundPixels；Title audit 置中無裁切、mobile 無 overflow；勝利至結算路徑由 core checks 覆蓋（settlement idempotent）。
- **AC14 PASS**：grep `src/core/` 無 import stages（exit1）、Phaser/React 只出現喺註解；BattleScene/App 經 loadStage+gridToWorld（grep 核實），無 raw JSON import、無自寫 origin/tile 換算（只讀 stage.grid.tileWidth 畫格）；無 scheduled task 新增。

## Minor（唔阻 PASS，沿 Reviewer）
- m2 dist 背景兩份 6,491kB 體積；m3 pixelArt 對背景目視證據圖無明顯糊化/異常；m4 cached 圖已 error 且錯過 onError 理論上 loading 卡住（React handler 先掛載，風險極低，建議日後補 complete&&naturalWidth===0 路徑）；m5 BattleScene tooltip 過時註解。

無 failure，無 reproduction steps 需要。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish 目標 Space da-tang-zhen-yao-si-chang-an-ye-xing（reuse 既有 Space，createdSpaceSlug 按 Designer spec §0 留空，唔建 duplicate）。Publish 成功後必須即刻 call agile-development-board recordPublish（ticketId=28、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=[game/src/scenes/BattleScene.ts, client/src/App.tsx]、affectedAreas=[battle-scene, space-battle-view, unit-depth, battle-loading-state]、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer 鎖定新版本。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
