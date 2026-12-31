# Ticket #43 序幕場景 1：盛唐上元燈會全景（8 秒鏡頭＋字幕＋跳過）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：high
- 修正循環輪次：第 2 輪
- 開發前 Space 版本（rollback 用）：v51
- 完成後 Space 版本：v53
- 驗收版本（Reviewer/Tester 鎖定）：v53（tester 鎖定，2026-12-31T18:37:38.374Z）
- 改動範圍：檔案 game/src/scenes/PrologueScene.ts、game/src/scenes/prologueConfig.ts、game/tests/prologue-checks.ts、client/src/prologueView.tsx；功能 prologue-scene01、prologue-skip-button、prologue-keyboard、phaser-cover-fit
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-20
- 開 Ticket 時間：2026-12-31T14:54:20.170Z；入目前欄位時間：2026-12-31T18:38:52.437Z
- Stage 時間：開 Ticket 2026-12-31T14:54:20.170Z；Development 排隊 2026-12-31T17:41:56.486Z；Development 開始 2026-12-31T18:20:37.586Z；驗收鎖定 2026-12-31T18:37:38.374Z（tester）；入 Done 2026-12-31T18:38:52.437Z
- 改動檔案：game/src/scenes/PrologueScene.ts、game/src/scenes/prologueConfig.ts、game/tests/prologue-checks.ts、client/src/prologueView.tsx
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer，排喺 #42 之後。唔改 src/core/；唔重新畫底圖；唔掂 Google Drive 上傳（只讀下載）。

背景：用戶 2026-12-31 14:54 指示：按新遊戲後會有劇情，包括 4 個場景，先做第一個。只做場景 1，場景 2–4 唔喺本 Ticket 範圍（轉場只留接口）。

用戶原話需求：
「請幫我在《大唐鎮妖司：長安夜行》（Vite + TypeScript + Phaser 3）實作『序幕・場景 1：盛唐上元燈會全景』，唔好重新畫底圖，亦唔好掂 Google Drive 上傳：
1. 素材與路徑：底圖 /tang_demon_bureau_changan_night/backgrounds/ep01_scene01_lantern_panorama.jpg（對應現有全景圖，16:9）；角色：本場景不顯示任何角色 sprite／立繪；路徑起點統一為 /tang_demon_bureau_changan_night/。
2. 鏡頭與走位（總長 8.0s）：0.0s–2.0s 黑幕淡入，camera 由 scale 1.08 緩慢拉回 1.00，x 偏移 +40 -> 0；章節牌『序幕・上元燈影』淡入後淡出。2.0s–6.5s camera 緩推至 scale 1.03；疊加輕量粒子／光影層（上升天燈光點、間歇煙花、燈籠/火堆呼吸閃爍、底部夜霧慢移）。6.5s–8.0s camera 微向右下偏移 (+24, +18)，邊緣暗角輕微加深，完成後觸發轉場至場景 2（西市後巷・黃符燃燒）。
3. 字幕與互動：2.0s–6.5s 顯示旁白：『世人皆道長安繁華如夢，卻不知夜幕之下，鎮妖司的燈火從未熄滅。』支援點擊推進／跳過，並提供可設定的 scene01Config（duration、pan、subtitle、nextSceneId）。
4. 輸出要求：列出新增／修改嘅檔案（例如 PrologueScene.ts、prologueConfig.ts）；附上簡短驗收清單（16:9 唔裁切黑邊、粒子唔影響點擊跳過、轉場可接場景 2）。」

實作約束：
- 底圖由 Google Drive tang_demon_bureau_changan_night/backgrounds/ep01_scene01_lantern_panorama.jpg 下載到本機專案對應 backgrounds 路徑（跟現有素材慣例），唔上傳 Drive、唔重畫、唔裁切內容；如 Drive 無此檔，停低 escalate 唔好用其他圖頂替。
- 新遊戲流程接入：按「初入長安」新遊戲後先播序幕場景 1，播完／跳過後去邊（現有劇情／出戰準備流程）Designer 要查現行流程並寫明，唔好打斷現有存檔／覆寫確認邏輯；場景 2 未做，nextSceneId 只留 config 接口，轉場觸發後暫接現有下一步流程，唔准假裝場景 2 已存在。
- Phaser 同 Space client 兩邊行為一致（跟現有雙 renderer 慣例）；16:9 全屏橫向，唔裁切、唔黑邊（cover/fit 策略 Designer 定並量度）；粒子層唔擋點擊跳過；跳過鍵／點擊推進明確可見但唔遮字幕。
- scene01Config 可設定：duration、pan、subtitle、nextSceneId，數值跟上面時間軸，唔寫死散落各處。

驗收：1280×720 同 844×390 landscape 截圖（章節牌、字幕、粒子、暗角各階段至少一張連時間點）；點擊跳過即時生效；播完自動轉場；新遊戲完整流程行得通；typecheck+build exit 0 實際 output；新增／修改檔案清單；簡短驗收清單（16:9 唔裁切黑邊、粒子唔影響點擊跳過、轉場可接場景 2）。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #43 Designer Spec — 序幕場景 1：盛唐上元燈會全景

## 0. 範圍與既有流程（已查現行 code）

- 目標係既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`，必須 reuse；唔建 duplicate Space，Developer 交回時 `createdSpaceSlug` 留空。同一 Space 一次一個 Developer，本 Ticket 排喺 #42 之後。
- 只做序幕場景 1。場景 2–4 唔喺本 Ticket 範圍；唔准假裝場景 2 已存在，只留 `nextSceneId` 接口。
- 唔改 `src/core/`（即 `game/src/core/`）、唔改存檔 schema、唔改既有對白 JSON 內容、唔重新畫／裁切／調色底圖、唔上傳 Google Drive（只讀下載）。
- 現行新遊戲流程（Space client `client/src/App.tsx` 同 Phaser `game/src/scenes/TitleScene.ts` 一致）：標題撳「初入長安（新遊戲）」→ 若有存檔先彈覆寫確認（取消留喺標題）→ 確認／無存檔先 `createNewSave` 並 persist → 既有序幕對白（`dialogues.prologue`）→ 出戰準備 Prep Stage 01。「重回舊憶（讀取）」直接去 Prep，唔播序幕。
- 本 Ticket 插入點：**新存檔建立並 persist 之後、既有序幕對白之前**播場景 1；播完／跳過後接返既有序幕對白，再去 Prep Stage 01。咁樣唔打斷覆寫確認、存檔建立時機同既有劇情。存檔損壞嘅「刪除存檔並新遊戲」流程照舊，刪除後重開新遊戲亦經場景 1。
- Phaser 同 Space client 兩邊行為一致：共用同一份 config／timeline sampler（見 §5），唔准兩邊各寫一套時間數值。

## 1. User flows

1. **新遊戲（無存檔）**：標題 →「初入長安」→ 建立並 persist 新存檔 → 場景 1（8.0s）→ 既有序幕對白 → Prep Stage 01。
2. **新遊戲（有存檔）**：標題 →「初入長安」→ 覆寫確認；撳「取消」留喺標題、舊存檔不變、唔播場景 1；撳「確定覆寫」先建立新存檔並播場景 1，其後同流程 1。
3. **繼續遊戲**：「重回舊憶」→ 直接 Prep（按 `save.nextStageId`），唔播場景 1。
4. **點擊推進**：場景播放期間撳畫面任意位置（跳過鍵除外）推進到下一個 beat：`t < 2.0s` 跳去 2.0s（字幕開始）；`2.0s ≤ t < 6.5s` 跳去 6.5s；`t ≥ 6.5s` 即完成並轉場。推進係即時跳時間軸狀態，唔排隊播 tween。
5. **跳過**：右上角常駐「跳過 Skip」鍵，任何時間（loading 除外）撳即結束場景並轉場；鍵盤 `Esc` 等同跳過，`Enter`／`Space` 等同點擊推進。
6. **自動轉場**：時間軸到 8.0s 自動觸發轉場（見 §4），唔使用戶操作。
7. **轉場目的地**：`nextSceneId` 指向場景 2（西市後巷・黃符燃燒）接口；場景 2 未註冊／未實作時，fallback 去既有序幕對白（流程 1 嘅下一步），唔顯示 placeholder 場景 2、唔報錯卡死。將來場景 2 Ticket 只需註冊該 id 嘅 handler，唔使改場景 1 時間軸。

## 2. 畫面與時間軸（總長 8.0s，時鐘喺底圖載入完成、第一幀顯示先開始）

設計座標以 1280×720 為準；`offsetX/offsetY` 係底圖層相對舞台中心嘅平移（design px，+x 向右、+y 向下），`scale` 係底圖相對「剛好填滿 16:9 舞台」嘅倍率。章節牌、字幕、跳過鍵係固定 UI 層，唔跟 camera scale／offset 移動。場景內**唔顯示任何角色 sprite／立繪**，亦唔 preload sprite sheet。

| 時間 | Camera | 畫面 |
|---|---|---|
| 0.0–2.0s | scale 1.08 → 1.00，offsetX +40 → 0，offsetY 0；ease-out | 黑幕 overlay alpha 1 → 0（淡入畫面）；章節牌「序幕・上元燈影」0.25–0.75s 淡入、hold、1.35–1.90s 淡出 |
| 2.0–6.5s | scale 1.00 → 1.03，offset (0,0)；linear 或 ease-in-out | 粒子／光影層（§3）；旁白字幕顯示（§4） |
| 6.5–8.0s | offset (0,0) → (+24,+18)；scale 1.03 → 1.06 | 邊緣暗角 alpha 約 0.18 → 0.34 加深；字幕已淡出；8.0s 觸發轉場 |

- Phase C scale 升到 1.06 係邊緣覆蓋需要：scale 1.03 時左右餘量只有 19.2px、上下 10.8px，唔夠覆蓋 (+24,+18) 平移會露邊；1.06 時餘量 38.4／21.6px，先至全程無露邊／黑邊。Phase A scale 1.08 餘量 51.2px ≥ offsetX 40，同樣無露邊。
- 章節牌：畫面中央偏上（約舞台高度 38%），serif 字體、金色字、半透明深色底＋細金邊，唔遮跳過鍵。
- 轉場：完成／跳過時 150–250ms 淡去黑再入下一畫面；轉場只觸發一次，重覆點擊／跳過／計時到期唔得重覆觸發。

### Cover／fit 策略（Designer 定案，附量度）

採 **cover 全屏**（跟 #42 battle cover-fit 慣例一致）：1280×720 設計舞台以 `s = max(viewportW/1280, viewportH/720)` 放大填滿 viewport，置中，唔拉伸變形、無黑邊。

- 1280×720：s = 1.0，底圖完整顯示，零裁切、零黑邊。
- 844×390（較 16:9 闊）：s = 0.659，底圖顯示 844×474.8，上下各裁約 42.4 CSS px（垂直共裁 17.9%），無黑邊、無變形；呢個係 cover 喺非 16:9 viewport 嘅必然取捨，優先保證全屏無黑邊。字幕同跳過鍵必須喺 viewport 安全區內（唔跟被裁嘅設計座標走），844×390 下完整可見。
- Phaser 版同 client 版都要達到同一 cover 結果（Phaser 現行全域 Scale FIT 喺 844×390 會 letterbox，Developer 要用場景級處理達到 cover，且唔影響其他場景嘅縮放行為；點實作由 Developer 定，驗收睇結果）。
- 直向（portrait）：唔拉伸；顯示既有「請橫置裝置」提示或 fit 置中，跳過鍵仍可撳；轉返橫向唔重啟時間軸。

## 3. 粒子／光影層（2.0s 起淡入，6.5–8.0s 漸弱但唔突然消失）

全部係輕量程式生成效果，唔新增圖片素材；層級喺底圖之上、章節牌／字幕／跳過鍵之下；**唔攔截點擊**（client `pointer-events: none`；Phaser 物件唔 setInteractive）。數量上限以 1280×720 計，細 viewport 可按面積減少但唔可增加上限：

- **上升天燈光點**：同時最多 36 點，暖黃色，半徑 2–5 design px，alpha 0.35–0.8，上升速度 12–28 px/s，輕微左右 sway；由畫面下半部生成、升到頂淡出。
- **間歇煙花**：約 2.8s、4.6s、6.1s 各一發（±0.3s），每發 18–28 粒火花向外散開，壽命約 0.9s 後淡出；唔做全屏閃光。
- **燈籠／火堆呼吸閃爍**：6–10 個暖色柔光暈，alpha 喺 0.05–0.14 之間呼吸，週期 1.6–2.4s 錯開；位置用相對座標 config，唔聲稱對齊底圖某盞燈。
- **底部夜霧**：3 條半透明霧帶覆蓋舞台底部約 82–100% 高度，alpha 0.08–0.16，喺 2.0–6.5s 期間水平慢移 ±30 design px。
- 粒子隨機用 config 入面固定 seed，令截圖證據可重現；兩邊 renderer 粒子位置唔要求逐粒相同，但種類、數量上限、出現時段要一致。
- `prefers-reduced-motion`：停用 camera 移動同粒子（或只留靜態微光），底圖以 scale 1.00 靜態顯示，章節牌同字幕照常按時間出現，跳過鍵照常可用。

## 4. 字幕與互動 UI

- 字幕文字（逐字照用）：「世人皆道長安繁華如夢，卻不知夜幕之下，鎮妖司的燈火從未熄滅。」
- 顯示時段 2.0–6.5s：2.0–2.35s 淡入，hold，6.15–6.5s 淡出。
- 位置：畫面底部置中，距底約 viewport 高度 7%（安全區內），最大闊度約 viewport 80%，serif 字體，字級 clamp 約 16–24 CSS px（844×390 下唔細過 15px），最多兩行，文字有深色半透明底／漸層襯底保證可讀；唔遮跳過鍵。
- 跳過鍵：「跳過 Skip」，右上角安全區內（距邊 ≥12 CSS px），觸控目標 ≥44×44 CSS px，深色半透明底＋金邊，任何階段（loading 除外）可見可撳；唔遮字幕。
- 推進提示：右下角細字「點擊推進」，alpha 低調，唔遮字幕主體；字幕出現前後都可顯示。
- 點擊推進嘅點擊區係成個舞台；撳跳過鍵只觸發跳過，唔同時觸發推進（事件唔穿透重覆處理）。

## 5. 資料契約（data contracts）

### 素材

- 來源（Drive，只讀下載）：`tang_demon_bureau_changan_night/backgrounds/ep01_scene01_lantern_panorama.jpg`（用戶寫嘅 `/tang_demon_bureau_changan_night/...` 係 Drive 邏輯路徑，唔係 web URL）。
- 本機落點跟現有素材慣例：`game/public/backgrounds/ep01_scene01_lantern_panorama.jpg`（單一來源；Phaser 以 `backgrounds/ep01_scene01_lantern_panorama.jpg` preload，client import 同一檔案，唔複製第二份）。
- 原檔原樣落盤：唔重畫、唔裁切、唔調色、唔轉格式。Developer 要記錄檔案尺寸（px）、長寬比（應為 16:9）同大小；若 Drive 無此檔或無權限讀取，**停低 escalate**，唔准用其他圖頂替、唔准上傳 Drive。

### `scene01Config`（共用 config，唔放 `src/core/`）

建議放 `game/src/scenes/prologueConfig.ts`，client 同 Phaser 都 import；所有時間／數值只喺呢度定義，唔散落各處寫死。最少包含以下欄位（型別示意，Developer 可微調命名但語意同數值唔可變）：

```ts
interface PrologueScene01Config {
  id: "ep01_prologue_scene01_lantern_panorama";
  backgroundPath: "backgrounds/ep01_scene01_lantern_panorama.jpg";
  duration: 8000;              // ms，總長
  chapterTitle: { text: "序幕・上元燈影"; fadeInMs: [250, 750]; fadeOutMs: [1350, 1900] };
  pan: [                        // camera keyframes，按 atMs 排序，之間插值
    { atMs: 0,    scale: 1.08, offsetX: 40, offsetY: 0 },
    { atMs: 2000, scale: 1.00, offsetX: 0,  offsetY: 0 },
    { atMs: 6500, scale: 1.03, offsetX: 0,  offsetY: 0 },
    { atMs: 8000, scale: 1.06, offsetX: 24, offsetY: 18 },
  ];
  subtitle: { text: "世人皆道長安繁華如夢，卻不知夜幕之下，鎮妖司的燈火從未熄滅。";
              startMs: 2000; endMs: 6500; fadeMs: 350 };
  particles: { seed: 4301; skyLanternMax: 36; fireworkAtMs: [2800, 4600, 6100]; /* 其餘上限見 §3 */ };
  vignette: { fromAlpha: 0.18; toAlpha: 0.34; startMs: 6500; endMs: 8000 };
  nextSceneId: "ep01_prologue_scene02_west_market_alley"; // 場景 2 接口，未註冊時 fallback 既有序幕對白
}
```

- 同檔提供純函數 timeline sampler（輸入 elapsed ms，輸出 scale／offset／黑幕 alpha／章節牌 alpha／字幕 alpha／暗角 alpha／粒子強度），兩邊 renderer 共用，方便 unit check 逐點驗證。
- Config 驗證：`duration > 0`、pan keyframes 按 `atMs` 遞增、`nextSceneId` 非空；唔合法時用預設值並 console 警告，唔 crash、唔卡喺黑幕。
- 場景完成事件只帶 `nextSceneId` 同完成方式（`"ended" | "skipped" | "advanced"`）；唔寫入存檔、唔新增存檔欄位。

### 預期新增／修改檔案（Developer 交回要列實際清單）

- 新增：`game/public/backgrounds/ep01_scene01_lantern_panorama.jpg`（Drive 下載原檔）
- 新增：`game/src/scenes/prologueConfig.ts`（config＋sampler）
- 新增：`game/src/scenes/PrologueScene.ts`（Phaser 版場景）
- 新增：`client/src/prologueView.tsx`（Space client 版場景）
- 修改：`game/src/main.ts`（註冊 PrologueScene）、`game/src/scenes/TitleScene.ts`（新遊戲改去 PrologueScene，完成後接既有序幕對白）
- 修改：`client/src/App.tsx`（Screen 加 prologue 狀態；`startNewGame` 先入場景 1，完成後入既有序幕對白）
- 如需要：`client/src/theme.css`（粒子／霧 keyframes）；可加 `game/tests/prologue-checks.ts` 做 sampler 檢查。
- 唔改：`game/src/core/**`、對白／關卡 JSON、存檔 schema、Drive 上任何檔案。

## 6. States（loading／empty／error／permission-denied／其他）

- **Loading**：底圖未載入完成前黑底＋「載入中…」，時間軸未開始，跳過鍵唔顯示／唔可撳；載入完成第一幀先由 t=0 播。
- **Empty**：若 config 字幕文字為空，唔顯示字幕底 bar，時間軸同轉場照常；既有序幕對白 lines 為空時照現行行為直接去 Prep。
- **Error（底圖載入失敗）**：唔用其他圖頂替；顯示錯誤面板（寫明載入失敗嘅路徑）＋「重試」同「略過（去序幕對白）」兩個選項，唔卡死、唔無限黑幕。
- **Permission-denied**：開發階段 Drive 讀取被拒／搵唔到檔案 → Developer escalate 停低，唔上傳、唔頂替；runtime 唔需要任何權限。存檔寫入失敗照現行行為顯示警告 banner 並以 in-memory 存檔繼續，唔阻止播場景 1。
- **Resize／轉向**：播放中 resize 或轉向唔重啟時間軸，camera／UI 按新 viewport 即時重排。
- **頁面隱藏**：tab 切走／app 入背景時時間軸暫停（用累積 elapsed，唔用牆鐘硬跳），返嚟由暫停點繼續，唔會一返嚟就跳過字幕或即刻轉場。
- **離開場景**：轉場／unmount 後清理 timer、rAF、tween、粒子同鍵盤 listener，唔留殘影影響下一畫面。

## 7. Acceptance criteria（逐條可測）

1. **素材**：`game/public/backgrounds/ep01_scene01_lantern_panorama.jpg` 存在，係 Drive 原檔下載（Developer 報告尺寸、長寬比 16:9±0.01、檔案大小）；repo 內只有一份，client 同 Phaser 用同一檔案；無 Drive 上傳紀錄。
2. **時間軸數值**：sampler／實測喺 t=0／1000／2000／4000／6500／7250／8000ms 輸出 scale、offset、黑幕／章節牌／字幕／暗角 alpha 符合 §2（容差：scale ±0.005、offset ±2 design px、alpha ±0.05、時間 ±150ms）。
3. **章節牌與字幕**：t≈1.0s 截圖見「序幕・上元燈影」；t≈4.0s 截圖見完整旁白原文（逐字核對）；t≈7.4s 截圖字幕已消失、暗角明顯深過 t≈4.0s。
4. **粒子**：t≈4.0s 截圖同時見上升光點、底部夜霧同暖光閃爍；2.8／4.6／6.1s 前後各有一次煙花（截圖或錄影時間點證據）；粒子數量唔超 §3 上限。
5. **無角色**：任何階段截圖無角色 sprite／立繪；scene／DOM 檢查無 sprite sheet 載入。
6. **Cover 量度**：1280×720 截圖底圖填滿全屏、零黑邊、零裁切（四邊內容同原圖邊緣對照）；844×390 截圖底圖填滿全屏、無黑邊、無拉伸變形，字幕同跳過鍵完整可見唔被裁。
7. **點擊推進**：t≈1s 撳畫面中心即跳去字幕段（2.0s 狀態）；再撳跳去 6.5s 狀態；再撳即轉場。粒子覆蓋位置點擊同樣生效（粒子唔擋點擊）。
8. **跳過即時**：任意 t（例如 0.5s、4.0s、7.0s）撳「跳過 Skip」或 `Esc`，300ms 內離開場景 1 入既有序幕對白；跳過鍵喺 1280×720 同 844×390 都可見、唔遮字幕、觸控目標 ≥44×44 CSS px。
9. **自動轉場**：唔操作下由第一幀起計 8.0±0.2s 觸發轉場，8.35s 前見到既有序幕對白；轉場只發生一次。
10. **新遊戲完整流程**：無存檔新遊戲行通「標題→場景 1→序幕對白→Prep Stage 01」；有存檔時覆寫確認取消唔播場景 1 且舊存檔不變，確定覆寫先播；「重回舊憶」唔播場景 1 直接 Prep；存檔損壞流程照舊。
11. **nextSceneId 接口**：config 有 `nextSceneId: "ep01_prologue_scene02_west_market_alley"`；場景 2 未註冊時完成／跳過 fallback 既有序幕對白，畫面無任何場景 2 placeholder；code 入面有註冊點俾將來場景 2 接入（Reviewer 查 code 證據）。
12. **雙 renderer 一致**：Phaser 版同 Space client 版各行一次流程 1，時間軸、字幕、跳過、轉場目的地一致；兩邊共用同一 config／sampler（code 證據）。
13. **狀態處理**：模擬底圖載入失敗見錯誤面板＋重試／略過，唔黑幕卡死；播放中 resize／轉向唔重啟；切走 tab 5s 返嚟時間軸由暫停點繼續；`prefers-reduced-motion` 下無 camera 移動同粒子但字幕／跳過照常。
14. **迴歸**：標題三個木牌鍵、Prep、Stage 01 戰鬥入口行為不變；`game/src/core/**` 無改動（diff 證據）。
15. **Build**：`npm run typecheck` 同 `npm run build`（game/）exit 0，附實際 output；Space client build／publish 由主 agent 處理，Developer 交回列明新增／修改檔案清單同簡短驗收清單（16:9 唔裁切黑邊、粒子唔影響點擊跳過、轉場可接場景 2）。
16. **截圖證據**：1280×720 同 844×390 各至少三張（t≈1.0s 章節牌、t≈4.0s 字幕＋粒子、t≈7.4s 暗角），每張標明 viewport 同時間點；Phaser 版至少一組同等證據。

## 8. 唔做嘅嘢

場景 2–4 內容、配音／BGM、角色立繪、存檔欄位新增、底圖再創作、Drive 上傳、scheduled task。Developer 完成後主 agent 即 publish 派 Reviewer。
## Developer 開發紀錄
# Ticket #43 Developer 第 2 輪 — 修 Reviewer blocker/major

開始前 live 版本：**v51**（Reviewer 鎖定 v49 之後場景 2 #44 已接入；本輪只改下面 4 個檔案，唔改 `game/src/core/**`、唔掂 Drive、唔建新 Space，`createdSpaceSlug` 留空）。完成後未 publish，live 仍 v51，`blockedKind=publish_pending`。

## 改動（file → acceptance criterion）

- `game/src/scenes/PrologueScene.ts` — **Blocker 1 / AC8、AC12**：`layoutUi` 按 cover factor 補償跳過鍵。factor<1 時 skip container `setScale(1/factor)`、inset 同步 `12×uiScale` design px，`skipBounds` 用放大後實際寬高，令渲染後 ≥44×44 CSS px、距邊 ≥12 CSS px；factor≥1（包括 1280×720）uiScale=1，外觀同行為不變。同一 code path 亦覆蓋場景 2 右下「跳過本場」。
- `game/src/scenes/prologueConfig.ts` — **AC8/AC12**：新增共用純函數 `prologueSkipUiScale(coverFactor)` 同常數 `PROLOGUE_SKIP_MIN_DESIGN_PX=44`、`PROLOGUE_SKIP_INSET_DESIGN_PX=12`，Phaser 同 checks 共用同一公式，唔複製數值。
- `game/tests/prologue-checks.ts` — **AC8 回歸檢查**：新增 844×390／1280×720／568×320／1920×1080 跳過鍵渲染尺寸＋inset 斷言。
- `client/src/prologueView.tsx` — **Major 2 / spec §1.5**：keydown 先處理 `Escape`（跳過鍵 focus 時都生效），之後先對 Enter/Space 做 focused-button 豁免，唔雙重觸發。順手修 **Minor 3 / §6**：finish timeout 保存 id，unmount 時 clearTimeout。

Minor 4–7（config 每幀驗證、Phaser 光暈 alpha、scene-2 handler context、低幀率 delta cap）按 Reviewer 指示非阻塞，本輪唔改，留後續 Ticket。

## 證據（`~/workspace/ticket-43-evidence/round2/`）

- `phaser-844x390-t4.0s-subtitle-skip.png`：Phaser 844×390，字幕完整可見、跳過鍵完整可見唔遮字幕。像素量度：按鈕深色內部 x=723–830、y=12–54，連金邊約 **110×44 CSS px**，右 inset 約 12 CSS px、頂 inset 12 CSS px（舊版約 29px 高／7.9px inset）。公式量度：factor=0.659、uiScale=1.517、height=44.0、inset=12.0。
- `phaser-844x390-t7.4s-vignette.png`：844×390 暗角階段（字幕已消失、邊緣加深、跳過鍵仍完整可見），補 AC16 之前缺嘅 Phaser vignette 證據。
- `phaser-844x390-before/after-edge-skip-click.png`：喺放大後按鈕邊緣位置（730,50；舊 29px 高按鈕範圍外）點擊，成功跳過場景 1 入場景 2，證明 skipBounds 同實際可撳範圍一致。
- 1280×720 行為不變：uiScale=1（checks 斷言 height=44.0、inset=12.0）。

## 本地驗證（實際 output）

- `bun run tests/prologue-checks.ts`（game/）：**ALL PROLOGUE CHECKS PASS，exit 0**，包括新增 `PASS skip >=44 CSS px, inset >=12 CSS px at 844x390 — factor=0.659 uiScale=1.517 height=44.0 inset=12.0`（其餘 1280×720／568×320／1920×1080 同樣 PASS）。
- `npm run typecheck`（game/，先 `bun install --offline` 補回缺失 node_modules）：**exit 0**。
- `npm run build`（game/）：**exit 0**，`✓ 42 modules transformed`、`✓ built in 7.71s`（只有既有 chunk-size warning）。
- Space `bun run typecheck`（client+server）：**exit 0**。

## 簡短驗收清單

- 16:9 唔裁切黑邊：cover 策略不變，844×390 截圖全屏無黑邊、字幕/跳過鍵完整可見。
- 粒子唔影響點擊跳過：粒子層不變（Phaser Graphics 唔 interactive、client pointer-events-none），邊緣 skip 點擊實測生效。
- 轉場可接場景 2：`nextSceneId` 接口不變，實測跳過/播完入場景 2（#44 已註冊）。
- Esc focus：client 跳過鍵 focus 時 Esc 照跳過，Enter/Space 唔雙重觸發（code 路徑）。
## Reviewer 報告（APPROVED）
# Ticket #43 Reviewer 第 2 輪 — APPROVED

鎖定版本：**v53**（verificationGeneration=2）。結論：**APPROVED — zero blockers、zero majors**。第 1 輪 blocker（Phaser 844×390 跳過鍵觸控目標／inset 不足）同 major（client 跳過鍵 focus 時 Esc 失效）均已正確修復；Minor 3（finish timeout unmount 清理）亦已修。以下只俾意見，冇改任何 code。

## 審查範圍與方法

- 對照 Designer spec §1.5、§2 cover 策略、§4／AC8、§6 cleanup、AC12 雙 renderer 一致、AC16 截圖證據。
- 逐檔 diff v51→v53：source 改動只有申報嘅 4 個檔案（`game/src/scenes/PrologueScene.ts`、`game/src/scenes/prologueConfig.ts`、`game/tests/prologue-checks.ts`、`client/src/prologueView.tsx`），其餘只係 build 產物；`game/src/core/**` 無改動、無 Drive 操作、無新 Space。
- 親自重跑 `bun run tests/prologue-checks.ts`（v53 tree `game/`）：`ALL PROLOGUE CHECKS PASS`，exit 0，包括新增四個 viewport 嘅 skip 尺寸斷言。
- 目視 round2 證據四張：844×390 t≈4.0s 字幕＋跳過鍵、t≈7.4s 暗角、邊緣點擊前／後（成功入場景 2，右下「跳過本場」同樣放大、完整可見）。

## Blocker

無。

## Major

無。

## 第 1 輪問題修復核實

### Blocker 1（AC8／AC12）— Phaser 跳過鍵 ≥44×44 CSS px、inset ≥12 CSS px：已修

- 公式正確：`game/src/scenes/prologueConfig.ts:53-64` 新增共用常數（44／12 design px）同純函數 `prologueSkipUiScale(f) = 1/f`（0<f<1），f≥1 回 1。844×390 cover factor = max(844/1280, 390/720) = 0.659，uiScale = 1.517，渲染高 = 44×1.517×0.659 = **44.0 CSS px**，inset = 12×1.517×0.659 = **12.0 CSS px**；1280×720 factor=1、uiScale=1，外觀行為不變；568×320 同 1920×1080 亦達標（checks 實測輸出一致）。闊度方面 skipW ≥96 design px（`PrologueScene.ts:236`），渲染後必然 ≥44 CSS px。
- 接線正確：`PrologueScene.ts:317-338` `layoutUi` 用 `displaySize.width / W` 計 factor，`setScale(uiScale)` 後以放大後 `skipW/skipH/inset` 定位並寫入 `skipBounds`，可撳範圍同可見按鈕一致——邊緣點擊證據（730,50，舊 29px 高範圍外）成功跳過入場景 2，證明 bounds 非紙上公式。容器 `setSize(skipW, skipH)`（`:240-241`）令 `this.skip.width/height` 為未縮放 design 尺寸，重覆 `layoutUi`（resize，`:123`、`:174`）以絕對 `setScale` 重算，冪等、唔會累積放大。
- 無遮擋回歸：t≈4.0s 截圖字幕完整可見、跳過鍵唔遮字幕；場景 2 共用同一 code path，字幕安全區計算用放大後 `skipW`（`:344-352`），右下「跳過本場」截圖完整、inset 約 12 CSS px。粒子層不變（Graphics 非 interactive），唔擋點擊。

### Major 2（spec §1.5）— client Esc 喺跳過鍵 focus 時失效：已修

- `client/src/prologueView.tsx:125-135`：keydown 先處理 `Escape`（跳過）先做 focused-button 豁免，focus 喺任何 button 時 Esc 照跳過；Enter／Space 仍 defer 俾 focused button，配合跳過鍵 onClick `stopPropagation`（`:369-376`）同 `finishedRef` 單次 guard（`:60-68`），唔會雙重觸發 skip+advance。status guard（playing／場景 2 loading）喺 Esc 之前，error 面板 focus 時 Esc 唔會誤觸。

### Minor 3（spec §6）— finish timeout 清理：已修

- `client/src/prologueView.tsx:59-74`：timeout id 存入 ref，unmount 時 `clearTimeout`，唔再留 pending callback。

## Minor（非阻塞，唔阻 APPROVED）

1. **Checks 只驗公式、未驗接線同闊度** — `game/tests/prologue-checks.ts:222-235`：斷言用同一常數／函數重算渲染高同 inset（近乎恆真），未覆蓋 `layoutUi` 實際定位／`skipBounds`，亦未斷言闊度。風險：日後改 `layoutUi` 接線出錯，unit check 唔會紅；今輪有截圖＋邊緣點擊實測補足。建議（後續 Ticket）：加一條以固定 factor 模擬 layout 幾何（position／bounds／width）嘅斷言，或喺 Tester 流程保留 844×390 邊緣點擊。
2. **無效 factor 靜默回 1** — `game/src/scenes/prologueConfig.ts:62-64`：factor 為 0／NaN 時 uiScale=1；若 `displaySize` 喺首幀前瞬態為 0，按鈕會短暫偏細，直至 RESIZE 事件觸發 `layoutUi` 修正。風險低（resize listener 已接，證據截圖正常）。建議：日後可喺 `layoutUi` 對 factor≤0 時跳過定位等 resize，唔使今輪改。
3. **Unmount 清 timeout 嘅理論邊界** — `client/src/prologueView.tsx:70-74`：若 parent 喺 200ms fade 期間因外部原因 unmount，`onComplete` 唔會觸發。現行流程 parent 只喺 onComplete 後先切畫面，無此路徑；屬 §6 cleanup 嘅正確取捨，記錄備查即可。
4. 第 1 輪 Minor 4–7（config 每幀驗證、Phaser 光暈 alpha、scene-2 handler context、低幀率 delta cap）本輪按指示未改，維持非阻塞分類，留後續 Ticket；今輪 diff 冇令其惡化。

## Regression／安全／架構

- factor≥1（包括 1280×720、1920×1080）uiScale=1，Phaser 跳過鍵外觀與行為不變；client Enter／Space／點擊推進路徑不變。
- 共用公式放 `prologueConfig.ts`（非 `src/core/`），Phaser 與 checks 共用，符合雙 renderer 一致慣例；無新增素材、網絡、輸入處理或權限面，無安全疑慮。
- `nextSceneId` 接口不變，實測跳過入場景 2（#44 已註冊）；cover 策略、字幕、粒子、時間軸均未觸碰。

## 結論

**APPROVED**（zero blockers、zero majors）。可入 Testing；Tester 建議重點複驗 AC8（844×390 Phaser＋client 跳過鍵尺寸／邊緣點擊／Esc focus）同 AC16 證據完整性。
## Tester 測試結果（PASS）
# Ticket #43 Tester 第 2 輪 — PASS（鎖定 v53 / generation 3）

結論：**PASS**。第 1 輪 blocker（Phaser 844×390 跳過鍵 <44px／inset <12px）同 major（client 跳過鍵 focus 時 Esc 失效）均獨立複驗修復；無新 blocker／major。只測試、無改 code（tester 產生嘅 game/dist、node_modules、bun.lock 已清理）。

## Executed commands / 實際操作與 observed outputs

1. `cd game && bun run tests/prologue-checks.ts` → **ALL PROLOGUE CHECKS PASS，exit 0**（含 skip 四 viewport 斷言：844×390 factor=0.659 uiScale=1.517 height=44.0 inset=12.0；1280×720 44.0/12.0；568×320 44.0/12.0；1920×1080 66.0/18.0；另有時間軸、粒子上限、advance、scene02 接口、handler 註冊等全部 PASS）。
2. 獨立幾何／sampler 腳本（`bun -e` import prologueConfig，唔用 checks 斷言重算）：
   - 跳過鍵渲染：844×390 H=44.0 W(min96)=96.0 inset=12.0；1280×720 44.0/96.0/12.0；568×320 44.0/96.0/12.0；800×600 44.0/96.0/12.0；1920×1080 66.0/144.0/18.0；390×844 portrait 51.6/112.5/14.1。Edge：factor 0/NaN/-1 → uiScale=1（唔 crash、唔 NaN 傳播），factor=1 → 1，0.999 → 1.001。
   - Sampler：t=0 scale1.08 off(+40,0) black1 chap0 sub0 vig0.18；t=1000 scale1.01 chap1 sub0；t=2000 scale1.00 black0；t=4000 sub1 part1 vig0.18；t=6500 scale1.03 sub0；t=7250 off(+12,+9) vig0.26；t=8000 scale1.06 off(+24,+18) vig0.34；t=9000/-100 clamp 唔越界。
   - Advance：0→2000、1999→2000、2000→6500、6499→6500、6500→null(finish)、8000→null。
3. `npm run typecheck`（game/，先 `bun install --offline` 補回缺失 node_modules；未補前 exit 2 係缺 vite/client types 嘅環境問題，非 code 錯誤）→ **exit 0**。`npm run build`（game/）→ **exit 0**，`✓ 42 modules transformed`、`✓ built in 9.06s`（只有既有 chunk-size warning）。Space `bun run typecheck`（client+server）→ **exit 0**。
4. 素材量度：`ep01_scene01_lantern_panorama.jpg` 2688×1512、比例 1.7778（16:9）、3,317,741 bytes；grep 證 client import 同一 `game/public/backgrounds/` 檔案、Phaser 用 config backgroundPath，單一來源。
5. 截圖目視（round2 + round1 證據，逐張開圖核對）：Phaser 844×390 t≈4.0s 字幕逐字「世人皆道長安繁華如夢，卻不知夜幕之下，鎮妖司的燈火從未熄滅。」完整可見、跳過鍵完整唔遮字幕、全屏無黑邊；t≈7.4s 字幕消失、暗角加深、跳過鍵仍完整；邊緣點擊後成功入場景 2（右下「跳過本場」完整可見）；client 1280×720 t≈1.0s 章節牌「序幕・上元燈影」；client 844×390 t≈4.0s 字幕＋粒子＋跳過鍵完整。像素取樣：844×390 按鈕金邊角約 (723,12)–(831,55)，即約 109×44 CSS px、右/頂 inset 約 12 CSS px。
6. Code 路徑核對（唔改 code）：client `prologueView.tsx` keydown 先處理 Escape 先做 focused-button 豁免（Enter/Space defer，唔雙重觸發）；finish timeout 存 ref、unmount clearTimeout；粒子層 pointer-events-none；skip `min-h-[44px] min-w-[44px]`、right-3/top-3（12px inset）；error 面板有重試／略過；document.hidden 暫停累積時鐘；reduced-motion 靜態底圖無粒子。Phaser `layoutUi` 用 prologueSkipUiScale 補償、skipBounds 用放大後尺寸。App.tsx：startNewGame 先 persist 後入 prologue、覆寫確認在前、continueGame 直接 Prep 唔播序幕、finishPrologueScene 按 nextSceneId 入場景 2／fallback 對白。雙 renderer 共用同一 prologueConfig sampler（grep 證）。`game/src/core/**` 檔案 mtime 全部 ≤2026-12-30，本輪無改動。

## Acceptance criteria 逐項

- AC1 素材：PASS（2688×1512、16:9、單一檔案、雙 renderer 共用）。
- AC2 時間軸數值：PASS（sampler 逐點輸出符合 §2，見上）。
- AC3 章節牌／字幕／暗角：PASS（截圖＋sampler alpha）。
- AC4 粒子：PASS（checks：天燈≤36、glows 6–10、fog=3、煙花 2.8/4.6/6.1s、sparks 18–28、seed deterministic；截圖見光點／霧／閃爍）。
- AC5 無角色：PASS（截圖無 sprite／立繪；prologue 兩檔 grep 無 sprite sheet 載入，只有註解）。
- AC6 Cover：PASS（1280×720／844×390 截圖全屏無黑邊無拉伸，字幕跳過鍵完整）。
- AC7 點擊推進：PASS（advance 邊界值實測；粒子 pointer-events-none／Phaser Graphics 非 interactive）。
- AC8 跳過即時／尺寸：PASS（本輪重點：Phaser 844×390 44.0px 高、~109px 闊、inset 12.0；client min 44×44＋12px inset；Esc focus 路徑已修；邊緣點擊證據入場景 2）。
- AC9 自動轉場：PASS（duration 8000、elapsed≥duration finish('ended')、finishedRef/finished 單次 guard）。
- AC10 新遊戲流程：PASS（App.tsx 路徑核對：覆寫取消唔播、確定先播、重回舊憶直接 Prep、場景1→場景2→對白→Prep）。
- AC11 nextSceneId 接口：PASS（config 值正確、handler 註冊點、未知 id fallback 對白；場景 2 已由 #44 註冊接入）。
- AC12 雙 renderer 一致：PASS（共用 config/sampler、同一底圖、跳過鍵兩邊均達 44px/12px）。
- AC13 狀態處理：PASS（loading/error 重試略過、hidden 暫停、reduced-motion、resize layoutUi、unmount 清理均有 code 路徑；invalid config fallback 有 checks 覆蓋）。
- AC14 迴歸：PASS（core 無改動、標題/Prep 入口路徑不變、factor≥1 uiScale=1 行為不變）。
- AC15 Build：PASS（game typecheck/build exit 0 實際 output 見上；Space typecheck exit 0）。
- AC16 截圖證據：PASS（1280×720 同 844×390 各三階段＋Phaser 844×390 t4.0/t7.4/邊緣點擊，逐張目視）。

## 簡短驗收清單

- 16:9 唔裁切黑邊：1280×720 零裁切；844×390 cover 全屏無黑邊、字幕/跳過鍵安全區完整。
- 粒子唔影響點擊跳過：pointer-events-none／非 interactive，邊緣 skip 點擊實測生效。
- 轉場可接場景 2：nextSceneId 接口＋實測跳過入場景 2。

## 非阻塞備註（唔阻 PASS）

- checks 跳過鍵斷言驗公式多於接線（Reviewer Minor 1）：本輪以獨立幾何（含闊度）＋像素取樣＋邊緣點擊證據補足。
- factor 0/NaN 時 uiScale=1（Minor 2）：實測唔 crash，resize 會修正。
- 本輪無重新 live 錄影全流程；流程以 code 路徑＋既有截圖證據＋checks 三方核對，證據一致。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish：本輪修改已入目標 Space da-tang-zhen-yao-si-chang-an-ye-xing 原始碼（reuse 既有 Space，createdSpaceSlug 留空，唔建 duplicate），live 仍係 v51。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=43、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=[game/src/scenes/PrologueScene.ts, game/src/scenes/prologueConfig.ts, game/tests/prologue-checks.ts, client/src/prologueView.tsx]、affectedAreas=[prologue-scene01, prologue-skip-button, prologue-keyboard, phaser-cover-fit]、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer（第 2 輪再審，鎖定新版本）。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
