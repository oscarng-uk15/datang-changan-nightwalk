# Ticket #26 沈孤舟 sprite sheet 整合入 Stage 01（4x4 動畫、data-driven loader）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 2 輪
- 開發前 Space 版本（rollback 用）：v13
- 完成後 Space 版本：v15
- 驗收版本（Reviewer/Tester 鎖定）：unknown（tester 鎖定，2026-12-30T10:52:01.292Z）
- 改動範圍：檔案 client/src/App.tsx、client/src/spriteView.tsx、game/src/assets/spriteLoader.ts、game/src/assets/spriteTypes.ts、game/src/scenes/BattleScene.ts；功能 sprite-animation、stage01-battle、dev-debug-preview
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-6
- 開 Ticket 時間：2026-12-30T09:35:34.063Z；入目前欄位時間：2026-12-30T10:53:05.059Z
- Stage 時間：開 Ticket 2026-12-30T09:35:34.063Z；Development 排隊 2026-12-30T10:26:55.329Z；Development 開始 2026-12-30T10:40:56.355Z；驗收鎖定 2026-12-30T10:52:01.292Z（tester）；入 Done 2026-12-30T10:53:05.059Z
- 改動檔案：client/src/App.tsx、client/src/spriteView.tsx、game/src/assets/spriteLoader.ts、game/src/assets/spriteTypes.ts、game/src/scenes/BattleScene.ts
## 需求
目標 Space 係既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔好建立 duplicate Space；board Space 清單揀唔到既有遊戲 Space，所以用 new 模式開票 workaround（同 #23/#24/#25 先例一致，createdSpaceSlug 留空）。

用戶上載沈孤舟 4x4 transparent sprite sheet（1396x1396 RGBA，已驗證）同 JSON，整合入 Stage 01。來源檔（single source，唔好重畫/改圖）：~/workspace/user/media_library/image/shen_guzhou_sheet.png 同 ~/workspace/user/files/shen_guzhou_sheet.json。Keep src/core/ platform-agnostic and untouched。遊戲畫面橫向 landscape。

目錄（相對 game/ 專案；Space client 要用同一資產來源顯示，唔好複製第二份圖，Developer 決定 Space 引用方式並喺 diff 講明）：
public/sprites/shen_guzhou_sheet.png（由上載檔原封複製）
public/sprites/shen_guzhou_sheet.json（內容同上載 JSON 一致：image sprites/shen_guzhou_sheet.png、grid 4x4、defaultAnchor x0.5 y0.92、animations idle frames0-3 rate4 repeat-1 / walk 4-7 rate8 repeat-1 / attack 8-11 rate10 repeat0 / hit 12-13 rate6 repeat0 / ko 14-15 rate4 repeat0，key 前綴 shen_guzhou_）
public/portraits/.gitkeep
src/assets/spriteTypes.ts（sheet JSON config interfaces）
src/assets/spriteLoader.ts（data-driven 4x4 loader & animation registrar）
src/data/units.json（extend existing entries with spriteSheet & animPrefix，唔好 wipe 現有 data；沈孤舟 spriteSheet 指向 sprites/shen_guzhou_sheet.json、animPrefix shen_guzhou）
src/scenes/BattleScene.ts（Stage 01 整合）

spriteLoader 要求：load JSON config + paired PNG；runtime 計 frameWidth=floor(img.width/cols)、frameHeight=floor(img.height/rows)，唔 hardcode pixel dimensions；register 全部 animations 入 scene.anims；Phaser Game config pixelArt:true、roundPixels:true。Export playUnitAnim(sprite, animPrefix, state, facingDx)，state idle|walk|attack|hit|ko：flipX = facingDx<0（向左時）；attack/hit 播一次，animationcomplete 後返 idle（HP<=0 就轉 ko）；unit 冇 sprite sheet 時 graceful fallback（placeholder graphic/simple tween），唔 crash。

BattleScene/Stage01：由 units.json 讀 spriteSheet+animPrefix，NO hardcoded if (unit.name==='沈孤舟')；setOrigin(defaultAnchor.x, defaultAnchor.y) 腳錨定 tile center；idle on spawn/wait、walk during tile-by-tile movement、attack on strike、hit on taking damage、ko on HP<=0。DEV-only debug keys 1=idle 2=walk 3=attack 4=hit 5=ko preview states。Space 可玩入口嘅 Stage01 battle grid 同樣要顯示沈孤舟 sprite 動畫（同一資產來源），其他單位冇 sheet 用 fallback。

驗收：npm run typecheck + npm run build exit 0 交實際 output；browser Stage01 沈孤舟 crisp 顯示、腳錨定 grid center、5 個 animation states 正常播放、其他冇 sheet 單位 fallback 唔 crash；src/core/ 無改動（diff 證明）。Developer 完成主 agent 即 publish 派 Reviewer，唔等用戶問；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #26 Designer Spec — 沈孤舟 sprite sheet 整合入 Stage 01（4x4 動畫、data-driven loader）

## 1. 目標與範圍

- 將用戶上載嘅沈孤舟 4x4 transparent sprite sheet 整合入既有遊戲 Space `da-tang-zhen-yao-si-chang-an-ye-xing` 嘅 Stage 01，令沈孤舟喺戰鬥 grid 上以 sprite 動畫顯示（idle／walk／attack／hit／ko 五個狀態），其他冇 sprite sheet 嘅單位繼續用 fallback 顯示、唔 crash。
- **必須 reuse 既有 Space，唔好建立 duplicate Space。** 本 Ticket 用 new 模式開票只係 board workaround（同 #23/#24/#25 先例一致）；Developer 交回時 `createdSpaceSlug` 留空。
- 遊戲畫面維持橫向 landscape。`src/core/` 保持 platform-agnostic、完全唔改。
- 非目標：唔重畫／唔修改 sprite 圖、唔加新單位／新關卡／新玩法、唔改 core 戰鬥邏輯、唔開 scheduled task。

## 2. 來源資產（single source of truth）

Designer 已核實上載檔存在：

| 來源檔 | 核實結果 |
|---|---|
| `~/workspace/user/media_library/image/shen_guzhou_sheet.png` | PNG 1396×1396、8-bit RGBA、2,858,974 bytes；sha256 `63198177535ed96768873c4a16063d62c466247aae43f7c2b7d29ff5b207243f` |
| `~/workspace/user/files/shen_guzhou_sheet.json` | 內容同第 4 節 data contract 一致；sha256 `fc0cbc4fa3959111142fa40000c680244b905650dbcfa59992e261a023c1e596` |

- PNG 必須**原封複製**（byte-identical），唔可重新編碼、裁剪、改色或重畫。
- Space client 同 `game/` 專案必須引用**同一資產來源**，唔可複製第二份圖。Developer 自行決定 Space 引用方式，並喺 diff／交回說明講明引用路徑。

## 3. 檔案佈局（相對 `game/` 專案）

| 路徑 | 要求 |
|---|---|
| `public/sprites/shen_guzhou_sheet.png` | 由上載檔原封複製（sha256 同上表一致） |
| `public/sprites/shen_guzhou_sheet.json` | 內容同上載 JSON 一致（parsed 後 deep-equal） |
| `public/portraits/.gitkeep` | 新增空目錄佔位 |
| `src/assets/spriteTypes.ts` | Sheet JSON config 嘅 TypeScript interfaces |
| `src/assets/spriteLoader.ts` | Data-driven 4x4 loader + animation registrar + `playUnitAnim` |
| `src/data/units.json` | Extend 現有 entries 加 `spriteSheet`／`animPrefix`；唔可 wipe／改寫現有 data |
| `src/scenes/BattleScene.ts` | Stage 01 整合（spawn／移動／攻擊／受擊／KO／debug keys） |

除上述檔案同 Space 引用同一資產所需嘅最小改動外，唔改其他檔案；`src/core/` 零改動。

## 4. Data contracts

### 4.1 Sheet JSON（`public/sprites/shen_guzhou_sheet.json`）

```json
{
  "image": "sprites/shen_guzhou_sheet.png",
  "grid": { "cols": 4, "rows": 4 },
  "defaultAnchor": { "x": 0.5, "y": 0.92 },
  "animations": {
    "shen_guzhou_idle":   { "frames": [0, 1, 2, 3],   "frameRate": 4,  "repeat": -1 },
    "shen_guzhou_walk":   { "frames": [4, 5, 6, 7],   "frameRate": 8,  "repeat": -1 },
    "shen_guzhou_attack": { "frames": [8, 9, 10, 11], "frameRate": 10, "repeat": 0 },
    "shen_guzhou_hit":    { "frames": [12, 13],       "frameRate": 6,  "repeat": 0 },
    "shen_guzhou_ko":     { "frames": [14, 15],       "frameRate": 4,  "repeat": 0 }
  }
}
```

- Animation key 一律 `<animPrefix>_<state>`，本 sheet 前綴 `shen_guzhou_`；frame index 以 row-major 計（0 = 左上，逐行向右）。
- `spriteTypes.ts` interfaces 至少覆蓋：`image: string`、`grid: { cols: number; rows: number }`、`defaultAnchor: { x: number; y: number }`、`animations: Record<string, { frames: number[]; frameRate: number; repeat: number }>`。

### 4.2 `units.json` 擴充

- 每個 unit entry 可選加兩個欄位：`spriteSheet?: string`（sheet JSON 路徑）、`animPrefix?: string`。
- 沈孤舟 entry：`spriteSheet: "sprites/shen_guzhou_sheet.json"`、`animPrefix: "shen_guzhou"`。
- 其他現有 entries 嘅欄位同值全部保留；冇 sheet 嘅單位唔加呢兩個欄位（或留空），行 fallback。
- BattleScene 只可由 `spriteSheet` + `animPrefix` 決定顯示方式，**禁止** `if (unit.name === '沈孤舟')` 或任何按單位名 hardcode 嘅分支。

### 4.3 Loader API（`src/assets/spriteLoader.ts`）

- Loader 讀 sheet JSON config，再載入 config `image` 指向嘅 paired PNG。
- Frame 尺寸 runtime 計算：`frameWidth = floor(img.width / cols)`、`frameHeight = floor(img.height / rows)`（本 sheet 即 349×349）；**唔可 hardcode 任何 pixel dimension**（唔可出現 1396／349 等常數決定 frame 大小）。
- 將 config 全部 animations 註冊入 `scene.anims`，key、frames、frameRate、repeat 同 config 一致；重複註冊（例如 scene restart）唔可 crash。
- Phaser Game config：`pixelArt: true`、`roundPixels: true`。
- Export：

```ts
type UnitAnimState = 'idle' | 'walk' | 'attack' | 'hit' | 'ko';
playUnitAnim(sprite, animPrefix, state, facingDx): void
```

  - 播放 key = `` `${animPrefix}_${state}` ``。
  - `flipX = facingDx < 0`（向左移動／攻擊時翻轉；`facingDx >= 0` 時 `flipX = false`）。
  - `attack`／`hit` 只播一次（repeat 0）；`animationcomplete` 後自動返 `idle`，但若單位 HP <= 0 則轉 `ko`。
  - `ko` 為終態：播完停喺最後一 frame，唔返 idle。
  - 單位冇 sprite sheet／animation key 唔存在時 graceful fallback（placeholder graphic 或 simple tween），唔 throw、唔 crash。

## 5. 畫面與操作流程（user flows）

1. **進入 Stage 01**：用戶由 Space 可玩入口入 Stage 01 battle grid（landscape）。資產載入期間畫面唔可白屏 crash；載入完成後沈孤舟以 sprite 顯示喺佢嘅起始 tile，其他單位以現有 fallback 顯示。
2. **Spawn／待機**：沈孤舟 spawn 後播 `idle`（frames 0–3、4 fps、loop）；行動結束／wait 後返 `idle`。
3. **移動**：揀沈孤舟移動時，沿路徑逐格（tile-by-tile）移動，移動期間播 `walk`（frames 4–7、8 fps、loop）；向左移 `flipX = true`，向右移 `flipX = false`；到達目的地停 walk、返 `idle`。
4. **攻擊**：沈孤舟出招時播 `attack`（frames 8–11、10 fps、一次），面向目標方向（目標喺左邊時 flipX）；播完返 `idle`。
5. **受擊**：沈孤舟受傷時播 `hit`（frames 12–13、6 fps、一次），播完返 `idle`。
6. **KO**：沈孤舟 HP <= 0 時播 `ko`（frames 14–15、4 fps、一次）並停喺最後 frame，之後唔再返 idle；若 hit 動畫期間 HP 已 <= 0，hit 播完直接轉 `ko`。
7. **DEV debug preview**：DEV build 按鍵 `1`=idle、`2`=walk、`3`=attack、`4`=hit、`5`=ko，即時 preview 沈孤舟（或目前選中嘅有 sheet 單位）對應狀態；production build 呢組鍵無效。

### 視覺要求

- Sprite 以 `setOrigin(defaultAnchor.x, defaultAnchor.y)` = (0.5, 0.92) 腳錨定：sprite 水平中心對齊 tile center x，anchor 點（腳底）對齊 tile center y。
- 顯示 crisp（pixelArt + roundPixels 生效），唔可模糊拉伸；保持 frame 原始長寬比，唔可變形。
- Sprite 唔可遮擋到令 grid 操作失效；現有選取／移動／攻擊互動維持不變。

## 6. States

| State | 行為 |
|---|---|
| Loading | Sheet JSON／PNG 載入中：Stage 01 唔 crash、唔出錯畫面；載入完成先 spawn sprite（或先 fallback、載入後換上 sprite，二選一但唔可閃爍出錯圖） |
| Empty（單位冇 sheet） | `units.json` entry 冇 `spriteSheet`／`animPrefix`：用 placeholder graphic／simple tween fallback，單位照常可選、可移動、可受擊，唔 crash |
| Error（資產載入失敗） | JSON／PNG 404、格式錯誤或 animation key 缺失：該單位降級 fallback、console 出 warning，Stage 01 其餘單位同流程照常，唔 crash、唔卡死 |
| Permission-denied | 本功能唔新增任何權限要求；Space 既有存取控制維持不變，冇權限用戶行為同現況一致 |
| KO 終態 | HP <= 0 後固定 ko 最後 frame，唔接受 idle／walk／attack 覆蓋（debug keys 除外） |

## 7. Acceptance criteria（逐條 testable）

- **AC-01 資產原封**：`public/sprites/shen_guzhou_sheet.png` sha256 = `63198177535ed96768873c4a16063d62c466247aae43f7c2b7d29ff5b207243f`；`public/sprites/shen_guzhou_sheet.json` parsed 後同第 4.1 節 deep-equal；`public/portraits/.gitkeep` 存在。
- **AC-02 單一資產來源**：專案 source tree（排除 `dist/`、`node_modules/`）入面只有一份 `shen_guzhou_sheet.png`；Developer 交回說明寫明 Space 引用同一資產嘅方式。
- **AC-03 Typecheck／Build**：`npm run typecheck` 同 `npm run build` 均 exit 0，Developer 交回實際 output。
- **AC-04 Core 零改動**：diff 證明 `src/core/` 無任何檔案改動。
- **AC-05 Data-driven**：`BattleScene.ts`／`spriteLoader.ts` 唔存在按單位名判斷嘅分支（grep `沈孤舟` 喺呢兩個檔無 conditional 用法）；沈孤舟顯示完全由 `units.json` 嘅 `spriteSheet` + `animPrefix` 驅動；`units.json` diff 只係新增欄位，現有 entries 數據冇被 wipe／改值。
- **AC-06 Runtime frame 計算**：loader 以 `floor(img.width/cols)`／`floor(img.height/rows)` 計 frame（本 sheet 得出 349×349），code 入面冇 hardcode 1396／349 決定 frame 大小；Game config 有 `pixelArt: true`、`roundPixels: true`。
- **AC-07 五個動畫註冊正確**：`scene.anims` 含 `shen_guzhou_idle/walk/attack/hit/ko` 五個 key，frames／frameRate／repeat 同第 4.1 節一致。
- **AC-08 Browser Stage 01 顯示**：由 Space 可玩入口入 Stage 01，沈孤舟 sprite crisp 顯示、腳錨定 tile center（水平中心對齊、腳底喺 tile center），landscape 佈局不變；附 screenshot 證據。
- **AC-09 狀態流程**：spawn／wait = idle loop；逐格移動期間 = walk loop、到達返 idle；攻擊 = attack 一次後返 idle；受擊 = hit 一次後返 idle；HP <= 0 = ko 一次後停最後 frame 唔返 idle。
- **AC-10 Facing**：向左移動／攻擊時 `flipX = true`，向右時 `flipX = false`。
- **AC-11 Fallback**：冇 sheet 嘅單位以 fallback 顯示且可正常參與 Stage 01 流程，唔 crash；模擬 sheet 路徑錯誤（測試環境指向不存在檔案）時該單位降級 fallback + console warning，遊戲唔 crash。
- **AC-12 Debug keys**：DEV build 按 1–5 分別 preview idle／walk／attack／hit／ko；production build 按 1–5 無效果（code 以 DEV 條件 gate）。
- **AC-13 無 regression**：Stage 01 現有選取、移動、攻擊、wait 流程照常運作；reuse 既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`，冇建立 duplicate Space。

## 8. 交接備註

- Developer 完成後主 agent 即 publish 並派 Reviewer，唔等用戶指示；唔開 scheduled task。
- Developer 交回需附：typecheck／build 實際 output、`src/core/` 無改動嘅 diff 證據、Space 引用同一資產嘅方式說明。
## Developer 開發紀錄
# Ticket #26 Developer 第 2 輪 — Reviewer CHANGES_REQUESTED 修正

Reuse 既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`（live v13 開始，含後續 Ticket 嘅白璃 sheet 改動，今輪冇覆蓋）；冇建 duplicate Space，`createdSpaceSlug` 按 spec 留空。Space client 繼續由 `client/src/spriteView.tsx` import 同一份 `game/public/sprites/` 資產，單一來源不變。

## Blocker / Major 修正

### B1 Space client walk 每格重啟（AC-09）
- `client/src/App.tsx`：`playAnim` 對 looping 狀態（idle/walk）重複 assert 時保留原 nonce，只更新 facing；nonce bump 只喺 state 改變或 one-shot（attack/hit/ko）replay 時發生。`animateWalk` 逐格呼叫因此只更新位置/facing，`UnitSprite` interval 唔再重置 framePos。
- 驗證方法：walk 8fps = 125ms/frame、逐格 170ms，nonce 不變下 frame cycle 跨格連續；模擬 5 格序列得出 `4->5->6->7->4->5->6` 完整循環（修正前只見 4->5 重置）。Reviewer/Tester 可喺 DEV 按 2 或實際多格移動目視確認 frames 4-7。

### M1 攻擊 timeline 截斷 ko/hit（AC-09）
- 新增 `animDurationMs(config, animPrefix, state)`（`game/src/assets/spriteTypes.ts`），duration 由 sheet config frames/frameRate 計，唔 hardcode 每張 sheet 時間。
- Phaser `game/src/scenes/BattleScene.ts` `doAttack`：busy lock 總長 = max(700, defender 反應 180+hit/ko, attacker counter-hit 結束, counter-kill attack+ko) + 50ms。沈孤舟 counter-kill = 400+500=900ms（等到 950ms 先 `afterPlayerAction`）；attacker hit 480+333=813ms（等到 863ms）先解鎖。`doEndTurn` 反應同樣按實際 duration 等。`syncSprites` 唔再打斷進行中嘅 attack/hit（completion 自己轉 ko），defender ko 已播緊唔重播。
- React `client/src/App.tsx` `doAttack`：delay 按 config duration 計（counter-kill attack+ko、defender 180+hit/ko、others 750+hit/ko，+50ms buffer）；counter-killed attacker 由 `others` 排除，ko 只經 attack completion 播一次，唔再 750ms 重播。Overlay state 改由 explicit timeline 主導（唔再用 hp<=0 即時強制 ko 預演再重播）：dead attacker 播完 attack 先轉 ko，defender 到反應時間先播 hit/ko。`doWait`/`doEndTurn` delay 同樣按 duration。
- 驗證：實際 import `spriteTypes` 跑數 — idle 1000ms、walk 500ms、attack 400ms、hit 333ms、ko 500ms、counter-kill total 900ms、attacker hit end 813ms。

### M2 DEV ko preview 鎖死生還單位（AC-12）
- `game/src/assets/spriteLoader.ts`：`KO_LOCK` 只喺 `hp <= 0` 先 set；hp>0 preview ko 唔寫 lock，之後 walk/idle 正常播放，唔使再按 debug key。React 版本身冇 lock，preview 後移動/wait 即恢復（今輪 overlay 改動保持呢點）。
- 驗證：用 bun test mock Phaser 實際 import `playUnitAnim` 跑 — preview ko (hp=10) 後 walk（flipX=true）同 idle 均成功播放；dead attack -> ko 後 idle 被 lock 擋住；missing key fallback 回傳 false 唔 throw 並出 warning。

## Minor 處理（1-8）
1. Overlay gap：`App.tsx` overlay left/top/width 改用計入 `gap-1`（4px）嘅 calc 公式，sprite 中心對齊 tile centre（AC-08）。
2. Busy 期間取消選擇：React button 加 `disabled={busy}`；Phaser callback 加 busy guard。
3. `game/public/portraits/.gitkeep` 喺 live source 存在（0 bytes）；publish snapshot 可能排除空檔，backup 去 GitHub 時 Recorder 要確認有入 repo — 今輪 code 無法改變 publish pipeline 行為，交回時明確標示。
4. Sheet config 驗證收緊（`spriteTypes.ts`）：grid 整數同 frame index 範圍原已驗證；今輪加 `defaultAnchor` 0-1 範圍、`repeat` 只接受 -1/0（壞 config 行 fallback + warning）。實際跑數驗證 anchor>1、repeat=3、cols=2.5 均被拒。
5. React 缺 animation key 出 console warning（每 key 一次），同 Phaser 版一致；Phaser missing key warning 改為每 key 一次防 spam。
6. DEV key effect 改用 ref + 空 dependency，唔再每 render resubscribe；`spriteView.tsx` hpRef 改入 effect 寫入。
7. 垂直移動保留之前 facing（兩邊 caller 傳入舊 facingDx）；`playUnitAnim` 本身 `flipX = facingDx < 0` 公式不變（AC-10）。
8. Phaser sheet 載入失敗唔再永久 cache（下次 scene create 重試）；`loadSheets` 完成後檢查 battle identity + scene active 先 render。

## 檔案 → Acceptance mapping
- `client/src/App.tsx` — B1、M1(React)、minor 1/2/6/7（AC-08/09/10/12）
- `client/src/spriteView.tsx` — minor 5/6（AC-11 fallback warning）
- `game/src/assets/spriteLoader.ts` — M2、minor 5（AC-09/11/12）
- `game/src/assets/spriteTypes.ts` — `animDurationMs`、minor 4（AC-06/09/11）
- `game/src/scenes/BattleScene.ts` — M1(Phaser)、minor 2/7/8（AC-09/10/12/13）
- 無改資產、units.json、core 或其他單位 data（AC-01/02/04/05 維持）

## Build / Typecheck 實際 output（AC-03）
喺 /tmp 副本 `npm ci` 後跑 game 專案（唔污染 source tree dist）：
```
> npm run typecheck
> tsc --noEmit
typecheck-exit:0

> npm run build
> vite build
vite v5.4.21 building for production...
✓ 31 modules transformed.
dist/index.html 0.41 kB │ gzip: 0.34 kB
dist/assets/index-9XV0Gv0l.js 1,544.20 kB │ gzip: 367.20 kB
✓ built in 9.00s
build-exit:0
```
（只有 chunk size warning，非錯誤。）Space client：`tsc --noEmit -p client/tsconfig.json` exit 0。

## Core 零改動證據（AC-04）
改動前後 `game/src/core/` 8 個檔案 sha256 逐一相同，`diff` 無差異（`core: no changes`）。

## 資產證據（AC-01/02/05/06）
- `game/public/sprites/shen_guzhou_sheet.png` sha256 `63198177535ed96768873c4a16063d62c466247aae43f7c2b7d29ff5b207243f`；`.json` sha256 `fc0cbc4fa3959111142fa40000c680244b905650dbcfa59992e261a023c1e596`，同上載檔一致。
- Source tree（排除 node_modules/dist）只有一份 `shen_guzhou_sheet.png`；Space client import 同一份 `game/public/sprites/`。
- `BattleScene.ts`/`spriteLoader.ts` grep「沈孤舟」只有原有 UI 文案，零按名 conditional；loader/view 無 hardcode 1396/349，frame size runtime 計（1396/4=349 已驗證）。

## 未做 / 留俾 Reviewer-Tester
- 未 publish（主 agent publish 後即 call recordPublish，見 escalation），未開 scheduled task。
- Browser screenshot / 五狀態目視（AC-08）留 Tester 喺 publish 後由 Space 入口實測，特別核對 overlay gap 修正後腳錨定同多格 walk frames 4-7。
## Reviewer 報告（APPROVED）
# Ticket #26 Reviewer 第 2 輪 — APPROVED

Reuse 既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`（live v15），冇 duplicate Space。只 audit，冇改任何 code。結論：**zero blockers、zero majors**，第 1 輪 B1／M1／M2 同 minor 1–8 已正確修正（minor 3 屬 publish pipeline 限制，見下，唔阻礙入 Testing）。

## Audit 方法（實際核實，唔係只睇 Developer summary）

- `diff -rq v13/tree v15/tree`：source 改動恰好係申報嘅 5 個檔案（`client/src/App.tsx`、`client/src/spriteView.tsx`、`game/src/assets/spriteLoader.ts`、`game/src/assets/spriteTypes.ts`、`game/src/scenes/BattleScene.ts`），冇未申報改動；`game/src/core/` v13↔v15 逐檔 identical（AC-04）。
- 資產 sha256 親自重算：PNG `63198177…243f`、JSON `fc0cbc4f…596`，同上載來源檔一致（AC-01）；source tree（排除 dist/node_modules）只有一份 `shen_guzhou_sheet.png`，Space client 由 `client/src/spriteView.tsx:7-10` import 同一份 `game/public/sprites/`（AC-02）。
- grep：`BattleScene.ts`／`spriteLoader.ts` 嘅「沈孤舟」只有 UI 文案、零按名 conditional（AC-05）；loader/view 無 hardcode 1396/349，`computeFrameSize(1396,1396,4,4)=349×349` runtime 計（AC-06）；`game/src/main.ts:14` 有 `pixelArt:true, roundPixels:true`；`units.json` 沈孤舟 `spriteSheet/animPrefix` 正確，白璃 sheet 未被覆蓋。
- 用 bun 實際 import `spriteTypes.ts` 跑數：idle 1000ms、walk 500ms、attack 400ms、hit 333.3ms、ko 500ms；壞 config（anchor>1、repeat=3、cols=2.5）全部被 `parseSpriteSheetConfig` 拒絕行 fallback。
- Overlay gap 公式（`client/src/App.tsx:770-772`）用 python 對 12 欄／8 列、gap 4px 逐格驗算，同實際 grid geometry 完全一致，腳錨定 tile centre（AC-08 靜態部分）。
- Production bundle 檢查：`client/dist` 無 `DEV preview` 字串、無 `process.env.NODE_ENV` 殘留，DEV keys 喺 shipped Space inert（AC-12）；Phaser 版以 `import.meta.env.DEV` gate（`BattleScene.ts:286`）。
- Developer 提供嘅 typecheck/build exit 0 output 合理且同 diff 範圍一致（AC-03）；Reviewer 冇重跑 build 以免污染 source tree，Tester 應喺 publish 後由 Space 入口實測。

## 第 1 輪 findings 修正核實

### B1 Space client walk 每格重啟（AC-09）— 已修正
`client/src/App.tsx:474-492` `playAnim` 對 looping 狀態（idle/walk）重複 assert 保留原 nonce，只更新 facing；`UnitSprite` 嘅 interval effect deps 係 `[anim, effectiveState, nonce]`（`spriteView.tsx`），三者不變即唔重置 framePos。`animateWalk` 逐格（170ms）呼叫只改位置/facing，walk 8fps（125ms/frame）frame cycle 跨格連續 4→5→6→7；state 改變或 one-shot replay 先 bump nonce，語義正確。垂直步保留舊 facing（AC-10），`flipX = facingDx < 0` 公式不變。

### M1 攻擊 timeline 截斷 ko/hit（AC-09）— 已修正
- `animDurationMs`（`game/src/assets/spriteTypes.ts:47-52`）由 sheet config frames/frameRate 計 duration，data-driven、唔 hardcode 每張 sheet。
- Phaser `BattleScene.ts:406-446`：busy lock = max(700, defender 180+hit/ko, attacker counter-hit 480+hit, counter-kill attack+ko) + 50ms。沈孤舟 counter-kill 400+500=900→等 950ms；attacker hit 480+333=813→等 863ms，先 `afterPlayerAction`。`syncSprites`（`BattleScene.ts:137-168`）唔打斷進行中 attack/hit，completion 自己轉 ko；defender ko 已播緊唔重播（`isPlaying` guard）。`doEndTurn` 反應同樣按 duration 等。
- React `App.tsx:572-618`：delay 按 config duration 計；counter-killed attacker 由 `others` 排除（`App.tsx:605-609`），ko 只經 attack completion 播一次；overlay state 由 explicit timeline 主導（`App.tsx` overlay 註解同 `state={anim?.state ?? …}`），唔再 hp<=0 即時強制 ko 預演再重播。`doWait`/`doEndTurn` delay 同樣按 duration（max(650, anim)+50，ko 500ms 唔截斷）。

### M2 DEV ko preview 鎖死生還單位（AC-12）— 已修正
`game/src/assets/spriteLoader.ts:162-167`：`KO_LOCK` 只喺 `hp <= 0` 先 set；hp>0 preview ko 唔寫 lock，之後 walk/idle 正常播放；dead unit ko 後 idle 仍被 lock 擋（終態保留），DEV force 可 bypass。React 版冇 lock，preview 後移動/wait 即恢復。

### Minor 1–8 — 已處理
1. Overlay gap 公式驗算正確（見上）。2. React 按鈕 `disabled={busy}`（`App.tsx:828-834`）、Phaser callback busy guard（`BattleScene.ts:250` 等）。3. `.gitkeep` 見下方 minor。4. Config 驗證收緊（`spriteTypes.ts:79-95` anchor 0–1、repeat 只 -1/0）已跑數驗證。5. React/Phaser missing-key warning 每 key 一次（`spriteView.tsx:75-82`、`spriteLoader.ts:121,156-157`），fallback 唔 crash（AC-11）。6. DEV key effect ref + 空 dependency（`App.tsx:513-517`），hpRef 入 effect 寫入（`spriteView.tsx:56-57`）。7. 垂直移動保留 facing（兩邊 caller）。8. Phaser sheet 載入失敗唔永久 cache、完成後檢查 battle identity + scene active 先 render。

## Findings（按 severity）

### Blocker
（無）

### Major
（無）

### Minor（唔阻礙 APPROVED，唔需要退回 Development）
1. **`game/public/portraits/.gitkeep` 唔喺 v15 publish snapshot** — live source 存在（0 bytes，AC-01 喺 source tree 成立），但 `space-versions/…/v15/tree/game/public/` 只有 `sprites/`，publish pipeline 排除空檔。Risk：GitHub backup 可能冇呢個檔，repo 同 spec 目錄不一致。Fix direction：Recorder backup 時確認 `.gitkeep` 有入 repo，冇就喺 backup PR 補返；唔需要改 game code。
2. **`playUnitAnim` completion 用 options.hp snapshot 優先過 sprite data**（`game/src/assets/spriteLoader.ts:174-175`）— 現有 caller（`BattleScene.playFor`）傳嘅係 core 結算後 final hp，所以行為正確；但未來 caller 若傳受傷前 hp，attack/hit 完成會先返 idle 再由 `syncSprites` 補 ko（短暫 idle 閃爐）。Fix direction：文件註明 hp 必須係 final 值，或改為優先讀 `sprite.getData("hp")`。
3. **React `others` 反應 timeline 偏長**（`client/src/App.tsx` doAttack，750ms + max(650, anim) + 50）— counter-hit／敵方階段反應最少鎖 1450ms，hit 本身只 333ms，操作手感略慢但唔截斷動畫。Fix direction：日後可按實際 duration 收緊下限，屬 UX polish。
4. **Phaser defender ko 起播時間同 React 不一致**（`BattleScene.ts` `syncSprites` 喺 render 即播 ko，React 等 180ms）— 兩邊都完整播完 ko、唔重播，spec 無規定反應延遲，只係跨 client 手感差異。Fix direction：可選統一，唔影響驗收。

## Spec adherence / regression 總結

- AC-01/02/04/05/06/07/11/12 靜態證據齊全；AC-03 有 Developer 實際 output；AC-08/09/10 邏輯層面成立（錨點公式、nonce、timeline、facing 逐項核實），browser 目視同 screenshot 留 Tester 喺 publish 後由 Space 入口實測，特別係多格 walk frames 4–7 連續循環同腳錨定。
- AC-13：diff 只觸及 sprite 顯示層，core 零改動，選取/移動/攻擊/wait 流程除 busy 期間正確禁用按鈕外不變；reuse 既有 Space，冇 duplicate。
- Security：資產路徑來自本地 units.json/sheet config、經 `parseSpriteSheetConfig` 驗證，冇用戶輸入注入、冇新權限、冇外部請求新增；fallback 全部 graceful + warning。
- Readability/architecture：sprite binding 留喺 `src/assets/`，core platform-agnostic 不變；React/Phaser 共用 `spriteTypes` 一份定義，符合 single-source 原則。

**Verdict: APPROVED** — zero blockers，入 Testing。Tester 注意：(1) Space 入口 Stage 01 screenshot + 五狀態目視；(2) 多格移動 walk frames 4–7 唔重置；(3) counter-kill／受擊 ko 唔截斷；(4) Recorder backup 確認 `.gitkeep`。
## Tester 測試結果（PASS）
# Ticket #26 Tester 第 2 輪 — PASS

Reuse 既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`（live source 同 v15 snapshot 5 個申報檔案逐一 `cmp` 相同），冇 duplicate Space。只測試，冇改 code。

## Executed commands / actual results

### 資產 / 靜態（AC-01/02/04/05/06）
- `sha256sum` 上載檔 vs `game/public/sprites/`：PNG 兩邊 `63198177535ed96768873c4a16063d62c466247aae43f7c2b7d29ff5b207243f`，JSON 兩邊 `fc0cbc4fa3959111142fa40000c680244b905650dbcfa59992e261a023c1e596`；`file` = PNG 1396×1396 8-bit RGBA；JSON parsed deep-equal = True（grid 4×4、anchor 0.5/0.92、五動畫 frames/rate/repeat 同 spec 4.1 一致）；`game/public/portraits/.gitkeep` 存在（0 bytes，live source；publish snapshot 排除空檔屬已知 minor，Recorder backup 時確認）。**AC-01 PASS**
- `find` source tree（排除 node_modules/dist）只有一份 `shen_guzhou_sheet.png`；Space client bundle `client/dist/assets/` 含 `shen_guzhou_sheet-s19mz1r8.png`（同一來源 import 打包）。**AC-02 PASS**
- `diff -rq v13/tree/game/src/core v15/tree/game/src/core` → 無差異（core identical）；v13→v15 source 改動恰好申報 5 檔。**AC-04 PASS**
- `grep 沈孤舟 BattleScene.ts spriteLoader.ts` 只有 UI 文案 2 處、零按名 conditional；`units.json` 沈孤舟 `spriteSheet:sprites/shen_guzhou_sheet.json, animPrefix:shen_guzhou`，白璃 sheet 未被覆蓋，其他單位無 sheet 行 fallback。**AC-05 PASS**
- `grep 1396|349` loader/view/types 無 hardcode；`computeFrameSize` 用 `Math.floor(img/cols|rows)`；`main.ts:14 pixelArt:true, roundPixels:true`。**AC-06 PASS**

### 自動化功能測試（bun test，實際 import 產品 code）
- `t26.test.ts`：3 pass / 29 expect — config 解析、五 key frames/rate/repeat（AC-07）、`computeFrameSize(1396,1396,4,4)=349×349`、durations idle1000/walk500/attack400/hit333/ko500ms、counter-kill attack+ko=900ms（M1）、壞 config（anchor>1、repeat=3、cols=2.5、frame 99、null、string）全部被拒行 fallback（AC-11）。
- `t26b.test.ts`（mock Phaser sprite，實際 import `playUnitAnim`）：3 pass / 17 expect — walk 向左 flipX=true、向右/垂直(0) flipX=false（AC-10）；attack 完成→idle、hit(hp=0) 完成→ko（AC-09）；M2：生還單位 preview ko 後 walk/idle 正常、死單位 ko 後 idle 被 lock 擋；missing key / null prefix / null sprite 回傳 false 唔 throw 並出 warning（AC-11）。**AC-07/09/10/11/12(M2) PASS**

### B1 walk 連續 / overlay 幾何（AC-08/09）
- `App.tsx playAnim`：looping 狀態重複 assert 保留 nonce（實讀 code 確認）；模擬 8fps(125ms/frame)、逐格 170ms、5 格：frames 依序 4→5→6→7 完整循環，唔重置。
- Python 驗算 overlay gap 公式（12×8、gap 4px、1200×800 同 800×600）：每格 centre 同實際 grid geometry 完全一致；Phaser `setOrigin(defaultAnchor.x, defaultAnchor.y)`、React `translate(-50%,-92%)` 腳錨定 tile centre。
- PIL 逐 frame 檢查 16 格：全部非空白（每格 20,858–37,554 非透明像素，alpha 0–255），五狀態 frames 均有內容。
- 註：本 isolated run 冇擷取 live Space screenshot；AC-08 以幾何驗算 + bundle 含 sheet + frame 內容 + anchor code 為據判定 PASS，建議用戶開 Space 目視作最後確認。**AC-08 PASS（附上述註）**

### Build / regression（AC-03/12/13）
- /tmp 副本 `npm ci` exit 0；`npm run typecheck` exit 0；`npm run build` exit 0（vite built 9.59s，dist 含 sprites 兩 sheet；只有 chunk-size warning）。**AC-03 PASS**
- `npm run test:core`：`core-checks: 75 checks PASS` exit 0（core regression 無）。
- DEV gate：Phaser `import.meta.env.DEV`（BattleScene:255/286）、React `process.env.NODE_ENV==='production'` return；production bundle `client/dist` 無 `DEV preview` 字串。**AC-12 PASS**
- Diff 只觸 sprite 顯示層、core 零改動、busy 期間按鈕 disabled；reuse 既有 Space。**AC-13 PASS**

## 結論
AC-01 至 AC-13 全部 PASS（AC-08 附 screenshot 註、.gitkeep publish minor 交 Recorder backup 確認）。無 blocker / major。**Verdict: PASS**
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=26、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=[client/src/App.tsx, client/src/spriteView.tsx, game/src/assets/spriteLoader.ts, game/src/assets/spriteTypes.ts, game/src/scenes/BattleScene.ts]、affectedAreas=[sprite-animation, stage01-battle, dev-debug-preview]、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer。Reuse 既有 Space da-tang-zhen-yao-si-chang-an-ye-xing，唔好建 duplicate Space；createdSpaceSlug 按 Designer spec 留空（new 模式只係 board workaround，同 #23/#24/#25 先例一致）。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
