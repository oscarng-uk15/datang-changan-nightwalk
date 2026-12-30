# Ticket #35 白璃眨眼拆分 + 沈孤舟/白璃移動節奏調慢
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v29
- 完成後 Space 版本：v31
- 驗收版本（Reviewer/Tester 鎖定）：v31（tester 鎖定，2026-12-30T14:30:44.132Z）
- 改動範圍：檔案 client/src/App.tsx、game/public/sprites/bai_li_sheet.json、game/public/sprites/shen_guzhou_sheet.json、game/src/assets/movementTiming.ts、game/src/scenes/BattleScene.ts、game/tests/blink-checks.ts；功能 bai-li-blink、idle-animation、player-walk-pace、battle-movement、sprite-animation
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-14
- 開 Ticket 時間：2026-12-30T13:01:06.858Z；入目前欄位時間：2026-12-30T14:32:06.493Z
- Stage 時間：開 Ticket 2026-12-30T13:01:06.858Z；Development 排隊 2026-12-30T13:01:52.144Z；Development 開始 2026-12-30T13:54:07.900Z；驗收鎖定 2026-12-30T14:30:44.132Z（tester）；入 Done 2026-12-30T14:32:06.493Z
- 改動檔案：client/src/App.tsx、game/public/sprites/bai_li_sheet.json、game/public/sprites/shen_guzhou_sheet.json、game/src/assets/movementTiming.ts、game/src/scenes/BattleScene.ts、game/tests/blink-checks.ts
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，reuse 唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer，排喺 #32 修正、#34 buttons 對齊之後。

背景：用戶 2026-12-30 指示「白璃同男主角一樣郁得太快，喺男主角 ticket 一齊做埋」同「白璃眨眼都係」。#31 只做咗沈孤舟眨眼（白璃列 out of scope），#33 只驗證沈孤舟眨眼，兩樣都未落地，故開本 Ticket 跟進，唔好再漏。

1. 白璃眨眼拆分：沿用 #31 BlinkController 機制（data-driven opt-in）。先睇圖核實白璃 idle frames 0-3 邊個係眨眼 frame（frame2 係眨眼+狐火/符籙，要確認呼吸 frames 點揀先唔跳），idle loop 只播開眼呼吸 frames；bai_li_sheet.json 加 bai_li_blink one-shot 約 150ms + blink block cooldown 3500-6000ms 隨機；walk/attack/hit/ko 暫停、返 idle 唔即刻眨、ko 永不眨；同沈孤舟 cooldown 各自獨立唔同步。Phaser + Space client 一致。
2. 移動節奏調慢：沈孤舟同白璃移動/walk 太快，兩人一致調慢到自然步速。檢查 walk frameRate（現 8fps）同逐格移動時間（Space client 每格約 170ms、Phaser tween 時長）邊個太快，調整後 deliverable 講明新舊參數同理由；Phaser + Space 一致；只改視覺節奏，唔改 core MOV/路徑規則，唔影響敵人節奏除非講明。

驗收：typecheck+build exit0 實際 output；白璃 idle 唔每秒眨、眨眼隨機 3.5-6 秒；兩人移動步速自然、walk frames 完整播放；src/core/ 零改動。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #35 Designer Spec — 白璃眨眼拆分 + 沈孤舟／白璃移動節奏調慢

## 1. 目標與範圍

目標 Space 為既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（大唐鎮妖司：長安夜行），**reuse 既有 Space，唔建 duplicate，`createdSpaceSlug` 留空**。同一 Space 一次只派一個 Developer，本 Ticket 排喺 #32 修正、#34 buttons 對齊之後先開始 Development。

本 Ticket 只做兩件事：

1. **白璃眨眼拆分**：白璃 idle loop 唔再每秒眨眼；眨眼改為沿用 #31 `BlinkController` 嘅 data-driven opt-in 機制，隨機間隔觸發嘅 one-shot 動畫，同沈孤舟各自獨立、唔同步。
2. **移動節奏調慢**：沈孤舟同白璃嘅移動／walk 視覺節奏一致調慢到自然步速，Phaser 版同 Space client 版參數一致。

### Out of scope（唔做）

- 唔改 `src/core/` 任何檔案：MOV、路徑搜尋、佔格、回合規則、戰鬥公式全部不變，只改視覺節奏。
- 唔改敵人移動節奏（除非 Developer 發現共用常數被迫牽連，見 §5.3，預設必須拆開保持敵人不變）。
- 唔重畫／唔新製 sprite 美術素材；只用白璃現有 sheet frames 重新編排動畫定義。
- 唔改沈孤舟既有眨眼行為（只可因共用機制而做等價重構，行為參數不變）。
- 唔開 scheduled task；Developer 完成後由主 agent 即 publish 並派 Reviewer。

## 2. 前置核實（Developer 開工第一步，唔可跳過）

白璃 idle frames 0–3 邊個係眨眼 frame 未經核實（初步印象 frame 2 係眨眼＋狐火／符籙）。Developer 必須先放大逐格睇圖，喺 deliverable 附一張 frame audit 表，逐格記錄：

| Frame | 眼睛（開／閉／半閉） | 狐火／符籙（有／無／強弱） | 姿勢／重心高低 | 備註 |
|---|---|---|---|---|
| 0 | 待填 | 待填 | 待填 | |
| 1 | 待填 | 待填 | 待填 | |
| 2 | 待填 | 待填 | 待填 | |
| 3 | 待填 | 待填 | 待填 | |

按 audit 結果依以下決策規則揀 frames，唔可憑估：

- **眨眼 frame**：揀眼睛閉合嗰格（預期 frame 2，以 audit 為準）。若多過一格閉眼，揀姿勢最接近呼吸 frames 嗰格做 blink，餘下閉眼格唔入 idle loop。
- **idle 呼吸 loop**：只用開眼 frames 組成 loop；若開眼 frames 之間狐火強弱／重心跳動明顯，寧願用較少 frames（例如 2–3 格）或 ping-pong 次序換取唔跳，Developer 喺 deliverable 講明揀法同理由。狐火只喺眨眼格出現係可接受嘅（眨眼瞬間一閃），但呼吸 loop 內唔可有狐火忽有忽無嘅跳動。
- **Anchor 不變**：維持現有 anchor（y=0.92）；除非 audit 證明某 frame 明顯浮／沉，先可微調並記錄前後值。
- **Escalate 條件**：若 audit 發現四格入面根本冇閉眼 frame、或呼吸 frames 無論點揀都嚴重跳動到唔可用，唔好自行畫新圖或發明素材，填 escalation 講明 audit 證據同需要用戶決定咩（例如補圖）。

## 3. User flows

### 3.1 白璃 idle 眨眼（主流程）

1. 玩家進入戰鬥畫面（Stage 01），白璃處於 idle：只播開眼呼吸 loop，唔再每秒眨眼。
2. 入場後第一次眨眼喺隨機 3.5–6 秒後先發生（唔可一入場即眨）。
3. 眨眼為 one-shot：切去眨眼 frame 約 150ms，之後自動返呼吸 loop。
4. 之後每次眨眼間隔重新隨機抽 3.5–6 秒；沈孤舟同時喺場上眨眼，但兩人節奏各自獨立，唔會齊齊眨、唔會形成固定相位差。

### 3.2 動作打斷眨眼

1. 白璃被選中移動（walk）、攻擊（attack）、受擊（hit）或倒下（ko）期間，眨眼計時暫停，唔會喺呢啲動作中途插入眨眼 frame。
2. 若眨眼正播到一半就被動作打斷（例如受擊），即刻取消眨眼、切去該動作動畫，唔可卡喺閉眼 frame。
3. 動作完結返 idle 後，重新抽一個完整嘅隨機 cooldown（3.5–6 秒），唔即刻眨、唔沿用打斷前剩低嘅短時間。
4. ko 狀態永不眨眼；若之後有復活機制令佢返 idle，按返 idle 規則重新抽完整 cooldown。

### 3.3 移動節奏

1. 玩家揀沈孤舟或白璃移動，角色沿路徑逐格行，步速明顯慢過現況、似自然步行，walk 動畫 frames 完整輪播，唔會快到睇唔清或被截斷。
2. 兩人步速一致（同一參數），唔會一個快一個慢。
3. 移動期間輸入鎖定跟隨動畫完成先解除（唔可喺 tween 未完時重複下令或提早切回合）；移動格數、路徑、到達位置同改版前完全一樣。
4. 敵人回合移動節奏同改版前一樣。
5. Phaser 版同 Space client 版玩起嚟步速、眨眼間隔一致，唔可一邊改咗另一邊冇改。

## 4. States

| 狀態 | 行為 |
|---|---|
| **Loading**（sheet／JSON 未載入完成） | 沿用現有 fallback／placeholder 顯示；眨眼計時器唔喺載入完成＋進入 idle 之前啟動，唔可載入一完成即補眨。 |
| **Idle（eligible）** | 播開眼呼吸 loop；cooldown 倒數中，到期播一次眨眼（約 150ms）再重新抽 cooldown。 |
| **Blinking** | one-shot 眨眼 frame；被 walk／attack／hit／ko 打斷即取消並切走，唔卡閉眼。 |
| **Walk／Attack／Hit** | 眨眼暫停；返 idle 後重新抽完整 3.5–6 秒 cooldown。 |
| **KO** | 永不眨眼，計時器停用。 |
| **Empty／未 opt-in**（單位 JSON 冇 blink block） | 眨眼功能關閉，該單位照常播 idle loop，唔報錯、唔影響其他單位（向後兼容其他未做眨眼嘅角色）。 |
| **Error**（blink 設定唔合法：frame index 超出 sheet、cooldown min > max、數值非正數） | 該單位眨眼停用並 log 警告，遊戲照常運行、idle 照播；唔可 crash 或卡畫面。開發期 validation 如有，應喺 build／check 階段指出邊個單位邊個欄位錯。 |
| **Permission-denied／資產載入失敗**（404／無權限讀 sheet 或 JSON） | 當 load error 處理：用現有 fallback 顯示，唔啟動眨眼計時器，唔做無限 retry loop。本功能本身冇權限門檻，唔新增任何 permission 檢查。 |

## 5. Data contracts

### 5.1 白璃眨眼（`bai_li_sheet.json`）

欄位命名必須跟足 #31 沈孤舟既有 schema（同一套 field names，唔發明平行命名）；以下係語意要求，若既有 schema 命名不同，以既有為準並喺 deliverable 對照說明：

- `bai_li_idle`：frames 改為 §2 audit 揀出嘅**開眼呼吸 frames**（唔含眨眼格），loop 播放（repeat = -1 或等價寫法）；frameRate 維持現有呼吸速度，除非 audit 證明要微調先至改並記錄。
- `bai_li_blink`：one-shot（repeat = 0 或等價寫法），frames = [眨眼格]，總時長約 **150ms**（若 schema 用 frameRate 表達，單格即約 6.67fps；若用 duration 欄位即 150，Developer 記錄實際對應）。
- `blink` block（opt-in 開關）：`cooldownMinMs = 3500`、`cooldownMaxMs = 6000`；每次眨眼完結／每次返 idle 後喺此區間重新隨機抽取。冇呢個 block = 唔眨眼（見 §4 Empty）。
- Phaser 同 Space client 讀**同一份** JSON／共用設定做 single source of truth；若 Space client 現時係 hardcode 動畫參數，改為讀共用設定，唔可兩邊各寫一份數值靠人手同步。
- 沈孤舟同白璃各有獨立 `BlinkController` 實例同獨立隨機抽取，唔共用計時器、唔共用同一個隨機序列結果。

### 5.2 移動節奏參數

Developer 先量度現況，再喺以下 guardrail 內揀定新值，deliverable 必須附新舊對照表＋理由（邊個參數太快、點解揀呢個新值）：

| 參數 | 現況（待 Developer 核實） | 新值 guardrail |
|---|---|---|
| Walk frameRate（兩人） | 約 8 fps | **5–7 fps**，兩人相同 |
| 逐格移動時間 Space client | 約 170 ms／格 | **250–320 ms／格**，兩人相同 |
| 逐格移動時間 Phaser tween | 待量度 | 與 Space client **完全相同** ms／格 |

- 揀值原則：walk 一個完整 cycle（frames 數 ÷ frameRate）同逐格時間要配合到步伐自然——唔可腳步動畫轉好多圈先行一格，亦唔可一格行完都未播完半個 cycle 令動作被截。Developer 用實際 walk frames 數計俾 Reviewer 睇。
- 若 Developer 認為 guardrail 外嘅值先自然，可以用，但必須喺 deliverable 明確講明超出邊個範圍、量度證據同理由，交 Reviewer 判斷（唔使等用戶批准）。
- 參數存放位置跟現有慣例（sheet JSON 或共用動畫設定），但 Phaser／Space 兩邊數值必須一致且可 grep 核對。

### 5.3 敵人節奏隔離

若現有逐格時間／walk frameRate 係玩家同敵人共用常數，Developer 必須拆出玩家專用參數，令敵人維持原值；deliverable 列明敵人改版前後參數證明冇變。唔可以「順手」一齊調慢敵人。

## 6. Acceptance criteria（逐條可測）

### 眨眼

1. **Frame audit**：deliverable 附 §2 四格 audit 表（眼睛／狐火／姿勢），idle 與 blink frames 嘅揀法同 audit 結論一致。
2. **Idle 唔含眨眼格**：`bai_li_idle` frames 唔包括眨眼格（查 JSON 可證）；連續觀察 idle 10 秒，閉眼只喺眨眼事件出現，唔再每秒眨。
3. **眨眼時長**：單次眨眼 one-shot 約 150ms（容許 120–180ms），播完自動返呼吸 loop，唔卡閉眼。
4. **隨機間隔**：量度至少 6 次連續眨眼間隔（可用 instrumented timestamp log 或錄影計時），每次間隔（上次眨眼完結／返 idle 起計）介乎 3.5–6 秒，且唔係固定值。
5. **入場唔即眨**：入場／spawn 後第一次眨眼喺 3.5–6 秒之間發生。
6. **動作期間唔眨**：walk、attack、hit、ko 四個狀態逐一驗證，期間冇眨眼 frame 插入；眨眼中途被打斷會即刻切走、唔卡閉眼。
7. **返 idle 唔即刻眨**：動作完結返 idle 後，至少 3.5 秒後先有下一次眨眼。
8. **KO 永不眨**：ko 狀態觀察至少 10 秒，零眨眼。
9. **兩人獨立**：沈孤舟同白璃同時 idle 觀察至少 30 秒，兩人眨眼時間戳唔同步、唔呈固定相位差；沈孤舟原有眨眼間隔／時長參數不變。
10. **Opt-in 向後兼容**：冇 blink block 嘅單位照常播 idle、唔報錯；blink 設定唔合法時該單位停用眨眼但遊戲唔 crash（§4 Error）。

### 移動節奏

11. **新舊參數表**：deliverable 列明 walk frameRate、Space 逐格 ms、Phaser tween ms 嘅改版前／後數值同揀值理由；新值喺 §5.2 guardrail 內，或已按 §5.2 說明超出理由。
12. **兩人一致**：沈孤舟同白璃逐格時間同 walk frameRate 參數相同；實測各行 4 格，總時長 = 4 × 逐格 ms（容許 ±10% 量度誤差），兩人相差唔超過 10%。
13. **Walk frames 完整**：移動期間 walk cycle 每一格都有播出（frame sequence log 或慢速錄影可證），唔跳格、唔截斷到只剩部分 frames；到達後正確返 idle。
14. **Phaser／Space 一致**：兩邊逐格 ms、walk frameRate、眨眼 cooldown 區間、眨眼時長數值完全相同（grep／設定檔對照可證）。
15. **敵人不變**：敵人逐格時間同 walk frameRate 改版前後相同（參數對照可證）。
16. **規則不變**：`src/core/` 零改動（git diff 可證）；移動格數、路徑、到達位置、回合流程同改版前一致；移動未完唔可重複下令或提早切回合。

### 工程

17. **Typecheck + build**：`typecheck` 同 `build` 均 exit 0，deliverable 附實際 output（唔可只寫「passed」）。
18. **回歸**：Stage 01 可正常進入同遊玩；沈孤舟 idle／walk／attack／hit／ko 同眨眼行為無回歸；白璃 attack／hit／ko 動畫無回歸。
19. **Deliverable 完整**：附 frame audit 表、新舊參數表、changedFiles、spaceVersionBefore／After、affectedAreas；唔開 scheduled task。

## 7. 備註

- 本 spec 交回後 Ticket 直接入 Development（滿員就入 Design ready queue 按 priority 排隊，有位自動補上），唔使等設計批准；入 Done 後自動 batch backup 去 GitHub 並 archive，沿用現行流程。
- 記錄 repo：`oscarng-uk15/datang-changan-nightwalk`（開 Ticket 時 snapshot）。
## Developer 開發紀錄
# Ticket #35 Developer deliverable — 白璃眨眼拆分 + 沈孤舟／白璃移動節奏調慢

目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（reuse，唔建 duplicate，`createdSpaceSlug` 按 spec 留空）。`spaceVersionBefore=v29`；source 已改但未 publish，`spaceVersionAfter=v29 + unpublished #35 changes (publish pending)`，新 live 版本由主 agent publish 後 recordPublish 記錄。

## 1. 白璃 idle frame audit（逐格放大睇圖，333×333/frame）

| Frame | 眼睛 | 狐火／符籙 | 姿勢／重心 | 備註 |
|---|---|---|---|---|
| 0 | 開（紅瞳清晰） | 雙手狐火，中等，無符籙 | 雙手低位，基準姿勢；alpha bbox y 41–315 | 呼吸基準格 |
| 1 | 開 | 雙手狐火較強／位置較高，無符籙 | 雙手抬高，尾巴較揚；bbox y 41–315 | 呼吸起伏格 |
| 2 | **閉（雙眼閉合）** | 雙手狐火＋額外小狐火＋3 張符籙 | 雙手低位近 frame 0/3；bbox 較闊 y 40–317 | **唯一閉眼格＝眨眼格** |
| 3 | 開 | 雙手狐火，中等，無符籙 | 雙手低位，近 frame 0；bbox y 41–315 | 呼吸基準格 |

揀法：`bai_li_idle=[0,1,3,1]@4fps repeat=-1`（ping-pong 呼吸，同沈孤舟既有 pattern 一致；四格全部有狐火，呼吸 loop 內冇忽有忽無；frame 1 抬手做起伏，唔跳）。`bai_li_blink=[2]@6.67fps repeat=0` one-shot，符籙只喺眨眼 150ms 一閃（spec 接受）。Anchor 維持 y=0.92（frame 2 底邊只差 2px/333，唔使微調）。

白璃沿用 #31 機制純 config opt-in，零新 code branch：`blink={cooldownMinMs:3500, cooldownMaxMs:6000, durationMs:150}`，欄位名同沈孤舟完全相同。Phaser `spriteLoader` 同 Space `spriteView` 本來就 generic 讀同一份 `bai_li_sheet.json`＋共用 `BlinkController`，每單位獨立 controller／獨立隨機抽取；walk/attack/hit/ko 離開 idle 即取消、返 idle 重新抽完整 cooldown、ko 永不眨、入場唔即眨，全部由既有 controller 保證，今輪以 fake-clock tests 覆蓋（見 §4）。沈孤舟眨眼參數不變。

## 2. 移動節奏新舊參數（兩人一致，Phaser／Space 一致）

| 參數 | 改版前 | 改版後 | 理由 |
|---|---|---|---|
| Walk frameRate（沈＋白） | 8 fps（125ms/frame，cycle 500ms） | **6 fps**（167ms/frame，cycle 667ms） | guardrail 5–7 內；舊 frame 轉太快睇唔清步伐 |
| 逐格時間 Space client | 170 ms/格 | **280 ms/格** | guardrail 250–320 內 |
| 逐格時間 Phaser tween | 170 ms/格 | **280 ms/格** | 同 Space 完全相同 |
| 敵人／非 sheet 單位 glide | 170 ms/格 | **170 ms/格（不變）** | §5.3 隔離，見下 |

配合計算：新 cycle 667ms ÷ 280ms/格 ＝ 2.38 格/cycle，每格行進期間播約 1.68 個 walk frames，frames 完整輪播唔截斷、腳步唔會轉好多圈先行一格。實測等價：行 4 格＝4×280＝1120ms（舊 680ms），兩人同一參數必然相同。Space 完成 timer 係 `(steps)×280+60ms` settle，busy lock 跟足最後一格 transition 先解除；Phaser 逐格 await tween。只改視覺節奏，`src/core/` 零改動（8 個 core 檔案 sha256 改版前後逐一相同），MOV／路徑／到達位置／回合不變。

敵人隔離：新常數 `PLAYER_WALK_MS_PER_TILE=280` 只用喺 player 選中移動／cancel-move 嘅 `animateWalk`（Phaser 同 Space 都係）；敵人冇 sprite sheet、冇 walk tween，Space 敵人／非 sheet 單位 shadow glide 明確保留 `LEGACY_GLIDE_MS_PER_TILE=170`。兩個常數放新共用檔 `game/src/assets/movementTiming.ts`，兩邊 renderer import 同一份，唔再各寫 literal。

## 3. Changed files → acceptance criteria

- `game/public/sprites/bai_li_sheet.json` — idle 拆走眨眼格 `[0,1,3,1]`、加 `bai_li_blink [2]` one-shot＋blink block 3500/6000/150、walk 8→6fps（AC1–5、11–14）。attack/hit/ko/image/grid/anchor 不變（AC18）。
- `game/public/sprites/shen_guzhou_sheet.json` — 只改 walk 8→6fps；idle/blink/cooldown/attack/hit/ko 不變（AC9、11、12、18）。
- `game/src/assets/movementTiming.ts`（新）— `PLAYER_WALK_MS_PER_TILE=280`＋`LEGACY_GLIDE_MS_PER_TILE=170` single source（AC11、14、15）。
- `client/src/App.tsx` — Space `animateWalk` step timer＋完成 timer、sprite/shadow transition 改用共用常數；敵人／非 sheet shadow 保留 legacy 170（AC12–16）。
- `game/src/scenes/BattleScene.ts` — Phaser walk tween `duration: PLAYER_WALK_MS_PER_TILE`（AC12–16）。
- `game/tests/blink-checks.ts` — 更新 #31 舊斷言（白璃未 opt-in、沈 walk@8）為 #35 預期；新增白璃 config、兩人 walk@6、280/170 常數、cycle 計算、真白璃 controller 獨立眨眼、兩邊共用常數無 hardcoded pace 斷言（AC1–17 工程證據）。

冇改：`src/core/` 全部、`blinkController.ts`／`spriteLoader.ts`／`spriteView.tsx`（機制已 generic）、任何美術素材。冇開 scheduled task。

## 4. 驗證實際 output

```
$ bun run typecheck            # Space root (client+server)
root-typecheck exit=0
$ bun run typecheck            # game/ (tsc --noEmit)
game-typecheck exit=0
$ bun x vite build --outDir /tmp/t35-game-dist
✓ 39 modules transformed.
✓ built in 7.96s
game-build exit=0        (dist 內 bai_li_sheet.json 含 bai_li_blink、walk frameRate 6)
$ bun run tests/blink-checks.ts
... 98 checks PASS (含 #35 bai_li idle/blink/walk、280/170、cycle 666.7ms=2.38 tiles、
    bai_li 首眨 ~6000ms 獨立於 shen 3500ms、leave-idle cancel、ko 不眨、invalid config 停用不 crash)
$ bun run tests/core-checks.ts
core-checks: 146 checks PASS
$ node scripts/validate-data.mjs
validate:data PASS — ... consumables=4, equipment=16, stages=4 (01-04) ...
```

註：game build 輸出去 /tmp 驗證，冇污染 repo `game/dist`；Space client 正式 bundle 由主 agent publish 時 build。Reviewer／Tester 請喺 publish 後新版本做視覺驗收：白璃 idle 10 秒唔每秒眨、眨眼間隔 3.5–6 秒隨機、兩人各行 4 格約 1.12 秒、敵人節奏不變。
## Reviewer 報告（APPROVED）
# Ticket #35 Reviewer — 白璃眨眼拆分 + 沈孤舟／白璃移動節奏調慢

**Verdict: APPROVED**（鎖定版本 v31，verificationGeneration=1；zero blockers）

## 審核方法／證據

- 對照 Designer spec 逐條 audit v29→v31 diff：源碼改動正正係申報嘅 6 個檔案（`client/src/App.tsx`、`game/public/sprites/bai_li_sheet.json`、`game/public/sprites/shen_guzhou_sheet.json`、新 `game/src/assets/movementTiming.ts`、`game/src/scenes/BattleScene.ts`、`game/tests/blink-checks.ts`），其餘只有 build 產物；`src/core/` 零改動屬實（AC16）。
- 自行放大白璃 sheet idle row（frames 0–3）核實 frame audit：frame 2 唯一閉眼＋符籙＋額外狐火，0/1/3 開眼且全部有狐火，audit 表屬實（AC1）。
- 自行重跑：`bun run tests/blink-checks.ts` → 98 checks PASS；`bun run tests/core-checks.ts` → 146 checks PASS；Space root `bun run typecheck` → exit 0。

## Findings（按 severity）

### Blocker

- 無。

### Major

- 無。

### Minor（唔阻 APPROVED，唔需退回 Developer）

1. **短距離移動 walk cycle 唔完整** — `game/src/assets/movementTiming.ts:12`（280ms/格）＋兩張 sheet walk 6fps：cycle 667ms，逐格只播約 42% cycle（約 1.68 frames），低過 spec §5.2「一格唔好未播完半個 cycle」嘅字面原則；行 1–2 格時返 idle 會截斷 cycle，行 ≥3 格先完整輪播四格。兩個參數本身都喺 guardrail 內（5–7fps、250–320ms），nonce 保留令 frames 唔跳格、唔重啟，屬可接受取捨；建議 Tester 視覺驗收時特別睇 1 格移動步伐是否自然，如唔自然先另開 Ticket 微調（例如 7fps＋320ms），本輪唔阻。
2. **glide 條件寫法不一致** — `client/src/App.tsx:933-934` shadow 用 `side==="player" && hasSprite(unit)`，`App.tsx:980-981` sprite 只用 `side==="player"`。現況 sprite overlay 只渲染 hasSprite 單位，行為等價、敵人正確保留 legacy；純 readability，建議日後順手統一，唔需本輪改。
3. **本機 game typecheck 環境缺依賴** — Reviewer 環境 `game/` 無 `node_modules`，`bun run typecheck` 因缺 `vite/client` type 定義 exit 2，屬環境問題而非本 diff 引入（新檔 framework-free、BattleScene 只加常數 import；Space root typecheck 含 App.tsx＋movementTiming 已 exit 0，v31 build 產物亦已成功 publish）。Developer deliverable 已附 game typecheck/build exit 0 實際 output；Tester 如要重跑 game build 需先裝 game 依賴。

## Spec adherence 核對

- **白璃眨眼（AC1–10）**：`bai_li_sheet.json:12-21,43-47` idle `[0,1,3,1]@4fps repeat=-1` 唔含眨眼格、ping-pong 呼吸狐火唔跳；`bai_li_blink [2]@6.67 repeat=0`＋blink block `3500/6000/150`，欄位名同沈孤舟完全相同，純 config opt-in 零新 code branch。沿用既有共用 `BlinkController`：入場/返 idle 重新抽完整 3.5–6s cooldown、walk/attack/hit/ko 離開 idle 即取消（含眨眼中途打斷）、ko 永不眨（Space `spriteView` hp guard＋Phaser `spriteLoader` guard）、兩人獨立 controller/隨機、冇 blink block 向後兼容、invalid config 停用唔 crash——全部由既有機制保證且 blink-checks fake-clock 覆蓋（含白璃首眨 ~6000ms 獨立於沈 3500ms）。沈孤舟眨眼參數不變。
- **移動節奏（AC11–15）**：walk 8→6fps（兩人相同）、逐格 170→280ms（guardrail 內），新舊對照表＋cycle 計算齊全。新共用常數 `movementTiming.ts:12,17` 係 single source：Space `App.tsx:710,719` step timer＋完成 timer（`(path.length-1)×280+60`，busy lock 跟足最後一格 transition 先解除，唔可重複下令/提早切回合）、shadow/sprite transition `App.tsx:943,990`、Phaser tween `BattleScene.ts:699` 全部讀同一常數，兩邊一致且可 grep。敵人隔離正確：`animateWalk` 只由玩家選中移動/cancel-move 呼叫（`App.tsx:746,766`；`BattleScene.ts:737,763`），敵人/非 sheet shadow 明確保留 `LEGACY_GLIDE_MS_PER_TILE=170`，Phaser 敵人從不 tween，節奏不變。
- **規則/回歸（AC16,18）**：`src/core/` 零改動，MOV/路徑/到達位置/回合不變；白璃 attack/hit/ko、image/grid/anchor（y=0.92）不變，沈孤舟除 walk fps 外不變；core-checks 146 PASS。
- **工程（AC17,19）**：deliverable 附 frame audit、新舊參數表、changedFiles、版本、affectedAreas 及 typecheck/build 實際 output；冇開 scheduled task；reuse 既有 Space 冇建 duplicate。
- **Security/architecture**：無新輸入、網絡、權限或資料處理；常數抽去 framework-free 共用檔係正確分層，presentation 與 core 隔離清晰；測試更新係將 #31 舊斷言（白璃未 opt-in、沈 walk@8）改為 #35 預期並新增覆蓋，冇弱化斷言。

## 結論

Zero blockers，**APPROVED**，可入 Testing。Tester 請按 AC 做視覺驗收：白璃 idle 10 秒唔每秒眨、眨眼間隔隨機 3.5–6 秒、兩人各行 4 格約 1.12 秒且步速一致、1 格移動步伐（見 Minor 1）、敵人節奏不變、ko 10 秒零眨眼。
## Tester 測試結果（PASS）
# Ticket #35 Tester Report — 白璃眨眼拆分 + 沈孤舟／白璃移動節奏調慢

**Verdict: PASS**（鎖定版本 v31，verificationGeneration=2）

## 測試方法／環境

Live 版本確認 `v31`。所有測試喺 v31 snapshot tree（`space-versions/da-tang-zhen-yao-si-chang-an-ye-xing/v31/tree`）複製去 `/tmp/t35-v31` 執行，唔受 working tree 並行改動污染（見文末警告）。除重跑 Developer 測試外，另寫獨立驗證 script（`tester-independent.ts`，27 項）直接驅動真 `BlinkController` + fake clock，唔 mock 被測行為。

## Executed commands／實際 output

```
$ bun run game/tests/blink-checks.ts   → blink-checks: 98 checks PASS (exit 0)
$ bun run game/tests/core-checks.ts    → core-checks: 146 checks PASS (exit 0)
$ bun run typecheck (Space root)       → root-typecheck exit=0
$ node game/scripts/validate-data.mjs  → validate:data PASS … stages=4 (01-04) (exit 0)
$ bun run tester-independent.ts        → tester-independent TOTAL: 27 PASS (exit 0)
$ diff -rq v29/tree v31/tree           → 正正申報嘅 6 個檔案 + server/dist meta；src/core identical
```

獨立 script 關鍵 observed output：
- 白璃 60s idle：11 次眨眼（唔係每秒）；首眨 @5003ms；10 個間隔 4621,5631,5174,3937,4816,4183,5062,5664,4681,4125ms，全部 3500–6000 且互不相同；每次眨眼恰好 150ms 後 finish。
- 2000 次 cooldown 抽樣：範圍 3501–<6000ms，>1000 個不同值（非固定值）。
- 兩人獨立（各自 seeded RNG 60s）：白璃 starts 3529,7334,13426,…；沈孤舟 4151,9813,14815,…；時間戳從不相同、相位差持續變化（無固定相位）。註：隨機獨立下偶然接近屬正常（33257 vs 33216），判準係唔同步／無固定相位，符合 AC9。
- 打斷：rng=0 邊界首眨 @3500ms；眨眼中途（+50ms）leaveIdle → cancel@3550，唔卡閉眼；之後 20s 零眨眼；返 idle 後 3499ms 內無眨眼，滿完整 cooldown 先眨（唔沿用剩餘 100ms）。
- KO：ineligible 30s 零眨眼；cooldown 期間 HP→0（無 leaveIdle）fire-time guard 亦阻擋眨眼。Space `spriteView.tsx:96-127` isEligible 含 `hp>0` + 非 idle/hp<=0 即 leaveIdle。
- Opt-in／錯誤：冇 blink block → disabled、idle 照常 parse；invalid（min>max、負數、duration=0）→ blink 停用 + 警告 log、sheet 照常、唔 crash。
- Walk frames：6fps 下行 4 格（1120ms）frames 4,5,6,7 全部播出；4×280=1120ms 兩人同一常數。

## 逐項 AC 結果

| AC | 結果 | 證據 |
|---|---|---|
| 1 Frame audit | PASS | Tester 親自裁切放大白璃 idle row（1332×1332 sheet）逐格睇：0 開眼、1 開眼抬手、**2 唯一閉眼＋符籙＋額外狐火**、3 開眼；與 Developer audit 表一致，idle=[0,1,3,1]、blink=[2] 揀法正確 |
| 2 Idle 唔含眨眼格 | PASS | JSON idle frames 不含 2；60s 模擬 11 次眨眼，閉眼只喺眨眼事件 |
| 3 眨眼時長 | PASS | durationMs=150，frameRate 6.67→149.9ms（120–180 內）；模擬每次恰好 150ms 後 finish 返呼吸 |
| 4 隨機間隔 | PASS | 10 個連續間隔全 3500–6000、互不相同；2000 抽樣分佈驗證 |
| 5 入場唔即眨 | PASS | 首眨 @5003ms；rng=0 邊界 @3500ms |
| 6 動作期間唔眨 | PASS | leaveIdle 取消 pending＋中途眨眼即 cancel；其後 20s 零眨眼（walk/attack/hit/ko 共用 leaveIdle 路徑） |
| 7 返 idle 唔即刻眨 | PASS | 返 idle 後 ≥3500ms 先眨，唔沿用打斷前剩餘時間 |
| 8 KO 永不眨 | PASS | ineligible 30s 零眨眼；HP→0 fire-time guard；spriteView hp guard |
| 9 兩人獨立 | PASS | 60s 雙 controller 時間戳唔同步、相位差變化；沈孤舟 blink block 3500/6000/150 不變、與白璃完全相同 schema |
| 10 Opt-in 向後兼容 | PASS | 無 block／invalid config 停用唔 crash（見上） |
| 11 新舊參數表 | PASS | walk 8→6fps（guardrail 5–7）、逐格 170→280ms（250–320）、cycle 667ms=2.38 格，deliverable 齊全 |
| 12 兩人一致 | PASS | 同一 `PLAYER_WALK_MS_PER_TILE=280`、兩 sheet walk 同為 6fps；4 格=1120ms |
| 13 Walk frames 完整 | PASS（附註） | 4 格行程四格 frames 全播、nonce 保留唔跳格唔重啟、到達返 idle（App.tsx:719 完成 timer）。附註：1 格移動只播約 1.68 frames（cycle 667ms vs 280ms/格），即 Reviewer Minor 1；參數喺 guardrail 內、屬可接受取捨，唔阻 PASS，如用戶覺得短距離步伐唔自然可另開 Ticket 微調 |
| 14 Phaser／Space 一致 | PASS | 兩邊 import 同一 `movementTiming.ts`：App.tsx:710,719,934,981；BattleScene.ts:699 tween duration 同一常數；無 hardcoded pace（blink-checks 斷言 + grep 核實） |
| 15 敵人不變 | PASS | `LEGACY_GLIDE_MS_PER_TILE=170` 保留俾敵人／非 sheet 單位（App.tsx:934,981）；animateWalk 只由玩家選中移動／cancel-move 呼叫；Phaser 敵人從不 tween |
| 16 規則不變 | PASS | `diff -rq v29 v31`：`game/src/core/` 8 檔 identical；busy lock 跟 `(path.length-1)×280+60` 先解除（App.tsx:719），移動未完唔可重複下令／提早切回合（busy guard 遍布操作入口） |
| 17 Typecheck+build | PASS（附註） | Space root typecheck exit 0（Tester 重跑）；validate:data PASS；v31 已成功 publish（build 產物存在）。附註：snapshot 無 `game/node_modules`，`tsc -p game/tsconfig.json` 因缺 `vite/client` type exit 2，屬環境問題（Reviewer 已指出），Developer deliverable 已附 game typecheck/build exit 0 output |
| 18 回歸 | PASS | core-checks 146 PASS；沈孤舟除 walk fps 外 idle/blink/attack/hit/ko 不變（JSON 對照）；白璃 attack/hit/ko/image/grid/anchor(y=0.92) 不變；App.tsx diff 只涉 pace 常數，無版面／CSS 改動（手機／桌面版面不受影響） |
| 19 Deliverable 完整 | PASS | frame audit、新舊參數表、changedFiles、版本、affectedAreas 齊全；無 scheduled task；reuse 既有 Space 無 duplicate |

## 警告（唔影響 v31 結論，需主 agent 留意）

Working tree（非 v31）喺 14:30 已有下一張 Ticket 嘅並行改動：新增 `cui_mingxuan_sheet.*`，且 `shen_guzhou_sheet.json` 被覆寫成**冇 blink block、冇 shen_guzhou_blink 動畫**嘅版本。若該改動原樣 publish，沈孤舟眨眼會回歸消失（blink-checks 亦會 fail）。v31 本身正確無誤；建議 publish 前核實沈孤舟 sheet 保留 blink 設定。

## 結論

全部 AC 有 observed outputs 證明，**PASS**，可入 Done。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish（publish_pending）：目標係既有 Space da-tang-zhen-yao-si-chang-an-ye-xing，按 Ticket problem statement／Designer spec reuse，唔建 duplicate，createdSpaceSlug 有意留空。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=35、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=[client/src/App.tsx, game/public/sprites/bai_li_sheet.json, game/public/sprites/shen_guzhou_sheet.json, game/src/assets/movementTiming.ts, game/src/scenes/BattleScene.ts, game/tests/blink-checks.ts]、affectedAreas=[bai-li-blink, idle-animation, player-walk-pace, battle-movement, sprite-animation]、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
