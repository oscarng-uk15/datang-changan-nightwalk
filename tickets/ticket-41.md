# Ticket #41 Stage 01 格仔位置再修正：棋盤移位對準廣場、單位踩格心
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：high
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v43
- 完成後 Space 版本：v45
- 驗收版本（Reviewer/Tester 鎖定）：v45（tester 鎖定，2026-12-31T12:20:26.440Z）
- 改動範圍：檔案 game/public/stages/stage01.json、game/src/stages/renderStyle.ts、game/src/stages/stageLoader.ts、client/src/App.tsx、game/src/scenes/BattleScene.ts、game/tests/core-checks.ts；功能 stage01-grid、unit-render-style、token-rendering、prop-rendering、sprite-anchor
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-18
- 開 Ticket 時間：2026-12-30T23:57:00.579Z；入目前欄位時間：2026-12-31T12:26:36.299Z
- Stage 時間：開 Ticket 2026-12-30T23:57:00.579Z；Development 排隊 2026-12-31T00:01:08.984Z；Development 開始 2026-12-31T00:01:09.026Z；驗收鎖定 2026-12-31T12:20:26.440Z（tester）；入 Done 2026-12-31T12:26:36.299Z
- 改動檔案：game/public/stages/stage01.json、game/src/stages/renderStyle.ts、game/src/stages/stageLoader.ts、client/src/App.tsx、game/src/scenes/BattleScene.ts、game/tests/core-checks.ts
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer，排喺 #40 之後。src/core/ 零改動；12×9、spawn 座標、terrain 效果、勝負不變，只改渲染位置/參數。

用戶 2026-12-30 23:56 實玩截圖（v41，#38 格仔對齊 + #39 P0 之後）指示：「好D, 都係唔岩位」。截圖可見：(1) 藍色移動高亮格網偏左，左邊格壓住燈架/圍欄/左建築，右邊大片石廣場空置；(2) 單位同敵人 token 擠喺高亮右邊緣，腳底/token 中心同格心對唔上，敵人 token 互相重疊；(3) 崔明軒企喺石燈籠 prop 上面；(4) 地形 prop（攤檔盒）同紫色妖氣格位置同背景物件/格網關係唔清晰，妖氣格似孤立浮喺右邊。

Designer 必須用截圖同實際背景量度，唔好估：疊加棋盤 extents、每格格心、spawn/敵人/terrain 格心喺背景圖上，量度棋盤應該移幾多（originX/originY）、tileWidth/tileHeight/skewX 要唔要再調，令：棋盤主體落喺中央石廣場/街道可用平面，左角唔壓燈架圍欄建築，右邊廣場唔好大片空置；格邊同街道走向平行；每個單位腳底、敵人 token 中心、地形 prop 底邊、妖氣格中心精準對齊各自 (col,row) 格心（截圖逐個核實，唔係只計公式）；敵人 token 唔重疊（token 大小跟格，必要時再縮）。參數只改 stage01.json grid + 共用 render 設定，Phaser 同 Space client 一致。

如量度證明棋盤移位後仍有格必然壓建築/圍欄，要喺 spec 列明邊幾格、點解、建議（例如縮細棋盤、改 spawn 視覺位置唔改座標、或換背景圖方案），唔准靜靜雞改 spawn 座標或玩法。

驗收：1280×720 實玩截圖（連移動高亮狀態一張、無高亮一張）+ 844×390 landscape 一張：棋盤喺廣場平面、左唔壓圍欄建築、單位/token/prop/妖氣逐個踩格心、token 唔重疊；點擊四角+中心格回傳 (col,row) 吻合；typecheck+build exit 0 實際 output；改動檔案清單同參數前後對照。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #41 Designer Spec — Stage 01 格仔再修正：棋盤移位對準廣場、單位踩格心

## 0. 硬約束
- Reuse 既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`，唔建 duplicate，`createdSpaceSlug` 留空；同一 Space 一個 Developer，排 #40 之後；唔開 scheduled task。
- 只改渲染位置／參數：`src/core/` 零改動；12×9、spawn／增援座標、terrain 座標與效果、勝負、回合流程不變；唔准改 spawn 座標或玩法就位。
- 允許改動上限：`game/public/stages/stage01.json`（只准 `grid`）、`game/src/stages/renderStyle.ts`、`game/src/stages/stageLoader.ts`（只准 `tileRenderSizes`）、`client/src/App.tsx` 與 `game/src/scenes/BattleScene.ts`（只准 token／sprite／prop 錨點與尺寸用法）、`game/tests/core-checks.ts`（只准更新本票期望值）。唔手改 `game/dist/**`，唔換／唔 inpaint 背景。Phaser 與 Space 共用同一 grid＋`UNIT_RENDER_STYLE`／`tileRenderSizes`，唔准第二份寫死數字。

## 1. 量度證據（實測，唔係估）
背景 1344×756，設計空間 1280×720，比例恰 1.05、16:9 stage box 內無裁切，設計 px＝背景 px÷1.05。Designer 將現行棋盤 extents、108 格格心、spawn／敵人／terrain 格心疊加背景逐格核對，並以座標尺量地標（±15px）：左建築右緣 x≤185；左燈架桿 x≈305、y285–445，燈籠 x260–340；左圍欄由 (335,415) 斜落 (175,495)，背景石燈籠約 (345,435–480)；中央攤檔／燈籠架 x420–930、y230–345，架底 y≈345；右石燈籠約 (910,435–480)、攤檔 x950–1150、y405–545；右建築屋簷 x≥1075、牆 x≥1130；南圍欄轉角約 (660,590)；街道／圍欄斜率 dy/dx≈±0.33。
現行 `87×29, origin(599,252), skewX-6` extents x156.5–1124、y237.5–542：左角 (0,8) 格心 (203,368) 壓左建築／燈架／圍欄；頂角 (0,0)=(599,252) 入中央建築／燈籠架；頂行穿中央攤檔；右下廣場 x850–1100、y480–620 空置。證實用戶四點。
另外三個公式級問題：(a) Token 錨點錯：Space `translate(-50%,-100%)`、Phaser 圓心 `center.y-radius`，即底邊＝格心、圓心高出格心 22.5px，必然唔對格心。(b) 敵人重疊必然：對角敵人 (9,3)↔(10,4)、(8,4)↔(9,5) 格心距 √(skewX²+tileHeight²)≈29.6px＜token 直徑 45px。(c) 崔明軒 (1,4)=(444.5,324.5)，石燈籠 prop (3,6)=(432.5,382.5) 高 68px、頂 y≈314 且 depth 在前，故似企喺燈籠上。Sprite alpha 底邊實測 y≈0.946–0.969、anchor.y=0.92；Space 寫死 anchor.x=50%，須改用 anchor.x 同 Phaser 一致。

## 2. 目標參數
### 2.1 stage01.json grid
|參數|現行|目標|
|---|---:|---:|
|cols×rows／projection|12×9 isometric|不變|
|tileWidth|87|**70**|
|tileHeight|29|**24**（th/tw=0.343，貼街道 1/3）|
|originX|599|**570**|
|originY|252|**350**（頂角落燈籠架底以南石面）|
|skewX|-6|**+4**（row 步進 (-31,+12)，左角唔再推入圍欄）|
目標 extents **x289–988、y338–590**。四角格心 (0,0)=(570,350)、(11,0)=(955,482)、(0,8)=(322,446)、(11,8)=(707,578)；中心格 (5,4)=(621,458)；col 步進 (+35,+12)、row 步進 (-31,+12)。
微調只准喺截圖證據顯示目標違反 §6 時用，範圍：originX560–580、originY342–355、tileWidth68–72、tileHeight23–25、skewX+2…+6，且 extents 仍在 x[275,1000]、y[330,595]，col 斜率 th/tw∈[0.32,0.36]，row 斜率絕對值∈[0.32,0.40]；必須申報實際值＋新 overlay。超出＝唔合格。
### 2.2 共用 render 設定
- spriteScale 1.15→**1.00**（display 70px）；sprite 錨點 (anchor.x,anchor.y) 對正格心，Space 改 `translate(-anchor.x*100%,-anchor.y*100%)`。
- Token 改**扁橢圓地面徽章、中心＝格心**：tokenWidthScale=0.52×tileWidth、tokenHeightScale=0.83×tileHeight，即 **36×20px**；Space `translate(-50%,-50%)`，Phaser 橢圓圓心＝格心、內鑽石同心。唔重疊證明：對角向量 (4,24)：(4/36)²+(24/20)²=1.45＞1；col 相鄰 (35,12)：1.30＞1；row 相鄰 (-31,12)：1.10＞1。
- propWidth 0.92×tileWidth 不變（64px）；propHeight 0.78→**0.66×tileWidth**（46px），stone_lantern 另乘 **0.8**（37px），共用設定定義。崔明軒格心 (481,410)、腳底約 y413；石燈籠 (3,6)=(489,458) 頂 y≈421，低過腳底約 8px，唔再遮腳。
- Shadow／HP 比例不變：outer 36×11、core 24×7、HP 42×4，shadow 中心＝格心，HP 置中於格心、頂邊喺 shadow 底下 3px。
- `tileRenderSizes` 回傳 spriteDisplay／tokenWidth／tokenHeight／HP／shadow／prop 尺寸（目標值如上，`Math.round`）；唔准留舊圓形 token 路徑。
### 2.3 目標格心表（設計 px，逐個核實用；全部落開闊石面）
單位：沈孤舟(2,5)=(485,434)；白璃(2,3)=(547,410)；崔明軒(1,4)=(481,410)；敵人 (7,2)=(753,458)、(8,4)=(726,494)、(7,6)=(629,506)、(9,3)=(792,494)、殘符狐巫(9,5)=(730,518)、玄印咒使(10,4)=(796,518)。
地形：攤檔 (4,0)=(710,398)、(6,0)=(780,422)、(9,6)=(699,530)、(10,6)=(734,542)；燈架(5,0)=(745,410)；石燈籠 (3,6)=(489,458)、(8,6)=(664,518)；妖氣 (1,1)=(574,374)、(10,2)=(858,494)。

## 3. User flows
1. 入 Stage 01：棋盤主體喺中央石廣場／街道，左角離開左建築／燈架／圍欄主體，右邊廣場有覆蓋，格邊同街道大致平行。
2. Idle 無選取：淡格線、妖氣菱形中心對格心；單位腳底、token 中心、prop 底邊、shadow 中心逐個踩 §2.3 格心；敵人 token 唔重疊。
3. 選我方單位：藍色移動高亮唔偏左壓燈架／圍欄／建築，高亮菱形同格線重合，單位喺高亮內正確格位。
4. 移動／攻擊／敵方階段：單位格心到格心滑行，停低準確落目標格心；HP bar 唔遮腳。
5. Turn 2 崔明軒 (1,4) 出現：腳底踩格心，唔被 (3,6) 石燈籠遮腳。
6. Hover／點擊：tooltip (col,row) 同指住菱形一致（AC-07）。
7. 844×390 landscape：等比縮放唔拉伸唔裁切，相對位置同 1280×720 一致。

## 4. States
- Loading：背景未 settle 顯示既有載入、格 disabled；唔准以舊參數閃現棋盤。
- Empty：無選取／無高亮即 §3.2，須有驗收截圖。
- Error：grid 無效→既有 StageDataError 面板，唔 fallback 舊參數／硬編碼地圖；背景失敗→既有 placeholder，棋盤位置不變。
- Permission-denied：本票無新增權限閘門，唔准新增登入／權限提示；reuse Space／排隊係看板流程，唔係 UI state。
- Acted／KO 既有表現保留，錨點尺寸跟新設定，唔移位。

## 5. 必然輕觸背景嘅空置邊緣格（唔准改玩法）
12×9 菱形塞入透視廣場幾何必然：再東移壓右攤檔、西移壓左圍欄、北移入中央攤檔、南移撞南圍欄。目標參數下僅以下空置格（無 spawn／terrain）菱形邊緣輕觸背景，格心全喺石面：(0,0) 頂尖輕觸燈籠架底；(0,7)、(0,8) 西尖輕觸左圍欄／背景石燈籠底座；(10,0)、(11,0)、(11,1) 東緣輕觸右石燈籠／攤檔西緣；(11,7)、(11,8) 南緣近南圍欄轉角但仍喺北側。本票接受淡格線／高亮輕觸；若用戶之後唔接受，另開 Ticket 揀 (a) tileWidth≤64（點擊／sprite 更細）、(b) 換背景、(c) 改 spawn／terrain（玩法，須用戶決定）；本票唔准自行做。
取捨：row 斜率 -0.387 對街道 -0.333 偏差 0.054，換左角離圍欄；崔明軒(1,4) 與沈孤舟(2,5) 對角相鄰 sprite 身軀必然部分重疊，靠 depth 分前後，驗收只要求腳底／shadow 各踩格心＋唔被石燈籠遮腳。

## 6. Acceptance Criteria（testable）
證據換算：每張截圖須寫明 stage box rect (x,y,w,h)，以 scale=boxW/1280 將 §2.3 設計 px 換算核對；容差格心 ±3 設計 px、token 中心 ±2。無 box rect／換算＝證據唔合格。
- AC-01：1280×720 實玩截圖兩張（移動高亮＋無高亮）＋844×390 一張；extents 符合 §2.1，左唔壓建築／燈架／圍欄主體、頂行唔入中央攤檔、右廣場有覆蓋；§5 清單外壓背景＝FAIL。
- AC-02：截圖逐個指認 §2.3 全部 9 單位（崔明軒用 Turn 2 後證據）腳底／token 中心／shadow 中心偏差喺容差內，唔准只計公式。
- AC-03：6 敵人 token 橢圓 bbox 兩兩交集面積=0（截圖量度或附計算數字）；token 中心＝格心。
- AC-04：7 prop 底邊中心、2 妖氣中心偏差喺容差內；崔明軒腳底＋shadow 可見，唔被石燈籠遮。
- AC-05：實際參數 col 斜率∈[0.32,0.36]、row 斜率絕對值∈[0.32,0.40] 附數字；格線同石紋／圍欄走向大致平行。
- AC-06：Phaser／Space 同一設定；至少一邊全尺寸截圖＋另一邊截圖／量度表，同一單位格心（設計 px）一致。
- AC-07：點擊／hover (0,0)、(11,0)、(0,8)、(11,8)、(5,4) 格心，回傳／tooltip (col,row) 逐個吻合；`worldToGrid` 對 5 格心回傳相同；棋盤外 null／無動作，唔 clamp。
- AC-08：diff 證明 `src/core/` 零改動；stage01.json 只改 `grid`，spawns／reinforcements／terrain／objectives 不變。
- AC-09：game/ `npm run typecheck`＋`npm run build` exit 0 附實際 output；Space client typecheck（如有）exit 0；`test:core` 通過，期望值更新至 70×24、origin(570,350)、skewX+4、token 36×20、sprite 70。
- AC-10：回報附改動檔案清單＋參數前後對照（grid 五參數、spriteScale、token 尺寸／錨點、propHeight）；用微調須申報＋overlay。
- AC-11：loading／背景失敗／資料錯誤行為不變；移動、攻擊、敵方階段、Turn 2 增援、勝負正常，無點唔中格／單位消失／HP 遮腳。

## 7. Data contracts
- `grid={cols:12,rows:9,projection:"isometric",tileWidth:70,tileHeight:24,originX:570,originY:350,skewX:4}`（微調限 §2.1）；其餘欄位內容不變。
- 格心公式只喺 `stageLoader.gridToWorld`：cx=originX+(col-row)*tileWidth/2+skewX*row，cy=originY+(col+row)*tileHeight/2；`worldToGrid` 逆運算、棋盤外 null；renderer 唔新增第二套公式。
- `UNIT_RENDER_STYLE` 一次定義 spriteScale=1.00、tokenWidthScale=0.52、tokenHeightScale=0.83、propHeight 0.66、lantern 高度係數 0.8、shadow／HP 比例不變，兩 renderer 共用。
- 錨點合約：sprite 錨點、token 中心、shadow 中心、prop 底邊中心、妖氣菱形（`tileCorners`）中心全部對正格心。

## 8. 交接
Developer 完成主 agent 即 publish 派 Reviewer；Reviewer／Tester 按 §6 逐條核，證據唔齊退回；入 Done 後自動 batch backup GitHub，成功 archive。
## Developer 開發紀錄
# Ticket #41 Developer 交回（第 1 輪）

Reuse 既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`（v43 → 等主 agent publish，`createdSpaceSlug` 留空）。用 Designer 目標參數，**無微調**；Developer 以背景圖疊加 overlay（1280×720 設計空間，108 格＋9 單位＋7 prop 框＋2 妖氣中心）核實：棋盤主體落中央石廣場，僅 §5 清單空置邊緣格輕觸燈籠架底／左圍欄石燈籠／右石燈籠攤檔西緣／南圍欄北側，敵人 token 無重疊。

## 參數前後對照（AC-10）
| 參數 | 前 | 後 |
|---|---:|---:|
| tileWidth×tileHeight | 87×29 | **70×24** |
| originX, originY | 599, 252 | **570, 350** |
| skewX | -6 | **+4** |
| board extents | x156.5–1124, y237.5–542 | **x289–988, y338–590** |
| spriteScale（display） | 1.15（100px） | **1.00（70px）** |
| token | 圓形 Ø45，底邊＝格心 | **扁橢圓 36×20，中心＝格心** |
| propWidth×propHeight | 80×68 | **64×46**（stone_lantern **64×37**，×0.8） |
| shadow outer/core | 45×14 / 30×9 | 36×11 / 24×7（比例不變） |
| HP bar | 52×4 | 42×4（比例不變，頂邊 shadow 底下 3px） |
| sprite 錨點（Space） | translate(-50%, -anchor.y) | **translate(-anchor.x, -anchor.y)**，同 Phaser setOrigin 一致 |

斜率：col 12/35=0.343 ∈[0.32,0.36]；row 12/31=0.387 ∈[0.32,0.40]（AC-05）。Token 唔重疊：對角向量 (4,24) 歸一化 1.45>1，core-checks 逐對驗證 6 敵人 bbox 交集=0（AC-03 數字證明；截圖證據留 Reviewer/Tester 按 §6）。

## 改動檔案 → Acceptance Criterion
- `game/public/stages/stage01.json` — 只改 `grid` 五參數至 §2.1 目標（AC-01/05/08）；非 grid 內容 hash 前後相同（sha256 409da48e…），spawns/reinforcements/terrain/objectives 不變。
- `game/src/stages/renderStyle.ts` — `UNIT_RENDER_STYLE` 一次定義 spriteScale=1.00、tokenWidthScale=0.52、tokenHeightScale=0.83、prop {0.92, 0.66, lantern 0.8}；刪除舊 `tokenScale` 圓形路徑（AC-02/03/04/06，§7）。
- `game/src/stages/stageLoader.ts` — 只改 `tileRenderSizes`（＋其 interface/註解）：回傳 spriteDisplay/tokenWidth/tokenHeight/HP/shadow/propWidth/propHeight/lanternPropHeight，全部由共用 style 衍生、Math.round（AC-06/09）。`gridToWorld`/`worldToGrid` 公式零改動。
- `client/src/App.tsx` — token 改扁橢圓 `translate(-50%,-50%)` 中心對格心、內鑽石同心（clip-path 菱形 38%）；sprite 改用 anchor.x；stone_lantern 用 lanternPropHeight（AC-02/03/04/06）。
- `game/src/scenes/BattleScene.ts` — Phaser token 改 `add.ellipse` 圓心＝格心、內鑽石同心 38%；stone_lantern 用 lanternPropHeight；HUD band 註解更新新 extents（AC-02/03/04/06）。
- `game/tests/core-checks.ts` — 期望值更新至 70×24、origin(570,350)、skewX+4、token 36×20、sprite 70、prop 64×46/37、extents/格心/斜率；新增 §2.3 全部 18 個單位/地形格心表＋敵人 token 兩兩唔重疊檢查（AC-02/03/07/09）。

`src/core/` 零改動（8 檔案 sha256 前後 diff 無差異，AC-08）。`game/dist/**` 無手改（build 產物由 `npm run build` 重新產生，未列入 changedFiles）。

## 本地驗證（實際 output，AC-09）
- `game/ npm run typecheck` → exit 0（`tsc --noEmit` 無輸出）
- `game/ npm run build` → exit 0（vite v5.4.21，40 modules transformed，built in 7.30s；僅既有 chunk-size warning）
- Space client `bun run typecheck`（client+server）→ exit 0
- `game/ bun run test:core` → **core-checks: 213 checks PASS**（含四角+中心 worldToGrid 回傳吻合、棋盤外 null、108 格 round-trip）
- `game/ bun run test:blink` → 124 checks PASS（回歸）

## 交接
等主 agent publish（blockedKind=publish_pending）；publish 後即 call recordPublish（見 escalation）再派 Reviewer。Reviewer/Tester 需按 §6 補 1280×720 高亮+無高亮、844×390 實玩截圖連 stage box rect 換算逐個核 §2.3 格心（AC-01/02/04/06/11 截圖部分未喺 Developer 本地證據內）。
## Reviewer 報告（APPROVED）
# Ticket #41 Reviewer — APPROVED（鎖定版本 v45）

## 結論
Zero blockers。Developer 用 Designer 目標參數、無微調，改動範圍同 spec §0/§7 一致；可以入 Testing。截圖類證據（AC-01/02/04/06/11 實玩部分）按交接由 Tester 喺 v45 補齊逐個核，唔係今輪 diff 嘅 blocker，但 Tester 證據唔齊唔可以 PASS。

## Findings（按 severity）

### Blocker
- 無。

### Major
- 無。

### Minor
1. **HP bar 頂邊間距 3.5px 而非 spec 寫嘅 3px（捨入）** — `game/src/stages/stageLoader.ts:255-256` `hpBarTopOffset = Math.round(shadow.outerHeight/2)+3`，shadow outer 高 11 → offset 9，shadow 底喺格心+5.5，實際 gap 3.5px。風險：純視覺 0.5px，唔遮腳、喺 AC 容差外亦無量度要求。建議：唔使改；若日後追求精確可用 `shadow.outerHeight/2+3` 唔 round。
2. **Phaser token 描邊令有效尺寸略大過 Space** — `game/src/scenes/BattleScene.ts:704-706` `add.ellipse(36,20)` + `setStrokeStyle(2)`，Phaser stroke 以邊界為中心向外擴約 1px（有效約 38×22）；Space `client/src/App.tsx:1118-1122` border-2 喺 border-box 內（36×20）。風險：兩 renderer token 外框差約 2px；已核對唔影響 AC-03——對角敵人 dy=24 > 22，bbox 仍不交、橢圓歸一化 (4/38)²+(24/22)²>1。建議：可接受；如要像素一致，Phaser 改 ellipse 34×18 + stroke 2。
3. **Prop 實際繪製頂低過 propHeight 盒頂** — 兩邊 prop 幾何最高點約 -0.86~0.88×ph（`client/src/App.tsx:1030-1045` 石燈籠 knob -0.86ph、`game/src/scenes/BattleScene.ts:600-615` 同步），即石燈籠實際高約 35px 而非盒高 37px。風險：無，方向上更唔遮崔明軒腳（格心 (481,410) vs 燈籠 (489,458) 頂約 y423）；只係「37px」係盒高唔係墨跡高，Tester 量度時要知。建議：唔使改，Tester 按腳底可見核 AC-04。

## Spec adherence 核對（逐項）
- **Grid（§2.1/§7）**：`game/public/stages/stage01.json` grid = 12×9 isometric、tileWidth 70、tileHeight 24、origin(570,350)、skewX +4， exactly 目標值無微調；terrain/spawns/reinforcements 座標同 spec §2.3 對照一致（攤檔 (4,0)/(6,0)/(9,6)/(10,6)、燈架 (5,0)、石燈籠 (3,6)/(8,6)、妖氣 (1,1)/(10,2)、敵人 6 隻座標不變），無改 spawn/玩法。
- **共用 render 設定（§2.2/§7）**：`game/src/stages/renderStyle.ts:13-26` 一次定義 spriteScale 1.00、tokenWidthScale 0.52、tokenHeightScale 0.83、prop {0.92, 0.66, lantern 0.8}；舊 `tokenScale` 圓形路徑已刪（全 repo grep 無殘留、無舊參數 87/599/252 寫死）。`stageLoader.ts:245-264` `tileRenderSizes` 全部由共用 style 衍生 + Math.round，回傳 sprite 70、token 36×20、HP 42×4、shadow 36×11/24×7、prop 64×46、lantern 37，同 spec 一致；`gridToWorld`/`worldToGrid` 公式無改（`stageLoader.ts:50-95`），renderer 無第二套公式。
- **Token 錨點（AC-02/03）**：Space `client/src/App.tsx:1110-1135` 扁橢圓 `translate(-50%,-50%)`、中心＝格心、內鑽石 38% 同心；Phaser `BattleScene.ts:700-720` `add.ellipse(center)` 圓心＝格心、內鑽石 dx/dy=0.19×token 同心。舊底邊＝格心錨點已消除。
- **Sprite 錨點（AC-02/06）**：Space `App.tsx:1161` 改 `translate(-anchor.x*100%, -anchor.y*100%)`，同 Phaser setOrigin(anchor.x, anchor.y) 一致，唔再寫死 50%。
- **Prop（AC-04）**：兩邊 stone_lantern 用 `lanternPropHeight`（`App.tsx:973`、`BattleScene.ts:531`），prop 底邊中心＝格心（translate(-50%,-100%) / foot 座標），depth obstacleDepth 不變。
- **斜率/extents（AC-01/05 數字部分）**：col 步進 (+35,+12) 斜率 0.343∈[0.32,0.36]；row 步進 (-31,+12) 斜率 0.387∈[0.32,0.40]；extents x289–988、y338–590 喺 spec box 內，tests 有斷言（`core-checks.ts:579-582`）。
- **點擊逆運算（AC-07 數字部分）**：core-checks 含四角+中心 worldToGrid 回傳、棋盤外 null、108 格 round-trip。
- **範圍（AC-08）**：改動只限申報 6 檔案，全部喺 spec §0 允許上限內；`src/core/` 無改動證據同 Developer hash 申報一致，grep 無 core 相關參數滲入。
- **Regression**：shadow/HP 比例、depth offsets、ambient、loading/error 路徑無改；token 由圓改橢圓只影響無 sprite 單位 marker，acted/KO 表現保留（`App.tsx` opacity、`BattleScene.ts` setAlpha）。無新增權限閘門、無安全面改動（純渲染參數，無輸入/網絡/儲存變更）。

## 驗證（Reviewer 實跑）
- `game/ bun run test:core` → **213 checks PASS**（含 §2.3 全部 18 格心、敵人 token 兩兩不重疊、extents、四角+中心 worldToGrid、棋盤外 null）。
- Grep 核對：無 `tokenScale`、無舊圓形 token、無舊 grid 數字寫死喺 renderer。
- Developer 申報 typecheck/build/test:blink exit 0，diff 內容同申報一致，無矛盾。

## 交 Tester 注意
AC-01/02/04/06/11 截圖證據未喺 Developer 交回內：Tester 須喺 v45 補 1280×720（高亮+無高亮）+ 844×390 實玩截圖、寫明 stage box rect 並換算逐個核 §2.3 格心（含 Turn 2 崔明軒腳底唔被石燈籠遮）、§5 清單外壓背景即 FAIL。
## Tester 測試結果（PASS）
# Ticket #41 Tester Report — PASS（鎖定 v45, generation 3）

獨立驗證（只測試、無改 code；`game/` 僅 `npm ci` 裝依賴）。證據目錄 `~/workspace/ticket-41-tester/`（截圖＋log＋playwright scripts）。

## Executed commands / actual results
- `game/ npm ci` exit 0（初跑 typecheck 因缺 node_modules 報 TS2688 vite/client，裝依賴後重跑通過——環境問題非 code 問題）。
- `game/ npm run typecheck` → exit 0（tsc 無輸出）。
- `game/ npm run build` → exit 0（vite 5.4.21，40 modules，built 9.10s，僅既有 chunk-size warning）。
- Space `bun run typecheck`（client+server）→ exit 0。
- `game/ bun run test:core` → **213 checks PASS** exit 0（含 §2.3 全部 18 格心、敵人 token 兩兩唔重疊、extents、四角+中心 worldToGrid、棋盤外 null、108 格 round-trip）。
- `game/ bun run test:blink` → **124 checks PASS** exit 0（回歸）。
- `grep -rn tokenScale client/src game/src game/tests` → 無結果（舊圓形 token 路徑已刪）。
- 獨立 python 重算：四角格心 (570,350)/(955,482)/(322,446)/(707,578)、中心 (621,458)；col 斜率 0.343、row 斜率 0.387；6 敵人 15 對 token bbox 交集全部 = 0（最近對角 dx=4,dy=24）。

## 實玩截圖 + DOM 量度（stage box rect 換算）
Space client 本地 serve `.space-build`（v45 build），playwright chromium。
- **1280×720 無高亮** `space-1280-nohighlight.png`、**移動高亮** `space-1280-highlight.png`（選沈孤舟，藍格 47 格）：stage box rect=(80,199,784,441)，scale=0.6125。棋盤主體落中央石廣場，左角離開左建築/燈架/圍欄主體，頂行唔入中央攤檔，右廣場有覆蓋（敵人/攤檔 prop/妖氣格喺右中），高亮唔再偏左壓燈架圍欄；§5 清單外無壓背景。
- **844×390 landscape** `space-844x390.png` + stage-box element shot `space-844-stagebox.png`：box=(16,0,812,456.75)，scale=0.6344，等比無拉伸，DOM 換算格心同 1280 一致（偏差同下表）。
- **DOM 逐個量度**（design px，容差格心 ±3/token ±2）：shadow 中心偏差全部 ≤0.7px——沈孤舟 (485.4,433.6) vs (485,434)、白璃 (547.2,409.8) vs (547,410)、6 敵人 (752.7,457.6)/(725.8,493.4)/(629,505.3)/(791.6,493.4)/(729.8,517.3)/(795.6,517.3) vs spec 表偏差 ≤0.7。敵人 token 實測 35.9×19.9 design px（≈36×20）、中心同 shadow 中心重合、6 個 token 兩兩 bbox 無交集（量度 script 另含 shadow 橢圓，交集只出現喺同一單位 shadow/token 之間，非敵人間）。Sprite 70×70 design px，沈/白 sprite 中心 x 同格心一致。HP bar 42×4、置中於格心、頂邊喺 shadow 底下（沈 top y=442.6 vs 格心 434），唔遮腳。
- **Turn 2 崔明軒** `space-stagebox-turn2b.png`：結束回合→敵方階段（6 敵人移動 log）→第 2 回合崔明軒登場 (1,4)，shadow 中心 (481.4,409.8) vs (481,410) 偏差 0.4/0.2，sprite 70×70，截圖腳底+shadow 可見、唔被 (3,6) 石燈籠 prop 遮（prop 喺其右下、頂低過腳底）。
- **Prop/妖氣**：截圖 7 prop（4 攤檔盒、燈架、2 石燈籠）底邊落各自格位、2 紫色妖氣菱形中心對 (574,374)/(858,494) 格位（core-checks 18 格心表數字核實；prop 無 data attr 故以截圖+core 數字為證）。
- **點擊/hover AC-07**：hover (0,0)/(11,0)/(0,8)/(11,8)/(5,4) 格心 tooltip 逐個回傳相同 (col,row)；棋盤外 (60,60) 無 tooltip（null/無動作，唔 clamp）。選沈孤舟→點 (3,5) 成功移動，log「沈孤舟 移動至 (3,5)」，停低 shadow 中心 (520.3,445.6) vs 格心 (520,446)。
- **Phaser AC-06**：`game/dist` serve 後全尺寸 1280×720 截圖 `phaser-battle-1280.png` + 選沈高亮 `phaser-battle-highlight.png`（canvas 1280×720 @0,0，design px=截圖 px）：單位/token/prop/妖氣位置同 Space 一致，token 扁橢圓唔重疊，高亮喺中央廣場。兩邊共用同一 grid+UNIT_RENDER_STYLE（grep 無第二份寫死、無舊參數）。
## AC 逐項
- AC-01 PASS：三張截圖齊（高亮/無高亮/844），extents x289–988/y338–590，左唔壓建築燈架圍欄主體、右廣場有覆蓋。
- AC-02 PASS：9 單位（含 Turn2 崔）shadow/token 中心偏差 ≤0.7 design px，截圖+DOM 逐個核。
- AC-03 PASS：6 敵人 token 36×20、中心=格心、15 對 bbox 交集=0（DOM+獨立重算+core）。
- AC-05 PASS：col 0.343∈[0.32,0.36]、row 0.387∈[0.32,0.40]，格線同街道走向大致平行（截圖）。
- AC-06 PASS：Phaser 全尺寸截圖 + Space DOM 量度，同一單位格心一致。
- AC-07 PASS：四角+中心 hover 全中，棋盤外無動作；worldToGrid core 213 checks 內。
- AC-08 PASS（範圍內證據）：stage01.json grid=70×24/origin(570,350)/skewX+4，spawns/reinforcements/terrain 座標同 spec §2.3 一致無改玩法；本地無 git repo 故 src/core 零改動以 Developer hash 申報+Reviewer 核對+grep 無 core 參數滲入為據，Tester 無發現矛盾。
- AC-09 PASS：typecheck/build/client typecheck/test:core 全部 exit 0 附實際 output（log 喺證據目錄）。
- AC-10 PASS：Developer 參數前後對照齊，無微調（實測值同目標一致）。
- AC-11 PASS：移動、敵方階段、Turn2 增援實玩正常，無 pageerror、無點唔中格/單位消失/HP 遮腳；loading/錯誤路徑無改動（Reviewer 核對）+blink 回歸通過。攻擊/勝負未逐一實玩到終局，以 core-checks 213 項（含戰鬥邏輯）覆蓋，src/core 零改動。

## 結論
**PASS** — 全部 AC 有 observed outputs 證明，無 failure，無需 reproduction steps。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish：reuse 既有 Space da-tang-zhen-yao-si-chang-an-ye-xing（createdSpaceSlug 留空，唔建 duplicate）。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=41、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=[game/public/stages/stage01.json, game/src/stages/renderStyle.ts, game/src/stages/stageLoader.ts, client/src/App.tsx, game/src/scenes/BattleScene.ts, game/tests/core-checks.ts]、affectedAreas=[stage01-grid, unit-render-style, token-rendering, prop-rendering, sprite-anchor]、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
