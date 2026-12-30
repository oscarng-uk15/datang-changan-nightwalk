# Ticket #34 主頁木牌 buttons 細啲、移右啲，同上面遊戲名字中間對齊
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v27 (da-tang-zhen-yao-si-chang-an-ye-xing live before edit)
- 完成後 Space 版本：v29
- 驗收版本（Reviewer/Tester 鎖定）：v29（tester 鎖定，2026-12-30T13:54:58.318Z）
- 改動範圍：檔案 game/src/ui/titleLayout.ts、client/src/titleView.tsx、game/src/scenes/TitleScene.ts、client/src/theme.css；功能 title-homepage、title-layout
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-13
- 開 Ticket 時間：2026-12-30T12:31:05.470Z；入目前欄位時間：2026-12-30T13:57:10.134Z
- Stage 時間：開 Ticket 2026-12-30T12:31:05.470Z；Development 排隊 2026-12-30T12:32:27.285Z；Development 開始 2026-12-30T13:29:18.157Z；驗收鎖定 2026-12-30T13:54:58.318Z（tester）；入 Done 2026-12-30T13:57:10.134Z
- 改動檔案：game/src/ui/titleLayout.ts、client/src/titleView.tsx、game/src/scenes/TitleScene.ts、client/src/theme.css
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。排隊：同一 Space 一次一個 Developer，跟 board pull system 次序（而家 #32 Review、#33 Development 排隊中），唔並行改同一 Space。

用戶指示（2026-12-30，睇完 #32 主頁 v23 後）：「homepage button 可以細D, 移右D, 同上面D字, 中間對齊」。

需求：主頁三個木牌 buttons（初入長安／重回舊憶／整裝待發）而家太大、太靠左。改為：(1) 細啲——Designer 定新寬度（現為舞台寬 22%，建議約 15–17%，高按各圖 aspect 自動，唔拉伸）；(2) 移右啲，同上面背景圖遊戲名書法字中間對齊——即三個 button 嘅水平中心線對齊遊戲名字嘅水平中心（書法字約佔舞台 x 8%–51%，中心約 x 29.5%，Designer 要按實際背景圖量度核實，唔好估）；(3) 三個 button 保持垂直排列、次序不變，caption（尚無存檔／Stage N 準備等）跟 button 對齊方式一齊調整，位置唔因 caption 內容跳動；(4) 唔遮沈孤舟／白璃同右邊建築，底邊唔溢出舞台，窄畫面／portrait letterbox 不變。

Phaser TitleScene 同 Space client 主頁兩邊一致，共用 layout 常數（game/src/ui/titleLayout.ts）改一處兩邊生效，唔好兩邊各寫一份數字。Hover/pressed/disabled 狀態、存檔邏輯、設定 panel、資產載入失敗 fallback 全部不變。唔改 game/src/core/，唔改背景圖同木牌圖本身。

驗收：typecheck+build exit 0 交實際 output；1280×720 截圖量度三個 button 中心線同遊戲名字中心對齊（誤差 ≤1% 舞台寬）、button 明顯細過而家、唔遮人物、底邊 ≤98% 舞台高；844×390 landscape 手機三 button 全部可見可撳（高 ≥32px）；hover/disabled/新遊戲/讀取/設定流程不變。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #34 Designer Spec — 主頁木牌 buttons 細啲、移右啲，同遊戲名字中間對齊

## 1. 目標與範圍

- 目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`，必須 reuse，唔建 duplicate（`createdSpaceSlug` 留空）。同一 Space 一次一個 Developer，跟 board pull system 次序排隊（#32 Review、#33 Development 在前），唔並行改同一 Space。
- 用戶指示（2026-12-30，睇完 #32 主頁 v23 後）：「homepage button 可以細D, 移右D, 同上面D字, 中間對齊」。
- 只改主頁三個木牌 button（初入長安／重回舊憶／整裝待發）嘅尺寸、水平位置、caption 對齊同 hover/pressed 縮放原點。Phaser `TitleScene` 同 Space client 主頁（`client/src/titleView.tsx`）兩邊一致。
- 唔改：`game/src/core/`、背景圖 `game/public/backgrounds/homepage.jpg`、三張木牌圖本身、存檔邏輯、設定 panel 內容、資產載入失敗 fallback 流程、hover/pressed/disabled 嘅視覺幅度與時序（只改縮放原點，見 §4）。

## 2. 量度證據（實際背景圖，唔係估）

量度對象：`game/public/backgrounds/homepage.jpg`（2688×1512，16:9），舞台座標以舞台寬／高百分比計。

- 書法字「大唐鎮妖司／長安夜行」兩行合併 bbox（視覺量度，不計燈籠同藍色火焰特效）：x ≈ 7.7%–49.6%，y ≈ 10.4%–44.6%，水平中心 ≈ 28.7%。
- 像素核實：大字行墨跡（luminance < 25）x ≈ 6.2%–52.1%（含墨點／筆鋒尾），中心 ≈ 29.1%。
- 兩種量法中心相差約 0.4% 舞台寬；取整定案中心線 **x = 29.0%**，同兩種量法誤差均 ≤0.3%，亦喺用戶／Ticket 估計（約 29.5%）1% 誤差內。
- 人物沈孤舟＋白璃 bbox：x ≈ 58.1%–83.5%，y ≈ 54.7%–86.8%；右邊建築 x ≳ 79%。新 button 右邊 37.0%（見 §3），同人物左邊相距約 21% 舞台寬，唔會遮擋。
- 現況（#32 v23）：`TITLE_BUTTON_LEFT = 0.065`、`TITLE_BUTTON_WIDTH = 0.22`，即左 6.5%、右 28.5%、中心 17.5%——太靠左、太大，同書法字中心（約 29%）差約 11.5% 舞台寬。

## 3. 畫面規格（定案數字）

三個 button 垂直排列、次序不變（初入長安 → 重回舊憶 → 整裝待發），共用同一條水平中心線：

| 項目 | 現況 | 定案 |
|---|---|---|
| Button 寬（舞台寬） | 22.0% | **16.0%**（窄 27%，面積約細一半，明顯細過而家） |
| 中心線 x（舞台寬） | 17.5% | **29.0%**（對齊書法字中心） |
| 左邊 x | 6.5% | **21.0%**（= 29.0 − 16.0/2，移右 14.5% 舞台寬） |
| 右邊 x | 28.5% | **37.0%** |
| 第一牌 top（舞台高） | 48.5% | **50.0%**（書法字底約 44.6%，留約 5.4% 呼吸位） |
| 牌間 gap（舞台高） | 1.7% | **2.4%**（720 高 = 17.3px，容納 caption，見 §5） |

- 高度按各圖 aspect 自動（唔拉伸、唔裁切）：aspect 不變——newGame 960/366、load 960/364、settings 960/392。定案高度（舞台高）：初入長安 10.84%、重回舊憶 10.79%、整裝待發 11.62%。
- Tops（舞台高）：50.00%／63.24%／76.43%；第三牌底邊 **88.04%**（≤98% 要求，底下前景城牆／石階保持可見，唔再貼底）。
- 1280×720 舞台換算：寬 204.8px、左 268.8px、中心 371.2px、右 473.6px；高 78.1／77.7／83.6px；tops 360.0／455.4／550.3px；底邊 633.9px。
- 844×390 landscape 手機：舞台 letterbox 後為約 693×390，button 寬約 110.9px、高 42.3／42.1／45.3px，全部 ≥32px 可撳要求。
- 窄畫面／portrait：16:9 舞台 letterbox 行為不變（portrait 提示文字不變），唔拉伸背景或木牌。

## 4. 操作流程與互動狀態

流程全部沿用現況，只改幾何：

1. 入主頁 → 背景圖全舞台顯示（書法字係圖嘅一部分，唔疊文字標題）→ 三牌按 §3 位置顯示。
2. 初入長安：無存檔直接新遊戲；有存檔先彈覆寫確認（確定覆寫／取消），邏輯不變。
3. 重回舊憶：有存檔先可撳，入 `Stage N 準備`；無存檔 disabled（見 §6）。Enter 快捷鍵（Phaser）不變。
4. 整裝待發：開設定 panel（暫無設定 shell），關閉／Esc／撳外面關閉、focus 返回設定牌，全部不變；panel 開啟時背後三牌 inert。
5. Hover／focus-visible：brightness 1.12 + scale 1.03（120ms）；pressed：scale 0.97。**縮放原點由左邊改為 button 中心**（client `transform-origin: center`；Phaser container origin 改為牌中心），令縮放對稱於 29.0% 中心線，唔再向右漂移。幅度、時序、filter、reduced-motion 行為不變。
6. Disabled（重回舊憶無存檔）：brightness 0.55 + grayscale 0.6、無 hover/pressed 反饋、唔可撳，不變。

## 5. Caption 規格

- Caption（檢查存檔中…／尚無存檔／Stage N 準備）跟 button 對齊方式一齊調整：由左對齊改為**置中於 29.0% 中心線**——容器左邊／寬同 button 欄相同（21.0%／16.0%），文字 center 對齊；Phaser 版文字 origin (0.5, 0)、x = 中心線。
- 垂直位置固定：緊貼重回舊憶牌底（top = 第二牌 top + 其高度），坐喺 2.4% gap 入面，唔遮牌面。
- 位置唔因 caption 內容跳動：三種文字（長度唔同）共用同一固定 top 同中心線，只換文字唔移位；button tops 亦唔因存檔狀態 resolve 而郁。
- 字體大小、顏色、陰影、aria-live 不變；存檔錯誤 modal 顯示時 caption 隱藏嘅現況不變。

## 6. States

- **Loading**：存檔檢查中 caption 顯示「檢查存檔中…」、重回舊憶 disabled；Phaser 資產載入中顯示「載入中…」。三牌位置喺 loading 期間已按 §3 固定，resolve 後唔跳位。
- **Empty（無存檔）**：caption「尚無存檔」、重回舊憶 disabled 樣式；初入長安／整裝待發正常可用。
- **有存檔**：caption「Stage N 準備」（N = `save.nextStageId`）、重回舊憶可用。
- **Error**：(a) 任一主頁資產（背景或木牌）載入失敗 → 現有文字版 fallback 主頁（同流程、同 disabled 規則），唔出現空白舞台或死牌；fallback 版面唔受今次幾何改動影響。(b) 存檔損壞 → 現有存檔錯誤 modal（刪除存檔並新遊戲／回標題），不變。(c) persistence warning／寫入錯誤 banner 不變。
- **Permission-denied**：不適用——主頁無登入／角色權限閘，所有訪客見到同一主頁；今次唔新增任何權限狀態。重回舊憶 disabled 係存檔狀態，唔係權限。

## 7. Data contract（共用 layout 常數）

唯一數字來源：`game/src/ui/titleLayout.ts`。Client 同 Phaser 兩邊 import 同一份，唔准各自寫一份數字。

- `TITLE_BUTTON_WIDTH = 0.16`（原 0.22）
- 新增 `TITLE_BUTTON_CENTER_X = 0.29`；`TITLE_BUTTON_LEFT` 改為衍生值 `TITLE_BUTTON_CENTER_X − TITLE_BUTTON_WIDTH / 2`（= 0.21），唔寫死第二個數字。
- `TITLE_BUTTON_FIRST_TOP = 0.50`（原 0.485）；`TITLE_BUTTON_GAP = 0.024`（原 0.017）。
- `TITLE_BUTTONS`（id／label／assetPath／aspect）、`titleButtonHeight()`、`titleButtonTops()` 公式不變，自動跟新常數出 §3 嘅高／tops。
- 消費者只准引用常數／函數：`client/src/titleView.tsx`（left/top/width %、caption 置中容器）、`game/src/scenes/TitleScene.ts`（x 由中心線或 LEFT 衍生、caption 置中、牌 container 中心 origin）、`client/src/theme.css`（只改 transform-origin 關鍵字，唔寫幾何數字）。
- 唔新增 server action／schema／存檔欄位；唔改 `game/src/core/` 任何檔案；唔改背景圖同木牌圖檔案。

## 8. Acceptance criteria（逐條 testable）

- **AC1 對齊**：1280×720 舞台截圖量度（以舞台 rect 為準，唔係 viewport）：三牌各自中心 x = 371.2px ±12.8px（29.0% ±1% 舞台寬），三者中心線一致；同書法字中心（§2 量法）誤差 ≤1% 舞台寬。附截圖同量度數字。
- **AC2 細咗＋移右**：每牌寬 = 204.8px ±2px（16.0% 舞台寬），明顯細過舊 281.6px（22%）；左邊 268.8px ±2px、右邊 473.6px ±2px。
- **AC3 唔拉伸**：每牌高 = 78.1／77.7／83.6px ±2px，寬高比同各自 aspect（960/366、960/364、960/392）誤差 ≤1%。
- **AC4 垂直版面**：tops = 360.0／455.4／550.3px ±3px，次序不變；底邊 633.9px ±3px 且 ≤705.6px（98% 舞台高）；第一牌唔遮書法字（top ≥48% 舞台高）。
- **AC5 唔遮人物／建築**：截圖核實三牌右邊（37.0%，hover 放大後 ≤37.3%）同沈孤舟／白璃（x ≳58%）及右邊建築（x ≳79%）無重疊，人物全身可見。
- **AC6 手機 landscape**：844×390 截圖：三牌全部可見、可撳，每牌高 ≥32px（預期約 42／42／45px）；portrait letterbox 同橫置提示不變，背景／木牌無拉伸。
- **AC7 Caption**：無存檔「尚無存檔」、有存檔「Stage N 準備」、檢查中「檢查存檔中…」三態截圖或量度：caption 中心 x = 29.0% ±1% 舞台寬、top 固定喺第二牌底同第三牌頂之間；三態之間 button 位置零跳動。
- **AC8 互動不變**：hover/focus 放大 1.03 且對稱於中心線（放大後中心仍 29.0% ±0.5%）、pressed 0.97、disabled 無反饋；新遊戲（連覆寫確認）、讀取、設定 panel 開關／Esc／focus 返回流程同改版前一致，逐項有測試記錄。
- **AC9 兩邊一致＋單一來源**：Phaser TitleScene 同 client 主頁用同一組常數，幾何一致（量度或 code 核對）；grep 證據：`titleView.tsx`／`TitleScene.ts`／`theme.css` 無寫死 0.16／0.21／0.29 等幾何字面值（常數定義檔除外）。
- **AC10 無越界改動**：changed files 只限 title layout 相關（預期 `game/src/ui/titleLayout.ts`、`client/src/titleView.tsx`、`game/src/scenes/TitleScene.ts`、`client/src/theme.css`）；`game/src/core/`、背景圖、三張木牌圖零改動（以 diff 檔案清單證明）。
- **AC11 建置**：typecheck + build exit 0，交實際 output（唔係口頭聲稱）；資產載入失敗 fallback 同存檔損壞 modal 流程驗證不變。

## 9. 交接

Developer 按 §3／§7 數字實作，唔使再估中心位置；完成後主 agent 即 publish 並派 Reviewer（Reviewer／Tester 按 §8 量度，附截圖數字）。唔開 scheduled task。
## Developer 開發紀錄
# Ticket #34 Developer hand-back — 主頁木牌 buttons 細啲、移右啲，同遊戲名字中間對齊

Existing Space `da-tang-zhen-yao-si-chang-an-ye-xing` reused (live v27 before edit); no duplicate Space created, `createdSpaceSlug` left empty per Problem statement / Designer spec §1. Source edited in place; waiting for main-agent publish (see escalation), then Reviewer.

## Change summary (file → acceptance criteria)

- `game/src/ui/titleLayout.ts` — single source of geometry (AC9): `TITLE_BUTTON_WIDTH` 0.22 → **0.16**, new `TITLE_BUTTON_CENTER_X = 0.29`, `TITLE_BUTTON_LEFT` now derived `CENTER_X − WIDTH/2` (= 0.21, no second hard-coded number), `TITLE_BUTTON_FIRST_TOP` 0.485 → **0.50**, `TITLE_BUTTON_GAP` 0.017 → **0.024**. `TITLE_BUTTONS` aspects and `titleButtonHeight()`/`titleButtonTops()` formulas unchanged (AC2/AC3/AC4). Comment records the measured calligraphy bbox basis from spec §2.
- `client/src/titleView.tsx` — caption container now same left/width as the plaque column (`TITLE_BUTTON_LEFT`/`TITLE_BUTTON_WIDTH`) with `text-center`, so 檢查存檔中…／尚無存檔／Stage N 準備 is centred on the 29.0% line at a fixed top under the load plaque (AC7). Plaque left/top/width already read the shared constants, so they pick up the new geometry with no literal numbers (AC1/AC2/AC9). Save logic, modals, fallback, aria-live untouched (AC8/AC11).
- `game/src/scenes/TitleScene.ts` — Phaser parity (AC9): imports `TITLE_BUTTON_CENTER_X` instead of LEFT; plaque container origin is now the plaque centre (`setOrigin(0.5, 0.5)`, container at centerX) so hover 1.03 / pressed 0.97 scaling is symmetric about the centre line (AC8); caption text at centerX with `setOrigin(0.5, 0)` (AC7). Handlers, disabled styling, Enter/Esc, fallback, banners unchanged.
- `client/src/theme.css` — `.title-plaque` `transform-origin: left center` → **`center`** (AC8); hover/focus brightness 1.12 + scale 1.03, pressed 0.97, disabled brightness 0.55 + grayscale 0.6, 120ms timing and reduced-motion all unchanged. No geometry literals in CSS (AC9).

No changes to `game/src/core/`, `game/public/backgrounds/homepage.jpg`, or the three plaque PNGs (AC10) — verified by mtime scan: only the four files above were modified in this round; core/assets untouched.

## Geometry verification (computed from the shipped constants, 1280×720 stage)

```
width 16.0% = 204.8px | left 21.0% = 268.8px | centre 29.0% = 371.2px | right 37.0% = 473.6px
heights 78.08 / 77.65 / 83.63 px (aspects 960/366, 960/364, 960/392 — no stretch)
tops 360.0 / 455.36 / 550.29 px | bottom 633.92px = 88.04% stage height (≤98%)
caption top 533.01px (in the gap between plaque 2 bottom and plaque 3 top 550.29px)
844×390 landscape: stage ≈693×390, plaque heights 42.3 / 42.1 / 45.3 px (all ≥32px)
right edge 37.0% vs characters x≈58%+ — no overlap (AC5)
```

Grep evidence (AC9): no `0.16/0.21/0.29/0.50/0.024` geometry literals in `titleView.tsx`, `TitleScene.ts` or `theme.css`; numbers exist only in `titleLayout.ts`.

## Build / typecheck (actual local output)

```
$ bun x tsc --noEmit -p client/tsconfig.json && bun x tsc --noEmit -p server/tsconfig.json
SPACE_TYPECHECK_EXIT=0

$ bun build ./client/src/titleView.tsx --outdir /tmp/t34-build --target=browser
Bundled 10 modules in 18ms
  titleView.js  69.1 KB (entry point) + homepage/plaque assets emitted
TITLEVIEW_BUNDLE_EXIT=0
```

Honest limitation: `game/` has no local `node_modules`, so `tsc -p game/tsconfig.json` stops at `error TS2688: Cannot find type definition file for 'vite/client'` (exit 2) before checking source — a missing-dependency issue, not a code error; I did not install deps to avoid lockfile changes outside scope. The TitleScene edit is type-trivial (constant swap, `setOrigin` chaining already used in the file). Full production build runs at main-agent publish; screenshot measurement at 1280×720 and 844×390 (AC1/AC5/AC6) is for Reviewer/Tester against the published version.

## Scope declaration

- changedFiles: `game/src/ui/titleLayout.ts`, `client/src/titleView.tsx`, `game/src/scenes/TitleScene.ts`, `client/src/theme.css`
- affectedAreas: `title-homepage`, `title-layout`
- spaceVersionBefore: v27; spaceVersionAfter: pending main-agent publish (live still v27 at hand-back).
## Reviewer 報告（APPROVED）
# Ticket #34 Reviewer — APPROVED（鎖定版本 v29，verificationGeneration=1）

結論：**APPROVED**。Zero blockers。改動同 Designer spec §3/§4/§5/§7 一致，幾何經獨立驗算吻合，client 同 Phaser 共用單一 layout 來源，現有主頁流程無 regression 跡象。以下 findings 按 severity 排序；只有一項 minor（non-blocking）。

## Blocker

無。

## Major

無。

## Minor（non-blocking，唔需要退回）

1. **Phaser caption 有 +1px 垂直偏移，同 client/spec 字面值差 1px**
   - 位置：`game/src/scenes/TitleScene.ts:121-122`（`captionY = (tops[1] + titleButtonHeight(loadSpec)) * TITLE_DESIGN_HEIGHT + 1`），對照 spec §5「top = 第二牌 top + 其高度」同 client `client/src/titleView.tsx:85,216`（無偏移）。
   - 風險：極低。1px = 0.14% 舞台高，caption 仍喺第二牌底（533.0px）同第三牌頂（550.3px）之間嘅 17.28px gap 入面，符合 AC7；兩邊視覺差異不可見。
   - 建議方向：日後順手改版時可刪走 `+ 1` 令兩邊公式完全一致；今次唔構成退回理由。

## Spec adherence 核對（逐項）

- **§3/AC1/AC2 尺寸同對齊**：`game/src/ui/titleLayout.ts:17-21` — `TITLE_BUTTON_WIDTH=0.16`、`TITLE_BUTTON_CENTER_X=0.29`、`TITLE_BUTTON_LEFT` 為衍生值 `CENTER_X − WIDTH/2`（=0.21，無第二個寫死數字）、`FIRST_TOP=0.50`、`GAP=0.024`，同定案數字逐一相同。獨立驗算（1280×720）：寬 204.8px、左 268.8px、中心 371.2px（29.0%）、右 473.6px，同 spec §3/AC1/AC2 完全吻合；中心線同書法字量度中心（28.7%–29.1%）誤差 ≤0.3% 舞台寬。
- **AC3 唔拉伸**：`titleLayout.ts:31-40` aspects（960/366、960/364、960/392）同 `titleButtonHeight()` 公式不變；驗算高 78.08/77.65/83.63px，同實際 PNG 尺寸（`file` 核實 960×366/364/392）aspect 一致。Client 用 `aspectRatio: spec.aspect` + `object-fit: contain`（`titleView.tsx:205`、`theme.css:69-76`），Phaser 用 `setDisplaySize(w,h)` 按同一公式（`TitleScene.ts:114,136`），兩邊都唔拉伸唔裁切。
- **AC4 垂直版面**：驗算 tops 360.0/455.36/550.29px、底邊 633.92px = 88.04% 舞台高（≤98%），次序不變（`TITLE_BUTTONS` 順序未改），第一牌 top 50% ≥48%，唔遮書法字（底約 44.6%）。
- **AC5 唔遮人物／建築**：右邊 37.0%，hover 放大 1.03 後右邊 = 29.0% + 8.0%×1.03 = 37.24%（≤37.3%），同人物 x≳58%、建築 x≳79% 無重疊。v29 audit 截圖（1440×900）目視確認：三牌置中於書法字下方，沈孤舟/白璃全身可見、無遮擋。
- **AC6 手機 landscape**：驗算 844×390 → 舞台約 693.3×390，牌高 42.3/42.1/45.3px，全部 ≥32px；letterbox 公式（`titleView.tsx:188-189` `aspect-video` + `width: min(100%,177.778vh)`）同 portrait 提示（`:228-230`）未改。
- **§5/AC7 Caption**：Client caption 容器左/寬同牌欄相同（`titleView.tsx:212-216` 用 `TITLE_BUTTON_LEFT/WIDTH`）+ `text-center`，置中於 29.0% 線；top 固定 = 第二牌 top + 其高度（`:83-85`），三態（檢查存檔中…/尚無存檔/Stage N 準備，`:54-56`）只換文字唔移位，button tops 唔依賴存檔狀態；`aria-live`、字體、陰影、saveError 時隱藏（`:211`）不變。Phaser caption x=centerX、`setOrigin(0.5,0)`（`TitleScene.ts:123-127`），同規格一致（+1px 見 minor）。
- **§4/AC8 互動不變**：Client `theme.css:61-96` — `transform-origin: center`（:66），hover/focus brightness 1.12 + scale 1.03、pressed 0.97、disabled brightness 0.55 + grayscale 0.6、120ms、reduced-motion、focus outline 全部保留，disabled 用 `:not(:disabled)` 守衛無反饋。Phaser container 置於牌中心（`TitleScene.ts:135-140` image origin 0.5,0.5、container at centerX, top+h/2），tween scale 1.03/0.97/1 對稱於中心線（:150-165）；disabled 牌無 interactive（:143-148）；pressed-guard、Enter/Esc、modal inert/disable、覆寫確認、設定 panel、focus 返回（client `:62-81,194`）邏輯未改。
- **§7/AC9 單一來源**：grep 證據（Reviewer 獨立重跑）— `titleView.tsx`、`TitleScene.ts`、`theme.css` 無 `0.16/0.21/0.29/0.50/0.024` 幾何字面值；全部消費者只引用 `titleLayout.ts` 常數/函數。Client 用 LEFT 衍生值、Phaser 用 CENTER_X，兩者由同一組常數推導，幾何必然一致。
- **AC10 無越界**：mtime 掃描確認今輪只改申報嘅四個檔案（`titleLayout.ts`、`titleView.tsx`、`theme.css`、`TitleScene.ts`，2026-12-30 13:29）；`game/src/core/`、背景圖、三張木牌圖 mtime 均早於今輪（資產 12:17），零改動。無新增 server action/schema/存檔欄位。
- **AC11 建置**：Reviewer 獨立重跑 `bun x tsc --noEmit -p client/tsconfig.json && bun x tsc --noEmit -p server/tsconfig.json` → exit 0。Published v29 dist 已含新幾何（bundle 內 `Xs=0.16`、left 衍生 `0.20999…`、CSS `transform-origin:center`），audit 截圖正常、無 broken images。Developer 披露嘅 `game/` typecheck 缺 `vite/client` type（缺 local deps，唔係 code error）屬實且已誠實申報；TitleScene 改動為常數替換 + 既有 `setOrigin` chaining，import 無 unused（CENTER_X 有用、LEFT 已移除），喺 `noUnusedLocals` 下亦成立。資產失敗 fallback（client `:151-182`、Phaser `:169-192`）同存檔損壞 modal（client `:122-130`、Phaser `:69-79`）未改。

## Correctness / Security / Readability / Architectural fit

- Correctness：幾何公式同衍生關係正確，浮點誤差（left=0.209999…）喺 AC 容差（±2px）內可忽略；caption/button 位置唔依賴非同步存檔狀態，loading resolve 後零跳位，符合 §6。
- Security：無新輸入面、無新 server action；caption 嘅 `nextStageId` 沿用既有渲染（React 文字節點自動 escape / Phaser text），無注入風險變化。
- Readability：`titleLayout.ts:11-16` comment 記錄量度依據（bbox 同採用中心），`theme.css:55-60`、`TitleScene.ts:137-139` comment 解釋 origin 改動原因，意圖清晰。
- Architectural fit：完全跟 spec §7 — 單一數字來源、消費者只引用常數、CSS 只改 origin 關鍵字；reuse 既有 Space、無 duplicate，符合 Problem statement。

## 結論

Zero blockers、zero majors，一項 minor non-blocking。**APPROVED**，可入 Testing 按 AC1–AC11 做截圖量度（1280×720 中心線/尺寸、844×390 可撳高度、三態 caption、hover 對稱）同流程回歸。
## Tester 測試結果（PASS）
# Ticket #34 Tester Report — PASS（鎖定 v29, verificationGeneration=2）

結論：**PASS**。AC1–AC11 全部有 observed outputs 證明，無 failure。只測試、無改 code（測試 script 放 /tmp/t34-tester/，repo 零改動）。方法：(1) bun 直接 import shipped `game/src/ui/titleLayout.ts` 跑幾何斷言；(2) 本地 serve 已 publish bundle（`.space-build/`，v29 audit 同批 13:53）用 headless Chromium CDP 實測 DOM rect／hover／pressed／click／Esc／fallback，並截 1280×720 與 844×390 圖目視；(3) v29 audit 截圖（1440×900 desktop、390×758 portrait）visual-grounding 量度＋像素探測；(4) typecheck／grep／mtime 靜態核對。註：本地 static serve 無 server API，存檔走 local fallback；new-game click 只影響本地 headless profile，唔掂 live 資料。

## Executed commands 同 actual results

### 1. 幾何斷言（bun run /tmp/t34-tester/geometry.test.ts → GEOMETRY_EXIT=0, ALL PASS）
```
PASS AC1 centre centre=371.2px (29.0%) vs calligraphy 28.7-29.1% diff<=0.3%
PASS AC2 width/left/right w=204.8 left=268.8 right=473.6 oldW=281.6 shrink=27.3%
PASS AC3 heights 78.08/77.65/83.63px, aspect 2.6230/2.6374/2.4490 = spec (960/366,960/364,960/392)
PASS AC4 tops=360.00/455.36/550.29 bottom=633.92px=88.04% <=98% firstTop=50%>=48% order=newGame>load>settings
PASS AC5 right=37.0% hoverRight=37.24% characters>=58% gap=20.76%
PASS AC6 844x390 stage=693.3x390 plaqueW=110.9 heights=42.3/42.1/45.3 all>=32; portrait stage=390x219.4 aspect=1.7778
PASS AC7 captionCentre=29.0% captionTop=533.01px between plaque2 bottom and plaque3 top 550.29, gap=17.28px
PASS AC8 scale1.03 left=20.76% right=37.24% centre=29.00%; scale0.97 centre=29.00%
```

### 2. Headless Chromium CDP 實測 published bundle（1280×720）
```
STAGE {x:0,y:0,w:1280,h:720}
RECTS1280 初入長安 {disabled:false,x:268.8,y:360,w:204.8,h:78.1,cx:371.2}
          重回舊憶 {disabled:true, x:268.8,y:455.4,w:204.8,h:77.6,cx:371.2}
          整裝待發 {disabled:false,x:268.8,y:550.3,w:204.8,h:83.6,cx:371.2}
CAPTION {text:尚無存檔,x:268.8,y:533,w:204.8,cx:371.2}
HOVER   {transform:matrix(1.03,0,0,1.03,0,0),filter:brightness(1.12),origin:102.4px 39.0px(centre),cx:371.2,w:210.9}
PRESSED {transform:matrix(0.97,0,0,0.97,0,0),cx:371.2,w:198.7}
DISABLED_CLICK {plaques:3,caption:尚無存檔}  ← 撳 disabled 重回舊憶無反應、留喺主頁
SETTINGS_OPEN {dialog:整裝待發（遊戲設定）,text:暫無設定|關閉,focus:關閉}
SETTINGS_ESC {dialog:false,focus:整裝待發（遊戲設定）}  ← Esc 關閉＋focus 返回設定牌
SETTINGS_CLICK_OUTSIDE {dialog:false}
RECTS844x390 stage{x:75.3,y:0,w:693.3,h:390} plaques h=42.3/42.0/45.3 w=110.9 全部可見（y 195→343.4<390）
PORTRAIT stage{w:390,h:219.4} hint=[請橫置裝置以獲得最佳戰棋視野]
ASSET_FALLBACK（dispatch error 落背景 img）→ 文字版主頁：新遊戲 New Game(enabled)／繼續 Continue（尚無存檔）(disabled)／整裝待發(enabled)
```
另：無存檔撳初入長安 → 入序幕《上元燈影，盛世暗湧》對白（新遊戲流程不變，本地 profile）。1280×720 同 844×390 截圖目視：三牌細咗、移右置中於書法字下方、caption 置中、沈孤舟／白璃全身可見無遮擋、右邊建築完整。

### 3. v29 audit 截圖量度（1440×900，stage 1440×810 topOffset 45）
```
plaque1/2/3 grounding x 20.8-37.1% centre=28.95% width=16.3%（grounding 約數，與 DOM 實測 21.0/37.0/29.0/16.0 一致）
title grounding x 7.7-49.8% centre=28.75% → 同牌中心差 0.20% 舞台寬 (<=1%)
characters grounding x 58.0-83.6% → 同牌右邊 37.1% 無重疊
mean luminance plaque1(enabled)=80.8 plaque2(disabled)=46.9 plaque3(enabled)=90.6 ← disabled 明顯暗啲
portrait mobile 截圖：16:9 letterbox＋橫置提示，三牌同 caption 置中、無拉伸
```
audit report.json：ok=true、console_errors=[]、images broken=[]、aria 三 button（重回舊憶 disabled）＋尚無存檔、mobile overflow 0。

### 4. 建置／單一來源／範圍
```
$ bun x tsc --noEmit -p client/tsconfig.json && bun x tsc --noEmit -p server/tsconfig.json → TYPECHECK_EXIT=0
$ grep -nE '0.16|0.21|0.29|0.50|0.024' client/src/titleView.tsx game/src/scenes/TitleScene.ts client/src/theme.css → 無 match (exit 1)
bundle 含 0.16 常數同 transform-origin:center；titleView 用 TITLE_BUTTON_LEFT/WIDTH、TitleScene 用 TITLE_BUTTON_CENTER_X，兩邊 import 同一 titleLayout.ts
mtime：四個申報檔 2026-12-30 13:29；game/src/core/* 最遲 10:54、homepage.jpg＋三張木牌 PNG 12:17 → 零越界改動
file：homepage.jpg 2688x1512、btn PNG 960x366/364/392 與 aspect 常數吻合
```
（按 repo AGENTS.md 唔跑 bun build；production build 已喺 publish v29 完成，bundle 實測如上。game/ typecheck 缺 vite/client types 係 Developer 已披露嘅缺 deps 問題，TitleScene 改動經 code 核對＋常數共用證明，唔影響 client 實測。）

## AC 逐項 verdict
- **AC1 對齊 PASS**：DOM cx=371.2px 三牌一致；截圖牌中心 28.95% vs 書法字中心 28.75%，差 0.20% ≤1%。
- **AC2 細咗＋移右 PASS**：w=204.8（舊 281.6，窄 27.3%）、left=268.8、right=473.6，DOM 實測逐一吻合。
- **AC3 唔拉伸 PASS**：h=78.1/77.6/83.6，aspect 同 PNG 實際尺寸一致。
- **AC4 垂直版面 PASS**：tops 360/455.4/550.3、底 633.9=88.04% ≤98%、次序不變、第一牌 50% 唔遮書法字。
- **AC5 唔遮人物／建築 PASS**：右邊 37.0%（hover 37.24%）vs 人物 x≥58%；兩張截圖人物全身可見。
- **AC6 手機 landscape PASS**：844×390 DOM h=42.3/42.0/45.3 ≥32、全可見；portrait letterbox＋提示不變。
- **AC7 Caption PASS**：尚無存檔 cx=371.2、y=533 喺第二牌底同第三牌頂之間；三態共用固定 top/中心（code：caption 只換文字、tops 純函數唔依賴存檔狀態）；檢查中／Stage N 兩態經 code 路徑核對（titleView.tsx:54-56）＋aria-live 保留。
- **AC8 互動不變 PASS**：hover 1.03+brightness1.12 對稱中心（cx 不變 371.2）、pressed 0.97、disabled 撳無反應＋明顯較暗、新遊戲入序幕、設定開／Esc／撳外面關／focus 返回全部 CDP 實測；有存檔覆寫確認同讀取路徑經 App.tsx/titleView code 核對未改。
- **AC9 兩邊一致＋單一來源 PASS**：grep 無幾何字面值；Phaser 用 CENTER_X＋container 中心 origin、caption origin(0.5,0)，與 client 同一組常數推導。
- **AC10 無越界 PASS**：mtime 證明只改四個申報檔，core／背景／木牌圖零改動。
- **AC11 建置＋fallback PASS**：typecheck exit 0；資產失敗 fallback CDP 實測出文字版主頁同 disabled 規則；存檔損壞 modal 路徑 code 未改（titleView.tsx:122-130、TitleScene saveError modal）。

## Edge cases 覆蓋
Loading（檢查存檔中… caption＋disabled，code 核對）、empty 無存檔（實測）、有存檔 caption 格式（code）、資產失敗（實測）、存檔損壞 modal（code 未改）、portrait／landscape letterbox（實測）、hover/pressed 對稱（實測）、disabled 無反饋（實測）、modal inert＋focus 返回（實測 Esc 路徑）。Reviewer minor（Phaser caption +1px）喺 gap 內、唔影響 AC7，同意 non-blocking。

無 failure，無需 reproduction steps。**PASS**，可入 Done。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：Developer changes are complete in the existing Space da-tang-zhen-yao-si-chang-an-ye-xing source (reuse per Problem statement/Designer spec §1; createdSpaceSlug intentionally left empty, no duplicate Space created) and are waiting for the main agent to publish. Main agent: publish the Space, then IMMEDIATELY call agile-development-board recordPublish with ticketId=34, targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing, newVersion=<new live version>, changedFiles=[game/src/ui/titleLayout.ts, client/src/titleView.tsx, game/src/scenes/TitleScene.ts, client/src/theme.css], affectedAreas=[title-homepage, title-layout], publishedBy=<publisher>, to trigger overlap detection (Tickets in Review/Testing overlapping these files/areas must be flagged for re-verification), and only then dispatch the Reviewer. Developer hand-back without publish triggers no overlap flagging.
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
