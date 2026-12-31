# Ticket #40 三角色 sprite JSON 同步 Drive 新版（保留白璃眨眼、沈 idle [0,1]）
- 目標 Space：新 Space：大唐鎮妖司：長安夜行（開新 Space：大唐鎮妖司：長安夜行，未建立）
- Opened by：Unknown
- 優先級：normal
- 修正循環輪次：第 1 輪
- 開發前 Space 版本（rollback 用）：v41
- 完成後 Space 版本：v43
- 驗收版本（Reviewer/Tester 鎖定）：v43（tester 鎖定，2026-12-30T23:58:11.490Z）
- 改動範圍：檔案 game/public/sprites/shen_guzhou_sheet.json、game/public/sprites/bai_li_sheet.json、game/public/sprites/cui_mingxuan_sheet.json、game/tests/blink-checks.ts、game/README.md；功能 sprite-sheets、sprite-animations、blink、dev-preview
- 需重驗：否；重驗次數：0
- 歷史設計批准時間（新流程唔再需要）：（無；交回 spec 後直接入 Development）
- GitHub repo（Ticket 紀錄，開 Ticket 時 snapshot，來源：manual）：oscarng-uk15/datang-changan-nightwalk
- Backup batch：batch-18
- 開 Ticket 時間：2026-12-30T21:52:00.629Z；入目前欄位時間：2026-12-31T13:59:58.470Z
- Stage 時間：開 Ticket 2026-12-30T21:52:00.629Z；Development 排隊 2026-12-30T21:52:42.945Z；Development 開始 2026-12-30T22:12:00.448Z；驗收鎖定 2026-12-30T23:58:11.490Z（tester）；入 Done 2026-12-31T13:59:58.470Z
- 改動檔案：game/public/sprites/shen_guzhou_sheet.json、game/public/sprites/bai_li_sheet.json、game/public/sprites/cui_mingxuan_sheet.json、game/tests/blink-checks.ts、game/README.md
## 需求
目標 Space 既有 da-tang-zhen-yao-si-chang-an-ye-xing，reuse 唔建 duplicate，createdSpaceSlug 留空。同一 Space 一次一個 Developer，排喺 #38、#39 之後。唔上傳 Drive，只改本機專案。

用戶 2026-12-30 更新 Drive 三個角色 JSON，主 agent 已下載核實，內容存 ~/workspace/drive-assets/sprites-v2/{shen_guzhou,bai_li,cui_mingxuan}_sheet.json（Drive 下載 JSON 檔本身 0 byte，內容由主 agent 按下載回傳逐欄重建）。三人統一新格式 schemaVersion 1.0.0：anchor {0.5,0.92}，grid 4x4 totalFrames16，image=/tang_demon_bureau_changan_night/sprites/<unit>_sheet.png，animations 未加 prefix：idle[0,1,2,3]@4/-1、walk[4,5,6,7]@6/-1、attack[8,9,10,11]@8/0、hit[12]@6/0、ko[13]@4/0、victory[14,15]@4/-1 fallback idle（沈/白 verified:false，崔 verified:true）、blink:null。

用戶裁決（2026-12-30 21:51）：用新 JSON，但兩個例外必須保留：
1. 白璃眨眼保留（#35）：bai_li idle 用開眼 loop 唔含 frame2（現行 [0,1,3,1]@4），bai_li_blink [2] + blink block 3500/6000/150 照舊，唔跟 blink:null。
2. 沈孤舟 idle 用 [0,1]（#36 修正，frame2 拔劍格唔入 idle loop），無眨眼 opt-in。
其餘跟新 JSON：三人 attack@8（沈由@10改）、hit 單格[12]、ko 單格[13]（沈由[14,15]改）、victory 三人都有 [14,15]@4/-1（沈/白 verified:false 要喺 deliverable/README 標明未驗證，DEV preview 可播，gameplay 觸發唔喺範圍）、walk@6、崔 idle[0,1,2,3] 照新值。

落檔對齊現有 loader contract：game/public/sprites/<unit>_sheet.json，image 改 sprites/<unit>_sheet.png，anchor→defaultAnchor，animation keys 加 <unit>_ prefix，非 contract 欄位（unitId/name/totalFrames/schemaVersion/verified/fallback）唔落檔或明確 document 處理；loader/types 如需支援 victory fallback 語意要講明。units.json binding 不變。README sprite 章節同步三人最終 frames/frameRate 同兩個例外。唔改 src/core/。

驗收：三份 JSON 逐欄對照表（Drive 值→落檔值→例外原因）；typecheck+build exit0 實際 output；blink-checks 更新斷言全 PASS；Stage01 白璃眨眼照舊、沈 idle 唔閃拔劍、hit/ko 單格正確、DEV 鍵7 三人 victory 可播。Developer 完成主 agent 即 publish 派 Reviewer；唔開 scheduled task。
## Designer 設計（需求／畫面／操作流程／資料要求／驗收標準）
# Ticket #40 Designer Spec — 三角色 sprite JSON 同步 Drive 新版（保留白璃眨眼、沈 idle [0,1]）

## 1. 目標與範圍

將用戶 2026-12-30 更新嘅 Drive 三角色 sprite JSON（沈孤舟 `shen_guzhou`、白璃 `bai_li`、崔明軒 `cui_mingxuan`）同步入既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`（大唐鎮妖司：長安夜行）嘅本機專案，對齊現有 loader contract，並保留兩個用戶裁決例外（2026-12-30 21:51）。

**In scope**
- 改三份落檔 JSON：`game/public/sprites/{shen_guzhou,bai_li,cui_mingxuan}_sheet.json`。
- 如 loader／types（`src/core/` 以外）需要先可以註冊／播放 `victory` animation，做最小改動並喺 deliverable 講明；唔需要就唔改。
- 更新現有 blink-checks 斷言至新最終值，全部 PASS。
- README sprite 章節同步三人最終 frames／frameRate、兩個例外、verified 狀態同 fallback 語意。
- Developer deliverable 附逐欄對照表（Drive 值 → 落檔值 → 例外原因）同 typecheck／build 實際 output。

**Out of scope（唔做）**
- 唔建立新 Space、唔建 duplicate；reuse 既有 Space，`createdSpaceSlug` 留空。
- 唔上傳／唔寫入 Drive，只改本機專案；Drive 來源只讀。
- 唔改 `src/core/` 任何檔案；唔改 `units.json` binding；唔改 PNG 圖檔。
- 唔實作 victory 嘅 gameplay 觸發（勝負流程接駁唔喺本 Ticket 範圍），victory 只需 DEV preview 可播。
- 唔開 scheduled task；唔加任何人手批准 gate。

**排程約束**：同一 Space 一次只派一個 Developer，本 Ticket 排喺 #38、#39 之後；spec 交回後直接入 Development（滿額就入 Design ready queue 按 priority 排隊，有位自動補上，spec 唔使重做）。Developer 完成後主 agent 即 publish 並派 Reviewer。

## 2. 來源資料（single source of truth）

- 權威來源：`~/workspace/drive-assets/sprites-v2/{shen_guzhou,bai_li,cui_mingxuan}_sheet.json`（主 agent 已下載核實並按回傳逐欄重建；Drive 下載 JSON 檔本身 0 byte，唔好重新下載後以空檔或猜測值覆蓋）。
- 三人 Drive 新格式統一：`schemaVersion 1.0.0`，`anchor {0.5, 0.92}`，grid 4×4、`totalFrames 16`，`image = /tang_demon_bureau_changan_night/sprites/<unit>_sheet.png`，animations 未加 prefix：`idle [0,1,2,3]@4/-1`、`walk [4,5,6,7]@6/-1`、`attack [8,9,10,11]@8/0`、`hit [12]@6/0`、`ko [13]@4/0`、`victory [14,15]@4/-1`（fallback idle；沈／白 `verified:false`，崔 `verified:true`）、`blink: null`。
- 格式記法：`frames@frameRate/repeat`，`repeat -1` = 無限 loop，`0` = 播一次。
- 來源檔缺失、讀唔到或同本 spec 數值衝突時：停低 escalate，唔好發明或 backfill 任何 frames／數值。

## 3. 用戶裁決例外（必須保留，優先過 Drive 新值）

1. **白璃眨眼保留（#35）**：`bai_li` idle 用開眼 loop `[0,1,3,1]@4/-1`，唔含 frame 2；另有 `bai_li_blink [2]` animation 同既有 blink block（數值 `3500 / 6000 / 150`，沿用現行檔案嘅欄位名同語意，唔改名、唔改值）。唔跟 Drive 嘅 `blink: null`，亦唔跟 Drive idle `[0,1,2,3]`。
2. **沈孤舟 idle `[0,1]`（#36 修正）**：`shen_guzhou_idle = [0,1]@4/-1`，frame 2（拔劍格）唔入 idle loop；沈無眨眼 opt-in（無 `shen_guzhou_blink`、無 blink block），跟 Drive `blink: null` 嘅結果一致。

其餘全部跟 Drive 新值，包括：三人 `attack@8`（沈由 @10 改）、`hit` 單格 `[12]`、`ko` 單格 `[13]`（沈由 `[14,15]` 改）、三人都有 `victory [14,15]@4/-1`、`walk@6`、崔 idle `[0,1,2,3]@4/-1` 照新值、崔無眨眼。

## 4. 畫面與操作流程（User Flows）

本 Ticket 唔新增任何畫面／UI 元件，只改變既有畫面嘅動畫數據。

### Flow A — Stage 01 正常遊玩
1. 玩家進入 Stage 01，三角色以各自 idle loop 待機：沈只喺 frame 0／1 之間循環（唔閃拔劍格 frame 2）；白璃 idle 喺 `[0,1,3,1]` 開眼格循環，並按既有 blink block 節奏（3500／6000／150）間歇播 `bai_li_blink` frame 2 眨眼，之後返 idle；崔 idle 依 `[0,1,2,3]` 循環，唔眨眼。
2. 角色移動時播 `<unit>_walk [4,5,6,7]@6` loop；攻擊時播 `<unit>_attack [8,9,10,11]@8` 一次；受擊播 `<unit>_hit [12]@6` 單格一次；陣亡播 `<unit>_ko [13]@4` 單格一次並停喺該格（沿用現行 ko 後處理，唔改 core 邏輯）。
3. 正常 gameplay 唔觸發 victory（本 Ticket 唔接駁），勝負流程行為同改版前一致。

### Flow B — DEV preview 驗證 victory
1. 開發者喺 DEV preview 按既有鍵 `7`，可逐一／依現行 preview 機制播放三人 `<unit>_victory [14,15]@4` loop。
2. 沈／白 victory 雖 `verified:false`（未驗證 frame 內容是否真係勝利姿勢），preview 照樣可播俾人肉眼核對；崔 `verified:true`。
3. Preview 播放唔影響 Stage 01 正常狀態，離開 preview 後角色返 idle。

### Flow C — Developer 同步流程
1. 讀 §2 來源三檔同現行三份落檔 JSON、loader／types，確認現有 contract 欄位形狀。
2. 按 §5 數據合約寫入三份落檔 JSON；只在 loader 無法註冊 victory 時先做 `src/core/` 以外最小改動。
3. 更新 blink-checks 斷言同 README sprite 章節；跑 typecheck、build、blink-checks，保存實際 output 入 deliverable。
4. 附逐欄對照表交回；主 agent 即 publish 派 Reviewer。

## 5. 數據合約（Data Contracts）

### 5.1 落檔位置與欄位對齊
| 項目 | Drive 值 | 落檔值（loader contract） |
|---|---|---|
| 檔案路徑 | — | `game/public/sprites/<unit>_sheet.json` |
| `image` | `/tang_demon_bureau_changan_night/sprites/<unit>_sheet.png` | `sprites/<unit>_sheet.png`（相對路徑，無 leading slash、無 Drive 資料夾前綴） |
| `anchor {0.5, 0.92}` | `anchor` | `defaultAnchor`，值 `{x: 0.5, y: 0.92}`（沿用現行欄位形狀，只確保數值） |
| grid | 4×4、`totalFrames 16` | 沿用現行 grid 欄位形狀，`cols = 4`、`rows = 4`；frame 尺寸欄位如現行已有且同 PNG 一致則不變 |
| animation keys | 未加 prefix（`idle`、`walk`…） | 全部加 `<unit>_` prefix（例 `shen_guzhou_idle`、`bai_li_blink`） |
| 非 contract 欄位 | `unitId`、`name`、`totalFrames`、`schemaVersion`、`verified`、`fallback` | 唔落檔；其資訊（尤其 verified／fallback）寫入 README 同 deliverable 對照表。例外：若 Developer 核實 loader／types 實際消費其中某欄位，保留該欄位並喺 deliverable 逐項說明理由，否則一律唔寫入 |

### 5.2 三人最終 animations（落檔值，逐項權威）
| Animation key | 沈孤舟 `shen_guzhou` | 白璃 `bai_li` | 崔明軒 `cui_mingxuan` |
|---|---|---|---|
| `<unit>_idle` | `[0,1]@4/-1`（例外 2） | `[0,1,3,1]@4/-1`（例外 1） | `[0,1,2,3]@4/-1` |
| `<unit>_walk` | `[4,5,6,7]@6/-1` | `[4,5,6,7]@6/-1` | `[4,5,6,7]@6/-1` |
| `<unit>_attack` | `[8,9,10,11]@8/0`（由 @10 改） | `[8,9,10,11]@8/0` | `[8,9,10,11]@8/0` |
| `<unit>_hit` | `[12]@6/0` | `[12]@6/0` | `[12]@6/0` |
| `<unit>_ko` | `[13]@4/0`（由 `[14,15]` 改） | `[13]@4/0` | `[13]@4/0` |
| `<unit>_victory` | `[14,15]@4/-1`，verified:false | `[14,15]@4/-1`，verified:false | `[14,15]@4/-1`，verified:true |
| `<unit>_blink` | 無（無 opt-in） | `[2]`，blink block `3500/6000/150` 照舊（例外 1） | 無 |

- 每個 animation 沿用現行檔案嘅欄位形狀（frames／frameRate／repeat 等欄位名以現行 contract 為準），只改數值同增刪 key；`bai_li_blink` 嘅 frameRate／repeat 沿用現行值唔改。
- 所有 frame index 必須喺 `0–15` 範圍內（4×4 = 16 格）。

### 5.3 victory fallback 語意
- Drive 語意：`victory` 嘅 fallback 係 `idle`，即係將來 gameplay 若要播 victory 而該 animation 不存在／不可用時，退回播 idle，唔好 crash 或停格。
- 本 Ticket 處理：`fallback` 唔落檔（見 §5.1），語意寫入 README；三人 victory animation 本身要真實註冊並可喺 DEV 鍵 7 播放，唔可以用 fallback 代替註冊。若 loader／types 需要型別或註冊清單支援先認得 `victory` key，喺 `src/core/` 以外做最小改動並喺 deliverable 講明改咗咩、點解；唔實作 gameplay 觸發同 runtime fallback 邏輯（如現行 loader 已有通用 fallback 機制，沿用即可，唔好喺 core 新增）。
- 沈／白 `verified:false` 必須喺 deliverable 同 README 明確標明「victory frames 未驗證」，唔可以寫成已驗證。

### 5.4 不變項
- `units.json` 嘅 unit → sprite binding 完全不變（檔案內容零改動）。
- `src/core/` 零改動；PNG 圖檔零改動；Drive 零寫入。

## 6. 狀態處理（States）

- **Loading**：Stage 01／DEV preview 載入三份 JSON + PNG 期間沿用現行 loading 行為；本 Ticket 唔改 loading UI。載入完成後三人 idle 依 §5.2 播放，先算成功。
- **Empty／缺席即正常**：沈、崔無 blink animation／blink block 係預期狀態（`blink: null` 結果），唔係錯誤，唔顯示警告、唔補假眨眼；gameplay 無 victory 觸發同樣係預期，唔顯示空狀態 UI。
- **Error**：JSON parse 失敗、檔案缺失、frame index 超出 0–15、animation key 無 prefix 或重複，必須喺 typecheck／build／blink-checks 階段以非零 exit code 或明確 FAIL 暴露，唔可以靜默用舊值或預設值掩蓋（victory→idle fallback 只係 §5.3 嘅文件語意，唔係掩蓋載入錯誤嘅機制）。Stage 01 若因 sprite 載入失敗無法顯示角色，沿用現行錯誤呈現，唔新增錯誤畫面。
- **Permission-denied**：Drive 唯讀——Developer 無權亦唔需要寫入 Drive；若來源檔因權限讀唔到，用 §2 已下載嘅本機副本，兩者都唔得就 escalate 俾主 agent，唔好繞過權限或自行重建數值。看板權限沿用現行規則，本 Ticket 唔改任何權限設定。

## 7. 驗收標準（Acceptance Criteria，全部 testable）

1. **逐欄對照表**：Developer deliverable 含三份 JSON 逐欄對照表（欄位／animation × 三人），每格列 Drive 值 → 落檔值 → 例外原因（無例外寫「跟 Drive」）；同 §5.2 逐項一致，零遺漏欄位。
2. **落檔數值**：三份 `game/public/sprites/<unit>_sheet.json` 逐項等於 §5.2 表格（frames、frameRate、repeat 全對），包括沈 idle `[0,1]`、白 idle `[0,1,3,1]` 且唔含 2、崔 idle `[0,1,2,3]`、三人 attack `@8`、hit `[12]@6/0`、ko `[13]@4/0`、victory `[14,15]@4/-1`、walk `[4,5,6,7]@6/-1`。
3. **眨眼例外**：`bai_li_blink = [2]` 存在且 blink block 數值 `3500/6000/150` 同改版前一致；沈、崔檔案內無 blink animation key、無 blink block。
4. **Contract 對齊**：三檔 `image = sprites/<unit>_sheet.png`；`defaultAnchor` 值為 0.5／0.92；grid cols／rows = 4／4；所有 animation keys 帶 `<unit>_` prefix；非 contract 欄位（`unitId`、`name`、`totalFrames`、`schemaVersion`、`verified`、`fallback`）喺三檔內出現次數為 0（grep 可驗），或每個保留欄位喺 deliverable 有 loader 消費證據同理由。
5. **不變項**：`units.json` 同改版前 byte-identical（diff 為空）；`src/core/` diff 為空；PNG 檔 diff 為空；無任何 Drive 寫入操作。
6. **自動檢查**：typecheck 同 build 均 exit 0，deliverable 附實際指令 output（唔可以只寫「成功」）；blink-checks 已更新至 §5.2／§7.3 斷言並全數 PASS，附實際 output。
7. **Stage 01 人手驗證**（Tester 執行，記錄觀察結果）：白璃眨眼照舊（idle 開眼 loop + 間歇 frame 2 眨眼）；沈 idle 只見 frame 0／1 循環、唔閃拔劍格；三人 hit 為單格 frame 12、ko 為單格 frame 13 並停格。
8. **DEV preview**：按鍵 `7` 三人 victory `[14,15]@4` 均可播放 loop；沈／白喺 README 同 deliverable 標明 verified:false 未驗證、崔 verified:true；README sprite 章節列出三人最終 frames／frameRate、兩個例外同 victory fallback idle 語意，同 §5.2 逐項一致。
9. **流程**：無新建 Space（`createdSpaceSlug` 空）、無 scheduled task、無 gameplay victory 觸發改動；Developer 完成後由主 agent publish 並派 Reviewer，Reviewer／Tester 以本 §7 逐項核對。

## 8. 風險與升級條件

- 來源副本同本 spec 數值不一致、loader contract 形狀同 §5.1 假設不符（例如 victory 註冊必須改 `src/core/`）、或 blink-checks 唔存在／無法更新：Developer 停低 escalate，寫明衝突欄位同需要邊個決定，唔好自行取捨或改 core 硬闖。
- 沈／白 victory frames 未驗證屬已知風險，已用 verified:false 標明同 DEV preview 人肉核對緩解；若 preview 發現 frame 內容明顯唔係勝利姿勢，記錄觀察並 escalate，唔好自行改 frames。
## Developer 開發紀錄
# Ticket #40 Developer Deliverable — 三角色 sprite JSON 同步 Drive 新版

Reuse 既有 Space `da-tang-zhen-yao-si-chang-an-ye-xing`（無建新 Space，createdSpaceSlug 留空）；spaceVersionBefore=v41；等主 agent publish（blockedKind=publish_pending）。來源：`~/workspace/drive-assets/sprites-v2/*_sheet.json`（只讀，無 Drive 寫入）。

## 改動檔案 → 驗收標準
- `game/public/sprites/shen_guzhou_sheet.json` — AC2/3/4：idle [0,1]@4/-1（例外2）、attack@8、hit[12]、ko[13]、新增 victory[14,15]@4/-1（verified:false，未驗證）、無 blink。
- `game/public/sprites/bai_li_sheet.json` — AC2/3/4：idle [0,1,3,1]@4/-1 唔含 frame2、`bai_li_blink`[2]@6.67/0 + blink block 3500/6000/150 照舊（例外1）、hit[12]、ko[13]、新增 victory（verified:false，未驗證）。
- `game/public/sprites/cui_mingxuan_sheet.json` — AC2/3/4：idle [0,1,2,3]@4/-1 照 Drive、victory（verified:true）、無 blink。
- `game/tests/blink-checks.ts` — AC6：斷言更新至 §5.2 最終值（沈 idle@4、attack@8/hit/ko/victory、白 hit/ko/victory、崔 idle、三人非 contract 欄位缺席、沈/白 victory duration 500ms），124 checks 全 PASS。
- `game/README.md` — AC8：sprite 章節同步三人最終 frames/frameRate、兩個例外、verified 狀態（沈/白 verified:false 未驗證、崔 verified:true）、victory fallback idle 語意。
- Loader/types 無需改動：`spriteLoader.ts` 通用註冊 config 內全部 animations、`UnitAnimState` 已含 victory、DEV 鍵 7 兩 renderer 已接（#36）；fallback 語意沿用現有 missing-key keep-idling 路徑，`fallback` 唔落檔（README 已 document）。`src/core/`、`units.json`、PNG 零改動（md5 前後一致：units 38a0d81d…、三 PNG 不變）。

## 逐欄對照表（Drive 值 → 落檔值 → 例外原因）
| 欄位/animation | 沈孤舟 | 白璃 | 崔明軒 |
|---|---|---|---|
| image | /tang_demon_bureau_changan_night/sprites/shen_guzhou_sheet.png → sprites/shen_guzhou_sheet.png（contract 相對路徑） | 同左模式 → sprites/bai_li_sheet.png | 同左模式 → sprites/cui_mingxuan_sheet.png |
| anchor {0.5,0.92} | → defaultAnchor {x:0.5,y:0.92}（contract 欄位名） | 同 | 同 |
| grid 4x4 totalFrames16 | → grid {cols:4,rows:4}；totalFrames 唔落檔（非 contract） | 同 | 同 |
| unitId/name/schemaVersion 1.0.0 | 唔落檔（非 contract，README 記錄） | 同 | 同 |
| idle [0,1,2,3]@4/-1 | → shen_guzhou_idle [0,1]@4/-1（例外2：frame2 拔劍格唔入 loop） | → bai_li_idle [0,1,3,1]@4/-1（例外1：開眼 loop 唔含 frame2） | → cui_mingxuan_idle [0,1,2,3]@4/-1（跟 Drive） |
| walk [4,5,6,7]@6/-1 | → shen_guzhou_walk 同值（跟 Drive） | → bai_li_walk 同值 | → cui_mingxuan_walk 同值 |
| attack [8,9,10,11]@8/0 | → shen_guzhou_attack 同值（由舊 @10 改，跟 Drive） | → bai_li_attack 同值 | → cui_mingxuan_attack 同值 |
| hit [12]@6/0 | → shen_guzhou_hit 同值（跟 Drive） | → bai_li_hit 同值 | → cui_mingxuan_hit 同值 |
| ko [13]@4/0 | → shen_guzhou_ko 同值（由舊 [14,15] 改，跟 Drive） | → bai_li_ko 同值 | → cui_mingxuan_ko 同值 |
| victory [14,15]@4/-1 fallback idle | → shen_guzhou_victory [14,15]@4/-1；verified:false/fallback 唔落檔，README 標未驗證+fallback 語意 | → bai_li_victory 同；verified:false 未驗證 | → cui_mingxuan_victory 同；verified:true |
| blink null | → 無 blink key/block（跟 Drive） | → bai_li_blink [2]@6.67/0 + blink block 3500/6000/150（例外1 保留 #35，唔跟 null） | → 無 blink key/block（跟 Drive） |

## 實際指令 output
- blink-checks：`blink-checks: 124 checks PASS`，exit 0（含 #40 新斷言全 PASS）。
- core-checks（回歸）：`core-checks: 195 checks PASS`，exit 0。
- Space root typecheck：`bun run typecheck`（client+server tsc --noEmit）exit 0。
- Game typecheck（/tmp 副本 npm ci 後）：`tsc --noEmit` exit 0（本機 game/node_modules 未安裝，故用副本；專案內無 lockfile 改動）。
- Game build（同副本）：`vite v5.4.21 … ✓ 40 modules transformed … dist/assets/index-D-fK06-O.js 1,579.45 kB … ✓ built in 15.00s`，exit 0；dist 三份 sprite JSON 均含 victory。
- Space root `bun run build`：server bundle 成功；client build 被平台 guard 拒絕手動 build（"This web artifact cannot be built by hand"，exit 1）— 屬預期，publish 由主 agent 經 artifact builder 執行。
- 非 contract 欄位 grep 三檔：0 命中；`blink` 只出現喺 bai_li 檔。

## 待 Reviewer/Tester
Stage01 人手驗證（白璃眨眼、沈 idle 唔閃拔劍、hit/ko 單格）同 DEV 鍵 7 三人 victory 播放屬 AC7/8，publish 後執行；沈/白 victory frames 未驗證（verified:false），preview 時請肉眼核對。
## Reviewer 報告（APPROVED）
# Ticket #40 Reviewer Deliverable — APPROVED (zero blockers)

驗收鎖定版本 v43（verificationGeneration=1）。獨立核實：讀 Drive 來源副本 `~/workspace/drive-assets/sprites-v2/{shen_guzhou,bai_li,cui_mingxuan}_sheet.json`、落檔三份 JSON、v41→v43 snapshot diff、blink-checks diff、README sprite 章節、loader/types（`game/src/assets/spriteLoader.ts`、`spriteTypes.ts`）、React `client/src/spriteView.tsx`，並親自重跑 blink-checks。只俾意見，無改任何 code。

## 結論
**APPROVED** — 無 blocker、無 major。Spec §5.2／§7 逐項對齊，兩個用戶裁決例外完整保留，不變項成立。AC7/AC8 人手驗證（Stage01 眨眼／沈 idle／hit-ko 單格、DEV 鍵 7 三人 victory）交 Tester 喺 publish 後執行，沈/白 victory verified:false 須肉眼核對。

## 核實證據（逐項）
- **AC1 對照表**：Developer 表格覆蓋 image/anchor/grid/unitId/name/schemaVersion/idle/walk/attack/hit/ko/victory/blink 全部欄位 × 三人，Drive 值同我讀到嘅來源副本逐格一致，例外原因正確標明。
- **AC2 落檔數值**：三檔逐項等於 §5.2 — 沈 idle `[0,1]@4/-1`、白 idle `[0,1,3,1]@4/-1`（唔含 2）、崔 idle `[0,1,2,3]@4/-1`、三人 walk `[4,5,6,7]@6/-1`、attack `[8,9,10,11]@8/0`（沈由 @10 改）、hit `[12]@6/0`、ko `[13]@4/0`（沈由 `[14,15]` 改）、victory `[14,15]@4/-1` 三人齊。所有 frame index 喺 0–15。
- **AC3 眨眼例外**：`bai_li_sheet.json:17` `bai_li_blink [2]@6.67/0` + `:48-52` blink block 3500/6000/150 照舊；grep 證實 `blink` 只出現喺 bai_li 檔，沈/崔無 blink key/block。
- **AC4 Contract**：三檔 `image=sprites/<unit>_sheet.png`、`defaultAnchor {0.5,0.92}`、grid 4×4、animation keys 全帶 `<unit>_` prefix；非 contract 欄位（unitId/name/totalFrames/schemaVersion/verified/fallback）grep 三檔 0 命中。
- **AC5 不變項**：v41→v43 snapshot diff 除 build artifacts 外只改三份 sprite JSON + `game/tests/blink-checks.ts`；`src/core/` diff 為空、三 PNG diff 為空、`units.json` 同 v41 byte-identical（md5 38a0d81d…，同 Developer 申報一致）。無 Drive 寫入證據／申報。
- **AC6 自動檢查**：我親自重跑 `bun run tests/blink-checks.ts` → `blink-checks: 124 checks PASS`，exit 0；新增斷言正確覆蓋沈 idle@4/attack@8/hit[12]/ko[13]/victory、白 hit/ko/victory、崔 idle `[0,1,2,3]@4`、三人非 contract 欄位缺席、沈/白 victory duration 500ms。Developer 附 typecheck/build 實際 output（game build 喺 /tmp 副本、Space root client build 被平台 guard 拒屬預期），無只寫「成功」。
- **AC8（文件部分）**：`game/README.md:126-181` sprite 章節列齊三人最終 frames/frameRate、兩個例外（:166-173）、沈/白 verified:false 未驗證 + 崔 verified:true（:151-154）、victory fallback idle 語意（:155-160）、DEV 鍵 7（:154-155,181），同 §5.2 一致，無將未驗證寫成已驗證。
- **Loader 無需改動屬實**：`spriteLoader.ts:165` 通用註冊 config 全部 animations；`spriteTypes.ts:60-64` `UnitAnimState`/`UNIT_ANIM_STATES` 已含 victory；missing-key fallback 路徑存在（`spriteLoader.ts:269`、React `spriteView.tsx:169-182` victory→idle）；DEV 鍵 7 兩 renderer 已接（`BattleScene.ts:829-830`）。無 gameplay victory 觸發改動、無新 Space、無 scheduled task。
- **Regression 評估**：改動只係數據值；預期行為變化包括沈 attack 400→500ms、hit 兩格→單格（約 333→167ms）、ko 兩格→單格（500→250ms）、沈/崔 idle frameRate 2→4——全部係 spec 明文要求，唔係意外 regression；walk@6 同 blink 節奏不變，blink-checks 既有 100+ 斷言全 PASS。Security：純靜態 JSON 數據，無新輸入面、無路徑穿越（image 已改相對路徑）。

## Findings（按 severity）
### Blocker
- 無。
### Major
- 無。
### Minor（唔阻 APPROVED，建議順手跟進）
1. `game/src/assets/spriteTypes.ts:56-57` 註解仍寫 victory 係 cui_mingxuan opt-in、其他 sheet 無——#40 後三人都有，註解已過時。Risk：後人誤判 fallback 係常態路徑。Fix：下次掂呢檔時更新註解（本 Ticket 唔需要為此退回）。
2. `game/README.md:163-165` 沿用 #36 講法「沈 frame 2 係 open-eyed pose」，同 :171-172「frame 2 係 sword-draw pose」互相矛盾（前者係舊文殘留）。Risk：文件自相矛盾，影響日後 frame audit 判斷。Fix：刪改 :163-165 令佢同例外 2 講法一致。
3. `game/README.md` 唔喺 v41/v43 publish snapshot 內（兩版都缺，屬既有排除規則，唔係本 Ticket 引入）；README 更新只存在本機專案。Risk：backup/publish 唔會帶 README，AC8 文件證據靠本機檔。Fix：Tester/backup 時確認 README 有入 GitHub batch backup，否則記錄為已知缺口。
4. 俾 Tester 嘅觀察點（唔係 defect）：hit/ko 單格後播放時間縮短（見上），Stage01 人手驗證時留意受擊/陣亡停格是否仍清晰；沈/白 victory frames 未驗證，DEV 鍵 7 須肉眼確認 [14,15] 是否勝利姿勢，如明顯唔係按 spec §8 記錄並 escalate，唔好自行改 frames。

## Resolution conditions
無需退回 Developer。Minor 1–3 可喺後續 Ticket 或 backup 階段處理；Tester 按 AC7/AC8 執行人手驗證並記錄觀察結果。
## Tester 測試結果（PASS）
用戶 2026-12-31 13:59 揀方案 (a)：之後俾新白璃 victory 素材，另開 Ticket 接入，#40 照入 Done backup。Tester 原結論 PASS（v43）維持；白璃 victory frames 14/15 似 KO 嘅已知風險記錄在案，victory gameplay 接駁等新素材 Ticket，唔阻 #40 入 Done。
## Escalate／blocked 紀錄
- Designer：（未填）
- Developer：等主 agent publish：reuse 既有 Space da-tang-zhen-yao-si-chang-an-ye-xing（唔建新 Space，createdSpaceSlug 按 spec 留空）。主 agent publish 成功後必須即刻 call agile-development-board 嘅 recordPublish action（ticketId=40、targetSpaceSlug=da-tang-zhen-yao-si-chang-an-ye-xing、newVersion=新 live 版本、changedFiles 同 affectedAreas 如本交回申報、publishedBy），觸發重疊偵測，然後先派 Reviewer 鎖定新版本。
- Reviewer：（未填）
- Tester：（未填）
## Backup
Ticket 入 Done 後自動 batch backup 去 GitHub（一個 commit + 一個文件 PR，唔使人手 Approve）；PR 開好後 Ticket soft-archive 由 board 移除，紀錄保留。
