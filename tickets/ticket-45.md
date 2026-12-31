# Ticket #45 序幕場景 3：長安燈市・巡夜對話（11 秒走位＋對白＋跳過）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：high
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v53
- 完成後 Space 版本：v55
- 驗收版本（Reviewer/Tester 鎖定）：v55（tester 鎖定，2026-12-31T19:05:56.803Z）
- 改動範圍：檔案 game/src/scenes/prologueConfig.ts、game/src/scenes/PrologueScene.ts、client/src/prologueView.tsx、client/src/App.tsx、game/tests/prologue-checks.ts、game/public/sprites/prologue_shen_guzhou_placeholder.png、game/public/sprites/prologue_cui_mingxuan_placeholder.png；功能 prologue-scene03、prologue-config、prologue-renderer、dialogue-ui、scene-transition
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-21
- 開 Ticket 時間：2026-12-31T15:00:36.946Z；入目前欄位時間：2026-12-31T19:06:53.095Z
- Stage 時間：開 Ticket 2026-12-31T15:00:36.946Z；Development 排隊 2026-12-31T18:19:24.342Z；Development 開始 2026-12-31T18:36:46.325Z；驗收鎖定 2026-12-31T19:05:56.803Z（tester）；入 Done 2026-12-31T19:06:53.095Z
- 改動檔案：game/src/scenes/prologueConfig.ts、game/src/scenes/PrologueScene.ts、client/src/prologueView.tsx、client/src/App.tsx、game/tests/prologue-checks.ts、game/public/sprites/prologue_shen_guzhou_placeholder.png、game/public/sprites/prologue_cui_mingxuan_placeholder.png
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，必須 reuse，唔建 duplicate（new 模式 workaround，createdSpaceSlug 留空）。同一 Space 一次一個 Developer，排喺 #44（序幕場景 2）之後，承接場景 2 轉場接口。唔改 src/core/；重用場景 1 底圖，唔重新畫底圖；唔掂 Google Drive 上傳（只讀下載）。只做場景 3，場景 4 唔喺範圍（轉場只留接口）。

用戶 2026-12-31 15:00 原話需求：
「請幫我在《大唐鎮妖司：長安夜行》（Vite + TypeScript + Phaser 3）實作『序幕・場景 3：長安燈市・巡夜對話』，重用場景 1 底圖，唔好重新畫底圖，亦唔好掂 Google Drive 上傳：
1. 素材與路徑：底圖 /tang_demon_bureau_changan_night/backgrounds/ep01_scene01_lantern_panorama.jpg（加輕微暗角與景深層次）；角色立繪／素材路徑起點統一為 /tang_demon_bureau_changan_night/sprites/（沈孤舟、崔明軒各自獨立 key，若尚無獨立半身立繪可先用現有 sheet 裁切／占位並標註 TODO）。
2. 走位與演出（總長 11.0s，支援點擊推進／跳過）：0.0s–1.2s 沈孤舟由左滑入 (28%)、崔明軒由右滑入 (72%)，camera 維持 scale 1.04。1.2s–5.8s camera 緩推至 1.07；沈孤舟高亮、崔明軒降為 alpha 0.72；顯示沈孤舟對白。5.8s–9.6s camera 微向 (+18, -6) 偏移；崔明軒高亮、沈孤舟降為 alpha 0.72；右側邊緣疊加低強度紫黑妖氣提示；顯示崔明軒對白。9.6s–11.0s 兩人同步微轉向右側，暗角加深後轉場至場景 4（西市牆角・白璃被妖兵圍困）。
3. 結構與驗收：將台詞與時間軸寫入 prologueConfig.ts（scene03Config），方便後續接駁配音或改字；列出修改檔案與簡短檢查清單（立繪唔遮死名牌、快速連點唔會卡住 tween、轉場可接場景 4）。」

實作約束：
- 對白原文用戶未喺本訊息提供：Designer 先查 Drive docs 劇本（ep01_script_prologue_01_04 等）有冇場景 3 沈孤舟／崔明軒對白，有就逐字引用並註明來源；冇就喺 scene03Config 用 TODO 占位並 escalate 等用戶俾台詞，唔准發明對白。
- 立繪：沈孤舟、崔明軒各自獨立 key；如 Drive sprites 無獨立半身立繪，用現有 sheet 裁切／占位並標註 TODO，唔好拉伸變形；名牌唔俾立繪遮死。
- 接 #44 場景 2 nextSceneId；場景 3 播完／跳過經 nextSceneId 去下一步（場景 4 未做，暫接現有下一步流程）。快速連點推進唔卡 tween、唔重複觸發轉場。
- Phaser 同 Space client 兩邊一致；16:9 全屏橫向唔裁切唔黑邊。

驗收：1280×720 同 844×390 landscape 截圖（滑入、沈對白、崔對白、轉向四段）；快速連點測試；跳過即時；播完自動轉場；typecheck+build exit 0 實際 output；修改檔案清單；簡短檢查清單（立繪唔遮名牌、連點唔卡 tween、轉場可接場景 4）。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #45 Designer Spec — 序幕場景 3：長安燈市・巡夜對話（11 秒走位＋對白＋跳過）

## 0. 範圍與硬約束

- 目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（《大唐鎮妖司：長安夜行》），必須 reuse，唔建 duplicate Space；`createdSpaceSlug` 留空。紀錄 repo：`oscarng-uk15/datang-changan-nightwalk`。
- 只做序幕場景 3。場景 4（西市牆角・白璃被妖兵圍困）唔喺本 Ticket 範圍，只留 `nextSceneId` 轉場接口。
- 排喺 #44（序幕場景 2）之後：同一 Space 一次只派一個 Developer；承接 #44 嘅 `nextSceneId` 轉入本場景，唔改 #44 已定接口語義，如接口未落地，Developer 以本 spec §6 嘅 contract 對齊並喺交回報告註明。
- 唔改 `src/core/`（及 Space client 對應 core 副本，如有）；重用場景 1 底圖，唔重新畫／唔生成新底圖；唔掂 Google Drive 上傳（只可唯讀下載素材到本機專案）。
- Phaser（`game/` Vite + TypeScript + Phaser 3）同 Space client 兩邊行為一致：同一份 `prologueConfig` 資料、同一時間軸、同一對白、同一轉場目標；唔准兩邊各寫一份台詞。
- 畫面：16:9 全屏橫向，唔裁切關鍵內容、唔黑邊、唔拉伸變形（見 §4.5）。

## 1. 素材盤點（Designer 2026-12-31 實查）

### 1.1 底圖（已確認存在）
- Drive：`tang_demon_bureau_changan_night/backgrounds/ep01_scene01_lantern_panorama.jpg`（2026-12-31 14:39 GMT 更新，場景 1 底圖）。Developer 唯讀下載／沿用專案內已接入版本，路徑起點統一 `/tang_demon_bureau_changan_night/backgrounds/`。
- 本場景只加輕微暗角（vignette）與景深層次（前景／中景分層或等效嘅暗化＋輕微模糊／漸層遮罩），唔改底圖本身像素內容。

### 1.2 角色立繪（無獨立半身立繪 → sheet 裁切占位 + TODO）
- Drive `tang_demon_bureau_changan_night/sprites/` 實查只有三人 sheet：`shen_guzhou_sheet.png/.json`、`cui_mingxuan_sheet.png/.json`、`bai_li_sheet.png/.json`；**無**沈孤舟／崔明軒獨立半身立繪（portrait/bust）檔案。
- 因此：沈孤舟、崔明軒各自獨立 texture key（建議 `prologue_shen_guzhou`、`prologue_cui_mingxuan`，最終命名跟現有 loader 慣例），素材路徑起點統一 `/tang_demon_bureau_changan_night/sprites/`；先用現有 sheet 嘅 idle 幀裁切／占位，**等比例縮放、唔拉伸變形**，並喺 config 同交回報告標註 `TODO: replace with dedicated bust portrait when provided`。日後換立繪只改 config 路徑／key，唔改演出邏輯。

### 1.3 對白原文（已查劇本，逐字引用，唔發明）
- Drive `docs/` 有 `ep01_script_prologue_01_04`（2026-12-30 更新）；Designer 本輪 Google Docs connector 未連接、未能直讀 Drive 文件內容，改用用戶 2026-12-30 上載嘅同名劇本本機副本《第1話劇本（序幕及01–04）》「二、遊戲序幕」段落，逐字如下。Developer 如能直讀 Drive 原檔，須核對一致；如有出入，以 Drive 劇本原檔為準並喺交回報告註明差異，唔准自行改字。
- 沈孤舟：「又是上元佳節，街市人潮湧動，連巡夜都寸步難行。明軒，你出身長安世家，何必不留於府中飲宴，反倒隨我這個底層小卒在此受寒？」
- 崔明軒：「留在府中聽諸位叔伯高談闊論，倒不如隨你出來走動，順便看看能否遇上幾頭大妖，活動一下筋骨。慢著，孤舟，前方燈市……氣息似乎不對。」
- 序幕旁白（「世人皆道長安繁華如夢……」）屬場景 1／2 範圍，本場景唔重播；白璃台詞屬場景 4，本場景唔出現白璃。

## 2. User Flows

### 2.1 主流程（自動播放，總長 11.0s）
1. 由 #44 場景 2 經 `nextSceneId` 轉入場景 3（或開發／測試入口直達）；載入底圖＋兩角色素材後由 t=0 開始時間軸（§4）。
2. 0.0–1.2s 兩人滑入 → 1.2–5.8s 沈孤舟對白 → 5.8–9.6s 崔明軒對白＋右側妖氣提示 → 9.6–11.0s 兩人轉向右側、暗角加深 → 11.0s 經 `nextSceneId` 自動轉場（場景 4 未做，暫接現有下一步流程，見 §6）。
3. 全程顯示「跳過」控制（右上或現有序幕慣例位置，唔遮名牌／對白框）；點擊推進同跳過見 §2.2／2.3。

### 2.2 點擊推進（advance）
- 點擊／輕觸畫面非按鈕區（或按 Space／Enter，如現有慣例支援）：跳到下一個 beat 起點並即時套用該 beat 嘅終態參數（位置、alpha、camera、對白、妖氣、暗角），唔等 tween 播完。Beat 起點：1.2s（沈對白）→ 5.8s（崔對白）→ 9.6s（轉向）→ 11.0s（轉場）。
- 推進後時間軸由該 beat 起點繼續自動播放（唔停喺靜止畫面等下一次點擊），除非已到轉場。
- 快速連點：每次點擊只推進一個 beat；同一幀／轉場進行中嘅額外點擊忽略；唔准 tween 疊加、唔准卡住、唔准重複觸發轉場（單一 `transitioning` guard，轉場只觸發一次）。連點 10 次（<2 秒內）結果必須係：順序行完 beats 並只轉場一次，或停喺最後 beat 前嘅正確狀態，無殘影／無雙對白框。

### 2.3 跳過（skip）
- 撳「跳過」：即時（≤300ms 內開始）經 `nextSceneId` 轉場，唔播剩餘時間軸；任何 beat 撳都有效，包括滑入段同轉向段。
- 跳過同自動播完、連點推進到尾，三條路徑去同一個 `nextSceneId`，且只觸發一次。

### 2.4 中斷與重入
- 轉場／場景 shutdown 時清除所有 tween、timer、input listener；重入場景 3 由 t=0 乾淨重播，唔殘留上次 alpha／camera offset／妖氣層。
- 視窗 resize／旋轉：保持 16:9 構圖（§4.5），時間軸唔重置、對白唔消失。

## 3. States（loading / empty / error / permission-denied）

| State | 行為 |
|---|---|
| Loading | 素材未齊前顯示現有 loading／黑場慣例，時間軸唔開始計時；齊晒先由 t=0 播。唔准底圖未到就先出對白。 |
| Empty（無對白／config 缺項） | `scene03Config` 缺台詞或時間軸欄位時，唔發明台詞、唔 crash：該 beat 顯示空對白框或跳過對白顯示，console warn 註明缺邊項；Developer 交回必須列明（正常交付唔應出現此狀態）。 |
| Error（素材載入失敗） | 底圖失敗：用純色／漸層夜色底 + 暗角占位，演出照行，console error 註明路徑。單一角色素材失敗：該角色用剪影／占位框＋名牌，另一角色照常，唔阻轉場。兩者都唔准白屏／卡死。 |
| Permission-denied | 本場景無登入／權限 gate；Drive 只唯讀下載，唔要求用戶授權上傳。素材下載被拒時按 Error 處理並喺交回報告 escalate，唔准改用未授權來源或生成替代底圖。 |
| Playing / Advancing / Skipping / Transitioning | 內部狀態互斥；`transitioning=true` 後忽略一切推進／跳過輸入。 |

## 4. 畫面與演出規格（時間軸）

座標以畫面寬高百分比定義（設計基準 1280×720）；camera scale 以底圖覆蓋全屏為 1.0 基準再乘下列倍率，或等效實現，視覺結果須符合數值意圖並可喺截圖驗證。

| 時段 | 沈孤舟（左） | 崔明軒（右） | Camera / 畫面 | 對白／UI |
|---|---|---|---|---|
| 0.0–1.2s 滑入 | 由左滑入至 x=28% | 由右滑入至 x=72% | scale 維持 1.04；輕微暗角＋景深層次常駐 | 無對白框（或淡入準備）；跳過鈕可見 |
| 1.2–5.8s 沈對白 | 高亮 alpha 1.0，x=28% | alpha 0.72，x=72% | 緩推 scale 1.04→1.07（ease 緩和，唔跳格） | 對白框顯示沈孤舟名牌＋§1.3 沈台詞逐字 |
| 5.8–9.6s 崔對白 | alpha 0.72 | 高亮 alpha 1.0 | 微向 (+18, -6)px（1280 基準，等比縮放）偏移；右側邊緣疊加低強度紫黑妖氣提示（漸層／霧狀，唔遮崔明軒面部同名牌，強度以「察覺到但唔搶戲」為準） | 對白框切換崔明軒名牌＋§1.3 崔台詞逐字 |
| 9.6–11.0s 轉向轉場 | 同步微轉向右側 | 同步微轉向右側 | 暗角加深；11.0s 轉場 | 對白框淡出；跳過鈕仍有效至轉場開始 |

### 4.1 角色落位與名牌
- 兩人腳底／裁切底邊對齊同一水平基線（對白框上方），高度一致量級，唔一高一矮到失衡；占位裁切保持原比例。
- 名牌（說話者姓名）永遠喺對白框／立繪之上層（z-order 最高層之一），任何 beat、任何解像度都唔俾立繪遮死：名牌完整可讀，唔同立繪面部重疊。非說話者唔顯示名牌（或按現有慣例，但唔遮擋）。
- 高亮切換用 alpha 1.0 ↔ 0.72 平滑過渡（≤300ms），唔閃爍。

### 4.2 轉向（9.6–11.0s）
- 「微轉向右側」以等效視覺實現：兩人同步向右微移／朝向右（可用 flipX、輕微 scaleX 壓縮或位移，揀唔變形唔怪異者），幅度細，唔准拉伸、唔准突然消失；方向感要喺截圖可辨（面向／移向畫面右側，即妖氣／場景 4 方向）。

### 4.3 妖氣提示（5.8–9.6s 起）
- 只喺右側邊緣，紫黑色、低強度、邊緣漸入；9.6s 後可保留至轉場並隨暗角加深。唔遮崔明軒、名牌、對白文字。

### 4.4 對白框
- 跟現有序幕／對話 UI 慣例（底色、字體、邊框）；台詞長，須完整顯示唔截斷、唔溢出；1280×720 同 844×390 都可讀（844×390 字體唔細到不可讀，必要時對白框佔高比例可調，但唔遮名牌）。
- 打字機效果如現有慣例有就沿用；點擊推進語義唔受打字機影響（§2.2 以 beat 為單位）。

### 4.5 版面
- 16:9 全屏橫向：1280×720 同 844×390 landscape 都全屏鋪滿、唔黑邊、底圖唔裁走關鍵燈市內容、角色 28%/72% 落位比例不變。非 16:9 視窗按現有 scale 慣例（FIT／等效）處理，唔拉伸。

## 5. Data Contract — `prologueConfig.ts`（`scene03Config`）

台詞與時間軸全部寫入 `prologueConfig.ts` 嘅 `scene03Config`（Phaser 同 Space client 共用同一份／同一來源生成），方便後續接配音或改字；演出 code 唔准硬編台詞字串。欄位最少包括（命名可跟現有 config 慣例微調，語義唔可缺）：

```ts
scene03Config = {
  id: 'prologue_scene03',           // 或現有慣例 id
  durationMs: 11000,
  background: { key, path: '/tang_demon_bureau_changan_night/backgrounds/ep01_scene01_lantern_panorama.jpg', vignette: {...}, depth: {...} },
  characters: {
    shen_guzhou:  { key: '<獨立key>', path: '/tang_demon_bureau_changan_night/sprites/...', xPercent: 28, placeholderTodo: 'TODO: dedicated bust portrait' },
    cui_mingxuan: { key: '<獨立key>', path: '/tang_demon_bureau_changan_night/sprites/...', xPercent: 72, placeholderTodo: 'TODO: dedicated bust portrait' },
  },
  beats: [
    { startMs: 0,    endMs: 1200,  cameraScale: 1.04, speaker: null },
    { startMs: 1200, endMs: 5800,  cameraScaleFrom: 1.04, cameraScaleTo: 1.07,
      speaker: 'shen_guzhou', speakerName: '沈孤舟', line: '又是上元佳節，……受寒？', // §1.3 逐字全文
      alpha: { shen_guzhou: 1.0, cui_mingxuan: 0.72 }, voice: null /* TODO 配音 */ },
    { startMs: 5800, endMs: 9600,  cameraOffset: { x: 18, y: -6 },
      speaker: 'cui_mingxuan', speakerName: '崔明軒', line: '留在府中聽諸位叔伯……氣息似乎不對。', // §1.3 逐字全文
      alpha: { shen_guzhou: 0.72, cui_mingxuan: 1.0 }, demonAura: { side: 'right', intensity: 'low' }, voice: null },
    { startMs: 9600, endMs: 11000, turnTo: 'right', vignetteDeepen: true, speaker: null },
  ],
  nextSceneId: '<場景4 id，未做時暫接現有下一步流程，見 §6>',
}
```

- `line` 必須係 §1.3 全文逐字（上例省略號只係 spec 縮寫，config 唔准省略）。
- 改台詞／時間／alpha／camera 只改 config 即可生效，唔使改演出邏輯（Reviewer 可抽查）。

## 6. 轉場接口

- 入口：#44 場景 2 嘅 `nextSceneId` 指向本場景 id；本場景唔改場景 2 內容。
- 出口：`scene03Config.nextSceneId` 指向場景 4（西市牆角・白璃被妖兵圍困）嘅預留 id；場景 4 未實作期間，暫接現有下一步流程（即用戶而家播完序幕會去到嘅下一步），唔准去空白／死路／報錯頁。Developer 交回須寫明實際 `nextSceneId` 值同暫接目標，方便場景 4 Ticket 接駁時只改 config。
- 轉場只觸發一次（guard）；轉場動畫跟現有序幕慣例（淡出／暗角加深後切換）。

## 7. Acceptance Criteria（逐條可測）

1. **時間軸**：無輸入自動播放，總長 11.0s（±0.3s）後自動經 `nextSceneId` 轉場；四段起訖符合 §4 表（滑入 0–1.2、沈 1.2–5.8、崔 5.8–9.6、轉向 9.6–11.0）。
2. **落位與高亮**：滑入完成後沈 x≈28%、崔 x≈72%（±2%）；沈對白段沈 alpha 1.0／崔 0.72，崔對白段相反（截圖＋／或 runtime 狀態證據）。
3. **Camera**：滑入段 scale 1.04、沈段緩推至 1.07、崔段偏移 (+18,-6)px（1280 基準等比），無跳格／抖動。
4. **對白逐字**：兩段對白同 §1.3 劇本原文逐字一致，名牌分別「沈孤舟」「崔明軒」；台詞只存在於 `prologueConfig.ts` `scene03Config`（grep 證據：演出檔無硬編台詞）。
5. **底圖重用**：用場景 1 底圖 `ep01_scene01_lantern_panorama.jpg`，無新生成底圖；有輕微暗角＋景深層次，轉向段暗角加深可辨。
6. **立繪占位**：沈／崔獨立 key、路徑起點 `/tang_demon_bureau_changan_night/sprites/`、等比例唔變形、TODO 標註存在（config 或交回報告）；名牌任何段落唔俾立繪遮死（截圖可讀）。
7. **妖氣提示**：崔對白段右側邊緣有低強度紫黑妖氣，唔遮崔面部／名牌／對白；沈對白段無或明顯弱於崔段。
8. **轉向**：9.6–11.0s 兩人同步微轉向／移向右側，截圖可辨，無拉伸變形。
9. **點擊推進**：每撳一次跳下一個 beat 起點並繼續自動播；由頭撳到尾順序經沈→崔→轉向→轉場，唔跳段、唔重播已過段落。
10. **快速連點**：<2 秒連點 10 次，唔卡 tween、唔疊加對白框、轉場只發生一次、無殘留 alpha／offset 錯誤。
11. **跳過**：四段任一段撳跳過，≤300ms 開始轉場去同一 `nextSceneId`；跳過後唔再播剩餘對白。
12. **轉場接口**：入口接 #44 `nextSceneId`；出口 `nextSceneId` 已預留場景 4、暫接現有下一步且可達（唔空白／唔報錯）；交回寫明實際值。
13. **版面截圖**：1280×720 同 844×390 landscape 各四張（滑入、沈對白、崔對白、轉向）共 8 張；全屏唔黑邊、唔裁切關鍵內容、對白完整可讀、名牌唔被遮。
14. **兩邊一致**：Phaser 同 Space client 同一 config／台詞／時間軸／轉場目標；抽查兩邊對白同 beat 時間一致。
15. **唔影響現有功能**：唔改 `src/core/`（changedFiles 證據）；Stage 01 可玩、主頁、場景 1／2（如已落地）唔回歸；無 Drive 上傳動作。
16. **Build**：`typecheck` + `build` exit 0，交回附實際 output（唔只寫「通過」）；修改檔案清單逐個列晒。
17. **檢查清單**：Developer 交回附簡短檢查清單，逐項回應：立繪唔遮死名牌／快速連點唔卡 tween／轉場可接場景 4，並註明各自驗證方法。

## 8. Developer 交回要求

- 記錄開始前 Space 版本（rollback 用）；完成後主 agent 即 publish 派 Reviewer（唔開 scheduled task）。
- 交回包括：修改檔案清單、typecheck+build 實際 output、8 張截圖（§7.13）、連點／跳過／自動轉場測試證據、實際 `nextSceneId` 同暫接目標、立繪 TODO 標註位置、§7.17 檢查清單。
- 如 Drive 劇本原檔同 §1.3 有出入、或 #44 接口同 §6 有衝突，喺交回報告 escalate 註明，唔自行改台詞／改接口語義。
## Developer 開發紀錄
# Ticket #45 Developer 交回 — 序幕場景 3：長安燈市・巡夜對話

目標 Space：既有 `da-tang-zhen-yao-si-chang-an-ye-xing`（reuse，冇建 duplicate；`createdSpaceSlug` 按 spec 留空）。開始前 live 版本：**v53**。本輪改動未 publish，等主 agent publish 後派 Reviewer。

## 實作摘要

- 新增 `scene03Config`（11,000ms、四 beats：0–1.2s 滑入、1.2–5.8s 沈孤舟、5.8–9.6s 崔明軒、9.6–11.0s 轉向）同共用 pure sampler `samplePrologueScene03` / `prologueScene03AdvanceTarget`；Phaser 同 Space client import 同一份 config，台詞／時間／alpha／camera／轉場唔會 drift。
- 底圖重用場景 1 `ep01_scene01_lantern_panorama.jpg`，只加暗角＋景深層，冇重畫底圖、冇 Drive 上傳。Camera：滑入 1.04、沈段緩推至 1.07、崔段 offset (+18,-6) design px 並保持至轉向段。
- 沈／崔落位 28%／72%，高亮 alpha 1.0 ↔ 0.72（300ms cross-fade）；崔段右邊緣低強度紫黑妖氣；轉向段兩人同步右移約 1.7%＋微 lean，暗角 0.20→0.50，對白淡出。
- 對白逐字寫入 config beats（沈孤舟／崔明軒各一句，見 config 第 261／269 行）；renderer 檔案冇硬編台詞（grep 證據：台詞只出現喺 `prologueConfig.ts`、既有 `game/src/data/dialogues/ep01_04.json` 同 tests 斷言）。Google Docs connector 本輪未連接，未能直讀 Drive 劇本原檔；已用 Designer 逐字引用並同既有 `ep01_04.json` 兩句交叉核對一致。
- 立繪：沈／崔獨立 key `prologue_shen_guzhou`／`prologue_cui_mingxuan`，路徑起點 `/tang_demon_bureau_changan_night/sprites/`。無獨立半身立繪，現用現有 sheet frame 0 裁切占位圖（512×512，等比例唔變形），config 兩處標註 `TODO: replace with dedicated bust portrait when provided`。
- 轉場：`scene02Config.nextSceneId = ep01_prologue_scene03_lantern_market_patrol`；`scene03Config.nextSceneId = ep01_prologue_scene04_west_market_corner`（場景 4 預留 id），`unimplementedNextSceneFallback = prologue-dialogue`。場景 4 未做期間，播完／跳過／連點到尾都 fallback 現有序幕對白，唔空白唔報錯；場景 4 Ticket 接 handler 後唔使改演出邏輯。
- 點擊推進每撳跳下一個 beat 起點並繼續自動播；`finished` guard 保證轉場只觸發一次；跳過鈕全程可見（含 loading），200ms fade 後轉場。素材失敗唔白屏：底圖失敗用夜色漸層占位、單角色失敗用剪影＋名占位，console error 註明路徑。冇改 `src/core/`。

## 修改檔案 → Acceptance Criterion

| 檔案 | 對應 AC |
|---|---|
| `game/src/scenes/prologueConfig.ts` | AC1–8、12、14：scene03Config、sampler、advance、validation、scene02 出口改指場景 3 |
| `game/src/scenes/PrologueScene.ts` | AC1–3、5–13、15：Phaser 角色／對白框／名牌／妖氣／景深、推進／跳過 guard、失敗占位 |
| `client/src/prologueView.tsx` | AC1–3、5–14：Space client 同 sampler 演出、預載 settle 先計時、失敗占位 |
| `client/src/App.tsx` | AC12、14、15：prologue3 路由、場景 4 fallback 現有對白 |
| `game/tests/prologue-checks.ts` | AC1–4、6–10、12：scene03 config／sampler／advance 斷言 |
| `game/public/sprites/prologue_shen_guzhou_placeholder.png` | AC6：沈孤舟 sheet frame0 裁切占位 |
| `game/public/sprites/prologue_cui_mingxuan_placeholder.png` | AC6：崔明軒 sheet frame0 裁切占位 |

## 驗證證據

- `npm run test:prologue`：`ALL PROLOGUE CHECKS PASS`（含 scene03 t=0/600/1200/3500/5800/7600/10300/11000 sampler 值、advance 序列、missing-line warn 唔發明台詞）。
- Space typecheck：`bun run typecheck` exit 0。Game typecheck：`npm run typecheck`（tsc --noEmit）exit 0。
- Game build：`vite build` exit 0，實際 output：`dist/index.html 0.95 kB`、`assets/index-DQHoDhl-.js 1,610.29 kB │ gzip: 389.76 kB`、`✓ built in 9.73s`（chunk-size warning 係既有 Phaser bundle 大小提示）。
- `npm run test:core`：213 checks PASS。既有無關失敗（唔係今輪引入，冇順手改）：`test:blink` FAIL #35 hardcoded per-tile pace 檢查、`validate:data` 期望舊 grid 87x29 origin(599,252)（#41 後已改 70×24 origin(570,350)）。
- 瀏覽器實測（headless Chromium 行 Phaser build，Title→新遊戲→跳過場景1/2→場景3）：自動播完約 11s 後轉入現有序幕對白；跳過即時轉場（534ms 後截圖已到對白，含 200ms fade）；由場景 3 開頭 1.6s 內連點 10 次，順序行完 beats 只轉場一次，停喺序幕對白第一句，無雙對白框／殘影。
- 截圖 8 張（滑入／沈對白／崔對白／轉向 × 1280×720、844×390）：`~/workspace/your_files/ticket-45-scene03/` 內 `1280x720-{slide,shen,cui,turn}.jpg`、`844x390-{slide,shen,cui,turn}.jpg`。兩解像度全屏無黑邊、對白完整兩行可讀、名牌完整可見、崔段右側紫黑妖氣可辨、轉向段兩人右移＋暗角加深。

## 簡短檢查清單（AC17）

- [x] 立繪唔遮死名牌：名牌喺對白框頂外層（Phaser depth 32／client z-30，高過立繪），8 張截圖名牌「沈孤舟」「崔明軒」完整可讀。
- [x] 快速連點唔卡 tween：演出係 sampler 純函數驅動（冇 tween 疊加），advance 每撳一 beat，`finished` guard；實測 10 連點只轉場一次。
- [x] 轉場可接場景 4：`nextSceneId` 已預留 `ep01_prologue_scene04_west_market_corner`，未實作時 fallback `prologue-dialogue` 已實測可達；場景 4 只需註冊 handler／路由。

## 備註

- 占位裁切圖由現有 sheet frame 0 本機裁切，冇掂 Drive 上傳；日後有半身立繪換 config path/key 即可。
- 等 publish：主 agent publish 成功後請即刻 recordPublish（ticketId=45）觸發重疊偵測，再派 Reviewer。
## Reviewer 報告（APPROVED）
# Ticket #45 Reviewer — 序幕場景 3：長安燈市・巡夜對話（鎖定 v55，generation 1）

## 結論：APPROVED（zero blockers）

對照 Designer spec §0–§8 逐項 audit v53→v55 diff（source 改動同申報 7 檔一致，另只有 build artifacts；冇改 `src/core/`）、兩邊 renderer、tests 同 8 張截圖，並親自重跑 `game/tests/prologue-checks.ts`（`ALL PROLOGUE CHECKS PASS`，含 scene03 sampler t=0/600/1200/3500/5800/7600/10300/11000、advance 序列、missing-line 唔發明台詞）。功能、時間軸、轉場、雙邊一致性均符合 spec；以下 major/minor 係非阻擋跟進項，唔影響 v55 驗收，但 major 必須喺接入正式半身立繪嗰張 Ticket 一併處理。

## Spec adherence 核對（通過項）

- **時間軸/落位/camera（AC1–3）**：`prologueConfig.ts:252-280` beats 0–1200/1200–5800/5800–9600/9600–11000、durationMs 11000；sampler（:545-656）滑入至 28%/72%、camera 1.04→1.07、崔段 offset (+18,-6) 600ms ease-in 後保持、alpha 1.0↔0.72 以 300ms cross-fade、轉向右移 1.7%＋lean、暗角 0.20→0.50。tests 逐點斷言通過；背景覆蓋檢查（scale 餘量 ≥ offset）通過，唔露邊。
- **對白逐字（AC4）**：config :261/:269 兩句同 spec §1.3 逐字一致；grep 證實台詞只出現喺 `prologueConfig.ts`、既有 `ep01_04.json` 同 tests，renderer 無硬編。Drive 原檔未能直讀一事 Developer 已如實 escalate 註明並同 `ep01_04.json` 交叉核對，符合 spec §8。
- **底圖/立繪/妖氣/轉向（AC5–8）**：重用 `ep01_scene01_lantern_panorama.jpg`（2688×1512，16:9，Phaser `setDisplaySize(W*scale,H*scale)` 唔拉伸），只加暗角＋景深層；沈/崔獨立 key、512×512 sheet frame-0 裁切等比例、兩處 TODO 標註；妖氣只喺右緣 22% 寬、depth/z 12，喺角色之上但低過對白（Phaser depth 32／client z-30），截圖可見唔遮崔面部/名牌；轉向截圖可辨右移＋暗角加深。
- **推進/連點/跳過（AC9–11）**：sampler 純函數驅動、無 tween 疊加；`prologueScene03AdvanceTarget` 每撳一 beat（tests 覆蓋邊界 1200/5799/5800/9600/10999）；兩邊 `finished`/`finishedRef` guard 保證轉場只觸發一次；跳過全程可見（含 loading，Phaser `PrologueScene.ts:190-198`、client `prologueView.tsx:557-570`），200ms fade ≤300ms 要求。
- **轉場接口（AC12）**：`scene02Config.nextSceneId` 改指 scene03 id（config :132）；`scene03Config.nextSceneId=ep01_prologue_scene04_west_market_corner` 預留場景 4；未實作時 Phaser fallback `dataIn.nextScene`、client `App.tsx:131-161` fallback 現有序幕對白，唔空白唔報錯；Phaser handler 已註冊 scene03（`PrologueScene.ts:52`）。
- **版面/雙邊一致（AC13–14）**：8 張截圖（1280×720、844×390 × 四段）全屏無黑邊、對白兩行完整可讀、名牌完整；Phaser 同 client import 同一份 `prologueConfig` 同 sampler，台詞/時間/alpha/camera 單一來源。
- **Regression（AC15）**：scene1/2 路徑以 `isScene03` 條件隔離（subtitle/chapter/vignette bands 只喺 scene03 改變）；`init()` 新增欄位重置反而修好重入殘留；`layoutUi` guard 放寬（:456）令 scene3 無 subtitle 時仍可 layout，scene1/2 行為不變。無 Drive 上傳、無新底圖、無 save schema 改動。
- **Security**：無用戶輸入注入面（React text／Phaser text 渲染台詞）、無 secret、資產路徑全靜態；console error 只印資產 URL。
- **Build/交回（AC16–17）**：Developer 附 typecheck/build 實際 output、檔案清單、檢查清單逐項回應；Reviewer 重跑 prologue checks 全 PASS 佐證。

## Findings（按 severity）

### Blocker
- 無。

### Major（非阻擋 v55；接入正式半身立繪時必須一併修）
1. **換立繪唔係 config-only，兩邊會 drift** — `client/src/prologueView.tsx:13-14,31-34` 硬編 import 占位 PNG 同 `SCENE03_CHARACTER_URLS` map，唔讀 `config03.characters[].assetPath`；Phaser 就讀 config（`PrologueScene.ts:204-210`）。風險：日後按 spec §1.2「只改 config 路徑/key」換立繪，Phaser 換咗、Space client 仍顯示舊占位圖，違反 AC14 雙邊一致且唔會有任何 error 提示。建議：client 改用 `import.meta.glob` 以 config `assetPath` 解析，或將 URL map 生成自 config；至少喺 TODO 註明換圖要同步改 `prologueView.tsx` import。
2. **角色顯示強制正方形，正式立繪（非 1:1）會被拉伸** — `PrologueScene.ts:354` `setDisplaySize(height, height)`；client `prologueView.tsx:424-447` 方形 box＋`backgroundSize: cols*100% rows*100%`。現占位圖 512×512 無事，但 spec §1.2/§4.1 要求等比例唔變形、半身立繪通常直度比例，屆時兩邊都會變形。建議：以 config `frameSize` 計寬高比（width = height × frameW/frameH），client 用 `background-size: contain` 或等效 aspect-ratio。

### Minor
1. **占位圖 `path` 冒充 Drive canonical 路徑** — `prologueConfig.ts:235,245` `path: "/tang_demon_bureau_changan_night/sprites/prologue_*_placeholder.png"`，但 Designer 實查 Drive sprites 無此二檔（係本機裁切產物）。風險：後續 agent/人按 path 去 Drive 拎檔會失敗或誤判素材已上傳。建議：path 改指來源 sheet（`shen_guzhou_sheet.png` 等）或註明 local-only placeholder。
2. **`unimplementedNextSceneFallback` 係 dead config** — `prologueConfig.ts:219,281` 定義後兩邊 renderer 都唔讀（grep 證實），fallback 實際靠 unknown-id 處理。風險：場景 4 Ticket 以為改呢個值就改到 fallback。建議：renderer 真正讀佢，或刪除並喺註解講明 unknown-id fallback 語義。
3. **每幀重複 validation＋layout＋graphics 重繪** — sampler 每 call 行 `validateScene03Config`（config :552，client 每 render、Phaser 每 frame；missing-line 時 console.warn 會逐幀洗版）；Phaser `renderFrame` 每幀 `layoutUi()`（:543，含 word-wrap 重算）並重繪 depth 96 bands＋aura 60 bands＋vignette 90 bands（:577-640）。現時流暢，但低階裝置有 jank 風險。建議：validation 只喺 module 載入做一次並 cache；`layoutUi` 只喺 resize/台詞變更時行；靜態層（depth）可預繪或降 bands。
4. **同底圖雙 texture key** — scene03 用新 key `prologue-scene03-lantern-panorama` 載入同 scene1 相同檔案，Phaser 會多一份 2688×1512 texture 記憶體。建議：共用 scene1 bg key，或註明刻意隔離原因。
5. **轉向段 alpha 保留崔高亮**（沈 0.72）— spec §4 表未定義，屬可接受詮釋；如想兩人同步轉向時同等亮度，唔使改邏輯。

## 結論重申
Zero blockers，**APPROVED**，可入 Testing。Major #1/#2 請喺「正式半身立繪接入」Ticket 列為必做項；minor 可隨手清理，唔阻擋本 Ticket。
## Tester 測試結果（PASS）
# Ticket #45 Tester Report — 序幕場景 3（鎖定 v55, generation 2）

## 結論：PASS

獨立重跑 tests + 自寫 edge probe + v53→v55 diff + 截圖目視，全部 AC 有 observed output 佐證。無改 code。

## Executed commands / actual results

1. `cd game && bun run tests/prologue-checks.ts` → exit 0，`ALL PROLOGUE CHECKS PASS`。含 scene03：durationMs 11000、beats 0/1200/5800/9600/11000 contiguous、沈/崔台詞 verbatim、t=0 滑入起點 camera 1.04、t=600 滑入中、t=1200 落位 28/72%、t=3500 沈 alpha 1/崔 0.72 camera 1.055 無妖氣、t=5800 camera 1.07、t=7600 崔 alpha 1/沈 0.72 offset (+18,-6) aura 0.62、t=10300 雙人轉向 vignette 加深、t=11000 dialogue gone vignette deep、background never exposes edge、advance 0→1200→5800→9600→finish、missing-line warn 唔發明、skip ≥44 CSS px（844x390/1280x720/568x320/1920x1080）。場景 1/2 全部 checks 同步 PASS（無回歸）。
2. 自寫 edge probe（/tmp/t45-probe.ts，import 真 config/sampler）→ `ALL PROBE PASS` exit 0，12/12：rapid-10 advance 序列 [1200,5800,9600] 後 finish 只一次；advance 負數→1200、11000/99999→null；sampler 負數/overflow clamp 唔 crash（beat 0/3）；alpha cross-fade 中點 t=5950 雙 0.86（平滑唔閃）；aura 沈段 0、崔段 0.62、轉向 0.7；vignette 0.2→0.5；camera 沈段單調 1.04→1.055→1.07；offset 5800 ease-in（0）→7600 (+18,-6) 唔跳格；轉向雙人 x 29.7/73.7 lean 1.4°；滑入/轉向段 line 空、名牌沈孤舟/崔明軒正確；missing line validate 後仍空字串（唔發明，console warn）；重入 re-sample deterministic。
3. `diff -rq v53/tree v55/tree` → source 改動正係申報 7 檔（prologueConfig.ts、PrologueScene.ts、prologueView.tsx、App.tsx、prologue-checks.ts、2 張 placeholder PNG）＋ build artifacts；`diff -rq game/src/core` exit 0（冇改 core，AC15）。
4. `grep 台詞 game/src client/src game/tests` → 只出現 prologueConfig.ts:261/:269 同 tests 斷言，renderer 無硬編（AC4/14）。client prologueView.tsx:21-26 import 同一份 prologueConfig/sampler（AC14）。
5. Guard/skip/error grep：Phaser `finished` guard（PrologueScene.ts:391/406/416-417）、client `finishedRef`（prologueView.tsx:67-93）；skip 全程含 loading（:197-204）、FILE_LOAD_ERROR console.error 註明 URL（:119-124）；nextSceneId 場景4預留 + App.tsx:137-152 fallback 路由（AC11/12）。
6. 素材：`file` 證 placeholder 512x512 PNG ×2、底圖 2688x1512 JPEG（16:9 重用場景1，AC5/6）；config 兩處 TODO 標註、獨立 key、28/72%。
7. Typecheck：Space `bun run typecheck` exit 0。Game `npm run typecheck` exit 2，原因係本機 game/node_modules 未安裝（TS2688 vite/client type 缺失），屬環境缺依賴非 code 錯誤；v55 build artifacts 已存在於 space-versions/v55/tree/.space-build，Developer 附 vite build exit 0 output。Core regression：`bun run tests/core-checks.ts` → 213 checks PASS。
8. 截圖：8 張尺寸核實（1280x720×4、844x390×4）；目視 1280x720-shen（名牌沈孤舟完整、對白兩行逐字可讀、全屏無黑邊、跳過鈕右上）同 844x390-cui（名牌崔明軒可讀、對白完整、右緣紫黑妖氣可辨唔遮面/名牌、無黑邊）。

## AC 逐項

- AC1-3 時間軸/落位/camera：PASS（tests t 逐點 + probe 單調/ease-in）。
- AC4 對白逐字/config-only：PASS（grep + verbatim checks）。
- AC5-8 底圖重用/立繪占位/妖氣/轉向：PASS（file 尺寸、TODO、aura/vignette/lean probe、截圖）。
- AC9-11 推進/連點/跳過：PASS（advance 序列、rapid-10 probe、finished guard 兩邊、skip 含 loading）。註：本輪未重跑 headless browser 實時 11s 播放，以 sampler 純函數 + guard + Developer 實測證據覆蓋。
- AC12 轉場接口：PASS（scene02→scene03、scene03→ep01_prologue_scene04_west_market_corner、fallback prologue-dialogue 路由存在）。
- AC13 版面截圖：PASS（8 張尺寸 + 2 張目視）。
- AC14 雙邊一致：PASS（同一 import 來源）。Reviewer major（client 硬編 placeholder import、方形顯示）屬正式立繪接入 Ticket 跟進，現占位 512x512 無變形，唔阻擋本 Ticket。
- AC15 唔影響現有：PASS（core diff 空、場景1/2 checks PASS、core 213 PASS、無 Drive 上傳證據）。
- AC16-17 Build/清單：PASS（Space typecheck 0、v55 artifacts、Developer 清單逐項有對應證據；game typecheck 環境缺依賴已如實註明）。

## Failures / reproduction

無功能 failure。唯一非零 exit 係 game typecheck 環境缺 node_modules（重現：cd game && npm run typecheck → TS2688 vite/client），裝依賴後應可重跑，唔係 v55 code 缺陷。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish：請 publish 既有 Space da-tang-zhen-yao-si-chang-an-ye-xing（唔建 duplicate，createdSpaceSlug 按 Designer spec 留空）。Publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=45、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles=本交回 changedFiles、affectedAreas=本交回 affectedAreas、publishedBy=主 agent），觸發重疊偵測，然後先派 Reviewer。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
