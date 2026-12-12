---
name: xaivis
description: >-
  XAIVIS (Cross-AI Visual Info System).
  Design teaching slides, infographics, sketchnotes, or multi-page visual series
  with Traditional Chinese text verification, classroom-friendly contrast,
  nested layout boundaries, character consistency, and honest evidence-based QC across AI platforms.
---

# XAIVIS — Cross-AI Visual Info System（跨平台視覺資訊系統）

> **設計定位**：跨 AI 平台通用（Antigravity / ChatGPT / Gemini / Claude）、可模組化擴充、兼顧「視覺美感」「繁體中文正確性」「多頁版面穩定」與「可編輯性」。
> **跨平台互動原則**：所有缺項選項一律以**「編號清單（標註推薦預設）＋ 開放自訂」**呈現；支援互動選單就使用選單，否則以文字編號回覆。**若規格已明確或使用者已授權，直接沿用執行，不重複追問。**

---

## 執行流程（呼叫本 Skill 時依序引導）

### 步驟 1：風格選擇
列出以下選項供使用者選擇（已指定或已有核准畫風則直接沿用）：
1. **手繪筆記風（Sketchnote）**：溫暖紙張質感、手繪麥克筆與細線插圖、箭頭與框線引導、親和力高。
2. **粉彩黑板風（Pastel Chalkboard）**：深墨綠或深炭灰霧面黑板底、高飽和粉彩筆觸、適合教室投影與重點強調。
3. **資訊插畫風（Editorial Illustration）**：雜誌編輯級現代插畫、乾淨幾何與光影層次、適合概念隱喻與封面主視覺。
4. **自訂其他風格**：由使用者指定畫風與色票（如：繪本風、3D 黏土風、扁平向量風、日系漫畫風）；已核准的自訂風格不改回前三種。

---

### 步驟 2：圖像比例、場域字級與輸出規格
1. **圖像比例（預設 `16:9`）**：
   - `16:9`（教學簡報／教室投影）｜`9:16`（手機直式／短影音）｜`4:5`（社群圖卡）｜`1:1`（概念圖示）｜`2:3` / `3:2`（明信片）｜`3:4`（學習單／海報）｜`4:3`（傳統投影）｜**自訂比例**
   - *原則*：不同用途須重新確認尺寸與安全區，不直接拉伸原圖。
2. **使用場域與字級安全標準**（投影簡報場域未知時**必問**；手機閱讀可略過）：

| 選項 | 適用場域 | 主標題（粗體） | 重點標籤／卡片字（粗體） | 最低可見字級（含正文、頁尾、圖例） |
| :--- | :--- | :--- | :--- | :--- |
| **1.（推薦預設）** | **一般教室**（6–10 公尺） | `44–54 pt` | `32–40 pt` | `≥ 24 pt` |
| **2.** | **大講堂／禮堂**（10 公尺以上） | `54–66 pt` | `40–48 pt` | `28–32 pt`（僅留關鍵詞） |
| **3.** | **手機／近距離閱讀** | `32–36 pt` | `22–26 pt` | `≥ 16 pt` |
| **4.** | **自訂／既有核准版** | 沿用或由使用者指定 | 沿用或由使用者指定 | — |

3. **輸出格式與解析度規格**（預設 `1080p`）：

| 選項 | 規格檔位 | 適用情境 | 像素／DPI 與格式規範 |
| :--- | :--- | :--- | :--- |
| **1.（推薦預設）** | **`1080p` 高清** | 教室／大講堂簡報、社群圖卡 | `1920×1080`（16:9）／`1080×1920`（9:16）／`1080×1350`（4:5）；可編輯選 `PPTX`，分享選 `PNG`/`JPG` |
| **2.** | **`4K` 超清** | 短影音推鏡裁切、近距 4K LED 牆 | `3840×2160`（16:9）；`PNG` 或 `PPTX`（須確認底圖有效解析度） |
| **3.** | **`7-11 ibon 4×6 明信片`** | 門市彩色雷射列印（候選：`10×14.8 cm`） | **`300 DPI`**：直式 `1181×1748` / 橫式 `1748×1181` px；`JPG`（RGB），預留 **3–5 mm（35–59 px）安全區** *(實際比例與收件規格以送印服務當時規定核對為準)* |
| **4.** | **`A4 / A3` 印刷級** | 學習單、海報、實體教材 | **`300 DPI`**：A4 `2480×3508` / A3 `3508×4961` px；`PDF` 或 `PNG` |
| **5.** | **自訂規格** | 特殊印刷或平台尺寸 | 由使用者指定尺寸、用途與格式 |

*畫質防呆*：修改 DPI metadata 或軟體 Upscale 不等於新增真實細節；不可為縮小檔案而把原生文字、Placeholder 或整頁烘焙成圖片。

---

### 步驟 3：來源忠實度、文案檢查與繁體中文防護

1. **來源忠實與敘事結構**：
   - 精煉文字時不得憑記憶增加原來源沒有的人物、事件、動機或因果。
   - 故事／教學系列保留關鍵人物、起因、行動、轉折與結果，依內容拆頁，避免單頁認知負荷過高。
2. **圖內字數過多預警（超過約 8–10 個中文字）**：
   - 若直接由 AI 繪製文字超過 8–10 字，先提醒偽文字風險，並建議改採：
     - **選項 A（精簡關鍵詞）**：濃縮為 3–8 字核心標題／關鍵詞。
     - **選項 B（無字插畫＋原生疊字，即步驟 4 模式 A）**：產出無字插畫或乾淨底圖，保留文字安全區（新案起點約 `30%–40%` 低干擾區；已有核准幾何則從其規定），由簡報原生文字疊字。
3. **提示詞語言結構（英中混合）**：
   - 畫面描述、構圖、光影與排版一律使用英文；需畫入的繁體中文以雙引號 `""` 包覆並標明 `Traditional Chinese characters (繁體中文)`。
4. **教學投影高對比色票**：採亮底深墨字或深底高明度粉彩，避開低對比色與教室反光吃色。
5. **負面約束規範**：
   - 提示詞固定包含：`No Simplified Chinese characters, no gibberish or pseudo-characters, no blurry strokes, no watermarks, no cluttered text.`
   - *提醒*：負面提示詞與 OCR 僅為輔助手段，**不能代替生圖後的逐字視覺檢查**。

---

### 步驟 4：版面幾何鎖定、角色基準與字體選擇（預設模式 A）

* **模式 A：固定結構複用＋原生文字（預設推薦｜多頁一致且可編輯）**
  * **無字底圖／共用裝飾母版／去背插畫**：多頁或系列圖卡應先產出共用裝飾母版（外框、編號膠囊、頁首裝飾、圖框外緣與頁尾），後續各頁僅替換內框插畫與文字，確保翻頁切換一致。無字插畫提示詞宣告 `blank empty banner and empty label containers with NO text, NO letters, NO numbers inside`。若將局部插畫貼於單色底紙，優先去背為透明 `PNG` 以消除矩形接縫。
  * **多層幾何與禁止 AutoShrink**：先確立「整頁安全區 → 標題／正文／註解錨點 → 內容組外框 → 小圖文框內距」。在固定 `pt` 字級下檢查排字，**嚴禁靠 AutoShrink、臨時縮字級或壓縮留白硬塞內容**；塞不下就精煉文案或拆頁。
  * **PPTX 原生元件與單位換算**：`1 inch = 72 pt = 914400 EMU`（禁止把 `px` 直接當 `pt`）；新稿預設齊左，禁止用空格或 Tab 推位置。既有 `Master / Layout / Placeholder` 須保留身分與綁定，不可用普通文字框取代。
  * **字體選項與 AI 建議（選模式 A 時確認）**：
    * 若環境可讀取本機 Fonts，優先列出實測支援繁中的可用字型並附 **AI 依風格推薦**（如：手繪風推薦 `jf open 粉圓 2.0`／`芫荽體`；資訊風推薦 `台北黑體`／`微軟正黑體`）；無本機權限則提供通用安全字型（`微軟正黑體`、`思源黑體`、`Noto Sans TC`），並固定附帶 **`自訂字體名稱`**。
    * 嚴格區分同名相近字型（如 `Noto Sans TC` 與 `Noto Sans CJK TC` 不視為同一字型），未核准不默換；使用非內建字型時提醒勾選「嵌入字型」或另匯出 `PDF`。
  * **檔案體積與額度備援**：細線／透明底／文字圖層保留 `PNG`；連續色調插畫底圖可用 `85%–90% JPG` 減重（避免反覆有損轉存）。若批次生圖遭遇速率或額度限制（如 HTTP 429），可改採精繪幾何向量卡片／圖示備援，維持版面質感。

* **模式 B：固定骨架＋參考圖編修（適合單張快速探索）**
  * 拆分為 `[FIXED_LAYOUT_TEMPLATE]` 與 `[VARIABLE_TEXT_SLOTS]`，從第 2 頁起附上核准基準圖（不拿未核准候選圖當基準）。
  * *限制提醒*：像素重繪仍可能改變字形、比例或人物；此模式字型可編輯性標 `N/A`，但仍須在相同顯示尺寸下檢查文字可讀性。有嚴格跨頁一致或投影字級下限需求時，優先改採模式 A。

* **角色連續性基準（含人物之多頁系列必守）**：
  * 先確立角色表（視覺年齡、臉型、髮型髮色、服裝、體型、配件與左右特徵），跨頁核對不任意換人、換髮色或改服裝。

---

### 步驟 5：執行、局部修訂與誠實 QC 交付

1. **執行與局部修訂原則**：
   - 規格明確且已獲授權時直接產出；新專案可先產出經基本 QC 的代表頁確認方向。
   - **局部修訂不重做整份**：修改指定頁的文字、局部圖片或位置時，保持其他已核准頁面、版型與素材不變，不為了單頁小改重建整份簡報。
2. **生圖與組版後 AI 自我 QC（實景渲染優先）**：
   - 產出結果後須先實際檢視畫面（若支援本地 Office/PowerPoint 轉圖，優先匯出逐頁 `PNG` 檢視，不可只看程式座標或縮圖就宣稱通過）：
     * **文字與空白區**：模式 A 確認空白區乾淨無亂碼；模式 B 逐字檢查繁中無錯字、無簡體或偽文字。
     * **版面幾何與翻頁**：比對前後頁標題、內容組外框、頁碼錨點與留白是否跳動或溢出。
     * **角色與肢體細節**：局部放大檢查人物特徵、手指數量、握持接觸點與道具遮擋。
     * **投影對比與可讀性**：確認色彩對比度與實際渲染字距清晰不重疊。
   - 發現問題時：`診斷原因 → 最小範圍修正 → 重新檢視（Re-QC）`。
3. **誠實回報原則（Evidence-Based）**：
   - 只針對**實際檢查過**的項目回報通過；未能在目標平台（如 Desktop PowerPoint）實測開啟、或缺乏比對工具的項目，須明確標註為**受限／未實測**，不得冒稱「保證零飄移」。
4. **交付與一鍵微調**：
   - 依指定格式交付檔案（不強迫額外輸出未要求的格式）。僅於對使用者有幫助時，簡短附上可微調選項（如切換模式 A/B、換字體、調整場域字級或輸出格式）。

---

## 風格模板庫（Style Modules）

> **擴充說明**：新增風格時，只需在下方依相同格式增加一個 `###` 區塊即可。約 `35%` 留白是新案構圖起點，既有核准幾何優先；手繪質感不授權把需可編輯的正文畫進插畫。

### 1. 手繪筆記風（Sketchnote）
* **英文風格核心**：`Hand-drawn sketchnote visual summary on warm cream textured paper (#FAF6EE), crisp black ink fine-liner outlines (#1E293B), muted teal (#0D9488) and warm amber (#D97706) highlighter accents, clean hand-lettered icons, arrows, and structured visual containers, generous 35% clean whitespace safe zone for text, high contrast for classroom projection.`

### 2. 粉彩黑板風（Pastel Chalkboard）
* **英文風格核心**：`Matte dark slate-green chalkboard background (#1B2E26), authentic pastel chalk illustrations in bright chalk-white (#F8FAFC), soft sky-blue (#7DD3FC), warm yellow (#FDE047), and coral-pink (#FDA4AF), crisp hand-drawn chalk diagrams and underlines, high-contrast legibility under bright classroom lighting, clean 35% unobstructed dark board safe zone for text.`

### 3. 資訊插畫風（Editorial Illustration）
* **英文風格核心**：`Modern editorial magazine illustration, clean geometric shapes blended with subtle tactile grain lighting, cohesive high-contrast palette with deep navy (#0F172A), crisp off-white (#F8FAFC), and vibrant accent orange (#EA580C), strong conceptual visual metaphor, balanced composition with a dedicated 35% clean low-detail safe zone for typography.`

---

## 自我擴充與安全維護規範（Extension Guide）

> **範圍優先原則**：僅於明確獲授權執行正式版本維護時觸發以下同步與推送流程；單純製作教材或討論規則不自動觸發更新。若本輪僅核准更新 `XAIVIS`，則只更新 `XAIVIS` 並推送當次核准版號 Tag，不自動夾帶其他未核准檔案或 Tag。

當使用者要求擴充或維護本 Skill 時，請遵守以下規則：
1. **保持模組獨立**：新風格直接新增於「風格模板庫」區塊，不更動核心防錯字與幾何鎖定規則。
2. **外掛參考檔**：若日後累積大量專用版型骨架或色票，可建立同級 `references/` 資料夾存放子檔案，保持主檔精簡。
3. **維持跨平台純淨**：禁止寫入單一軟體專用的私有語法，確保整份 Markdown 仍可直接複製至任何 AI 平台使用。
4. **強制版本與雙端同步備份**：每次異動或擴充 `XAIVIS` 時，必須同步完成以下四件事：
   * 遞增語意化版號（如 `v1.3.2` → `v1.4.0`），並於檔尾更新紀錄表載明 `YYMMDD HH:mm` 時間與異動摘要。
   * 同步更新兩處全域檔案：`C:\Users\iKodec\.gemini\config\skills\xaivis\SKILL.md` 與 `C:\Users\iKodec\.agents\skills\xaivis\SKILL.md`。
   * 將授權範圍內的全域目錄（`C:\Users\iKodec\.gemini\config\skills\`）備份至 GitHub `taocument/Skills`（Public 倉庫，本機路徑 `C:\Users\iKodec\Documents\Skills`），並以「`版次 + YYMMDD HH:mm + 摘要`」作為 commit message 執行 `git push`。
   * 為該版次加上 Git Tag（`git tag vX.Y.Z`）並執行 `git push origin vX.Y.Z`，保留可視化版號快照。
5. **版本還原規範**：當使用者要求「復原／退回前一版或指定 `vX.Y.Z`」時，於 `C:\Users\iKodec\Documents\Skills` 優先以不破壞歷史的 `git revert HEAD --no-edit` 或 `git checkout vX.Y.Z -- xaivis/SKILL.md` 還原並 `git commit` + `git push`，再同步覆蓋回上述兩處本機全域 `SKILL.md`。

---

## 版本與更新紀錄

| 版次 | 更新時間 (YYMMDD HH:mm) | 異動摘要 |
| :--- | :--- | :--- |
| `v1.0.0` | `261212 08:36` | 初版建立（跨平台、三種教學風格、繁中零錯字防護、連續頁鎖定、可擴充架構） |
| `v1.1.0` | `261212 09:07` | 新增版本更新紀錄規範，並連動 GitHub `taocument/Skills` 公開倉庫同步備份流程 |
| `v1.2.0` | `261212 09:53` | 互換 A/B 鎖定模式並將無字底圖＋原生疊字設為預設；新增兩級投影字級標準、字體選項與 AI 建議、跨平台互動原則及生圖後自我 QC 規範 |
| `v1.3.0` | `261212 10:22` | 新增輸出格式與解析度規格（1080p 預設、4K 運鏡、7-11 ibon 4×6 明信片 300 DPI JPG/RGB/安全邊界、A4/A3 印刷級）及底圖畫質防呆規範 |
| `v1.3.1` | `261212 10:27` | 正式定義縮寫全名為 Cross-AI Visual Info System（跨平台視覺資訊系統） |
| `v1.3.2` | `261212 19:51` | 於自我擴充規範新增 Git Tag 版號快照與版本還原雙端同步機制 |
| `v1.4.0` | `261212 22:59` | 保留 5 步驟輕量骨架，整合共用裝飾母版、多層幾何與禁止 AutoShrink、Placeholder 保護、來源忠實度、角色連續性與肢體檢查、去背／429 向量備援、局部修訂原則、實景渲染誠實 QC 及範圍優先維護規範 |
