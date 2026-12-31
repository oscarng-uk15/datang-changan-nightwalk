# Ticket #44 序幕場景 2：西市後巷・黃符燃燒（6.5 秒鏡頭＋妖氣粒子＋跳過）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：high
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v49
- 完成後 Space 版本：v51
- 驗收版本（Reviewer/Tester 鎖定）：v51（tester 鎖定，2026-12-31T18:24:36.639Z）
- 改動範圍：檔案 game/public/backgrounds/ep01_scene02_talismans_miasma.jpg、game/src/scenes/prologueConfig.ts、game/src/scenes/PrologueScene.ts、client/src/prologueView.tsx、client/src/App.tsx、game/tests/prologue-checks.ts；功能 prologue-scene-02、prologue-transition、prologue-particles、space-client-prologue、phaser-prologue
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-20
- 開 Ticket 時間：2026-12-31T14:57:36.285Z；入目前欄位時間：2026-12-31T18:33:14.301Z
- Stage 時間：開 Ticket 2026-12-31T14:57:36.285Z；Development 排隊 2026-12-31T14:58:06.860Z；Development 開始 2026-12-31T17:40:15.239Z；驗收鎖定 2026-12-31T18:24:36.639Z（tester）；入 Done 2026-12-31T18:33:14.301Z
- 改動檔案：game/public/backgrounds/ep01_scene02_talismans_miasma.jpg、game/src/scenes/prologueConfig.ts、game/src/scenes/PrologueScene.ts、client/src/prologueView.tsx、client/src/App.tsx、game/tests/prologue-checks.ts
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer，排喺 #43（序幕場景 1）之後，承接場景 1 轉場接口。唔改 src/core/；唔重新畫底圖；唔掂 Google Drive 上傳（只讀下載）。只做場景 2，場景 3–4 唔喺範圍（轉場只留接口）。

用戶 2026-12-31 14:57 原話需求：
「請幫我在《大唐鎮妖司：長安夜行》（Vite + TypeScript + Phaser 3）實作『序幕・場景 2：西市後巷・黃符燃燒』，唔好重新畫底圖，亦唔好掂 Google Drive 上傳：
1. 素材與路徑：底圖 /tang_demon_bureau_changan_night/backgrounds/ep01_scene02_talismans_miasma.jpg（16:9）；角色：本場景不顯示任何角色 sprite／立繪；路徑起點統一為 /tang_demon_bureau_changan_night/。
2. 鏡頭與走位（總長 6.5s）：0.0s–1.2s 承接場景 1 轉場淡入，camera 由 scale 1.06 推近至 1.12，對準前景燃燒黃符與地縫。1.2s–5.0s camera 緩推至 1.16 並加極輕微呼吸晃動；疊加粒子／光影層（黃符火光閃爍、火星上升、紫黑妖氣翻湧擴散、遠景燈籠微光）。5.0s–6.5s camera 略向巷口上方偏移 (0, -24)，紫黑 vignette 加深後轉場至場景 3（長安燈市・沈孤舟與崔明軒巡夜對話）。
3. 字幕與互動：支援可選旁白設定（預設可留空或顯示短句），點擊可推進／跳過，並提供 scene02Config（duration、zoom、miasmaIntensity、nextSceneId）。
4. 輸出要求：列出新增／修改嘅檔案（例如更新 PrologueScene.ts、prologueConfig.ts）；附上簡短驗收清單（16:9 唔裁切、紫黑妖氣唔遮死跳過按鈕、轉場可接場景 3）。」

實作約束：
- 底圖由 Google Drive tang_demon_bureau_changan_night/backgrounds/ep01_scene02_talismans_miasma.jpg 下載到本機專案對應 backgrounds 路徑，唔上傳 Drive、唔重畫；如 Drive 無此檔，停低 escalate 唔好用其他圖頂替。
- 接 #43 場景 1 嘅 nextSceneId 轉場：場景 1 播完／跳過入場景 2，場景 2 播完／跳過經 nextSceneId 接口去下一步（場景 3 未做，暫接現有下一步流程，唔准假裝場景 3 已存在）。跳過要講明係跳過當前場景定成段序幕，Designer 定並寫明。
- Phaser 同 Space client 兩邊一致；16:9 全屏橫向唔裁切唔黑邊；紫黑妖氣／vignette 唔遮跳過按鈕同字幕；旁白預設留空（唔發明旁白文字），config 可填。
- scene02Config 可設定：duration、zoom、miasmaIntensity、nextSceneId，數值跟上面時間軸。

驗收：1280×720 同 844×390 landscape 截圖（三段時間點各一張）；場景 1→2 轉場連貫；點擊跳過即時；播完自動轉場；typecheck+build exit 0 實際 output；新增／修改檔案清單；簡短驗收清單（16:9 唔裁切、妖氣唔遮跳過按鈕、轉場可接場景 3）。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #44 Designer Spec — 序幕場景 2：西市後巷・黃符燃燒

## 1. 目標與範圍

- 目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（《大唐鎮妖司：長安夜行》，Vite + TypeScript + Phaser 3）。本 Ticket 為 new 模式 workaround，**必須 reuse 既有 Space，唔建 duplicate，`createdSpaceSlug` 留空**。
- 排程：同一 Space 一次一個 Developer；本 Ticket 排喺 #43（序幕場景 1）之後，承接場景 1 嘅轉場接口。
- 只做序幕場景 2（6.5 秒鏡頭＋妖氣粒子＋跳過）。場景 3（長安燈市・沈孤舟與崔明軒巡夜對話）、場景 4 唔喺範圍，只留 `nextSceneId` 轉場接口。
- 唔改 `src/core/`；唔重新畫／改底圖；唔上傳 Google Drive（只讀下載）；本場景唔顯示任何角色 sprite／立繪。
- Phaser 版同 Space client 兩邊行為一致（同一 config、同一時間軸、同一跳過語意）。

## 2. 素材與路徑（資料要求）

- 底圖（唯一）：`/tang_demon_bureau_changan_night/backgrounds/ep01_scene02_talismans_miasma.jpg`，16:9。
- Developer 由 Google Drive `tang_demon_bureau_changan_night/backgrounds/ep01_scene02_talismans_miasma.jpg` 下載到本機專案對應 `backgrounds/` 路徑，保留原檔名；唔上傳 Drive、唔重畫、唔裁切改圖。
- **如 Drive 無此檔：停低 escalate，唔准用其他圖頂替、唔准自行生成底圖。**
- 路徑起點統一 `/tang_demon_bureau_changan_night/`；config 內 asset path 用相對專案路徑引用同一檔案，唔硬編碼絕對本機路徑。
- 無角色素材需求；唔新增 sprite／立繪載入。

## 3. 畫面規格

### 3.1 版面
- 16:9 全屏橫向（landscape），底圖填滿畫布：唔裁切重要內容、唔拉伸變形、唔黑邊。非 16:9 視窗以等比縮放置中（letterbox 區域用場景底色／延伸暗角填補，唔拉伸底圖）。
- 圖層次序（由底至面）：底圖 → 遠景燈籠微光 → 紫黑妖氣層 → 黃符火光／火星粒子 → 紫黑 vignette → 字幕（旁白）→ 跳過按鈕（最面）。
- **妖氣、粒子、vignette 永遠唔遮跳過按鈕同字幕**：UI 層 z-order 最高，妖氣粒子唔喺按鈕／字幕安全區生成或以低 alpha 通過。

### 3.2 鏡頭與走位（總長 6.5s，時間由場景開始計）
| 時段 | Camera | 畫面效果 |
|---|---|---|
| 0.0–1.2s | 承接場景 1 轉場淡入（fade-in）；scale 由 **1.06** 平滑推近至 **1.12**，焦點對準前景燃燒黃符與地縫 | 妖氣初現，火光開始閃爍 |
| 1.2–5.0s | 緩推至 **1.16**；加極輕微呼吸晃動（低頻、小幅度，唔暈眩、唔跳格） | 疊加粒子／光影：黃符火光閃爍、火星上升、紫黑妖氣翻湧擴散、遠景燈籠微光 |
| 5.0–6.5s | 略向巷口上方偏移 **(0, -24)**（設計座標 px，等比縮放）；維持推近感 | 紫黑 vignette 加深，尾段淡出／轉場至 `nextSceneId` |

- 所有 camera 移動用平滑 easing（線性或 easeInOut 均可，但三段之間唔跳變、唔回彈）。
- 呼吸晃動只喺 1.2–5.0s；5.0s 後停止晃動再做偏移，避免同轉場打架。
- 粒子強度由 `miasmaIntensity` 控制（見 §5）；預設值要做到「妖氣明顯但唔遮前景黃符主體同 UI」。

### 3.3 字幕（旁白）
- 可選旁白：預設**留空**（`narration: ""`），唔發明旁白文字；config 填咗先顯示。
- 有旁白時：置於畫面下方安全區、置中、半透明深色底／描邊確保喺妖氣背景上可讀；唔遮跳過按鈕。
- 無旁白時唔顯示空字幕框。

### 3.4 跳過按鈕
- 位置：右下角安全區（避開字幕），全程可見、可點；文案明確「跳過本場」／"Skip scene"（跟現有語言設定，如無則中文）。
- 按鈕喺淡入完成前已可點（唔等 1.2s）。

## 4. User flows 與操作流程

### 4.1 主流程（自動播放）
1. 場景 1 播完或跳過 → 經場景 1 嘅 `nextSceneId` 進入場景 2。
2. 場景 2 載入底圖 → 0.0s 淡入開始 → 按 §3.2 時間軸播 6.5s。
3. 播完（6.5s）→ vignette 加深＋淡出 → 經本場 `nextSceneId` 去下一步。
4. 場景 3 未實作期間：`nextSceneId` 暫接現有下一步流程（例如現有 Title／Stage 01 入口，以 #43 接口現況為準）；**唔准假裝場景 3 已存在、唔准跳去不存在嘅 scene key 而黑屏**。日後場景 3 Ticket 只改 config 嘅 `nextSceneId` 即可接上。

### 4.2 跳過（Designer 定義）
- **跳過 = 只跳過當前場景（場景 2），唔係成段序幕。**跳過後去向同播完一致（`nextSceneId`），令場景 3 接入後流程自然。
- 觸發：撳「跳過本場」按鈕，或點擊／輕觸畫面任意位置（按鈕以外）。兩者行為相同。
- 跳過即時生效：停止時間軸、粒子同 camera tween，短淡出（≤300ms）後轉場；唔重播、唔卡喺半透明狀態。
- 防重複觸發：轉場開始後忽略後續點擊，`nextSceneId` 只觸發一次。
- 鍵盤（桌面）：Space／Enter／Esc 同跳過按鈕等效（如現有序幕已有鍵盤慣例，跟現有慣例並喺交付說明寫明）。

### 4.3 推進
- 本場無對話段落，「點擊推進」即 §4.2 嘅跳至下一場景；唔設多段點擊節點。

## 5. Data contracts

### 5.1 `scene02Config`（放 `prologueConfig.ts` 或現有 prologue config 檔，兩邊共用同一份）
```ts
interface Scene02Config {
  id: string;              // 固定 "prologue-scene-02"（或跟 #43 命名慣例，交付時寫明）
  background: string;      // "backgrounds/ep01_scene02_talismans_miasma.jpg"（相對 /tang_demon_bureau_changan_night/）
  duration: number;        // 總長 ms，預設 6500
  zoom: { start: number; mid: number; end: number }; // 預設 { start: 1.06, mid: 1.12, end: 1.16 }
  miasmaIntensity: number; // 0–1，預設 0.6（妖氣粒子密度／alpha 基準）
  narration: string;       // 預設 ""（留空唔顯示）
  nextSceneId: string;     // 播完／跳過去向；場景 3 未做時接現有下一步
}
```
- 時間軸分段比例固定跟 duration 縮放：淡入推近段 0–1.2/6.5、緩推段 1.2/6.5–5.0/6.5、偏移轉場段 5.0/6.5–1。改 `duration` 唔使改 code。
- `zoom` 三值分別對應 0.0s／1.2s／5.0s 起嘅 scale；5.0–6.5s 維持 `end` 並加偏移 (0,-24)。
- `miasmaIntensity` clamp 喺 0–1；0 = 無妖氣粒子（火光／火星可保留低量或一併關，交付寫明），1 = 最濃但仍唔遮 UI。
- 場景 1 嘅 `nextSceneId` 必須指向本場 id；兩邊 config 交叉引用一致，唔硬編碼 scene key 喺邏輯入面。

### 5.2 預期新增／修改檔案（Developer 交付時列實際清單）
- 修改：`PrologueScene.ts`（場景 2 時間軸、粒子、跳過、轉場；路徑以專案現況為準）。
- 修改：`prologueConfig.ts`（新增 `scene02Config`，更新場景 1 `nextSceneId` 指向場景 2）。
- 新增：底圖檔 `.../backgrounds/ep01_scene02_talismans_miasma.jpg`（Drive 下載原檔）。
- 如需 preload manifest／asset 清單登記底圖，一併列出。
- 唔改 `src/core/` 任何檔案；如發現必須改，停低 escalate。

## 6. States

| State | 行為 |
|---|---|
| Loading | 底圖未載入完：顯示深色底＋載入指示（跟現有 Boot／序幕慣例）；時間軸唔開始計時；跳過按鈕可先顯示，撳跳過直接去 `nextSceneId` 唔等載入 |
| Playing | §3.2 三段時間軸；跳過全程可用 |
| Empty（無旁白） | `narration: ""` 時無字幕框，其餘照常；唔當 error |
| Error（底圖載入失敗） | 唔黑屏卡死：顯示可讀錯誤提示＋「跳過本場」仍可用，撳跳過去 `nextSceneId`；console 留明確錯誤（檔名／路徑）。開發期 Drive 無檔則按 §2 escalate，唔出貨頂替圖 |
| Permission-denied | 本場景無權限需求；如 Drive 下載無權限／被拒，Developer 停低 escalate 寫明檔名，唔繞過、唔用其他圖頂替 |
| Transitioning | 淡出中忽略點擊，轉場只觸發一次 |
| Reduced motion（如平台已有設定） | 跟現有設定減弱呼吸晃動；無現有設定則唔新增設定項（唔發明功能） |

## 7. Measurable acceptance criteria（逐條 testable）

1. **素材正確**：專案內存在 `backgrounds/ep01_scene02_talismans_miasma.jpg`，與 Drive 原檔一致（檔名／尺寸／檔案大小核對），無重畫、無 Drive 上傳紀錄；畫面無任何角色 sprite／立繪。
2. **16:9 唔裁切**：1280×720 截圖底圖填滿全屏、無黑邊、無拉伸、前景黃符與地縫完整可見；844×390 landscape 截圖同樣唔裁切唔變形、UI 喺安全區內。
3. **時間軸**：由場景開始計，總長 6.5s（±0.2s）；0.6s／3.0s／5.8s 三個時間點截圖（兩種解像度各一組）分別呈現：淡入推近中、緩推＋妖氣粒子、偏移＋vignette 加深。
4. **Camera 數值**：code／config 可查 scale 1.06→1.12（1.2s）→1.16（5.0s），5.0–6.5s 偏移 (0,-24)；播放中無跳格、無回彈。
5. **粒子／光影**：1.2–5.0s 可見黃符火光閃爍、火星上升、紫黑妖氣翻湧擴散、遠景燈籠微光（截圖或錄影證據）；改 `miasmaIntensity` 0／1 有可見分別。
6. **妖氣唔遮 UI**：任意時間點截圖，跳過按鈕同字幕（如有）清晰可讀、可點，妖氣／vignette 唔覆蓋 UI 層。
7. **場景 1→2 連貫**：場景 1 播完同跳過兩條路都入到場景 2 淡入，無黑屏、無閃爍、無重播場景 1。
8. **跳過即時**：場景 2 任意時點撳跳過按鈕或點擊畫面，≤300ms 開始淡出並去 `nextSceneId`（只跳本場）；連撳多次只轉場一次。
9. **播完自動轉場**：唔操作等 6.5s，自動經 `nextSceneId` 去現有下一步，唔停喺最後一幀、唔黑屏；config 改 `nextSceneId` 可指向其他既有場景並生效（證明場景 3 可接）。
10. **旁白可選**：預設 `narration: ""` 無字幕框；填入測試短句後字幕顯示喺下方安全區且可讀，清空即消失；交付版預設保持留空。
11. **Config 可調**：改 `duration`／`zoom`／`miasmaIntensity`／`nextSceneId` 唔使改邏輯 code 即生效（Tester 至少驗 duration 同 nextSceneId 各一次）。
12. **兩邊一致**：Phaser 版同 Space client 同一 config、同一時間軸、同一跳過語意，截圖比對無明顯差異。
13. **Error 路徑**：模擬底圖路徑錯誤時有錯誤提示、跳過仍可用、唔卡死（Tester 以改路徑或攔截請求驗證，驗完還原）。
14. **唔影響現有功能**：`src/core/` 無改動（changedFiles 清單核對）；Title／Stage 01 等現有流程可正常進入。
15. **Build 證據**：`typecheck` + `build` exit 0，附實際 output；附新增／修改檔案清單同簡短驗收清單（16:9 唔裁切、妖氣唔遮跳過按鈕、轉場可接場景 3）。

## 8. 交付要求（Developer）

- 列出新增／修改檔案清單（逐個路徑）、`spaceVersionBefore/After`、`affectedAreas`。
- 附 1280×720 同 844×390、三段時間點（0.6s／3.0s／5.8s）截圖證據同 typecheck/build 實際 output。
- 完成後由主 agent 即 publish 並派 Reviewer；唔開 scheduled task。
- Escalate 條件：Drive 無底圖檔或無下載權限、必須改 `src/core/`、#43 轉場接口未就緒或與本 spec 衝突——寫明原因停低，唔自行頂替／繞過。
## Developer 開發紀錄
# Ticket #44 Developer deliverable — 序幕場景 2：西市後巷・黃符燃燒

Reuse 既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`（無建 duplicate，`createdSpaceSlug` 留空）。開始前 live 版本 **v49**；Developer 無 publish 工具，source 已改好等主 agent publish（見 escalation）。唔改 `src/core/`、無角色 sprite／立繪、無 Drive 上傳、無重畫底圖。

## 實作摘要

- **場景 1 → 2**：沿用 #43 已發佈嘅 `scene01Config.nextSceneId = "ep01_prologue_scene02_west_market_alley"`，即 `scene02Config.id`。場景 1 播完同跳過都入場景 2（browser 實測兩條路）。
- **場景 2 時間軸（6.5s）**：0–1.2s 淡入、scale 1.06→1.12 對準前景黃符／地縫焦點 (610,525)；1.2–5.0s 緩推至 1.16＋極輕微呼吸晃動（邊界歸零、唔跳格）；5.0–6.5s 額外偏移 (0,-24)、紫黑 vignette 0.30→0.62 後淡出轉場。分段比例跟 `duration` 縮放。
- **粒子／光影**：遠景燈籠微光 → 紫黑妖氣翻湧（deterministic wisps 由地縫上升擴散）→ 黃符火光閃爍＋火星上升 → 紫黑 vignette → 字幕 →「跳過本場」（最面）。妖氣起源避開右下跳過安全區，粒子層 pointer-events-none／非 interactive，永遠唔遮 UI。
- **跳過語意**：只跳過當前場景（場景 2），唔係成段序幕；去向同播完一致。撳「跳過本場」、點擊畫面、Space／Enter／Esc 等效；200ms 淡出、防重複觸發、載入中同錯誤狀態都可跳過。
- **旁白**：`narration: ""` 預設留空、無空字幕框；config 填字先顯示喺下方安全區（避開跳過按鈕）。無發明旁白文字。
- **`scene02Config`**：`duration: 6500`、`zoom: {start:1.06, mid:1.12, end:1.16}`、`miasmaIntensity: 0.6`（clamp 0–1；0 只關妖氣，火光／火星／燈籠保留；1 最濃仍唔遮 UI）、`nextSceneId: "prologue-dialogue"`。場景 3 未實作，暫接現有序幕對白；日後場景 3 只改 `nextSceneId`。未知 id fallback 去現有對白，唔跳去不存在 scene key、唔黑屏。
- **兩邊一致**：Phaser 同 Space client 共用同一 `prologueConfig.ts`（config／sampler／粒子場）同同一張底圖檔。順手修兩個 Phaser 既有問題：ENVELOP 切換要同步 `displaySize.setAspectMode`（否則 844×390 letterbox 黑邊）；vignette 改 stepped translucent bands（`fillGradientStyle` 係 WebGL-only，Canvas renderer 會變 opaque 黑框）。

## 新增／修改檔案 → acceptance criterion

| 檔案 | 對應 criterion |
|---|---|
| `game/public/backgrounds/ep01_scene02_talismans_miasma.jpg`（新增，Drive 原檔下載） | 1 素材正確 |
| `game/src/scenes/prologueConfig.ts`（`scene02Config`、validate、sampler、粒子場） | 3 時間軸、4 camera 數值、5 粒子、10 旁白、11 config 可調 |
| `game/src/scenes/PrologueScene.ts`（Phaser 場景 2、handler 轉場、跳過、error/loading） | 2 16:9、6 妖氣唔遮 UI、7 場景1→2、8 跳過、9 自動轉場、13 error |
| `client/src/prologueView.tsx`（Space client 場景 2，同一 config／底圖） | 2、5、6、8、10、12 兩邊一致、13 |
| `client/src/App.tsx`（`prologue2` screen + nextSceneId routing） | 7、9、14 唔影響現有流程 |
| `game/tests/prologue-checks.ts`（場景 2 headless checks） | 3、4、5、10、11 證據 |

素材核對：Drive `tang_demon_bureau_changan_night/backgrounds/ep01_scene02_talismans_miasma.jpg`，2688×1512，2,782,437 bytes，MD5 `eebbd3f2be8f015cd1d1e008317200c1`；本機檔 MD5／大小／尺寸完全一致。

## 驗證證據

- `bun run tests/prologue-checks.ts` → **ALL PROLOGUE CHECKS PASS**（exit 0；含 zoom 1.06/1.12/1.16、(0,-24) 偏移、邊界呼吸歸零、edge coverage、miasma 0/1、narration 空／有字、duration 縮放、安全區）。
- `bun run tests/core-checks.ts` → **213 checks PASS**（exit 0）。
- Game typecheck：`npm run typecheck`（`tsc --noEmit`）→ **exit 0**。
- Game build：`vite build` → **exit 0**，`✓ 42 modules transformed`、`✓ built in 9.46s`，dist 含 `backgrounds/ep01_scene02_talismans_miasma.jpg`（只有既有 chunk-size warning）。
- Space typecheck：`bun run typecheck`（client + server `tsc --noEmit`）→ **exit 0**。Space client bundle 由 publish builder 產生（手動 `build:client` 被平台 guard 拒絕，唔係 code error）；publish 時會正式 build。
- Browser 實測（真 App harness，Playwright/Chromium）：**ALL BROWSER CHECKS PASS**。1280×720 同 844×390 各影 0.6s／3.0s／5.8s（實際 elapsed 625–672ms／3018–3092ms／5818–5841ms），檔案 `/tmp/ticket44-shots/scene02-{1280x720,844x390}-{0.6s,3.0s,5.8s}.png`；跳過按鈕 bbox 1280×720=(1170,664,98×44)、844×390=(734,334,98×44)，全程喺安全區。場景 1 自然播完入場景 2 PASS；點擊畫面跳過 222–290ms 入對白、連撳只轉一次 PASS；播完自動轉場 PASS；攔截底圖請求 → 錯誤面板寫明路徑＋「跳過本場」去對白 PASS（`/tmp/ticket44-shots/scene02-error-1280x720.png`）。
- Phaser 實測（臨時 harness，驗完已刪）：1280×720 3.0s／5.8s、844×390 3.0s 截圖全屏 cover、跳過清晰；播完自動轉場、點擊跳過 PASS。

## 簡短驗收清單

- [x] 16:9 唔裁切重要內容、唔拉伸、唔黑邊：1280×720 底圖填滿；844×390 cover（只裁上下 overflow，黃符／地縫／UI 完整，兩邊一致）。
- [x] 紫黑妖氣／vignette 唔遮跳過按鈕同字幕：UI 層最高，六張截圖「跳過本場」清晰可讀。
- [x] 轉場可接場景 3：`nextSceneId` 暫接現有序幕對白，場景 3 落地只改 config；唔假裝場景 3 已存在。
- [x] `src/core/` 無改動；Title／Stage 01 流程不變（core-checks 213 PASS）。
## Reviewer 報告（APPROVED）
# Ticket #44 Reviewer — 序幕場景 2：西市後巷・黃符燃燒

**Verdict: APPROVED**（zero blockers；以下只有 minor，唔阻入 Testing）

審查範圍：鎖定版本 v51（verificationGeneration=1）；檔案 `game/public/backgrounds/ep01_scene02_talismans_miasma.jpg`、`game/src/scenes/prologueConfig.ts`、`game/src/scenes/PrologueScene.ts`、`client/src/prologueView.tsx`、`client/src/App.tsx`、`game/tests/prologue-checks.ts`。對照 Designer spec §1–§8 逐項 audit correctness／security／readability／architectural fit／spec adherence 同 regression。

## 驗證方式（reviewer 親自核對，唔只信 Developer 摘要）

- 底圖實檔：2688×1512、2,782,437 bytes、MD5 `eebbd3f2be8f015cd1d1e008317200c1`，與 Developer 申報嘅 Drive 原檔核對值完全一致；無重畫跡象、路徑同檔名跟 spec §2。
- 親自重跑 `bun run tests/prologue-checks.ts` → `ALL PROLOGUE CHECKS PASS`（exit 0），含 zoom 1.06/1.12/1.16、(0,-24) 偏移、呼吸邊界歸零、edge coverage、miasma 0/1、narration 空／有字、duration 縮放、安全區。
- `game/src/core/` 檔案 timestamp 全部停留 2026-12-30，本輪無改動（spec §1／criterion 14）。
- 逐行讀晒三個實作檔同 App 路由段（`App.tsx:49,125-157,223-231`）。

## Spec adherence 核對（通過項）

- **素材／範圍**：`prologueConfig.ts:111-120` scene02Config 數值全跟 spec §5.1（duration 6500、zoom 1.06/1.12/1.16、miasmaIntensity 0.6、narration ""、background 相對路徑）；id 沿用 #43 已發佈嘅 `ep01_prologue_scene02_west_market_alley`，場景 1 `nextSceneId`（`prologueConfig.ts:78`）正確指向本場。無角色 sprite／立繪載入（兩 renderer 均無）。`nextSceneId: "prologue-dialogue"` 暫接現有對白、唔假裝場景 3 存在，未知 id 兩邊都 fallback 去現有對白（`PrologueScene.ts:272-285`、`App.tsx:137-157`），唔會跳去不存在 scene key 黑屏；場景 3 日後只改 config。
- **時間軸／camera 計算**：`samplePrologueScene02`（`prologueConfig.ts:311-362`）分段比例跟 duration 縮放（1.2/6.5、5.0/6.5）；zoom 以焦點 (610,525) 固定點公式 `offset=(1-scale)*(focus-centre)` 推導正確（scale 1.16 時 offset (+4.8,-26.4)，加尾段 (0,-24) 後 -50.4 仍在 57.6px 垂直 margin 內，唔露邊，headless edge-coverage check 覆蓋全程）；呼吸晃動 envelope `sin(pi*p)` 邊界歸零、5.0s 後停止再偏移，無跳格／回彈；vignette 0.18→0.30→0.62 紫黑加深。兩 renderer 共用同一 sampler／config／粒子場（single source of truth），行為一致（criterion 12 架構上成立）。
- **圖層／UI 安全**：兩邊圖層次序跟 spec §3.1（底圖→燈籠微光→妖氣→火光／火星→vignette→字幕→跳過最面）；粒子層 pointer-events-none／非 interactive，妖氣起源避開右下安全區；跳過按鈕右下「跳過本場」≥44px、淡入前已可點（client `prologueView.tsx:357-368` loading 態按鈕；Phaser `PrologueScene.ts:144-150`），字幕置中於跳過按鈕左側安全區、預設留空無空框（criterion 6、10）。
- **跳過語意**：只跳本場、去向同播完一致；按鈕／點擊畫面／Space／Enter／Esc 等效，200ms 淡出（≤300ms）、`finishedRef`/`finished` 防重複觸發只轉一次（criterion 8、9）；載入中同錯誤狀態都可跳過，錯誤面板寫明底圖路徑、唔用其他圖頂替（spec §6、criterion 13）。
- **Config 可調**：duration／zoom／miasmaIntensity（clamp 0–1，0 只關妖氣、火光／火星／燈籠保留並已寫明）／nextSceneId 改 config 即生效，唔使改邏輯（criterion 11）；validate 失敗 fallback 預設值唔黑屏。
- **Regression**：App 只新增 `prologue2` screen 同 nextSceneId 路由，Title／Continue／Stage 01／對白流程不變；Phaser ENVELOP 只喺序幕場景生效、shutdown 還原 FIT，唔影響其他場景縮放；vignette stepped bands 避開 Canvas renderer `fillGradientStyle` opaque 問題，處理正確。
- **Security**：旁白經 React text／Phaser Text 渲染，無 HTML injection 面；無新增網絡請求、無 secret、無 Drive 上傳路徑；asset path 係靜態相對路徑，唔硬編碼本機絕對路徑。

## Findings（按 severity 排序）

### Blocker
- 無。

### Major
- 無。

### Minor
1. **844×390 用 cover 裁切而非 spec §3.1 字面嘅 letterbox** — `prologueView.tsx:147-160`、`PrologueScene.ts:181-189`：非 16:9 時以 ENVELOP/cover 裁上下 overflow（約 42 CSS px），而非等比置中加底色填補。Spec 本身有內在矛盾（§3.1 letterbox vs「唔黑邊」＋criterion 2 唔裁切——2.16:1 視窗三者不可兼得），實作選擇同 #43 場景 1 一致、保住前景黃符／地縫焦點同 UI 安全區，屬合理取捨，唔構成 blocker。風險：底部前景內容喺 844×390 有機會被裁走一截。建議：Tester 喺 844×390 截圖逐張確認黃符／地縫完整可見（criterion 2）；日後 spec 應修訂 §3.1 寫明 cover 語意，消除矛盾。
2. **Phaser 物件引用喺 scene restart 後未重置** — `PrologueScene.ts:129-135` `init()` 只重置 status/elapsed/finished/loadFailed，`bg/black/skip/subtitle` 等引用喺場景 1→2 restart 後、create() 重賦值前指向已銷毀物件。載入中撳「跳過本場」時 `finish()` 會對已銷毀嘅 `black` 開 tween（`PrologueScene.ts:286-292`）；錯誤狀態下 resize 觸發 `layoutUi()` 亦會操作 stale 引用（`PrologueScene.ts:311-313`）。現行 Phaser 行為下大概率仍可完成轉場，但屬脆弱路徑。建議：`init()` 一併將所有 GameObject 引用設 null，令 loading/error 跳過走即時 `go()` 分支。
3. **validate 喺每幀 sampler 內執行** — `prologueConfig.ts:311-315` `samplePrologueScene02` 每 call 都 `validateScene02Config`；config 無效時 `console.warn` 會以幀率洗版 console。建議：validate 只喺 module 載入／config 變更時做一次，sampler 用已驗證 config；或 warn 只出一次。
4. **zoom 驗證唔保證唔露邊** — `prologueConfig.ts:136-138` 只驗 zoom > 0；若日後 config 將 zoom 設 <1（或 end 太細配 (0,-24) 偏移），底圖會露邊／黑邊，違反 criterion 2 嘅保證範圍。預設值安全。建議：validate 加 zoom ≥1（或按偏移 margin 驗證）並 fallback／warn。
5. **截圖證據路徑已不存在** — Developer 摘要引用 `/tmp/ticket44-shots/*.png`，reviewer 核對時該目錄已不存在，六張截圖無法覆核。唔影響 code 正確性，但 Tester 需自行重影 1280×720／844×390 三段時間點證據（criterion 2、3、5、6），唔好引用 Developer 嘅舊路徑。
6. **安全區測試只驗粒子起源、唔驗實際延伸** — `prologue-checks.ts:198-199` 只 assert wisp 起源＋半徑 < 安全區界，未計入 grow（×1.4）、sway 同 +36 drift 後嘅實際橢圓延伸；延伸有機會低 alpha 通過跳過按鈕下方。實作上 UI 層永遠喺最面、按鈕有半透明底，spec §3.1 亦容許低 alpha 通過，故只屬測試覆蓋小缺口。建議：日後將延伸計入 assert，或喺註解寫明容許低 alpha 通過。

## 結論

實作同 Designer spec 一致：6.5 秒三段時間軸、妖氣／火光／火星／燈籠粒子、只跳本場嘅跳過語意、scene02Config 四項可調、場景 1→2 承接同場景 3 config-only 接口、兩 renderer 共用同一 contract、唔改 core、底圖為 Drive 原檔。Zero blockers、zero majors，**APPROVED** 入 Testing；minor 1 同 5 交 Tester 喺截圖驗收時重點確認，minor 2–4、6 建議日後順手修，唔需退回 Developer。
## Tester 測試結果（PASS）
# Ticket #44 Tester Report — 序幕場景 2：西市後巷・黃符燃燒

**Verdict: PASS**（鎖定版本 v51，verificationGeneration=2；獨立驗證，唔只信 Developer/Reviewer 摘要；只測試，冇改 code）

## Executed commands / 操作與 observed outputs

### 1. 素材核對
- `md5sum game/public/backgrounds/ep01_scene02_talismans_miasma.jpg` → `eebbd3f2be8f015cd1d1e008317200c1`；`stat` → 2,782,437 bytes；`file` → JPEG 2688×1512。與 Developer 申報 Drive 原檔值完全一致。
- `grep sprite/角色名 client/src/prologueView.tsx game/src/scenes/PrologueScene.ts` → 只命中註解（"no sprite/portrait loaded"、sprite sheets 註解），無角色載入；截圖亦無角色。

### 2. Headless tests（親自重跑）
- `bun run game/tests/prologue-checks.ts` → **ALL PROLOGUE CHECKS PASS，exit 0**（含 scene02 zoom 1.06/1.12/1.16、(0,-24) 偏移、呼吸邊界歸零、edge coverage、miasma 0/1、narration 空/有字、duration 縮放、安全區、skip ≥44px）。
- `bun run game/tests/core-checks.ts` → **213 checks PASS，exit 0**（regression）。
- 自寫 edge script `/tmp/t44-edge.ts`（import 真 prologueConfig）→ **ALL EDGE CHECKS PASS，exit 0**：
  - t=0/1200/5000/6500 scale = 1.06/1.12/1.16/1.16；offsetY 6500−5000 = −24 精確；vignette 0.18→0.62；blackAlpha 1→0（1.2s）。
  - 全程每 16ms 掃描：scale 單調不減、最大幀間 offset 跳變 0.384px（無跳格/回彈）、背景永不露邊（|offset| ≤ zoom margin）。
  - duration 改 13000 → phase boundaries 2400/10000、sampler 跟隨；nextSceneId 改 "title" 經 validate 保留；miasmaIntensity 5→1、−5→0 clamp，count 0/18/30（0/0.6/1）；narration 空 alpha=0、有字 alpha>0；duration=0 fallback 6500；t 超界 clamp。
  - （首跑有一項 FAIL 係我測試腳本用浮點嚴格相等比 2399.999…，修正 tolerance 後 PASS，非產品缺陷。）

### 3. Typecheck / Build
- Space：`bun run typecheck`（client+server tsc --noEmit）→ **exit 0**。
- Game：`npm run typecheck`（tsc --noEmit）→ **exit 0**。
- Game build（/tmp 副本，唔污染 source）：`vite build` → **exit 0**，`✓ 42 modules transformed`、`✓ built in 9.97s`，dist/backgrounds/ 含 ep01_scene02_talismans_miasma.jpg（2.7M）；只有既有 chunk-size warning。

### 4. Browser 實測（Space client，v51 built bundle，headless Chromium CDP，真 App 流程：Title→新遊戲→場景1→場景2）
截圖 `/tmp/t44-shots/`（本輪新影，唔引用 Developer 舊路徑）：
- 1280×720：0.6s elapsed=601ms、3.0s=3001ms、5.8s=5800ms；skipBox=(1170,664,98×44) z=20 全程可見；img natural 2688×1512、transform scale 1.091→1.138→1.16。
- 844×390：0.6s=573ms、3.0s=2956ms、5.8s=5756ms；skipBox=(734,334,98×44)；scale 1.088→1.138→1.16。
- 目視六張截圖：底圖填滿全屏、無黑邊、無拉伸；前景燃燒黃符與地縫喺兩種解像度完整可見（844×390 cover 只裁上下 overflow，黃符/地縫主體完整，回應 Reviewer minor 1）；紫黑妖氣、火星、遠景燈籠微光可見；「跳過本場」清晰可讀、妖氣唔遮 UI；無角色；旁白預設留空（scene02 innerText 只有「跳過本場」，無空字幕框）。
- 場景1自然播完→場景2：wall 10134ms（含 boot/title/save-load），入到場景2淡入，無黑屏。場景1跳過→場景2：PASS。
- 場景2播完自動轉場：scene2 見到後 6979ms 離開（6.5s+200ms fade+polling），去現有序幕對白「序幕《上元燈影，盛世暗湧》」，唔停最後一幀、唔黑屏、唔假裝場景3。
- 跳過即時：844×390 點擊畫面連撳三次 → 216ms 入對白、只轉一次；1280×720 喺 elapsed=364ms（淡入未完）撳「跳過本場」→ 258ms 轉場；Esc → 220ms 轉場。全部 ≤300ms fade 語意，只跳本場。
- Error 路徑：CDP Fetch 攔截 ep01_scene02 jpg 請求並 fail（停用 cache 後）→ 錯誤面板「序幕場景載入失敗 / 無法載入底圖 backgrounds/ep01_scene02_talismans_miasma.jpg，不會以其他圖片代替。/ 重試 / 跳過本場」；撳「跳過本場」→ 入對白，唔卡死。截圖 `1280x720-error.png`。

### 5. Phaser 實測（/tmp build，1280×720）
- Title 正常載入（Phaser v3.90.0 Canvas，無 exception）；撳「初入長安」→ 場景1 → 跳過 → 場景2 約3s 截圖 `phaser-scene02-3s.png`：同 client 一致（同一底圖、紫黑妖氣、火星、「跳過本場」右下清晰、無角色、無黑框）；撳跳過 → 序幕對白。Console 無 exception。
- Phaser dist 底圖 HTTP 200、2,782,437 bytes。

### 6. Regression / 範圍
- `game/src/core/` 檔案 timestamp 全部 2026-12-30，本輪無改動；core-checks 213 PASS；Title/對白流程 browser+Phaser 實測正常。
- scene02Config：duration 6500、zoom 1.06/1.12/1.16、miasmaIntensity 0.6、narration ""、nextSceneId "prologue-dialogue"（暫接現有對白）；App 路由另支援 nextSceneId "title"/"prep"/handler/未知 fallback 對白，證明場景3日後 config-only 接入（criterion 9/11）。

## Acceptance criteria 逐項
1. 素材正確 **PASS**（MD5/大小/尺寸一致、無角色）
2. 16:9 唔裁切 **PASS**（1280 填滿；844 cover 黃符/地縫/UI 完整、無黑邊拉伸）
3. 時間軸 6.5s **PASS**（三時間點兩解像度截圖 elapsed 見上；自動轉場 ~6.98s wall 含 fade）
4. Camera 數值 **PASS**（1.06→1.12→1.16、尾段額外 (0,-24)、max jump 0.384px/frame）
5. 粒子/光影 **PASS**（截圖妖氣/火星/燈籠；miasma count 0/18/30）
6. 妖氣唔遮 UI **PASS**（skipBox 98×44、z=20、六截圖清晰）
7. 場景1→2 連貫 **PASS**（自然播完+跳過兩條路）
8. 跳過即時 **PASS**（216/258/220ms、連撳只轉一次、淡入前可跳）
9. 播完自動轉場 **PASS**（去現有對白；nextSceneId 可改 title/prep）
10. 旁白可選 **PASS**（預設空無框；sampler 有字 alpha>0）
11. Config 可調 **PASS**（duration 13000、nextSceneId、zoom/miasma clamp 實測）
12. 兩邊一致 **PASS**（共用 prologueConfig/底圖；Phaser 截圖比對一致）
13. Error 路徑 **PASS**（攔截請求→錯誤面板寫明路徑→跳過去對白）
14. 唔影響現有 **PASS**（core 無改動、213 checks、Title/對白正常）
15. Build 證據 **PASS**（typecheck×2 exit 0、vite build exit 0 42 modules）

## 簡短驗收清單
- [x] 16:9 唔裁切重要內容、唔拉伸、唔黑邊
- [x] 紫黑妖氣/vignette 唔遮跳過按鈕同字幕
- [x] 轉場可接場景3（只改 nextSceneId；現暫接對白，唔假裝場景3存在）

無 failure，無需 reproduction steps。Reviewer minors 2–4、6 為非阻塞建議，今輪實測未觸發問題。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish：請 publish 既有 Space da-tang-zhen-yao-si-chang-an-ye-xing（reuse，唔建 duplicate；live 目前 v49）嘅今次 source 改動。Publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=44、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles 同 affectedAreas 用本交回申報值、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
