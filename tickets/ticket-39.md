# Ticket #39 角色融入背景 P0：腳底影/depth sorting/HP條/暖色調/角色比例
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：high
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v39
- 完成後 Space 版本：v41
- 驗收版本（Reviewer/Tester 鎖定）：v41（tester 鎖定，2026-12-30T22:12:26.488Z）
- 改動範圍：檔案 game/src/stages/renderStyle.ts、game/src/stages/stageLoader.ts、game/src/scenes/BattleScene.ts、client/src/App.tsx、client/src/theme.css、game/tests/core-checks.ts；功能 battle-rendering、unit-shadow、hp-bar、depth-sorting、sprite-ambient、unit-scale
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-17
- 開 Ticket 時間：2026-12-30T20:56:02.441Z；入目前欄位時間：2026-12-30T22:15:28.837Z
- Stage 時間：開 Ticket 2026-12-30T20:56:02.441Z；Development 排隊 2026-12-30T20:57:10.707Z；Development 開始 2026-12-30T21:54:42.787Z；驗收鎖定 2026-12-30T22:12:26.488Z（tester）；入 Done 2026-12-30T22:15:28.837Z
- 改動檔案：game/src/stages/renderStyle.ts、game/src/stages/stageLoader.ts、game/src/scenes/BattleScene.ts、client/src/App.tsx、client/src/theme.css、game/tests/core-checks.ts
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer，排喺 #38（格仔同背景對齊）之後——角色比例要跟 #38 定案嘅新格仔大小，唔好喺舊參數上調完又重做。src/core/ 零改動，12×9 玩法/spawn/terrain/勝負不變，只改渲染視覺。唔需要新美術素材（P1 敵人 sprite/地形 prop、P2 斜向 frames 唔喺本 Ticket）。

背景：用戶 2026-12-30 20:45 手機截圖實玩後問角色同背景有冇唔夾，分析結論角色畫風本身同背景夾，唔夾嚟自放置方式，用戶揀開 Ticket 做 P0 改善。

P0 範圍（逐項）：
1. Depth sorting 修正：單位、地形標記、妖氣格、高亮按 isoDepth（col+row 或 y）正確排序；截圖入面石燈籠圖示遮住沈孤舟對腳係錯誤示範——企喺地形前面（row 較大/較近鏡頭）嘅單位要遮地形，後面先俾地形遮。敵人 token 同地形標記同樣跟規則。
2. 腳底接觸影：每個單位腳底加深色橢圓接觸影（貼格心、跟格仔比例、半透明深色，唔係而家淡白橢圓），令角色踩實地面唔浮起；移動時影跟單位一齊郁，walk bob 時影大小/濃淡輕微同步。Phaser 同 Space client 一致。
3. HP 條收細移位：而家薄荷綠/粉紅藥丸條太大太鮮、遮腳同地形。改為窄薄條（闊度約一格、高度明顯收薄）、深色邊框、飽和度降低；位置放單位頭頂或接觸影正下方，唔遮腳、唔遮地形圖示；敵人 HP 條同樣處理；數值/名稱 tooltip 行為不變。
4. 角色暖色調融入夜色：沈孤舟、白璃（及崔明軒登場時）渲染加輕微暖色環境光效果——例如 tint 偏暖、整體亮度/飽和度輕微下調，令角色似企喺燈籠夜街而唔係均勻打光貼紙；唔改 sprite 圖檔本身，效果參數放共用設定，Phaser 同 Space client 一致；唔好調到角色認唔出或同背景溶埋（白璃白衫仍要可辨、沈孤舟藍甲仍要搶眼）。Designer 定參數並寫明前後值。
5. 角色比例跟格仔：跟 #38 新 tile 尺寸定角色顯示高度/闊度比例（角色唔再闊過一格好多、相對攤檔/建築高度合理），三位主角比例一致，腳底 anchor 對齊格心；敵人 token 大小同步跟格。

驗收：1280×720 同手機 landscape 844×390 截圖：角色踩實地面有接觸影、無地形遮腳錯誤、HP 條唔遮腳唔搶眼、角色色調融入夜街但仍可辨、比例同格仔/建築合理；移動中影跟隨；typecheck+build exit 0 實際 output；改動檔案清單；Phaser/Space 一致證據。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #39 Designer Spec — 角色融入背景 P0：腳底影 / depth sorting / HP 條 / 暖色調 / 角色比例

## 0. 範圍與硬約束

- 目標 Space：**reuse 既有 `da-tang-zhen-yao-si-chang-an-ye-xing`**（new 模式 workaround，`createdSpaceSlug` 留空，唔建 duplicate）。紀錄 repo：`oscarng-uk15/datang-changan-nightwalk`。
- **排喺 #38（格仔同背景對齊）之後**，同一 Space 一次一個 Developer。本 spec 所有比例以 #38 定案格仔為基準；Developer 開工時先核實 #38 最終 `stage01.json` grid 值，若與下表 baseline 不同，**只套用比例公式、唔沿用絕對 px**，並喺 deliverable 寫明實際 baseline。
- 只改渲染視覺：`src/core/` **零改動**；12×9 玩法、spawn、terrain、勝負、存檔、數值全部不變。唔需要新美術素材；P1（敵人 sprite／地形 prop）、P2（斜向 frames）唔喺本 Ticket。唔改 sprite PNG／sheet JSON、唔改 `units.json`、唔改 stage JSON grid。
- Phaser（`game/src/scenes/BattleScene.ts`）同 Space client（`client/src/App.tsx`／`spriteView.tsx`）必須用**同一份共用設定**（見 §6），唔准兩邊各寫一份常數。

### Baseline（#38 後現況，Designer 已核對 code）

| 項目 | 現況 | 本 Ticket 目標 |
|---|---|---|
| Grid | tileWidth 87 × tileHeight 29、skewX −6、iso | 不變 |
| Sprite 顯示 | `1.29 × tileW` = 112px（正方形 frame） | `1.15 × tileW` = 100px |
| 敵人 token 直徑 | `0.60 × tileW` = 52px | `0.52 × tileW` = 45px |
| 腳底影 | 單層黑橢圓 57×16（`0.65×tileW`）、alpha 0.30、靜止 | 雙層接觸影 45×14 + 核心 30×9、alpha 0.42／0.38、walk 同步脈動 |
| HP 條 | 48×5px（`0.55×tileW`）、foot+4、圓角藥丸、我方 `#34d399`／敵方 `#f87171`、無邊框、depth = unitDepth**+200** | 52×4px（`0.60×tileW`）、影正下方、1px 深色邊框、我方 `#4f9d7a`／敵方 `#b8544d`、depth = unitDepth**+0.10** |
| 角色色調 | 無 tint／filter（`#ffffff`、brightness 1.0、saturation 1.0） | 暖色 ambient（§5 參數表） |
| Depth | unit `100+col+row+col×0.01`、obstacle −0.25、shadow −0.05、HP +200、高亮／妖氣屬地面層 | 公式保留，唯 HP 改 +0.10（§2） |

> 註：用戶截圖所見「淡白橢圓／大藥丸 HP 條」係 #38 前後過渡觀感；本 Ticket 以現況 baseline 為起點收尾，唔好倒退加寬 HP 條或放大角色。HP 闊度定 `0.60×tileW`（約一格視覺闊度、唔過格），高度收薄至 4px 係主要改善。

## 1. 用戶流程（無新操作，純視覺）

1. 玩家入 Stage 01 戰鬥畫面 → 沈孤舟、白璃（Turn 2 起加崔明軒）同敵人 token 企喺夜市背景上：腳底有深色接觸影、色調偏暖似企喺燈籠光下、HP 條細條貼喺影下方。
2. 揀單位 → 移動範圍／攻擊目標高亮照舊顯示喺地面層；單位行走時 sprite、影、HP 條三者同步移動，影隨步伐輕微縮放／變淡。
3. 單位行到石燈籠／攤檔前後 → 遮擋關係跟 iso 前後正確切換（§2），唔再出現地形圖示無故遮腳。
4. Hover／點按格子 → tooltip（名稱、HP 數值、地形說明）行為完全不變；HP 條本身唔顯示數字、唔可點（pointer-events none）。
5. 單位受擊扣血 → HP 條填充比例即時更新；死亡 → HP 條消失，sprite 播 ko（影保留，見 §7）。

## 2. Depth sorting 規則（P0-1）

單一 depth 公式（共用 `stageLoader` 既有函數，唔另寫一套）：`isoDepth(col,row) = 100 + (col+row) + col×0.01`，col+row 愈大（愈近鏡頭）depth 愈大、畫喺愈前。

| 元素 | Depth | 說明 |
|---|---|---|
| 背景圖 | 0 | 不變 |
| 妖氣格 fill、移動／攻擊／選取高亮、格線 | 地面層（< 100；Space 現 z20/21） | 永遠喺單位／地形之下；被前方單位腳遮住局部係正確 iso 表現 |
| 地形標記（攤檔／燈架／石燈籠 prop） | `isoDepth − 0.25` | 同格單位企喺佢前面（掩護站位） |
| 腳底接觸影 | `isoDepth − 0.05` | 喺自己單位之下、喺同格地形之上（影壓住燈籠底座＝踩實地面） |
| 單位 sprite／敵人 token | `isoDepth` | — |
| HP 條 | `isoDepth + 0.10`（**由 +200 改**） | 只高過自己單位；前方一格嘅地形（+0.75）同單位（+1）仍可遮住後方單位 HP 條，唔再全場浮面 |
| Foreground／tooltip／對話 | 現有最高層 | 不變 |

驗證情境（石燈籠喺 (3,6) 同 (8,6)）：
- 單位喺燈籠**前面**（如 (3,7) 或 (4,6)，col+row 更大）→ 單位遮燈籠，雙腳完整可見。
- 單位喺燈籠**後面**（如 (3,5) 或 (2,6)）→ 燈籠遮單位下身／腳，屬正確遮擋。
- 單位同燈籠**同格**（掩護）→ 單位喺燈籠前面，腳唔被遮。
- 敵人 token 同地形、單位同單位之間跟同一公式，唔准 token 有特殊優先級。
- 移動途中 depth 逐格更新（沿用現有 per-tile 更新），跨格時遮擋切換唔閃爍、唔跳層。

## 3. 腳底接觸影（P0-2）

- 每個單位（主角 sprite + 敵人 token）腳底一組**雙層深色橢圓**，中心對齊腳底 anchor（iso 下即格心，`gridToWorld(...,"bottom-center")` = tile centre）：
  - 外層：闊 `0.52×tileW`（87→45px）、高 `0.16×tileW`（→14px），色 `#120b06`、alpha **0.42**。
  - 核心層：闊 `0.34×tileW`（→30px）、高 `0.10×tileW`（→9px），同色、alpha **0.38**（疊加後中心最深＝接觸點）。
  - 唔准用白色／淡色橢圓；邊緣柔和（CSS radial-gradient 或 Phaser 雙橢圓皆可，兩邊觀感一致即可）。
- 移動時影跟單位 visualPos／tween 同步（沿用現有 glide／tween，唔准影留喺原格再跳過去）。
- **Walk bob 同步**：行走期間影以 walk cycle 為週期輕微脈動——scale `1.00 ↔ 0.92`、外層 alpha `0.42 ↔ 0.36`，yoyo 半週期 = walk 動畫總時長一半（三主角 walk 4 frames @6fps → 全週期 ≈667ms、半週期 ≈333ms；由 sheet config 計，唔 hardcode 333）。Idle／attack／hit／ko 時影靜止喺 scale 1.00、alpha 0.42。敵人 token 無 bob 動畫，影只跟位置唔脈動。
- 已行動（acted）單位 sprite 半透明時，影 alpha 不變（影係地面接觸，唔跟住淡）。

## 4. HP 條（P0-3）

- 尺寸：闊 `0.60×tileW`（87→52px）、高 **4px**（含邊框）、圓角 2px、邊框 1px `#14100c`、底槽 `rgba(10,8,6,0.78)`。
- 填充色（降飽和）：我方 `#4f9d7a`（由薄荷綠 `#34d399` 改）、敵方 `#b8544d`（由粉紅 `#f87171` 改）。唔加低血變色等新規則，填充闊度 = `hp/maxHp`，clamp 0–100%。
- 位置：水平中心對齊腳底 anchor x；頂邊 = 腳底 y + 外層影高/2 + 3px（87 格 → foot+10px），即**接觸影正下方**，唔遮腳、唔遮地形圖示主體。唔放頭頂（避免同後方單位／建築重疊搶眼）。
- Depth `isoDepth + 0.10`（§2）；移動時跟 visualPos 同步；敵人 HP 條同規格。
- 數值／名稱 tooltip 行為不變；HP 條唔顯示數字、唔攔截點擊。

## 5. 暖色調融入夜色（P0-4）

只套用喺**我方 sprite 單位**（沈孤舟、白璃、崔明軒登場時自動生效；以 `side==="player" && hasSprite` 判定，唔 hardcode 角色名單）。敵人 token 唔套用（保持威脅辨識）。唔改 sprite 圖檔本身。

| 參數 | 前 | 後（Designer 定案） |
|---|---|---|
| Phaser tint | 無（`0xffffff`） | `setTint(0xffe0bd)` |
| Space CSS filter | 無 | `sepia(0.22) saturate(0.88) brightness(0.95) contrast(0.98) hue-rotate(-4deg)` |
| 整體亮度 | 1.00 | ≈0.95 |
| 飽和度 | 1.00 | ≈0.88 |

- 效果必須套喺 sprite **容器層**，令 blink overlay、attack／hit／ko frames 同步受色，唔准眨眼或出招時閃返原色。
- Acted 半透明（opacity 0.60／Phaser alpha 0.6）疊加喺暖色之上，規則不變。
- 可辨識下限：白璃白衫仍係畫面中最亮嘅角色色塊、唔變黃衫；沈孤舟藍甲仍讀得出係藍（唔變紫／灰）；三人膚色唔過橙。截圖驗收以此為準（AC-6）。

## 6. 角色比例跟格仔（P0-5）＋資料契約

- Sprite 顯示邊長 `1.15×tileW`（112→100px @87），三位主角**同一比例**，保持 frame 長寬比唔拉伸；anchor 維持 sheet 既有 `(0.5, 0.92)`，腳底對齊格心。角色 frame 闊度由 1.29 格收至 1.15 格，唔再闊過一格好多；相對攤檔 prop（80×68）角色仍高過攤檔檯面、矮過背景建築，比例合理。
- 敵人 token 直徑 `0.52×tileW`（52→45px），內菱形比例不變，跟格同步縮放。
- **共用設定契約**：喺共用模組（建議擴充 `game/src/stages/stageLoader.ts` 嘅 `tileRenderSizes` + 新增 `UNIT_RENDER_STYLE` 常數，或同層新檔 `renderStyle.ts`）集中定義：`spriteScale 1.15`、`tokenScale 0.52`、`hpBar {widthScale 0.60, heightPx 4, offsetBelowShadowPx 3, border, track, allyFill, enemyFill}`、`shadow {outerW 0.52, outerH 0.16, coreW 0.34, coreH 0.10, color, outerAlpha 0.42, coreAlpha 0.38, bobScale 0.92, bobAlpha 0.36}`、`ambient {phaserTint 0xffe0bd, cssFilter}`、`depthOffsets {obstacle −0.25, shadow −0.05, hp +0.10}`。Phaser 同 Space client 都 import 呢份；兩邊 render code 唔准再出現上述數值嘅 literal 副本。
- 唔改任何資料 schema：stage JSON、units.json、sheet JSON、存檔格式全部不變；`tileRenderSizes` 回傳型別如擴充欄位，同步更新 `game/tests/core-checks.ts` 期望值。

## 7. States

- **Loading**：背景／sprite 載入中沿用現有 placeholder 同輸入鎖定；單位未渲染前唔准出現孤立嘅影／HP 條浮喺空格。
- **Empty／死亡**：無單位格唔畫影同 HP 條；sprite 單位死亡播 ko 時保留接觸影、移除 HP 條；token 單位死亡整組（token+影+HP）移除（沿用現況）。
- **Error**：sprite 載入失敗 → 跌返 token fallback，影／HP／depth 規格同正常 token 一致；背景載入失敗 → 格仔同單位照常渲染，影／HP 唔受影響。
- **Permission-denied**：不適用（純本地渲染，唔涉及權限／寫入）；唔新增任何權限檢查或提示。
- **Portrait／窄屏**：沿用現有 landscape letterbox／旋轉提示，唔拉伸；所有尺寸跟 tileW 等比縮放，唔加 breakpoint 特例。

## 8. Acceptance Criteria（逐條可測）

- **AC-1 Depth**：以石燈籠 (3,6) 為例，前格單位遮燈籠、後格單位被燈籠遮腳、同格單位喺燈籠前——三種情況截圖或 depth 數值斷言（core-checks 新增檢查）證明；敵人 token 同規則。HP 條 depth = isoDepth+0.10，後方單位 HP 條可被前方地形遮住（唔再 +200 全場浮面）。
- **AC-2 接觸影**：1280×720 截圖中每單位腳底有深色雙層橢圓影、中心貼格心、尺寸約 45×14px（design px）；無白色／淡色橢圓。移動中截圖（或錄影幀）顯示影同 HP 條跟單位同步移動，影有輕微縮放／濃淡脈動，停低後回復靜止。
- **AC-3 HP 條**：闊約 52px、高 4px、深色邊框、我方 `#4f9d7a`／敵方 `#b8544d`、位於影正下方唔遮腳；扣血後填充比例正確；hover tooltip 數值／名稱同改版前一致。
- **AC-4 暖色調**：前後對照截圖（同一場景同一位置）顯示三主角偏暖、略暗略降飽和；白璃白衫仍可辨為白、沈孤舟藍甲仍為藍；blink／attack 時無原色閃爍；敵人 token 色調不變。
- **AC-5 比例**：sprite 顯示 100px（1.15×tileW）、token 45px、三主角同比例、腳底 anchor 對齊格心；角色同攤檔／建築相對高度合理，唔闊過一格好多。
- **AC-6 雙尺寸截圖**：1280×720 同手機 landscape 844×390 各一張實玩截圖，逐項對照 AC-1～AC-5 無違例（角色踩實地面、無地形遮腳錯誤、HP 唔遮腳唔搶眼、色調融入夜街但可辨、比例合理）。
- **AC-7 一致性證據**：grep 證明 Phaser 同 Space client 共用同一份 render 設定、無重複 literal；兩邊截圖或參數對照表顯示影／HP／tint／比例一致。
- **AC-8 零玩法影響**：改動檔案清單逐個列明，`src/core/` 無任何檔案喺清單內；12×9、spawn、terrain、勝負不變（core-checks 全 PASS，含更新後嘅 render 尺寸／depth 期望值）。
- **AC-9 Build**：`npm run typecheck` 同 `npm run build`（game）exit 0，附實際 output；Space client build／publish 版本號記錄喺 deliverable（spaceVersionBefore／After）。

## 9. Developer 注意

- 開工先記錄 Space 版本（rollback 用）；完成即交回，由主 agent publish 並直接派 Reviewer，唔開 scheduled task。
- 若 #38 最終 tileW ≠ 87，按 §6 比例重算絕對值並喺 deliverable 註明；比例本身唔好自行改動，有衝突先 escalate。
- 唔好順手做 P1／P2（敵人 sprite、地形 prop 美術、斜向 frames）或任何 core 改動。
## Developer 開發紀錄
# Ticket #39 Developer 交回 — 角色融入背景 P0（第 1 輪）

目標 Space：reuse 既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（new 模式 workaround，`createdSpaceSlug` 留空，唔建 duplicate）。Space 版本：before **v39**（#38 已 publish，live=v39 核實）→ after **pending publish**（等主 agent publish，見 escalation）。

Baseline 核實：`stage01.json` grid = 12×9 iso、tileWidth **87** × tileHeight 29、skewX −6、origin (599,252)，與 Designer baseline 一致，絕對值直接套用：sprite 100px、token 45px、HP 52×4（top = foot+10）、影外層 45×14 + 核心 30×9。

## 改動檔案 → Acceptance Criterion

- **`game/src/stages/renderStyle.ts`（新）** — 唯一共用 `UNIT_RENDER_STYLE`：spriteScale 1.15、tokenScale 0.52、hpBar{0.60, 4px, offsetBelowShadow 3, border #14100c, track rgba(10,8,6,0.78), ally #4f9d7a, enemy #b8544d}、shadow{outer 0.52×0.16, core 0.34×0.10, #120b06, alpha 0.42/0.38, bob 0.92/0.36}、ambient{phaserTint 0xffe0bd, cssFilter sepia(0.22) saturate(0.88) brightness(0.95) contrast(0.98) hue-rotate(-4deg)}、depthOffsets{obstacle −0.25, shadow −0.05, hp +0.10}。→ AC-2/3/4/5/7
- **`game/src/stages/stageLoader.ts`** — `tileRenderSizes` 由共用 scale 衍生並擴充 hpBarHeight/hpBarTopOffset/shadow 尺寸；新增 `contactShadowSizes`、`hpBarDepth`（+0.10，取代 +200）；obstacle/shadow depth 改讀 depthOffsets。→ AC-1/2/3/5/7
- **`game/src/scenes/BattleScene.ts`（Phaser）** — 雙層接觸影 container（sprite + token）、walk bob tween（yoyo 半週期 = sheet walk cycle/2，經 animMs 計，唔 hardcode；停低回復 scale 1/alpha 0.42）、HP 條 rounded-rect 窄條喺影正下方 + 深色邊框 + 降飽和填充 + hpBarDepth、移動時 HP 條跟 tween 同步（delta offset）、我方 sprite `setTint(0xffe0bd)`（blink/attack/hit/ko 同一 GameObject 同步受色，敵人 token 唔 tint）、acted alpha 疊加不變、影 alpha 唔跟 acted 淡。→ AC-1/2/3/4/5
- **`client/src/App.tsx`（Space client）** — 同一份 `UNIT_RENDER_STYLE`/`tileRenderSizes`：雙層影（外層 bob alpha + container bob scale，CSS var 注入參數）、HP 條影下方窄條 + 邊框 + 降飽和色 + hpBarDepth zIndex、**HP/影/token 跟 visualPos 移動**（HP 以前用 unit 座標，今次修正跟隨）、sprite 容器層暖色 filter（`side==='player'`，blink overlay 同步）、tooltip/數值行為不變、HP pointer-events none。→ AC-1/2/3/4/5/7
- **`client/src/theme.css`** — `unit-shadow-bob`/`unit-shadow-bob-alpha` keyframes（參數經 CSS var 由共用設定注入，時長 inline 由 sheet 週期計；prefers-reduced-motion 停用）。→ AC-2/7
- **`game/tests/core-checks.ts`** — 更新 render 尺寸期望值（100/45/52×4/影 45×14+30×9、tileWidth 174 等比）+ 新增 T39 檢查：石燈籠 (3,6) 前/後/同格 depth、影喺同格地形上單位下、HP depth = +0.10 且後方 HP 可被前方地形/單位遮、影/HP/ambient 參數值。→ AC-1/2/3/4/5/8

`src/core/` **零改動**（find 核實無新改檔案）；12×9/spawn/terrain/勝負/存檔/數值、sprite 圖檔、units.json、stage JSON 全部不變；無 P1/P2。→ AC-8

## Build / Test 實際 output（`~/workspace/ticket-39-evidence/`）

- `npm run typecheck`（game）exit **0**；`npm run build`（game, vite）exit **0**（40 modules，dist/assets/index-D-fK06-O.js 1,579.45 kB）— `t39-build.log`
- Space client `bun x tsc --noEmit -p client/tsconfig.json` exit **0** — `t39-client-typecheck.log`（空 = 無 error）
- `npm run test:core` exit **0**，**195 checks PASS**（含 10 條新 T39）— `t39-core.log`
- 一致性 grep（`t39-grep.log`）：Phaser + Space + stageLoader 全部 import 同一份 `UNIT_RENDER_STYLE`；舊 literal（#34d399/#f87171/emerald-400/bg-black/30/+200/1.29）喺 render code 已清零（只剩 renderStyle 註解提及舊值）；新色值 literal 只出現喺 renderStyle.ts + core-checks 期望值。→ AC-7

## 截圖證據（Phaser dist 實玩，playwright-core 駕駛入戰鬥）

- `~/workspace/ticket-39-evidence/phaser-1280x720.png`：沈孤舟/白璃腳底深色接觸影貼格心、HP 細條喺影正下方唔遮腳、敵人 token 45px + 細紅條、白璃白衫仍可辨為白、沈孤舟藍甲仍為藍、色調偏暖融入燈籠夜街、石燈籠無遮腳錯誤。→ AC-2/3/4/5/6
- `~/workspace/ticket-39-evidence/phaser-844x390.png`：手機 landscape letterbox 同樣合格。→ AC-6
- `~/workspace/ticket-39-evidence/phaser-walk-mid.png`：沈孤舟移動中（(2,5)→(4,5) 中途）影 + HP 條跟單位同步移動。→ AC-2

註：Space client 截圖要等主 agent publish 後由 Reviewer/Tester 喺 live Space 驗（Developer 唔 publish）；Space 與 Phaser 共用同一參數源，grep 證據如上。崔明軒 Turn 2 登場自動套用（side+hasSprite 判定，唔 hardcode 名單）。
## Reviewer 報告（APPROVED）
# Ticket #39 Reviewer — APPROVED（鎖定版本 v41，verificationGeneration=1）

Zero blockers。對照 Designer spec §0–§9、Developer 交回、證據目錄 `~/workspace/ticket-39-evidence/`（grep/core/build logs + 三張 Phaser 截圖實物）逐項 audit。

## Findings（按 severity）

### Blocker
- 無。

### Major
- 無。

### Minor
1. **證據 log 命名易混淆** — `t39-typecheck.log` 殘留一次 `error TS2688: Cannot find type definition file for 'vite/client'`（應為 npm ci 前嘅失敗嘗試），而 `t39-build.log` 內含其後 `typecheck-exit:0` + `build-exit:0`（40 modules）。Risk：後人翻查會誤以為 typecheck 未過。Fix direction（非阻塞，Tester/Recorder 階段順手）：證據目錄只保留最終成功 log 或加註先後。AC-9 本身有實際 output 支持，成立。
2. **Space client 無截圖證據** — Developer 明言 Space 截圖待 publish 後由 Reviewer/Tester 喺 live Space 驗；現 v41 已 publish。AC-7 容許「截圖或參數對照」，grep 證據（`t39-grep.log`）已證明兩邊共用同一份設定，故唔構成阻塞；但 AC-6 雙尺寸實玩觀感喺 Space client 一側仍未有視覺證據。Fix direction：Tester 喺 live v41 補 1280×720 + 844×390 Space 截圖，特別睇 CSS filter 暖色同 Phaser tint 觀感差距、白璃白衫可辨度。

## Spec adherence 逐項核對

- **§0 硬約束 / AC-8**：改動清單 6 檔（renderStyle.ts 新、stageLoader.ts、BattleScene.ts、App.tsx、theme.css、core-checks.ts），`src/core/` 零改動，stage/units/sheet JSON 不在清單；reuse 既有 Space、createdSpaceSlug 留空；baseline tileW=87 與 #38 定案一致，絕對值套用正確。無 P1/P2 順手做。
- **§2 Depth / AC-1**：`stageLoader.ts:160/166/172` obstacle/shadow/hp depth 全部改讀 `UNIT_RENDER_STYLE.depthOffsets`（−0.25/−0.05/+0.10），HP 由 +200 改 +0.10 落實；core-checks 新增 T39 斷言覆蓋石燈籠 (3,6) 前/後/同格、影喺同格地形上單位下、後方 HP 可被前方地形/單位遮，全部 PASS。截圖中沈孤舟身前石燈籠遮擋關係正確，無地形無故遮腳。敵人 token 無特殊優先級（同一 isoDepth 公式）。
- **§3 接觸影 / AC-2**：雙層深色橢圓 45×14 + 30×9、#120b06、alpha 0.42/0.38（core-checks 參數斷言 PASS）；截圖每單位腳底有深色影貼格心、無淡白橢圓；walk-mid 截圖影+HP 跟單位同步移動；bob 半週期由 sheet animMs 計（BattleScene.ts:353/409、App.tsx:1052 + theme.css keyframes 經 CSS var 注入，prefers-reduced-motion 停用），唔 hardcode 333ms，符合 spec。
- **§4 HP 條 / AC-3**：52×4px、top=foot+10（=影高/2+3，公式喺 tileWidth 174 時得 17，core-checks 等比斷言 PASS，證明係比例衍生唔係絕對值）、1px #14100c 邊框、#4f9d7a/#b8544d 降飽和、影正下方唔遮腳（截圖確認）、pointer-events none、tooltip 不變；Space client HP 改跟 visualPos 係修正舊 bug，方向正確。
- **§5 暖色調 / AC-4**：Phaser `setTint(0xffe0bd)`（BattleScene.ts:403，同一 GameObject 令 blink/attack/hit/ko 同步受色）、Space 容器層 CSS filter（App.tsx:1157，`side==='player'` 判定唔 hardcode 名單，崔明軒登場自動生效）；敵人 token 唔 tint。截圖白璃白衫仍可辨為白、沈孤舟藍甲仍為藍、整體偏暖融入燈籠夜街，達可辨識下限。
- **§6 比例+共用契約 / AC-5/AC-7**：sprite 1.15×=100px、token 0.52×=45px、三主角同比例（core-checks 尺寸斷言 PASS）；grep 證明 Phaser/Space/stageLoader 三處 import 同一份 `UNIT_RENDER_STYLE`（App.tsx:33、BattleScene.ts:24、stageLoader.ts:16），舊 literal（#34d399/#f87171/+200/1.29）喺 render code 清零，只剩 renderStyle 註解提舊值；新色值 literal 只喺 renderStyle.ts + core-checks 期望值。架構 fit 良好：單一參數源正係 spec §6 要求。
- **§7 States**：死亡保留影移除 HP、token 死亡整組移除、acted alpha 疊加而影 alpha 不變、載入失敗 fallback 同規格——Developer 交回有交代，截圖/參數無反證；細項留 Tester 實測。
- **AC-6**：Phaser 1280×720 + 844×390 letterbox 截圖逐項合格（踩實地面、HP 唔遮腳唔搶眼、色調融入但可辨、比例同攤檔/建築合理）；Space 一側見 Minor 2，交 Tester 補。
- **AC-9**：game typecheck exit 0、build exit 0（vite 40 modules）、Space client tsc exit 0、core-checks 195 PASS（含 10 條新 T39），均有實際 log output。版本 v39→v41 已記錄。

## Regression / security
- 純渲染改動，無 core/數值/存檔/權限面；無新輸入處理、無外部請求、無 secret，接觸面為零。計算方法（depth 公式、hpBarTopOffset、等比縮放）經 core-checks 雙 tileWidth 斷言驗證，無錯誤。

## 結論
**APPROVED** — zero blockers、zero majors。兩項 minor 唔阻塞，建議 Tester 喺 live v41 補 Space client 雙尺寸截圖並實測 §7 states（死亡/acted/blink 無原色閃爍）。
## Tester 測試結果（PASS）
# Ticket #39 Tester — PASS（鎖定 v41，verificationGeneration=2）

獨立驗證（唔信 Developer/Reviewer 結論，全部重跑 + 補 Space client 實玩）。證據目錄：`~/workspace/ticket-39-tester/`（logs + Space 截圖 + playwright scripts）；Phaser 截圖沿用並親自檢視 `~/workspace/ticket-39-evidence/` 三張。

## Executed commands / actual results

| # | 命令/操作 | 實際結果 |
|---|---|---|
| 1 | `game: npm run test:core` | exit 0，**195 PASS、0 FAIL**，含 12 條 T39（尺寸 100/45/HP 52×4/topOffset 10/影 45×14+30×9、tileWidth 174 等比 200/90/104/topOffset 17、影色 #120b06 alpha 0.42/0.38 bob 0.92/0.36、HP #4f9d7a/#b8544d/#14100c、tint 0xffe0bd + cssFilter 全串、石燈籠 (3,6) 前/後/同格 depth、影喺同格地形上單位下、HP depth +0.10、後方 HP 被前方遮） |
| 2 | `game: npm run test:blink`（regression） | exit 0，**124 PASS**（blink/崔明軒 preload/walk pace 無回歸） |
| 3 | 乾淨副本 `/tmp/t39-game`: `npm ci` → `npm run typecheck` → `npm run build` | 三者 exit **0**；vite 40 modules，bundle `index-D-fK06-O.js` 1,579.45 kB — **hash 同 Developer log 完全一致**，證明測緊同一份 code。註：Space 目錄內直接跑 game typecheck 會 exit 2 `TS2688 vite/client`，因 game/node_modules 未安裝（環境問題，npm ci 後消失；亦解釋 Reviewer Minor 1 嘅殘留 log） |
| 4 | `bun x tsc --noEmit -p client/tsconfig.json` | exit **0** |
| 5 | `npm run validate:data` | exit 0 PASS（stage01/units 等資料無損） |
| 6 | grep 一致性（自跑） | Phaser `BattleScene.ts:24`、Space `App.tsx:33`、`stageLoader.ts:16` 全部 import 同一份 `UNIT_RENDER_STYLE`；舊 literal（#34d399/#f87171/1.29/+200）喺 render code 只剩註解提及；新色值 literal 只喺 `renderStyle.ts`；`find game/src/core -newermt 20:00` = **0 檔**，改動只係申報嘅 5 檔（+core-checks） |
| 7 | Playwright 駕駛 v41 `client/dist`（22:11 publish 產物）入戰鬥，1280×720 + 844×390，DOM 斷言 | 兩尺寸均：8 個 `[data-shadow-unit]` + 8 個 `[data-hp-unit]`（2 主角+6 敵）；影闊 3.51562%（=45/1280）、HP 4.0625%×0.5556%（=52×4/1280×720）、sprite 7.8125%（=100/1280）；z 序沈孤舟 shadow 10697 < sprite 10702 < HP 10712（即 −0.05/0/+0.10 ×100）；HP fill 我方 `rgb(79,157,122)`=#4f9d7a、敵方 `rgb(184,84,77)`=#b8544d、border `1px rgb(20,16,12)`=#14100c、pointer-events none、fillW 100%；sprite filter = `sepia(0.22) saturate(0.88) brightness(0.95) contrast(0.98) hue-rotate(-4deg)` 逐字正確 |
| 8 | Space 實玩互動：hover 沈孤舟 → 揀選 → 移至 (4,5)，mid-walk（300ms）DOM 採樣 | tooltip「(4,5) 平地｜沈孤舟 HP 320/320」正常；mid-walk 影帶 `unit-shadow-bob` class、影闊 27.48→25.38px（≈×0.92 bob）、影/HP/sprite 三者 left/top 同步跟 visualPos；停低後 bob class 消失、影闊回復 27.48、戰況「沈孤舟 移動至 (4,5)」 |

## AC 逐項

- **AC-1 Depth PASS**：core-checks T39 前/後/同格斷言 + Space DOM z 序實測 + Phaser/Space 截圖石燈籠遮擋正確（前方燈籠遮後方單位下身屬正確 iso，無無故遮腳）；HP +0.10 非 +200。
- **AC-2 接觸影 PASS**：雙層深色影貼格心（截圖 + DOM 尺寸）；Space mid-walk bob 實測（class + ×0.92 縮放 + 跟隨）；Phaser walk-mid 截圖影/HP 同步；無淡白橢圓。
- **AC-3 HP 條 PASS**：52×4、深邊框、降飽和色、影正下方唔遮腳（雙端截圖 + DOM）；ratio clamp `Math.min(1,Math.max(0,…))` 兩端 code 核實；tooltip 實玩不變；pointer-events none 實測。
- **AC-4 暖色調 PASS**：Space filter 逐字實測、Phaser tint 參數斷言；雙端截圖白璃白衫仍白、沈孤舟藍甲仍藍、整體偏暖；filter/tint 喺容器/GameObject 側（blink/attack/hit/ko 同步，code 核實）；敵 token 無 tint/filter。
- **AC-5 比例 PASS**：sprite 100px、token 45px（core + DOM % 換算）；三主角同一 spriteScale、anchor (0.5,0.92) 不變（blink-checks 斷言）；截圖相對攤檔/建築合理。
- **AC-6 雙尺寸 PASS**：Phaser 1280×720 + 844×390 letterbox（Developer 截圖親檢）；**補齊 Reviewer Minor 2**：Space client 1280×720（`space-1280x720.png`）+ 844×390（`space-844x390-board.png`，board scroll 入 view）實玩截圖，逐項無違例。
- **AC-7 一致性 PASS**：自跑 grep（見上 #6）+ DOM 參數同 Phaser/core 斷言逐值吻合。
- **AC-8 零玩法影響 PASS**：src/core 零改動（mtime + 改動清單雙證）；195 core + 124 blink + validate:data 全 PASS；12×9/spawn/terrain/勝負不變。
- **AC-9 Build PASS**：game typecheck/build exit 0（乾淨副本實跑，bundle hash 一致）、client tsc exit 0；v39→v41。

## Edge cases / states（code 核實 + 實測）

- 死亡：Space 影 filter `alive || (hp<=0 && hasSprite)`（sprite 死保留影、token 死整組消失）、HP 只畫 alive；Phaser syncSprites ko 保留影、HP overlay 只畫 occupant alive。
- Acted：sprite opacity-60/alpha 0.6 疊加暖色之上，影獨立元素 alpha 不變（兩端 code 核實）。
- 崔明軒：`side==='player'`（+hasSprite loop）判定，唔 hardcode 名單，Turn 2 登場自動套用；preload 由 blink-checks B1 斷言覆蓋。
- prefers-reduced-motion：theme.css 停用 bob keyframes；bob 半週期由 sheet animMs/2 計，唔 hardcode 333（兩端 code 核實）。
- HP 邊界：ratio clamp 0–100% 兩端；Phaser ratio=0 唔畫填充。

## 結論
**PASS** — 全部 AC 有 observed outputs（重跑測試、實測 DOM、雙端雙尺寸截圖、實玩移動/tooltip），零 fail。唯一註記：game typecheck 需先 `npm ci`（node_modules 未隨 Space 保留），乾淨環境 exit 0，非 code 缺陷。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish：reuse 既有 Space da-tang-zhen-yao-si-chang-an-ye-xing（createdSpaceSlug 按 spec 留空，唔建 duplicate）。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=39、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=[game/src/stages/renderStyle.ts, game/src/stages/stageLoader.ts, game/src/scenes/BattleScene.ts, client/src/App.tsx, client/src/theme.css, game/tests/core-checks.ts]、affectedAreas=[battle-rendering, unit-shadow, hp-bar, depth-sorting, sprite-ambient, unit-scale]、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
