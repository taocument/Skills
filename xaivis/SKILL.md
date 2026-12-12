---
name: xaivis
description: >-
  XAIVIS (Cross-AI Visual Info System).
  Use when designing teaching slides, infographics, sketchnotes, or multi-page visual series
  with Traditional Chinese zero-typo guardrails, classroom-friendly contrast, and layout-lock consistency.
---

# XAIVIS — Cross-AI Visual Info System（跨平台視覺資訊系統）

> **設計定位**：跨 AI 平台通用（Antigravity / ChatGPT / Gemini / Claude）、可模組化擴充、專注「視覺美感」與「繁體中文零錯字」。
> **跨平台互動原則**：所有可自訂選項一律以**「編號清單（標註預設推薦）＋ 開放自訂」**呈現；若當前平台支援互動式點選元件，可轉為點選選單，否則以純文字編號對話回覆即可。

---

## 執行流程（呼叫本 Skill 時依序引導）

### 步驟 1：風格選擇（請先詢問使用者）
列出以下選項供使用者選擇（支援輸入編號、名稱或自訂）：
1. **手繪筆記風（Sketchnote）**：溫暖紙張質感、手繪麥克筆與細線插圖、箭頭與框線引導、親和力高。
2. **粉彩黑板風（Pastel Chalkboard）**：深墨綠或深炭灰霧面黑板底、高飽和粉彩筆觸、適合教室投影與重點強調。
3. **資訊插畫風（Editorial Illustration）**：雜誌編輯級現代插畫、乾淨幾何與光影層次、適合概念隱喻與封面主視覺。
4. **自訂其他風格**：由使用者直接指定畫風與色票（如：3D 黏土風、扁平向量風、日系漫畫風）。

---

### 步驟 2：圖像比例、場域字級與輸出規格（詢問使用者）
1. **圖像比例（預設 `16:9`）**：
   - `16:9`（教學簡報／教室投影）｜`9:16`（手機直式／短影音）｜`4:5`（社群圖卡）｜`1:1`（概念圖示）｜`2:3` / `3:2`（7-11 ibon 明信片）｜`3:4`（學習單／海報）｜`4:3`（傳統投影）｜**自訂比例**
2. **使用場域與字級安全標準**（選 `16:9`、`4:3` 或教學簡報時**必問**；手機閱讀可略過）：

| 選項 | 適用場域 | 主標題（粗體） | 重點標籤／卡片字（粗體） | 安全下限（禁止更小） |
| :--- | :--- | :--- | :--- | :--- |
| **1.（推薦預設）** | **一般教室**（6–10 公尺） | `44–54 pt` | `32–40 pt` | `≥ 24 pt` |
| **2.** | **大講堂／禮堂**（10 公尺以上） | `54–66 pt` | `40–48 pt` | `≥ 28–32 pt`（僅留關鍵詞） |
| **3.** | **手機／近距離閱讀** | `32–36 pt` | `22–26 pt` | `≥ 16 pt` |
| **4.** | **自訂字級** | 由使用者指定標題與標籤 `pt` | — | — |

3. **輸出格式與解析度規格**（預設 `1080p`）：

| 選項 | 規格檔位 | 適用情境 | 像素／DPI 與格式規範 |
| :--- | :--- | :--- | :--- |
| **1.（推薦預設）** | **`1080p` 高清** | 教室／大講堂簡報、社群圖卡 | `1920×1080`（16:9）／`1080×1920`（9:16）／`1080×1350`（4:5）；`PPTX`（內嵌高畫質 JPG 底圖＋向量字）或 `PNG` *(大講堂搭 `54–66 pt` 向量字最流暢)* |
| **2.** | **`4K` 超清** | 短影音推鏡裁切、近距 4K LED 牆、一圖多用母檔 | `3840×2160`（16:9）；`PNG` 或 `PPTX`（高畫質 JPG 底圖） |
| **3.** | **`7-11 ibon 4×6 明信片`** | 門市彩色雷射列印（`10×14.8 cm`） | **`300 DPI`**：直式 `1181×1748` / 橫式 `1748×1181` px（`2:3`/`3:2`）；**強制 `JPG`（RGB）**（不收 PNG/PDF），四周預留 **3–5 mm（35–60 px）安全邊界** |
| **4.** | **`A4 / A3` 印刷級** | 學習單、海報、實體教材 | **`300 DPI`**：A4 `2480×3508` / A3 `3508×4961` px；`PDF` 或 `PNG` |
| **5.** | **自訂規格** | 特殊印刷或平台尺寸 | 由使用者指定格式、像素與 DPI |

---

### 步驟 3：文案檢查與繁體中文零錯字防護

組裝提示詞前，必須檢查使用者提供的**圖內文字**：
1. **字數過多預警（超過 8–10 個中文字）**：
   - 若直接由 AI 繪製文字且超過 8–10 字，**先暫停並提醒偽文字風險**，建議改採：
     - **選項 A（精簡關鍵詞）**：濃縮為 3–8 字核心標題／關鍵詞。
     - **選項 B（無字底圖＋簡報疊字，即步驟 4 模式 A）**：產出不含文字的乾淨底圖，預留 **文字留白安全區（Safe Text Zone，30%–40% 低干擾區域）**，由簡報軟體以固定字級疊字。
2. **提示詞語言結構（英中混合）**：
   - 畫面描述、構圖、光影與排版規格**一律使用英文**；需渲染的繁體中文用雙引號 `""` 包覆並宣告 `Traditional Chinese characters (繁體中文)`。
3. **教學投影友善色票**：強制高對比、抗教室反光吃色（亮底配深墨色，或深底配高明度粉彩）。
4. **防雷負面規範（Negative Constraints）**：
   - 提示詞固定包含：`No Simplified Chinese characters, no gibberish or pseudo-characters, no blurry strokes, no watermarks, no cluttered text.`

---

### 步驟 4：連續頁版面鎖定與字體選擇（預設模式 A）

依需求提供兩種鎖定模式：

* **模式 A：母版底圖複用＋簡報原生疊字（預設推薦｜多頁零飄移）**
  * **底圖規範**：產出保留空白標題橫幅與空白標籤區的乾淨無字底圖；英文提示詞須明確宣告 `blank empty banner and empty label containers with NO text, NO letters, NO numbers inside`，避免模型自動填假字。
  * **字體選項與 AI 建議（選模式 A 時必問）**：
    * 若環境可讀取本機 Fonts 資料夾，優先列出實測可用繁中字型並標註 **AI 依風格推薦**（如：手繪風推薦 `jf open 粉圓 2.0`／`芫荽體`；資訊插畫風推薦 `台北黑體`／`微軟正黑體`），若無本機權限則提供通用安全字型（`微軟正黑體`、`思源黑體`、`Noto Sans TC`）。
    * 固定附帶選項：**`自訂字體名稱（請輸入指定字型）`**。
  * **級距與相容性**：依步驟 2 場域套用固定 `pt` 字級與座標；若使用非系統內建字型，提醒使用者於 PowerPoint 存檔時勾選「嵌入字型」或匯出 PDF。
  * **底圖畫質與檔案瘦身**：若輸出選 `4K` 或 `300 DPI` 列印，須提醒底圖採 2K/4K 生成或經 Upscale 放大，避免「疊字銳利、底圖模糊」的割裂感；`PPTX` 內嵌底圖優先採高畫質 `JPG`（85%–90%）以維持輕巧體積。
* **模式 B：固定骨架＋參考圖編修（適合單張快速成圖）**
  * 拆分為 `[FIXED_LAYOUT_TEMPLATE]` 與 `[VARIABLE_TEXT_SLOTS]` 雙區塊；從第 2 頁起須附上第 1 頁作為參考圖（Reference Image）進行局部替換。
  * *注意*：AI 像素重繪仍可能有跨頁字級或外框比例微幅飄移風險，嚴格對齊需求請選模式 A。

---

### 步驟 5：輸出格式、自我 QC 與下一步確認

1. **規格確認摘要**（風格、比例、場域字級、輸出格式與解析度、鎖定模式、選定字體與安全區）。
2. **可直接複製的繪圖提示詞**（置於純文字程式碼區塊內）。
3. **生圖詢問**：若環境支援生圖工具，**先列出提示詞後詢問「是否要立即為您生成圖片？」**，經確認後再呼叫生圖。
4. **生圖後 AI 自我 QC 規範**（呼叫生圖工具回傳後，須先主動看圖完成以下 3 項檢查才回報）：
   * **繁中／空白區乾淨度**：模式 A 確認空白橫幅與標籤框內無多餘亂碼文字；模式 B 確認繁體中文零錯字、無簡體或偽文字。
   * **跨頁版面一致性**：比對前後頁容器寬度、色票與安全區位置是否飄移；若有明顯落差，主動回報並建議重繪。
   * **教室投影可視性**：確認高對比度與空白區高度足以容納步驟 2 設定的投影大字。
5. **模式 A 多格式交付**：依同套版面座標，除產出可編輯 `PPTX` 外，亦可透過繪圖腳本（讀入無字底圖＋本機字型）直接匯出含指定像素與 `300 DPI` metadata 的獨立 `PNG` / `JPG` 完稿。
6. **一鍵微調引導**（固定附於末尾）：
   `可回覆微調：切換模式 A/B / 更換字體 / 調整投影字級 / 切換輸出格式與解析度 / 改為第 N 頁延續版 / 切換比例`

---

## 風格模板庫（Style Modules）

> **擴充說明**：新增風格時，只需在下方依相同格式增加一個 `###` 區塊即可。

### 1. 手繪筆記風（Sketchnote）
* **英文風格核心**：`Hand-drawn sketchnote visual summary on warm cream textured paper (#FAF6EE), crisp black ink fine-liner outlines (#1E293B), muted teal (#0D9488) and warm amber (#D97706) highlighter accents, clean hand-lettered icons, arrows, and structured visual containers, generous 35% clean whitespace safe zone for text, high contrast for classroom projection.`

### 2. 粉彩黑板風（Pastel Chalkboard）
* **英文風格核心**：`Matte dark slate-green chalkboard background (#1B2E26), authentic pastel chalk illustrations in bright chalk-white (#F8FAFC), soft sky-blue (#7DD3FC), warm yellow (#FDE047), and coral-pink (#FDA4AF), crisp hand-drawn chalk diagrams and underlines, high-contrast legibility under bright classroom lighting, clean 35% unobstructed dark board safe zone for text.`

### 3. 資訊插畫風（Editorial Illustration）
* **英文風格核心**：`Modern editorial magazine illustration, clean geometric shapes blended with subtle tactile grain lighting, cohesive high-contrast palette with deep navy (#0F172A), crisp off-white (#F8FAFC), and vibrant accent orange (#EA580C), strong conceptual visual metaphor, balanced composition with a dedicated 35% clean low-detail safe zone for typography.`

---

## 自我擴充規範（Extension Guide）

當使用者要求擴充本 Skill（例如新增風格、學科規範或比例）時，請遵守以下規則：
1. **保持模組獨立**：新風格直接新增於「風格模板庫」區塊，不更動核心防錯字與連續頁鎖定規則。
2. **外掛參考檔**：若日後累積大量專用版型骨架或色票，可建立同級 `references/` 資料夾存放子檔案，保持主檔精簡。
3. **維持跨平台純淨**：禁止寫入單一軟體專用的私有語法，確保整份 Markdown 仍可直接複製至任何 AI 平台使用。
4. **強制版本與雙端同步備份**：每次異動或擴充 `XAIVIS` 時，必須同步完成以下四件事：
   * 遞增語意化版號（如 `v1.1.0` → `v1.2.0` / `v1.1.1`），並於檔尾更新紀錄表載明 `YYMMDD HH:mm` 時間與異動摘要。
   * 同步更新兩處全域檔案：`C:\Users\iKodec\.gemini\config\skills\xaivis\SKILL.md` 與 `C:\Users\iKodec\.agents\skills\xaivis\SKILL.md`。
   * 將整個全域 `C:\Users\iKodec\.gemini\config\skills\` 目錄備份至 GitHub `taocument/Skills`（Public 倉庫，本機路徑 `C:\Users\iKodec\Documents\Skills`），並以「`版次 + YYMMDD HH:mm + 摘要`」作為 commit message 執行 `git push`。
   * 為該版次加上 Git Tag（`git tag vX.Y.Z`）並執行 `git push --tags`，保留可視化版號快照。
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
