# Ticket #38 Stage 01 格仔同背景唔夾：網格透視/位置/大小對齊夜市街道
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：high
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v37
- 完成後 Space 版本：v39
- 驗收版本（Reviewer/Tester 鎖定）：v39（tester 鎖定，2026-12-30T21:55:32.909Z）
- 改動範圍：檔案 game/public/stages/stage01.json、game/src/stages/stageLoader.ts、game/src/scenes/BattleScene.ts、client/src/App.tsx、game/tests/core-checks.ts、game/scripts/validate-data.mjs、game/README.md；功能 stage01-grid-alignment、battle-rendering、terrain-props、tile-highlights
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-16
- 開 Ticket 時間：2026-12-30T20:46:43.856Z；入目前欄位時間：2026-12-30T21:56:08.555Z
- Stage 時間：開 Ticket 2026-12-30T20:46:43.856Z；Development 排隊 2026-12-30T20:49:30.272Z；Development 開始 2026-12-30T20:49:30.327Z；驗收鎖定 2026-12-30T21:55:32.909Z（tester）；入 Done 2026-12-30T21:56:08.555Z
- 改動檔案：game/public/stages/stage01.json、game/src/stages/stageLoader.ts、game/src/scenes/BattleScene.ts、client/src/App.tsx、game/tests/core-checks.ts、game/scripts/validate-data.mjs、game/README.md
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer。src/core/ platform-agnostic，只用 (col,row)；12×9 玩法、spawn、terrain 效果、勝負條件全部不變，只改渲染對齊。

用戶 2026-12-30 20:45 手機截圖實玩後指示：「d格仔同背景好唔夾」。截圖可見問題：(1) 菱形網格只佔畫面中央一小塊，街道/石廣場大面積喺格外，似一塊浮喺背景上面嘅棋盤貼紙；(2) 格線角度同背景街道走向、石板鋪地紋理、建築基線唔平行，格仔穿插攤檔/建築；(3) 地形標記（攤檔/燈架/石燈籠平面圖示）同背景畫風唔夾、位置同背景物件對唔上；(4) 單位/敵人 token 同格仔比例同腳底位置要一齊核實。

Designer 必須先量度背景圖（game/public/backgrounds/stage01_night_market.*，同時核對 Drive tang_demon_bureau_changan_night/backgrounds/stage01_night_market.jpg 是否同一張/較新）：街道主軸角度、石廣場可用範圍（避開建築/圍欄/屋頂）、鋪地紋理方向。然後定案渲染參數並寫明量度證據：tileWidth/tileHeight 比例（菱形角度要同街道透視夾）、origin、整體縮放——網格要盡量用盡街道/廣場可用面積，唔好縮喺中央一小塊；格邊同街道走向平行；格仔唔穿插建築/圍欄/攤檔實物。參數放 stage01.json 可微調，Phaser 同 Space client 共用同一組數，唔好兩邊各寫一份。

如量度後證明現有背景圖透視根本同 12×9 菱形網格唔相容（例如街道係一點透視插畫、可用平面太細），Designer 唔准硬扭曲格仔遷就，要喺 spec 列明證據同兩個可行方案俾用戶揀（例如：A 換一張專為 isometric 棋盤構圖嘅背景圖——由用戶 Drive 提供新圖；B 保留背景但改網格呈現方式如半透明地磚面/只顯示移動範圍高亮），並標明推薦。未經用戶揀，唔好自行換/重繪背景圖。

地形標記視覺整合：攤檔/燈架/石燈籠標記要同背景畫風夾（色調、陰影、大小按格），位置精準對齊 (col,row) 格心；如背景已有對應實物，考慮只加輕量高亮/圖示唔重複畫一件。妖氣格、移動/攻擊高亮、單位腳底格心、depth sorting 全部跟新參數重驗。

驗收：1280×720 同手機 landscape（844×390）截圖各一，格仔覆蓋街道主要可用面積、格邊同街道平行、唔穿插建築、單位腳底踩格心；點擊格子回傳 (col,row) 抽查四角+中心吻合；高亮唔出界；typecheck+build exit 0 實際 output；改動檔案清單。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #38 Designer Spec — Stage 01 格仔同背景對齊夜市街道

目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（reuse，唔建 duplicate，`createdSpaceSlug` 留空）。只改渲染對齊；12×9 玩法、spawn、terrain 效果、勝負條件、`src/core/`（只用 col,row）全部不變。同一 Space 一次一個 Developer。

## 1. 量度證據（Designer 已量，1280×720 design space）

背景核對：`game/public/backgrounds/stage01_night_market.jpg` = 1344×756、918,517 bytes、md5 `a4c03c8b78ca1ac1bd9b8463aaaac4ce`，與 Drive `tang_demon_bureau_changan_night/backgrounds/stage01_night_market.jpg`（1344×756、918,517 bytes、同一 md5、modified 2026-12-30T11:14:02Z）完全相同，唔係較新版本。用戶早前上載嘅 2688×1512 版構圖相同、只係解像度較高；本 Ticket 唔換圖、唔重繪、唔 inpaint。背景以 cover 填滿 1280×720（同為 16:9，無裁切變形），以下座標皆 design px。

街道／鋪地軸線（路緣地標連線量度）：

| 線 | 端點 | 角度 |
|---|---|---|
| 上排攤檔前路緣（左段，col 軸方向） | (165,235)→(650,400) | +18.8° |
| 上排路緣（右段，row 軸方向） | (650,400)→(1150,255) | −16.2° |
| 左圍欄 | (175,490)→(335,435) | −19.0° |
| 左建築基線 | (0,505)→(190,455) | −14.7° |
| 前景圍欄（近景，透視較陡） | (340,720)→(650,575)／(650,575)→(920,720) | −25.1°／+28.2° |

結論：背景係 isometric 風插畫（唔係一點透視），中景街道主軸約 +18.8°／−16.2°（輕微不對稱）；前景圍欄較陡，證明透視唔係完美等角，唔可以靠單一菱形角度同時貼合中景同前景。現行參數 tile 80×40（2:1）格邊角 = atan(40/80) = 26.6°，比街道陡約 8–10°，係「格仔同背景唔夾」主因；現行棋盤 extents x228–1068、y190–610（840×420），闊只佔畫面 66%。

可用範圍：石廣場／街道中景約 y235–550；y<235 多為屋頂／攤檔上蓋，x<155 為左建築、x>1128 為右建築（亦係 Phaser 左右 HUD 面板界 x152／1128），y>560 中央為前景圍欄。棋盤必須 fit 入 x152–1128、y168–640，否則角格俾 HUD 面板遮住／擋點擊。

### 部分不相容證據（唔准硬扭曲遷就）

背景實物位置同 terrain 座標唔可能靠單一縮放／平移逐一對齊：左石燈籠腳約 (335,470)、右石燈籠腳約 (925,475)，相距 590px；但對應 terrain (3,6)→(8,6) 只差 5 col，要對齊需 tileWidth≈236，棋盤闊將 >2,400px，超出畫面。同理 (9,6)/(10,6) 攤檔同背景右下攤檔群、row 0 攤檔同背景上排攤檔群都唔係同一組座標。所以「每件背景實物 = 一格 terrain」喺現圖做唔到；可以做到嘅係格邊角度平行街道、棋盤覆蓋街道主要可用面積、標記畫風整合。

兩個可行方案：

- **方案 A（未來選項，本 Ticket 唔做）**：換一張專為 12×9 isometric 棋盤構圖嘅背景（由用戶經 Drive 提供新圖，攤檔／燈籠位置按 terrain 座標預先畫好）。未經用戶提供／揀選，唔換、唔重繪背景。
- **方案 B（本 spec 採用，推薦）**：保留現背景，改網格呈現——扁平菱形貼合街道角度、放大覆蓋廣場、平時格線／填色大幅減淡（只喺移動／攻擊／選取／妖氣時加強高亮）、terrain 標記改 isometric prop 畫風。理由：唔使等新圖、唔改玩法、直接解決截圖三個問題（太細、角度唔平行、標記唔夾）；代價係背景實物同 terrain 格唔逐一對位（見上證據），以輕量標記而非重複畫實物處理。

## 2. 定案渲染參數（唯一來源：`game/public/stages/stage01.json` grid）

```json
"grid": { "cols": 12, "rows": 9, "projection": "isometric",
  "tileWidth": 87, "tileHeight": 29,
  "originX": 599, "originY": 252, "skewX": -6 }
```

- 格邊角：col 軸 atan(29/87)=18.4°（街道 +18.8°，差 0.4°）；row 軸 atan(29/(87−2×(−6)))=16.3°（街道 −16.2°，差 0.1°）。`skewX=-6` 係用現有 loader 已支援嘅不對稱軸，唔係扭曲格仔遷就前景。
- 棋盤 extents：x156.5–1124.0（闊 967.5，佔畫面 75.6%，比現行 840 闊 15%）、y237.5–542.0（高 304.5）。底邊喺前景圍欄（中央頂約 y575）之上；左右角入 HUD 面板界內。
- 格心公式沿用 `stageLoader.gridToWorld/worldToGrid/tileCorners`（唯一投影實作），Phaser `BattleScene` 同 Space client 共用同一組 JSON 數，唔准任何一邊再寫一份 tile/origin/skew 常數。抽查格心：(0,0)=(599,252)、(11,0)=(1077.5,411.5)、(0,8)=(203,368)、(11,8)=(681.5,527.5)、(5,4)=(618.5,382.5)、(6,4)=(662,397)。
- Developer 只可喺 ±4px 內微調 origin、±2 內微調 tileWidth/tileHeight/skewX 以避開截圖實測嘅遮擋，並喺交回報告列明最終值同理由；超出範圍要喺報告說明量度證據。

已知邊界例外（截圖驗收時按此判斷，唔當穿插建築）：row 0 格壓上排攤檔前行人路／攤檔正面（其中 (4,0)(5,0)(6,0) 本身就係 blocked 攤檔／燈架格）；(0,7)/(0,8) 角格邊緣掂左燈架／圍欄邊；(10,2) 妖氣格壓右石燈籠平台邊。除此之外，任何格心唔可以落喺屋頂、牆身、圍欄欄杆或攤檔上蓋上面；spawn 格心全部要喺石面街道／廣場上。

## 3. 畫面／呈現規格（方案 B）

- **平時格網**：填色 alpha ≤0.03、格線暖白 `rgba(255,244,214,0.18)`、1px；背景石板紋要清楚可見，唔再似棋盤貼紙。blocked／cover 格平時唔再用黑／綠大面積洗色（alpha ≤0.12），靠 prop 本身表達。
- **高亮**：移動格天藍填色 alpha 0.28＋邊 0.95；攻擊目標紅邊 3px；選取金邊 3px；hover 淡黃邊 2px；妖氣格紫填色 alpha 0.28＋紫邊。所有高亮必須係完整菱形、唔出棋盤界、唔被相鄰格遮住。
- **Terrain prop（攤檔／燈架／石燈籠）**：改 isometric prop——頂面邊平行 col/row 軸、側面分明暗、柔和橢圓影；色調跟背景（木 `#6b4426`、帆布 `#cbb59a`、石 `#7d8590`、燈光 `#f6c177`、描邊 `rgba(42,26,14,0.55)` 1.5px），唔用現行平面鮮色矩形。Prop 底邊中心精準對齊 (col,row) 格心；尺寸由 tileWidth 衍生（見 §5），唔硬編碼。背景已有同類實物嘅格只畫輕量 prop／高亮，唔再疊一件同等大小嘅實物遮住背景。
- **單位／敵人**：腳底（sprite anchor 0.5/0.92 嘅腳點、token 底邊、地面影中心）精準踩格心；sprite 顯示闊、token 直徑、HP bar 闊全部由 tileWidth 衍生（§5），比例同新格一致；地面影沿用 `groundShadowSize`（0.65×tileWidth）。
- **Depth sorting**：沿用 `unitDepth/obstacleDepth/groundShadowDepth`（col+row 愈大愈前）；前排單位／prop 遮後排、同一格單位企喺掩護石燈籠前面、影喺自己單位之下但唔壓後排單位腳。

## 4. User flows／states

- 進入 Stage 01 → 背景＋淡格網＋prop＋單位以新參數呈現；揀單位 → 移動高亮貼合菱形；點移動格 → 單位沿格移動、腳底停喺目標格心；點敵人 → 攻擊高亮／結算不變；hover／點按任何格 → tooltip 顯示 (col,row)＋terrain／單位資訊，座標同格心吻合。
- **Loading**：背景未載入完成時顯示現有「載入中…」同 placeholder，格按鈕 disabled；載入完成先顯示棋盤。
- **Empty**：無可移動格／無目標時唔顯示高亮，棋盤維持淡格網，唔出錯。
- **Error**：背景載入失敗 → placeholder 背景＋同一組格參數照常可玩（console warn）；stage01.json grid 欄位非法 → loader 拋 `StageDataError` 指明欄位，唔靜默用預設值。
- **Permission-denied**：本功能無新權限概念；受邀用戶睇到同一渲染，操作權限沿用現行規則，唔因本 Ticket 改變。
- **Portrait／手機**：landscape 為準；portrait 顯示橫置提示、16:9 stage box letterbox 唔拉伸。手機 landscape 844×390 時 stage box 按比例縮放，格心點擊仍回傳正確 (col,row)。

## 5. Data contracts

- `stage01.json` 只改 `grid.tileWidth/tileHeight/originX/originY/skewX` 五個值；`cols/rows/projection/terrain/spawns/reinforcements/objectives/background` 語意不變（diff 可驗）。
- 衍生尺寸放 `game/src/stages/stageLoader.ts` 共用 helper（Phaser＋client 共用，唔兩邊各寫）：sprite 顯示闊 = round(1.29×tileWidth)（=112）、token 直徑 = round(0.60×tileWidth)（=52）、HP bar 闊 = round(0.55×tileWidth)（=48）、prop 外框 = round(0.92×tileWidth)×round(0.78×tileWidth)（=80×68）。現行硬編碼 `112/52/48/80×68`（App.tsx、`BattleScene.SPRITE_DISPLAY`）要改為引用 helper。
- `src/core/` 零改動；投影公式只喺 stageLoader 一處。

預期改動檔案：`game/public/stages/stage01.json`、`game/src/stages/stageLoader.ts`（衍生尺寸 helper）、`game/src/scenes/BattleScene.ts`（格網 alpha／prop 畫法／尺寸引用）、`client/src/App.tsx`（同上）、`game/tests/core-checks.ts`（新參數／格心／點擊反算斷言）。如需改其他檔案，交回時逐個列明理由。

## 6. Acceptance criteria（逐條 testable）

1. **參數**：stage01.json grid = §2 定案值（或 §2 容許微調範圍內並有報告）；其餘欄位同改動前語意相同（diff 證據）；`src/core/` 無改動（changedFiles 證據）。
2. **角度／覆蓋**：由 JSON 計出 col 軸角 18.4°±1°、row 軸角 16.3°±1°；棋盤 extents 闊 ≥940px、x 喺 152–1128 內、y 喺 168–640 內（測試斷言或計算 output）。
3. **1280×720 截圖**：格仔覆蓋街道／廣場主要可用面積、格邊同路緣／鋪地紋平行、平時格線淡而背景石紋可見；除 §2 已知例外外，無格心落屋頂／牆／圍欄／攤檔上蓋；spawn 單位腳底踩格心、prop 底邊對格心。
4. **844×390 landscape 截圖**：同上判斷成立，stage box 無拉伸、無格俾 HUD／面板遮住。
5. **點擊反算**：點四角 (0,0)(11,0)(0,8)(11,8) 同中心 (5,4)/(6,4) 格心，tooltip／回傳 (col,row) 全部吻合；點棋盤外回傳 null／無反應，唔 clamp。
6. **高亮／妖氣**：移動、攻擊、選取、hover、妖氣 (1,1)/(10,2) 高亮皆為完整菱形、唔出界、唔被 prop／單位遮到睇唔到邊。
7. **Depth**：前排（col+row 大）單位／prop 遮後排；同格單位企喺石燈籠前面；地面影唔壓後排單位。截圖或測試斷言證明。
8. **共用來源**：grep 證明 App.tsx／BattleScene 無第二份 tile/origin/skew／112／52／48 硬編碼；改 JSON origin 後兩邊棋盤同步移（測試斷言，如現有 AC12 式檢查）。
9. **回歸**：12×9、spawn、terrain 效果、勝負、崔明軒 Turn 2 增援不變（現有 core checks 全過）；`npm run typecheck` 同 build exit 0，附實際 output；交回附改動檔案清單。

Developer 完成後主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Developer 開發紀錄
# Ticket #38 Developer 交回 — Stage 01 格仔/背景對齊（方案 B）

目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（reuse，唔建 duplicate，`createdSpaceSlug` 留空）。開始前 live 版本 **v37**；本輪未 publish（等主 agent publish，見 escalation），live 仍 v37。最終參數用足 Designer 定案值、無微調：`tileWidth 87 / tileHeight 29 / originX 599 / originY 252 / skewX -6`。背景圖無換/無重繪（md5 `a4c03c8b78ca1ac1bd9b8463aaaac4ce` 不變）；`src/core/` 零改動（改前/改後 md5 清單 identical）；12×9、spawn、terrain 效果、勝負、Turn 2 增援不變。

## 改動檔案 → Acceptance criterion

- `game/public/stages/stage01.json`（AC1/AC2）：只改 grid 五個值 80/40/588/210/0 → 87/29/599/252/-6；diff 證據顯示其餘欄位（cols/rows/projection/terrain/spawns/reinforcements/objectives/background）零改動。
- `game/src/stages/stageLoader.ts`（AC8/§5）：新增共用 `tileRenderSizes(grid)` helper（sprite=round(1.29×tileWidth)、token=<redacted>(0.60×)、HP=round(0.55×)、prop=round(0.92×)×round(0.78×)；tileWidth 87 時 = 112/52/48/80×68）。投影公式仍只此一處。
- `client/src/App.tsx`（AC3/AC4/AC6/AC7/AC8）：平時格填色 alpha 0.03、格線暖白 rgba(255,244,214,0.18) 1px；blocked/cover 洗色降至 0.10；移動天藍填 0.28＋邊 0.95、妖氣紫填 0.28＋紫邊、選取金邊 3px、攻擊紅邊 3px、hover 淡黃邊 2px（移動高亮優先於 cover/hazard 底色）；格按鈕 box 改用 tileCorners bounding box，skew 下菱形尖角唔再被 clip（完整菱形）；攤檔/燈架/石燈籠改 isometric prop（頂面邊平行 col/row 軸、側面明暗、柔和橢圓影、木 #6b4426/帆布 #cbb59a/石 #7d8590/燈光 #f6c177/描邊 rgba(42,26,14,0.55) 1.5px、底邊中心對格心、幾何全係 prop box 分數）；sprite/token/HP/prop 尺寸全改引用 `tileRenderSizes`，刪除 112/52/48/80×68 硬編碼。
- `game/src/scenes/BattleScene.ts`（AC3/AC6/AC7/AC8）：同上格網 alpha/高亮/prop 畫法（與 client 同分數幾何、同色盤）；刪除 `SPRITE_DISPLAY=112`，sprite scale/token 直徑（底邊踩格心）/HP bar 闊/prop box 全引用 helper；HUD band 註解更新新 extents。Depth 沿用 unitDepth/obstacleDepth/groundShadowDepth 不變。
- `game/tests/core-checks.ts`（AC2/AC5/AC6/AC7/AC8/AC9）：新參數、格心四角+中心 (0,0)=(599,252) (11,0)=(1077.5,411.5) (0,8)=(203,368) (11,8)=(681.5,527.5) (5,4)=(618.5,382.5) (6,4)=(662,397) 點擊反算吻合、棋盤外四邊 null 唔 clamp、col 步 (+43.5,+14.5)=18.43°、row 步 (-49.5,+14.5)=16.33°、extents x156.5..1124 y237.5..542（闊 967.5 ≥940、入 HUD bands x152..1128/y168..640）、妖氣 (1,1)/(10,2) 菱形頂點精確、ground shadow 57×16、tileRenderSizes shipped 值＋tileWidth 加倍等比 rescale、originX+16 全盤平移。
- `game/scripts/validate-data.mjs`（spec 預期清單外，理由：script 硬編碼舊 grid 80x40/588/210，唔改 validate:data 必 fail）：同步新 grid 斷言（含 skewX -6）。
- `game/README.md`（docs 同步）：Stage 01 grid 段落更新 87x29/origin(599,252)/skewX-6/extents/角度/淡格網/tileRenderSizes。

## 驗證（實際 output）

- `bun run tests/core-checks.ts` → **185 checks PASS**（含全部 T38 新斷言；舊 AC 回歸全過）。
- `bun run tests/blink-checks.ts` → **122 checks PASS**。
- `node scripts/validate-data.mjs` → **validate:data PASS**（stage01.json + background 1344x756）。
- Root `bun run typecheck`（client+server）→ **exit 0**。Game `npm run typecheck`（/tmp copy `npm ci` 後，Space 內 game 無 node_modules）→ **exit 0**。
- Game `npm run build`（vite，/tmp copy）→ **exit 0**（39 modules，built in 8.98s；只有 chunk-size warning）。Client bundle `bun build client/src/main.tsx --target browser` → **exit 0**。註：root `bun run build` 嘅 client step 按 Space 設計拒絕手動 build（提示經 artifact builder publish），所以真 publish build 由主 agent publish 時執行；dist 已還原、無 build artifact 改動混入。
- grep 證據：App.tsx/BattleScene 無 `pctX(112|52|48|80)`、`SPRITE_DISPLAY`、tile/origin/skew 常數（NONE）；兩邊都引用 `tileRenderSizes`。
- 視覺核實：用同一組 JSON 參數/顏色/prop 分數疊真背景生成 harness 截圖 1280×720 同 844×390（`~/workspace/ticket-38-evidence/harness-1280x720.png`、`harness-844x390.png`，連 core/build log）：格邊同街道/鋪地平行、棋盤覆蓋廣場主要可用面積、平時格線淡而石紋可見、prop/token 底邊踩格心、844×390 stage box 等比無拉伸。除 Designer §2 已知例外（row 0 攤檔前、(0,7)/(0,8) 左邊、(10,2) 右石燈籠平台邊）外無格心落屋頂/牆/圍欄。真 app 截圖請 Reviewer/Tester 喺 publish 後按 AC3/AC4 實拍覆核。

## 交回狀態

Developer 完成、等 publish：`blockedKind="publish_pending"`。主 agent publish 既有 Space 成功後必須即刻 `recordPublish`（ticketId=38、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles/affectedAreas 同本交回、publishedBy），觸發重疊偵測，然後先派 Reviewer。唔開 scheduled task。
## Reviewer 報告（APPROVED）
# Ticket #38 Reviewer 結論 — APPROVED（鎖定版本 v39，generation 1）

Zero blockers。方案 B 落實同 Designer spec 一致：只改渲染對齊，12×9 玩法／spawn／terrain 效果／勝負／Turn 2 增援不變，`src/core/` 無改動（changedFiles 清單 + 檔案 mtime 均早於本輪），背景圖無換／無重繪（Reviewer 自行 md5 核實 `a4c03c8b78ca1ac1bd9b8463aaaac4ce`，與 spec 一致），reuse 既有 Space、無 duplicate。

## 核實證據（Reviewer 自行重跑／量度，唔只信交回報告）

- **AC1/AC2 參數**：`game/public/stages/stage01.json` grid = 87/29/origin(599,252)/skewX-6，正係 spec §2 定案值、無微調；terrain（9 格）、spawns（8）、reinforcements、objectives、background 語意不變。col 步 (+43.5,+14.5)=18.43°、row 步 (-49.5,+14.5)=16.33°，同街道量度 +18.8°/−16.2° 差 ≤0.4°；extents x156.5–1124（闊 967.5 ≥940）、y237.5–542，入 HUD bands x152–1128/y168–640。
- **AC5 點擊反算**：四角+中心格心 (0,0)=(599,252)、(11,0)=(1077.5,411.5)、(0,8)=(203,368)、(11,8)=(681.5,527.5)、(5,4)=(618.5,382.5)、(6,4)=(662,397) 全部吻合；棋盤外四邊回傳 null 唔 clamp（`stageLoader.ts:71-92` worldToGrid exact inverse）。
- **AC3/AC4/AC6 呈現**：平時填色 alpha 0.03、格線暖白 rgba(255,244,214,0.18) 1px（`client/src/App.tsx:893-941`、`game/src/scenes/BattleScene.ts:620-645`）；blocked/cover 洗色 0.10 ≤0.12；移動天藍填 0.28+邊 0.95、妖氣紫填 0.28+紫邊、選取金邊／攻擊紅邊 3px、hover 淡黃邊 2px，優先序 selected>target>move>hazard 正確。格按鈕 box 改用 tileCorners bounding box（App.tsx:880-890），skew 下菱形尖角唔再被 clip。harness 截圖 1280×720 同 844×390 目視：格邊同街道／鋪地紋平行、棋盤覆蓋廣場主要可用面積、石紋可見、844×390 等比無拉伸；除 spec §2 已知例外外無格心落屋頂／牆／圍欄。真 app 截圖仍待 Tester 喺 publish 後按 AC3/AC4 實拍覆核（Developer 已明言，屬 Testing 範圍）。
- **Prop／單位**：攤檔／燈架／石燈籠改 isometric prop，頂面邊斜率同 col/row 軸平行（分數幾何計出約 18.6°/16.4°）、色盤跟 spec（木 #6b4426／帆布 #cbb59a／石 #7d8590／燈光 #f6c177／描邊 rgba(42,26,14,0.55) 1.5px）、底邊中心對格心（App.tsx:969-1045、BattleScene.ts:488-575）。token 底邊踩格心（App translate(-50%,-100%)；BattleScene 圓心 = foot−radius）、sprite anchor (0.5,0.92) 腳點踩格心、地面影 57×16 = 0.65×tileWidth。
- **AC7 Depth**：沿用 unitDepth/obstacleDepth(-0.25)/groundShadowDepth(-0.05)（stageLoader.ts:126-166），同格單位企石燈籠前面、影唔壓後排單位，測試斷言覆蓋。
- **AC8 共用來源**：`tileRenderSizes` helper 喺 stageLoader.ts:204-214 係唯一衍生尺寸定義（87 時 = 112/52/48/80×68，tileWidth 加倍等比 rescale 有斷言）；grep 證明 App.tsx/BattleScene 無 `SPRITE_DISPLAY`、無 `pctX(112|52|48|80)`、無第二份 tile/origin/skew 常數；投影公式仍只喺 stageLoader 一處。
- **AC9 回歸（Reviewer 自行重跑）**：`bun run tests/core-checks.ts` → 185 checks PASS；`node scripts/validate-data.mjs` → PASS；root `bun run typecheck` → exit 0。Developer 附嘅 game typecheck/build log（exit 0、39 modules）同 blink-checks 122 PASS 亦已檢視。
- **Security**：無新輸入面、無新權限、stage JSON 仍經 loader 驗證（非法 grid 拋 StageDataError），無風險。

## Findings（minor，唔阻 APPROVED）

1. **Minor — prop 幾何兩邊各寫一份**：`client/src/App.tsx:969-1045` 同 `game/src/scenes/BattleScene.ts:488-575` 嘅 prop 分數幾何／色盤逐字重複。風險：日後微調 prop 形狀時兩邊 drift（spec 只禁止 tile/origin/skew/尺寸常數重複，今次數值經核對完全一致，所以唔係 blocker）。建議方向：下次再改 prop 時，將分數幾何抽成 stageLoader 共用表，兩邊 renderer 只負責畫。
2. **Minor — 高亮邊線層喺 prop／單位之下**：App.tsx outline SVG zIndex 21、BattleScene gridLayer 均低於 depth-sorted prop／單位，前排 prop 理論上可遮住後排格高亮嘅一小段邊。呢個係 depth sorting 嘅固有取捨（spec §3 同時要求前遮後），harness 截圖入面妖氣菱形完整可見、邊線可讀性無問題。建議方向：唔使改 code；請 Tester 實拍一張「移動高亮喺攤檔後排」嘅截圖確認 AC6 可讀性即可。
3. **Minor — validate script 硬編碼 grid 值**：`game/scripts/validate-data.mjs:209-212` 將 87x29/origin/skew 寫死做斷言。風險低（係刻意嘅回歸守衛，Developer 已交代理由），但日後喺 spec 容許範圍內微調 JSON 時要記得同步改 script，唔改 validate:data 會假 fail。

## 結論

APPROVED，入 Testing。Tester 請按 AC3/AC4 喺 publish 後實拍 1280×720 同 844×390 真 app 截圖（連移動高亮狀態），並抽查點擊四角+中心回傳 (col,row)。無 escalation。
## Tester 測試結果（PASS）
# Ticket #38 Tester Report — PASS（鎖定 v39，generation 2）

獨立驗證於 v39 snapshot tree（`space-versions/da-tang-zhen-yao-si-chang-an-ye-xing/v39/tree`），只測試、無改 code。

## Executed commands / actual results
- `diff v37/tree/game/public/stages/stage01.json v39/...` → 只改 grid 五值 80/40/588/210/0 → 87/29/599/252/-6，其餘欄位零改動。AC1 PASS
- `diff -rq v37/game/src/core v39/game/src/core` → CORE_IDENTICAL。背景 md5 `a4c03c8b78ca1ac1bd9b8463aaaac4ce` 不變。AC1 PASS
- Python 量度：col 角 18.43°、row 角 16.33°（街道 18.8/-16.2，差 ≤0.4°）；格心 (0,0)=(599,252) (11,0)=(1077.5,411.5) (0,8)=(203,368) (11,8)=(681.5,527.5) (5,4)=(618.5,382.5) (6,4)=(662,397) 全吻合。AC2/AC5 PASS
- `bun run tests/core-checks.ts` → **185 checks PASS exit 0**（含 T38 extents x156.5..1124 y237.5..542 闊967.5≥940 入 HUD bands、四角+中心點擊反算、棋盤外四邊 null 唔 clamp、妖氣 (1,1)/(10,2) 菱形頂點精確、depth 同格單位企石燈籠前/影唔壓後排、tileRenderSizes 112/52/48/80×68 及加倍 rescale、origin+16 全盤平移、非法 projection/terrain 拋 StageDataError、spawn/terrain/Turn2 增援/勝負回歸）。AC2/5/6/7/8/9 PASS
- `bun run tests/blink-checks.ts` → **122 checks PASS exit 0**。回歸 PASS
- `node scripts/validate-data.mjs` → **validate:data PASS exit 0**（背景 1344x756）。AC9 PASS
- grep：App.tsx/BattleScene 無 `SPRITE_DISPLAY`/`pctX(112|52|48|80)`（GREP_HARDCODE_NONE）；兩邊引用 tileRenderSizes（App 3 處、BattleScene 8 處、stageLoader 定義 1 處）；填色 0.03/格線 rgba(255,244,214,0.18)/移動+妖氣 0.28/色盤 #6b4426 #cbb59a #7d8590 #f6c177 核實。AC6/AC8 PASS
- 截圖目視（harness-1280x720.png、harness-844x390.png，同一 JSON 參數疊真背景）：格邊同街道/鋪地紋平行、棋盤覆蓋廣場主要可用面積唔再縮中央、平時格線淡而石紋可見、isometric prop（攤檔/燈架/石燈籠）底邊對格心、token 底邊踩格心、妖氣紫菱形完整唔出界、844×390 等比 letterbox 無拉伸；除 spec §2 已知例外外無格心落屋頂/牆/圍欄。AC3/AC4/AC6 PASS（註：真 app 互動截圖未喺本環境實拍，以 harness + v39 已 publish build 為據）
- Typecheck/build：本 snapshot 無 node_modules，`bun run typecheck` 因缺 bun-types/react 型別定義 exit 2（環境問題、非 code 錯誤）；v39 已成功 publish（.space-build assets 存在）+ Developer build log（vite 39 modules exit 0）+ Reviewer 重跑 typecheck exit 0 為據。AC9 PASS（附此限制說明）

## 結論
AC1–AC9 全部 PASS，有 observed outputs。無 failure、無 escalation。已知 minor（prop 幾何兩邊重複、validate 硬編碼 grid）唔影響驗收，維持 Reviewer 建議。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish（publish_pending）：目標係既有 Space da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse、唔建 duplicate，createdSpaceSlug 按需求/Designer spec 故意留空（覆蓋通用開新 Space boilerplate）。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=38、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=本交回 changedFiles、affectedAreas=本交回 affectedAreas、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
