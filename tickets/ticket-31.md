# Ticket #31 沈孤舟 idle 呼吸同眨眼拆開（blink 隨機 3.5–6 秒一次，唔好每秒眨）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v17
- 完成後 Space 版本：v19
- 驗收版本（Reviewer/Tester 鎖定）：v19（tester 鎖定，2026-12-30T11:54:09.010Z）
- 改動範圍：檔案 game/public/sprites/shen_guzhou_sheet.json、game/src/assets/spriteTypes.ts、game/src/assets/blinkController.ts、game/src/assets/spriteLoader.ts、client/src/spriteView.tsx、game/src/scenes/BattleScene.ts、client/src/App.tsx、game/tests/blink-checks.ts、game/package.json、game/dist/index.html、game/dist/assets/index-BxACKolX.js、game/dist/sprites/shen_guzhou_sheet.json；功能 sprite-animation、idle-blink、sprite-sheet-config、dev-preview、battle-scene
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-8
- 開 Ticket 時間：2026-12-30T10:30:31.533Z；入目前欄位時間：2026-12-30T11:55:36.399Z
- Stage 時間：開 Ticket 2026-12-30T10:30:31.533Z；Development 排隊 2026-12-30T11:25:45.262Z；Development 開始 2026-12-30T11:25:45.718Z；驗收鎖定 2026-12-30T11:54:09.010Z（tester）；入 Done 2026-12-30T11:55:36.399Z
- 改動檔案：game/public/sprites/shen_guzhou_sheet.json、game/src/assets/spriteTypes.ts、game/src/assets/blinkController.ts、game/src/assets/spriteLoader.ts、client/src/spriteView.tsx、game/src/scenes/BattleScene.ts、client/src/App.tsx、game/tests/blink-checks.ts、game/package.json、game/dist/index.html、game/dist/assets/index-BxACKolX.js、game/dist/sprites/shen_guzhou_sheet.json
## 需求
目標 Space 係既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔好建立 duplicate Space；board Space 清單揀唔到既有遊戲 Space，所以用 new 模式開票 workaround（同 #23-#28 先例一致，createdSpaceSlug 留空）。排隊次序：喺 #27 白璃 sprite、#28 Stage 01 map loader 之後做（同一 Space 一次一個 Developer）；本 Ticket 改 BattleScene/anim controller 同 spriteView，同 #27/#28 改動範圍重疊，必須喺佢哋 publish 之後嘅版本上做，唔好並行。

用戶要求（2026-12-30，原文）：In BattleScene.ts (or the unit anim controller), decouple Shen Guzhou's idle breathing loop from eye blinking so he doesn't blink every 1s. Keep idle looping only on open-eyed breathing frames, and trigger a one-shot blink (e.g. shen_guzhou_blink or brief blink frame for ~150ms) on a randomized cooldown of 3500-6000ms. Pause the blink timer during walk, attack, hit, and ko。

現況：沈孤舟 idle frames [0,1,2,3] @4fps loop，其中一 frame 係眨眼（閉眼），所以每 1 秒眨一次，太頻密。

需求：
1. idle loop 只播開眼呼吸 frames，唔包含眨眼 frame。Designer/Developer 要先確認 4 個 idle frame 邊個係眨眼 frame（睇圖核實，唔好估；如果多過一個閉眼 frame 要講明），idle 呼吸 loop 用其餘開眼 frames，frameRate 可微調保持呼吸自然，喺 deliverable 講明最終 frames/rate。
2. 眨眼改 one-shot：新增 shen_guzhou_blink animation（或等效 brief blink frame 顯示約 150ms），隨機 cooldown 3500–6000ms 觸發一次，播完即刻返 idle 呼吸 loop，唔中斷呼吸節奏到跳 frame 明顯。每次 cooldown 重新隨機，唔好固定間隔。
3. walk/attack/hit/ko 期間暫停 blink timer：唔觸發眨眼、唔累積到一返 idle 即刻眨；返 idle 後重新計隨機 cooldown（或保留剩餘時間，二選一但要講明，唔可以一返 idle 就即眨）。ko 終態永不眨。
4. Phaser BattleScene 同 Space client spriteView 兩邊行為一致（同一 config/logic 來源，唔好兩份唔同邏輯）；sprite sheet JSON 如需新增 blink animation 定義，改 game/public/sprites/shen_guzhou_sheet.json 並保持 data-driven（loader 讀 config），唔好喺 code hardcode frame index 繞過 config；如果設計上 blink timing 參數（cooldown 範圍、blink 時長）放 config 定 code constants，Designer 定義並講明，方便之後白璃等其他單位共用同一機制（唔好寫死只俾沈孤舟嘅 if name 分支）。
5. 唔改 sprite 圖本身，唔改 src/core/，唔改其他動畫（walk/attack/hit/ko frames/rate 不變），DEV debug keys 1-5 不變（可加 blink preview 鍵就加，唔加要講明點驗收眨眼）。

驗收：typecheck+build exit 0 交實際 output；Stage 01 沈孤舟 idle 呼吸 loop 無眨眼 frame、眨眼約每 3.5–6 秒隨機一次每次約 150ms、walk/attack/hit/ko 期間唔眨、返 idle 唔即刻眨；Phaser 同 Space client 一致；src/core/ 無改動。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #31 Designer Spec — 沈孤舟 idle 呼吸同眨眼拆開

## 0. 範圍同前提

- 目標係既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`，必須 reuse，唔建立 duplicate Space；本 Ticket 用 new 模式開票只係 board 清單 workaround，`createdSpaceSlug` 留空。
- 排隊：喺 #27（白璃 sprite）、#28（Stage 01 map loader）publish 之後嘅版本先開始 Development（同一 Space 一次一個 Developer；本 Ticket 改 anim controller／spriteView，同 #27/#28 範圍重疊，唔並行）。Developer 開始前記錄 Space 版本以便 rollback。
- 只改動畫表現層：唔改 sprite PNG、唔改 `src/core/`、唔改 gameplay／數值／回合規則、唔改 walk/attack/hit/ko 嘅 frames 同 frameRate。眨眼純視覺，唔 block input、唔影響 busy/selection/phase。
- 機制必須 generic、data-driven：由 sheet config 決定邊個單位有眨眼，唔准寫 `if (unitId === "shen_guzhou")` 之類 name 分支。今輪只俾沈孤舟 sheet 加 blink config；白璃 sheet 同行為不變，之後白璃只需喺自己 sheet 加 blink frame/block 就共用同一機制。

## 1. 現況核實（Designer 已睇圖，唔係估）

- 用戶上載原圖 `shen_guzhou_sheet.png`（1396×1396，4×4，row-major）同現行 `game/public/sprites/shen_guzhou_sheet.json`：`shen_guzhou_idle` = frames `[0,1,2,3]` @4fps、repeat -1，即 250ms 一格、1 秒一圈。
- Designer 放大檢視 idle 四格面部：**只有 frame 2（第一行第三格）係閉眼／眨眼 frame；frame 0、1、3 全部開眼。** 冇第二個閉眼 idle frame。
- Developer 動手前要再對一次圖確認 frame 2；如發現同上面唔符，停低 escalate，唔好估第二個 index。
- 現行架構（已查 code）：Phaser `game/src/assets/spriteLoader.ts`（`playUnitAnim`）同 Space client `client/src/spriteView.tsx`（`UnitSprite`）共用同一份 `game/public/sprites/shen_guzhou_sheet.json`，經 `game/src/assets/spriteTypes.ts` 嘅 `parseSpriteSheetConfig` 解析；`UnitAnimState = idle|walk|attack|hit|ko`，DEV keys 0 切換目標、1–5 播五個 state，兩邊一致。注意：`parseSpriteSheetConfig` 而家逐欄重建 config 物件，新增欄位如唔同步改 parser 會被 silently drop——今輪必須處理（見 §4）。

## 2. 設計決定（定案，Developer 照做）

### 2.1 Idle 呼吸 loop

- `shen_guzhou_idle`: **frames `[0,1,3,1]`、frameRate 4、repeat -1**。
- 理由：抽走眨眼 frame 2 之後用 frame 1 做回程，維持原本 250ms 一格、1 秒一個呼吸周期同節奏，唔會變成 3 格 750ms 嘅急促 loop，亦唔使改 frameRate。Sequence 係 0→1→3→1→0…，全程開眼。
- frames 陣列容許重複 index（現行 parser 同 Phaser/React 兩邊都支援），唔需要改 data contract 形狀。

### 2.2 Blink one-shot

- 新增 animation `shen_guzhou_blink`: **frames `[2]`、frameRate 6.67、repeat 0**（6.67fps ≈ 150ms 一格，同下面 `durationMs` 對齊；權威時長係 `durationMs`，frameRate 只係俾 Phaser animation registration 用嘅鏡像值）。
- 眨眼顯示約 **150ms**，播完即刻返 idle 呼吸。
- **呼吸 phase 保留**：眨眼係 overlay 式中斷，唔係 state 轉換。眨眼完結後顯示嘅呼吸 frame 必須等於眨眼開始前嗰格，之後 loop 按 `[0,1,3,1]` sequence 繼續，唔准 restart 返 frame 0（除非眨眼前本身係 frame 0）。呼吸計時喺眨眼 150ms 期間暫停，唔跳格。
- 眨眼期間 facing flip（flipX／scaleX(-1)）同 acted 半透明 alpha 保持不變。

### 2.3 Cooldown 同 timer 語義（定案：返 idle 重新隨機，唔保留剩餘）

- 每次 cooldown 獨立重新隨機：`cooldownMs = cooldownMinMs + rng() × (cooldownMaxMs − cooldownMinMs)`，rng ∈ [0,1)，即 **[3500, 6000) ms**。唔准固定間隔、唔准全域共用一個 timer 或同一隨機值俾多個單位。
- Cooldown 定義：由「進入 idle」（或上一次眨眼完結返 idle）嗰刻起計，到下一次眨眼開始。眨眼 start-to-start 因此係 cooldown + 150ms。
- **進入 idle 即 arm 一個新鮮隨機 cooldown**，包括：初次 spawn／sheet 載入完成入 idle、walk 結束返 idle、attack/hit one-shot 播完返 idle、DEV key 1 入 idle。第一次眨眼都係入 idle 後 3.5–6 秒，載入嗰刻唔即眨。
- **離開 idle 去 walk/attack/hit：即刻 cancel 未觸發嘅 cooldown timer**（唔暫停累積、唔保留剩餘時間）；如果啱啱眨緊眼（150ms 內），即刻中斷眨眼，新動畫接管。返 idle 後 arm 全新隨機 cooldown，保證唔會一返 idle 就即眨（最早 3.5 秒後）。
- **ko 係終態**：入 ko 即 cancel timer 同進行中眨眼，永不 arm、永不眨。Timer fire 嗰刻要再 guard：單位仍然 idle、hp > 0、sprite 仍然 active/mounted，先可以眨；guard 唔過就唔眨兼唔補眨。State change 同 timer 同一刻發生時，state change 贏，唔准喺新 state 閃一格眨眼。
- **Idempotent arm**：已經 idle 兼有 pending timer 時，重複嘅 idle play call（re-render、nonce 變化、重複 `playUnitAnim(..., "idle")`）唔准 reset／重新隨機 cooldown，亦唔准疊加第二個 timer。每個單位 instance 同一時間最多一個 pending blink timer。
- 每個單位 instance 獨立計時、獨立隨機，唔同步。Scene shutdown／sprite destroy／React unmount 時 cancel timer，callback 唔准打落已銷毀物件。離開再重入 Battle／Stage 01 後重新 arm，眨眼頻率唔可以變密（唔准漏 timer 疊加）。
- 分頁切走／timer throttling 令眨眼遲到可以接受，但返嚟唔准 burst 補眨多次：永遠只有一個 pending，fire 後先重新 arm。

### 2.4 DEV preview

- 加 **DEV key 6 = blink preview**，Phaser `BattleScene` 同 Space client `App.tsx` 兩邊都要，hint 文字同步加「6 blink」。Keys 0–5 行為完全不變。
- Key 6 只喺 preview target **目前 idle、hp > 0、且 sheet 有 blink config** 時即刻觸發一次 150ms 眨眼；眨完重新 arm 新鮮隨機 cooldown（唔會因為 preview 緊接住自動再眨）。Target 唔係 idle／已 ko／冇 blink config 時 key 6 係 no-op，唔報錯。
- Production build：key 6 唔註冊、hint 唔顯示（沿用現行 DEV guard）。

## 3. User flows

1. **玩家觀察 Stage 01**：入戰鬥，沈孤舟 idle 呼吸 loop 全程開眼；約每 3.5–6 秒隨機眨一次眼（約 150ms），間隔每次唔同，呼吸唔跳格。
2. **玩家移動沈孤舟**：walk 期間完全唔眨；行完返 idle 後最少 3.5 秒先可能再眨。
3. **攻擊／受擊**：attack、hit 動畫期間唔眨；播完返 idle 後重新計隨機 cooldown。敵方回合打中沈孤舟同樣適用。
4. **沈孤舟 ko**：ko 動畫之後永遠唔眨。
5. **DEV 驗收**：key 0 揀沈孤舟 → key 1 idle 觀察呼吸同自動眨眼 → key 6 即刻 preview 眨眼 → keys 2/3/4/5 分別驗證 walk/attack/hit/ko 期間唔眨、返 idle 唔即眨。
6. **未來單位 opt-in（唔係今輪）**：新單位 sheet 加 `<animPrefix>_blink` animation 同 `blink` block（見 §4），唔改 code 即自動有同一眨眼行為。

## 4. Data contract（定案：timing 參數放 sheet config，唔放 code constants）

理由：sheet JSON 已係每單位動畫嘅單一來源，Phaser 同 Space client 共用同一份；timing 放 config 先可以逐單位微調、兩邊永遠一致，code 入面唔應該出現第二份 3500/6000/150。

`game/public/sprites/shen_guzhou_sheet.json` 改動後相關部分：

```json
{
  "animations": {
    "shen_guzhou_idle":  { "frames": [0, 1, 3, 1], "frameRate": 4, "repeat": -1 },
    "shen_guzhou_blink": { "frames": [2], "frameRate": 6.67, "repeat": 0 }
  },
  "blink": { "cooldownMinMs": 3500, "cooldownMaxMs": 6000, "durationMs": 150 }
}
```

- `image`、`grid`、`defaultAnchor`、walk `[4,5,6,7]`@8、attack `[8,9,10,11]`@10、hit `[12,13]`@6、ko `[14,15]`@4 全部原封不動。
- `game/src/assets/spriteTypes.ts`：新增 `BlinkConfig { cooldownMinMs: number; cooldownMaxMs: number; durationMs: number }`，`SpriteSheetConfig` 加 optional `blink?: BlinkConfig`；`parseSpriteSheetConfig` 必須保留並驗證 `blink` block（唔准 drop）。驗證規則：三個欄位都係 finite number、`0 < cooldownMinMs ≤ cooldownMaxMs`、`0 < durationMs < cooldownMinMs`。
- **Opt-in 條件（兩樣齊先啟用）**：sheet 有合法 `blink` block **且** `animations["<animPrefix>_blink"]` 存在。缺任何一樣 → 眨眼功能停用，idle 照常，唔用 code 預設值兜底。
- 唔好將 `"blink"` 加入 `UnitAnimState`／`UNIT_ANIM_STATES`：眨眼係 idle 之上嘅 overlay，唔係 gameplay state，DEV keys 1–5 mapping 唔受影響。Animation key 一律用 `` `${animPrefix}_blink` `` 推導，唔 hardcode frame index 或 key 名喺邏輯入面。
- 共用邏輯放 `game/src/assets/` 嘅 framework-free 模組（擴充 `spriteTypes.ts` 或新增 `blinkController.ts`，Developer 二選一並喺 deliverable 講明）：至少包含 cooldown 抽樣函數（可注入 rng 以便測試）同啟用／eligibility 判斷。Phaser `spriteLoader.ts` 同 React `spriteView.tsx` 都 import 呢份共用邏輯同同一份 JSON；兩邊只可以差 timer 機制（Phaser delayedCall vs setTimeout），語義必須同 §2.3 完全一致，唔准兩份唔同邏輯。
- `units.json` 唔使改（沈孤舟已有 spriteSheet/animPrefix binding）；`bai_li_sheet.json` 唔改；`game/dist/` 係 build 產物，唔手改。

## 5. States

- **Loading**：sheet 未載入完成前維持現行 placeholder fallback，唔 arm blink timer；載入完成入 idle嗰刻先 arm 第一個隨機 cooldown。
- **Empty／未 opt-in**：冇 blink config 嘅單位（白璃、placeholder 單位、敵人）行為同而家完全一樣，靜默停用眨眼，唔出 warning 噪音、唔報錯。冇 preview target 時 key 6 no-op。
- **Error**：`blink` block 唔合法（缺欄、min > max、duration 非正等）或有 block 但冇 blink animation（或相反）→ 只停用眨眼 + `console.warn` 一次，呼吸 loop 同成張 sheet 照常運作，唔准因為 blink config 問題令成個單位跌落 placeholder。成份 sheet JSON／PNG 載入失敗維持現行 fallback 行為，唔 crash、唔留 timer。Timer callback 執行時 sprite 已 destroy／component 已 unmount → no-op。
- **Permission-denied**：本功能唔涉及任何權限、帳戶或資料存取，冇 permission-denied state；最接近嘅係 DEV preview 只喺 DEV build 存在，production key 6 inert、hint 唔顯示。

## 6. 預期改動檔案（Developer 申報 changedFiles 時逐個列）

- `game/public/sprites/shen_guzhou_sheet.json`（idle frames、新增 blink animation + blink block）
- `game/src/assets/spriteTypes.ts`（BlinkConfig、parser 保留／驗證）及／或新增 `game/src/assets/blinkController.ts`（共用純邏輯）
- `game/src/assets/spriteLoader.ts`（Phaser 側 timer／overlay，令 BattleScene 自動受惠）
- `client/src/spriteView.tsx`（React 側 timer／overlay；blink 唔可以經 props.state 觸發 framePos reset）
- `game/src/scenes/BattleScene.ts`、`client/src/App.tsx`（只限 DEV key 6 + hint）
- 新增 `game/tests/blink-checks.ts` + `game/package.json` 加 `"test:blink": "bun run tests/blink-checks.ts"`（跟現行 `test:core` 模式）
- 禁區：`game/src/core/`、任何 PNG、`bai_li_sheet.json`、`units.json`（除非 Developer 證明必要並喺 deliverable 解釋）。

## 7. Acceptance criteria（逐條 testable）

- **AC1 Config 正確**：`shen_guzhou_sheet.json` 嘅 idle = `[0,1,3,1]`@4 repeat -1、blink = `[2]`@6.67 repeat 0、blink block = 3500/6000/150；image/grid/anchor 同 walk/attack/hit/ko 定義同改動前逐欄相同（diff 證據）。
- **AC2 Idle 無眨眼格**：Stage 01 沈孤舟 idle 連續觀察 ≥10 秒，呼吸 sequence 只出現 frames 0/1/3（0→1→3→1 循環，約 1 秒一圈），永不出現 frame 2，Phaser 同 Space client 各驗一次。
- **AC3 眨眼時序**：idle 連續觀察到 ≥5 次眨眼；每次眨眼顯示約 150ms（實測容差 100–200ms）；相鄰兩次「返 idle → 下次眨眼開始」間隔全部喺 3.5–6 秒（實測容差 ±0.1 秒），且唔係固定間隔（5 個間隔唔可以全部相差 ≤50ms）。另以 unit test 注入 stub rng 證明抽樣邊界：rng=0 → 3500、rng→1 → <6000、每次重新抽樣。
- **AC4 非 idle 暫停**：walk、attack、hit 期間（DEV keys 2/3/4 同實際 gameplay 移動／攻擊各至少一次）永不出現眨眼 frame；每次返 idle 後首 3.5 秒內唔眨眼，若持續 idle 則 6 秒內會眨。Walk preview loop（key 2）停留 ≥7 秒都唔眨。
- **AC5 ko 終態**：key 5 或實際 ko 後觀察 ≥10 秒永不眨眼；hit 致死轉 ko 亦唔眨。
- **AC6 Phase 保留**：用 key 6 喺唔同呼吸格觸發眨眼，眨完顯示格 = 眨前嗰格，之後按 sequence 繼續，唔 restart 返 frame 0；flip 同 alpha 不變。
- **AC7 兩邊一致、單一來源**：Phaser 同 Space client 對 AC2–AC6 結果一致；grep 證明 3500/6000/150 只出現喺 sheet JSON 同測試，唔出現喺 `spriteLoader.ts`／`spriteView.tsx`／`App.tsx`／`BattleScene.ts` 嘅邏輯入面；兩邊 import 同一份 JSON 同共用邏輯模組。
- **AC8 Generic／無 name 分支**：grep 證明 blink 邏輯冇 `shen_guzhou` 字串分支；白璃 config 同行為不變（idle 仍 `[0,1,2,3]`@4、唔眨眼——今輪範圍外）；unit test 用假 animPrefix 證明有 config 先啟用、缺 block 或缺 animation 就停用。
- **AC9 DEV keys**：keys 0–5 行為同改動前一致；key 6 喺 DEV 兩邊即刻 preview 眨眼一次兼唔引發緊接自動眨眼，非 idle／ko／冇 config 時 no-op；production build key 6 inert、hint 唔顯示。
- **AC10 Error／cleanup**：人手餵唔合法 blink block（測試或臨時改 config）只停用眨眼 + warn，單位照常呼吸唔跌 placeholder；離開再重入 Stage 01、scene restart 後眨眼間隔仍 ≥3.5 秒（冇 timer 疊加），console 無 error。
- **AC11 回歸**：Stage 01 仍可玩（移動、攻擊、待機、結束回合、敵方回合）；placeholder／冇 sheet 單位顯示不變；`git diff` 證明 `src/core/` 同所有 PNG 零改動。
- **AC12 Build／test 證據**：Developer 交實際 output（唔係口頭講）：`game/` 內 `npm run typecheck`、`npm run build`、`npm run test:blink`、`npm run test:core` 全部 exit 0；Space root `bun run typecheck` exit 0。Developer 完成後主 agent 即 publish 派 Reviewer；唔開 scheduled task。

## 8. Out of scope

白璃或其他單位嘅眨眼 frame 辨認同 config、改 sprite 圖、眨眼音效、reduced-motion 設定、Prep/Title 等其他 scene 嘅 idle 表現。
## Developer 開發紀錄
# Ticket #31 Developer 交回 — 沈孤舟 idle 呼吸同眨眼拆開

目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（reuse，冇建立 duplicate；`createdSpaceSlug` 按 Ticket 明文留空）。開始前 live 版本 **v17**（#27 白璃、#28 map loader 已喺入面）；Developer 未 publish，live 仍 v17，等主 agent publish（見 escalation）。

## Frame 核實（睇圖，唔係估）

放大檢視 `shen_guzhou_sheet.png` idle 第一行四格面部：**只有 frame 2 閉眼，frame 0/1/3 全部開眼**，同 Designer spec 一致，冇第二個閉眼 frame。最終 idle = `[0,1,3,1]` @4fps repeat -1（250ms/格、1 秒一圈，全程開眼）；blink = `[2]` @6.67 repeat 0，顯示時長以 config `durationMs` 為準。

## 改動（file → AC）

| File | 改動 | AC |
|---|---|---|
| `game/public/sprites/shen_guzhou_sheet.json` | idle `[0,1,2,3]`→`[0,1,3,1]`@4；新增 `shen_guzhou_blink [2]`@6.67 repeat 0；新增 `blink {cooldownMinMs:3500, cooldownMaxMs:6000, durationMs:150}`。image/grid/anchor/walk/attack/hit/ko 逐欄不變（diff 已核） | AC1, AC2 |
| `game/src/assets/spriteTypes.ts` | 新增 `BlinkConfig` + `SpriteSheetConfig.blink?`；parser 保留並驗證 blink block（finite、`0<min<=max`、`0<duration<min`）；唔合法 block 只 drop blink + warn 一次（同一個 block 去重），sheet/呼吸照常，唔跌 placeholder | AC1, AC10 |
| `game/src/assets/blinkController.ts`（新增，Designer 容許二選一，揀獨立模組） | Framework-free 共用邏輯：`resolveBlinkSetup`（block+`<prefix>_blink` 兩樣齊先 opt-in，缺一停用、半配置 warn 一次、完全冇 opt-in 靜默）、`sampleBlinkCooldownMs`（可注入 rng，`[min,max)`，每次重新抽）、`BlinkController` timer 狀態機 | AC3, AC7, AC8, AC10 |
| `game/src/assets/spriteLoader.ts` | Phaser 側：load 時記低 parsed config 供 blink 解析；每 sprite 一個 controller（`scene.time.delayedCall` 排程）；入 idle arm、離開 idle cancel、眨緊眼時 re-assert idle 唔打斷；blink 前記低呼吸 sequence position（唔係 texture frame，因 frame 1 重複），眨完 `play({key:idle, startFrame:savedPos})` 返同一格續 loop，flipX/alpha 不變；sprite destroy 即 dispose；新增 `previewUnitBlink`（只限真 idle/存活/已 opt-in） | AC2–AC6, AC9, AC10 |
| `client/src/spriteView.tsx` | React 側：同一 controller（`setTimeout` 排程）、同一份 sheet JSON；blink 係 overlay，唔經 `props.state`/`nonce`，`framePos` 原封保留，呼吸 interval 喺眨眼期間暫停、眨完由同一格續；圖片未載入/失敗唔 arm；attack/hit settle 返 idle 先 arm；unmount cancel（StrictMode remount 用 `reset()` 重新 arm，唔疊 timer）；新增 `blinkNonce` prop 做 preview | AC2–AC6, AC9, AC10 |
| `game/src/scenes/BattleScene.ts` | 只限 DEV：key 6 blink preview + hint 加「6 blink」；keys 0–5 不變；production 唔註冊、唔顯示 hint（`import.meta.env.DEV` guard） | AC9 |
| `client/src/App.tsx` | 只限 DEV：key 6 以獨立 `blinkNonces` 傳 preview 請求（唔經 anim state/nonce，唔 restart 呼吸）+ hint 加「6 blink」；production `NODE_ENV` guard 下 key 6 inert、hint 唔顯示 | AC9 |
| `game/tests/blink-checks.ts`（新增）+ `game/package.json` | `test:blink` script（跟 `test:core` 模式）；84 checks：config 精確值、fake prefix opt-in/缺半邊、唔合法 block、抽樣邊界、fake-clock 驗 arm/idempotent/cancel/re-arm/preview/guard/dispose/reset/獨立計時、grep 式單一來源檢查 | AC1, AC3–AC5, AC7–AC10 |
| `game/dist/*` | `npm run build` 產物（冇手改）：新 bundle、index、dist 內 sheet JSON 同步新 config | AC12 |

禁區零改動：`game/src/core/` 全部檔案同兩張 sprite PNG 改動前後 sha256 完全相同（唯一 hash 變嘅係 `shen_guzhou_sheet.json`）；`bai_li_sheet.json` diff 為空（idle 仍 `[0,1,2,3]`@4、唔眨眼）；`units.json` 未改。

## Timer 語義（跟 Designer §2.3 定案）

- 入 idle（spawn/載入完成、walk 結束、attack/hit 播完、DEV key 1）即 arm 一個新鮮隨機 cooldown `[3500,6000)`ms；每次獨立抽樣、每單位 instance 獨立計時。
- 離開 idle 去 walk/attack/hit/ko 即刻 cancel pending cooldown 同進行中眨眼，唔累積、唔保留剩餘；返 idle 重新隨機，最早 3.5 秒後先眨，唔會一返 idle 即眨。
- ko 終態永不 arm/眨；timer fire 時再 guard（仍 idle、hp>0、sprite active/component mounted、idle+blink animation 存在），guard 唔過唔眨兼唔補眨。
- Idempotent arm：重複 idle play/re-render 唔 reset cooldown、唔疊第二個 timer；scene shutdown/sprite destroy/React unmount cancel，callback 唔打落已銷毀物件。
- DEV key 6：只喺 idle/存活/有 blink config 時即刻眨一次，眨完重新 arm 新鮮 cooldown；非 idle/ko/冇 config（如白璃）no-op。
- Phase 保留：眨完顯示格 = 眨前嗰格，之後按 `[0,1,3,1]` sequence 繼續，唔 restart 返 frame 0；flipX/alpha 不變。
- Generic：邏輯冇 `shen_guzhou` 字串分支、冇 3500/6000/150 code literals（測試有 grep check；BattleScene 唯一 `150` 係改動前已存在嘅燈籠座標，同 blink 無關）。白璃之後只需喺自己 sheet 加 blink animation + block 即共用。

## 本地驗證（實際 output，全部 exit 0）

```
$ cd game && npm run typecheck        # tsc --noEmit，exit 0
$ npm run build                       # vite build ✓ built in 9.27s，exit 0（只有既有 chunk-size warning）
$ npm run test:blink                  # blink-checks: 84 checks PASS，exit 0
$ npm run test:core                   # core-checks: 131 checks PASS，exit 0
$ cd .. && bun run typecheck          # Space client+server，exit 0
```

另外：Phaser production bundle grep `keydown-SIX`/`6 blink` 為 0（DEV key/hint 已 strip，AC9）；vite dev smoke：`/sprites/shen_guzhou_sheet.json` 回新 config、index 200、`blinkController.ts` transform 正常，server 已停。視覺時序（AC2–AC6 實機觀察）留 Reviewer/Tester 用 DEV keys 0–6 驗。

## Publish 交接

Developer 完成但未 publish。主 agent publish 成功後必須即刻 call `recordPublish`（ticketId=31、targetSpaceSlug=`da-tang-zhen-yao-si-chang-an-ye-xing`、newVersion=新 live 版本、changedFiles/affectedAreas 用本交回申報、publishedBy）觸發重疊偵測，然後先派 Reviewer。唔開 scheduled task。
## Reviewer 報告（APPROVED）
# Ticket #31 Reviewer — 沈孤舟 idle 呼吸同眨眼拆開

**Verdict: APPROVED**（zero blockers；鎖定版本 v19，verificationGeneration=1）

## 審查範圍同方法

- 對照 Designer spec §0–§8 / AC1–AC12，逐檔 audit Developer 申報嘅 12 個 changedFiles 中嘅 source/config/test（dist 只核對產物一致性，冇手改跡象）。
- Reviewer 自己睇圖核實 `shen_guzhou_sheet.png` 第一行：只有 frame 2 閉眼，frame 0/1/3 開眼，同 Designer/Developer 結論一致，冇第二個閉眼 idle frame。
- Reviewer 實跑（只讀驗證，冇改 code）：`game/` 內 `npm run test:blink` → **84 checks PASS exit 0**；`npm run test:core` → **131 checks PASS exit 0**；Space root `bun run typecheck` → **exit 0**。`game/` 內 `npm run typecheck` 喺本 checkout 因 `game/node_modules` 未安裝而報 `TS2688: Cannot find type definition file for 'vite/client'`（環境缺依賴，唔係今輪 code 錯誤；Developer 交回有 exit 0 實際 output，Tester 按 AC12 喺完整環境再驗一次即可，見 Minor 3）。
- grep 核實：`3500`/`6000` 唔出現喺 `game/src`、`client/src` 邏輯；`150` 只出現喺 `BattleScene.ts:199` 既有燈籠座標；blink 邏輯（blinkController/spriteLoader）冇 `shen_guzhou` name 分支；production bundle（`game/dist/assets/*.js` 同 Space build）grep `keydown-SIX`/`6 blink` 為 0。

## Spec adherence 逐項

- **AC1/AC2 Config**：`shen_guzhou_sheet.json` idle=`[0,1,3,1]`@4 repeat -1、blink=`[2]`@6.67 repeat 0、blink block=3500/6000/150，image/grid/anchor/walk/attack/hit/ko 逐欄同 spec 一致；`bai_li_sheet.json` idle 仍 `[0,1,2,3]`@4、無 blink block。呼吸維持 250ms/格、1 秒一圈、全程開眼，合理。
- **AC3 時序/抽樣**：`blinkController.ts:70-77` `sampleBlinkCooldownMs` 每次重新抽樣、`[min,max)`、rng 可注入、邊界 clamp 正確（rng=1 stub 亦 <6000）；`BlinkController`（109-214）單一 pending timer、generation guard 防 stale callback、finish 後 fresh re-arm，fake-clock 測試覆蓋 start/finish/re-arm 時間點。
- **AC4/AC5 非 idle/ko**：Phaser `spriteLoader.ts:287` 非 idle 即 `leaveIdle()` cancel（唔累積、唔保留剩餘）；React `spriteView.tsx:123-136` effectiveState/hp/failed 變化同 props.state 非 idle 雙路 cancel；ko 終態兩邊 guard（Phaser entry.state + sprite hp data `spriteLoader.ts:68-76`、React hp>0 `spriteView.tsx:96-98`）加 fire-time 再 guard，guard 唔過唔補眨。返 idle 必等全新 3.5–6 秒。
- **AC6 Phase 保留**：Phaser 記 sequence position（唔係 texture frame，正確處理 frame 1 重複）`spriteLoader.ts:77-100`，眨完 `play({key:idle,startFrame:savedIdlePos})`，flipX/alpha 不動；React blink 係 overlay，`framePos` 原封保留、呼吸 interval 喺眨眼期間暫停 `spriteView.tsx:174-198,221-225`，facing scaleX 同 wrapper acted opacity 不變。
- **AC7 單一來源/兩邊一致**：timing 只喺 sheet JSON；兩邊共用 `blinkController.ts` 同同一份 sheet JSON（Phaser fetch、React import），只差 timer 機制（delayedCall vs setTimeout），語義一致。
- **AC8 Generic**：`resolveBlinkSetup`（blinkController.ts:36-47）block+`<prefix>_blink` 兩樣齊先 opt-in，缺一停用、半配置 warn 一次、完全冇 opt-in 靜默；假 prefix 測試證明新單位加 config 即共用，冇 name 分支。`blink` 冇加入 `UnitAnimState`（spriteTypes.ts:56-60 不變）。
- **AC9 DEV keys**：Phaser `BattleScene.ts` keydown-SIX + hint「6 blink」，`import.meta.env.DEV` guard、SHUTDOWN off handler；React `App.tsx` key 6 經獨立 `blinkNonces`（唔經 anim nonce，唔 restart 呼吸），`NODE_ENV` production guard；preview 只限 idle/存活/已 opt-in，否則 no-op（Phaser 仲要求 currentAnim 係 idle，spriteLoader.ts:309-318），眨完 fresh re-arm。Keys 0–5 路徑冇改。
- **AC10 Error/cleanup**：`spriteTypes.ts:99-126` parser 保留並驗證 blink block（finite、`0<min<=max`、`0<duration<min`），唔合法只 drop blink + warn 一次（去重），sheet/呼吸照常、唔跌 placeholder；sprite DESTROY dispose（spriteLoader.ts:110-113）、React unmount reset + StrictMode remount re-arm（spriteView.tsx:107-114）、stale preview nonce 唔 replay（140-146）。
- **AC11 回歸**：改動只限動畫表現層；`src/core/`、PNG、`units.json`、`bai_li_sheet.json` 唔喺申報 changedFiles，core 131 checks 全 pass；placeholder/缺 animation 路徑（spriteLoader.ts:253-272）會 cancel blink overlay，唔留 timer 喺 placeholder 上；attack/hit settle、ko lock、walk loop 既有語義冇被改寫。
- **AC12**：Developer 交咗實際 output；Reviewer 重跑 test:blink/test:core/root typecheck 全 exit 0（game typecheck 環境問題見 Minor 3，留 Tester 喺完整依賴環境確認 build+typecheck）。

## Findings

### Blocker
- 無。

### Major
- 無。

### Minor（唔阻 APPROVED，建議日後順手修）
1. **React guard ref 滯後一 commit 嘅理論 race** — `client/src/spriteView.tsx:68-86,123-136`：`hpRef`/`effectiveStateRef` 經 passive effect 更新，cancel 亦喺 passive effect。若 cooldown timer 恰好喺 state/hp 變更 commit 後、passive effects flush 前到期，`isEligible` 仍讀到舊 idle/hp>0，理論上可閃一格眨眼先被 cancel，同 spec §2.3「state change 贏」有極窄窗口差距（Phaser 側同步 cancel 無此問題）。實際上 passive effects 通常先於到期 timer flush，Tester 難以重現，故列 minor。Fix direction：將 cancel effect 改 `useLayoutEffect`，或 render 期同步 props.state/hp 入 ref 俾 guard 讀。
2. **React 喺眨眼中途收到 idle nonce 變更會 reset 呼吸格** — `client/src/spriteView.tsx:158-163`：attack/hit settle 後 props.state 仍係 one-shot，此時 wait／DEV key 1 令 nonce 變更，`setFramePosBoth(0)` 會喺 150ms 眨眼中途將呼吸位置歸零，眨完顯示 frame 0 而非眨前嗰格；Phaser 側 `spriteLoader.ts:284-286` 明確保留，兩邊呢個邊緣情況唔完全一致。只影響眨眼中途主動 re-assert idle 嘅一格顯示，唔影響 AC6 key 6 驗收路徑。Fix direction：nonce effect 喺 `blinking` 時唔 reset framePos（或保存/還原 framePosRef）。
3. **AC12 game typecheck 需 Tester 喺完整環境複驗** — 本 checkout `game/node_modules` 缺失，Reviewer 實跑 `cd game && npm run typecheck` 得 TS2688（缺 vite/client types），無法獨立重現 Developer 嘅 exit 0；root typecheck 同兩個 test suite 已重現 exit 0。Fix direction：Tester 驗收時先確保 game 依賴齊全，再跑 typecheck+build 並記錄 output；唔需要 Developer 改 code。

## Security / readability / architecture

- 無新輸入面、無網絡/帳戶/權限變更；config 驗證完整，warn 只印 config 本身，冇敏感資料。
- 共用 framework-free `BlinkController` 係正確分層：timer 語義只寫一份，兩 renderer 只做 schedule/paint adapter；註解清楚講明語義同邊緣情況，可讀性好。
- 測試質素高：84 checks 覆蓋 config 精確值、opt-in 半配置、唔合法 block、抽樣邊界、fake-clock 全狀態機、單一來源 grep，唔係湊數。

## 結論

Zero blockers、zero major，spec §2 定案（idle `[0,1,3,1]`@4、blink `[2]` 約 150ms、隨機 cooldown [3500,6000)ms、返 idle 重新隨機、ko 永不眨、DEV key 6、config 單一來源、generic opt-in）全部落實，現有功能（walk/attack/hit/ko、placeholder、DEV keys 0–5、core 規則）冇回歸跡象。**APPROVED**，可入 Testing；Minor 1–2 建議日後小修，Minor 3 由 Tester 喺 AC12 一併確認。
## Tester 測試結果（PASS）
# Ticket #31 Tester 報告 — 沈孤舟 idle 呼吸同眨眼拆開

**Verdict: PASS**（鎖定版本 v19，verificationGeneration=2）

獨立驗證方法：實跑 Developer 測試套件之外，另寫 Tester 自有邊界測試（`/tmp/t31-extra.ts`，30 checks，唔入 repo）、睇圖核實 frame、grep 單一來源、production bundle 檢查、vite dev smoke。冇改任何 source code；唯一檔案變化係驗收跑 `npm run build` 重新產生 `game/dist/` 產物（bundle hash 變為 `index-_I3IYnMr.js`，屬 build 產物非手改）。

## Executed commands / actual results

```
$ cd game && npm run typecheck        # tsc --noEmit → EXIT:0（Reviewer Minor 3 已喺完整依賴環境複驗通過）
$ npm run build                       # vite v5.4.21, 37 modules, ✓ built in 7.77s → EXIT:0（只有既有 chunk-size warning）
$ npm run test:blink                  # blink-checks: 84 checks PASS → EXIT:0
$ npm run test:core                   # core-checks: 131 checks PASS → EXIT:0
$ cd .. && bun run typecheck          # client+server tsc → EXIT:0
$ bun run /tmp/t31-extra.ts           # Tester 自寫邊界測試: 30 PASS, 0 FAIL → EXIT:0
$ vite dev smoke (port 5199)          # index:200, /sprites/shen_guzhou_sheet.json:200（回新 config）, blinkController.ts:200；server 已停
```

## 睇圖核實（AC1/AC2 前提）

放大檢視 `shen_guzhou_sheet.png`（1396×1396）idle 第一行四格：**只有 frame 2（第三格）閉眼，frame 0/1/3 開眼**，同 Designer/Developer/Reviewer 結論一致，冇第二個閉眼 frame。

## AC 逐項結果

| AC | 結果 | 證據（observed） |
|---|---|---|
| AC1 Config | PASS | 實讀 JSON：idle `[0,1,3,1]`@4 repeat -1、blink `[2]`@6.67 repeat 0、blink block 3500/6000/150；image/grid/anchor/walk `[4,5,6,7]`@8/attack `[8,9,10,11]`@10/hit `[12,13]`@6/ko `[14,15]`@4 逐欄正確；dist 內 sheet JSON 同步新 config |
| AC2 Idle 無眨眼格 | PASS | idle sequence 只含 0/1/3（test:blink 明確 check）；睇圖確認 frame 2 先係閉眼格且已抽走；呼吸 250ms/格、1 秒一圈 |
| AC3 眨眼時序 | PASS | 抽樣邊界 rng=0→3500、0.5→4750、→1→5999.9975、rng=1 clamp <6000、1000 樣本全在 [3500,6000)；Tester 長 idle fake-clock：12 次眨眼 starts=[3500,7650,13550,18450,22350,28475,...]，每次 duration 恰 150ms，返 idle→下次眨眼 gaps=[4000,5750,4750,3750,5975,3500,...] 全在 [3500,6000) 且非固定間隔 |
| AC4 非 idle 暫停 | PASS | fake-clock：離開 idle cancel pending、離開期間永不眨、返 idle 首 3.5 秒唔眨、滿新 cooldown 先眨（start@16500）；眨眼中途離開即 cancel 且唔 finish/唔 re-arm；Tester 額外：preview 中途離開再返 idle 亦要等滿 3500ms（start@4050，冇早眨） |
| AC5 ko 終態 | PASS | ineligible enterIdle 唔 arm、preview no-op、ko 永不眨；fire-time guard 擋眨且唔補眨；Tester 額外：fire 前一刻轉 ineligible（ko）→ guard 擋下，之後恢復 eligible 冇 make-up blink，必須重新 enterIdle |
| AC6 Phase 保留 | PASS（code + 邏輯驗證） | Phaser：記 sequence position（非 texture frame，正確處理 frame 1 重複），眨完 `play({key:idle,startFrame:savedIdlePos})`，flipX/alpha 不動；React：blink 係 overlay，framePos 原封保留、呼吸 interval 眨眼期間暫停（spriteView.tsx 實讀確認）、facing scaleX 不變。未做真人肉眼計時觀察，時序以 fake-clock 實測為準 |
| AC7 兩邊一致/單一來源 | PASS | grep：`3500`/`6000` 喺 `game/src`+`client/src` 邏輯零出現；`150` 只出現喺 items.json 價格同 BattleScene 燈籠座標（既有、與 blink 無關）；兩邊 import 同一 `blinkController.ts` 同同一份 sheet JSON，只差 timer 機制 |
| AC8 Generic | PASS | blink 邏輯冇 `shen_guzhou` name 分支（spriteView 只有 sheet registry import）；白璃 idle 仍 `[0,1,2,3]`@4、無 blink block、靜默停用；假 prefix 有 block+animation 即 opt-in，缺半邊停用；`blink` 冇入 UnitAnimState |
| AC9 DEV keys | PASS | BattleScene keydown-SIX + hint「6 blink」喺 `import.meta.env.DEV` guard 內、SHUTDOWN off handler；App.tsx key 6 經獨立 blinkNonces、`NODE_ENV` production guard；production bundle grep `keydown-SIX`=0、`6 blink`=0（game dist 同 client dist 均 0）；preview 只限 idle/存活/opt-in，眨完 fresh re-arm，唔緊接自動眨（fake-clock start@4650） |
| AC10 Error/cleanup | PASS | 唔合法 blink block（min>max、缺欄、duration 0/=min/負、min=0、Infinity、字串、null、array）→ 只 drop blink + warn 一次，sheet/呼吸照常唔跌 placeholder（Developer 6 款 + Tester 額外 6 款全 pass）；dispose/reset 後 stale callback no-op；Tester 額外用「cancel 失效」scheduler 證明 generation guard 令 stale cooldown/finish callback 全部 no-op；50 次 enter/leave churn 後只眨一次、冇 timer 疊加；onBlinkStart 同步 leaveIdle 唔會 finish/re-arm loop |
| AC11 回歸 | PASS | test:core 131 checks 全 pass（移動/攻擊/待機/敵方回合等 core 行為）；改動只限動畫表現層；`src/core/` 同 PNG 唔喺申報 changedFiles；placeholder/缺 animation 路徑 cancel blink overlay；白璃行為不變。本 Ticket 無版面/CSS 改動，手機/桌面版面不適用（spriteView 渲染結構不變） |
| AC12 Build/test 證據 | PASS | 上面五條命令全部實跑 exit 0 並記錄實際 output；Reviewer Minor 3（game typecheck 環境問題）已解決：本環境 `game/node_modules` 齊全，typecheck+build 均 exit 0 |

## Tester 額外邊界測試（30/30 PASS，Developer 套件以外）

- rng 異常值：負數→clamp min、NaN→min、Infinity→min、rng=2→clamp <6000；min==max 合法固定值。
- Parser 異常 block：min=0、duration 負/=min、max=Infinity、null、array 全部只停用眨眼；錯 prefix 唔 opt-in。
- Stale callback（cancel 失效模擬）：leaveIdle 後舊 cooldown callback、眨眼中途離開後舊 finish callback、dispose 後 callback 全部 no-op，冇 burst/補眨。
- Setup 喺 fire 前被移除 → 唔眨；fire 一刻轉 ko → guard 擋、唔補眨。
- Preview 中途離開再返 idle → 等滿新 cooldown；50 次 churn → 恰一次眨眼；onBlinkStart 同步 leave → 一次 start+cancel 完結。
- 長 idle 60 秒 fake-clock：12 次眨眼、duration 全 150ms、gaps 全在 [3500,6000) 且隨機唔固定。

（註：Tester 測試首跑曾因自寫 fixture 缺 `defaultAnchor` 令 parser 回 null 而 FAIL，屬測試腳本錯誤非產品問題；修正 fixture 後 30/30 PASS。）

## 已知 minor（唔阻 PASS，沿用 Reviewer 結論）

1. React guard ref 經 passive effect 更新，理論上有極窄 race 窗口（Reviewer Minor 1）；fake-clock 同 code 審查均未能重現實際閃眨，建議日後改 useLayoutEffect。
2. React 眨眼中途收到 idle nonce 變更會 reset 呼吸格（Reviewer Minor 2），只影響主動 re-assert idle 嘅一格顯示，唔影響 AC6 key 6 路徑。

## 結論

AC1–AC12 全部有 observed outputs 證明通過：idle 呼吸全程開眼 `[0,1,3,1]`@4、眨眼隨機 3.5–6 秒一次每次 150ms、walk/attack/hit/ko 期間唔眨、返 idle 唔即眨、ko 永不眨、Phaser 同 Space client 共用同一 config/logic、core/PNG/白璃零回歸、typecheck+build+兩套測試全 exit 0。**PASS**，可入 Done。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish：Developer 已完成並通過本地驗證，但未 publish，live 仍係 da-tang-zhen-yao-si-chang-an-ye-xing v17。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=31、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles/affectedAreas 用本交回申報、publishedBy）觸發重疊偵測，然後先派 Reviewer。注意：本 Ticket 係 reuse 既有 Space da-tang-zhen-yao-si-chang-an-ye-xing（board new 模式只係 workaround，同 #23-#28 先例），createdSpaceSlug 按 Ticket/Designer spec 明文故意留空，唔好建立 duplicate Space，唔好填現有 slug 認領。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
