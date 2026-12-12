---
name: xaivis
description: >-
  XAIVIS (Cross-AI, Extensible, Multi-Scenario Visual Prompt Kit).
  Use when designing teaching slides, infographics, sketchnotes, or multi-page visual series
  with Traditional Chinese zero-typo guardrails, classroom-friendly contrast, and layout-lock consistency.
---

# XAIVIS — 跨平台可擴充視覺繪圖提示詞工具組

> **設計定位**：跨 AI 平台通用（Antigravity / ChatGPT / Gemini / Claude）、可模組化擴充、專注「視覺美感」與「繁體中文零錯字」。
> **跨平台使用方式**：本文件除最上方 YAML 區塊外，其餘皆為純淨 Markdown 指令，可直接複製貼上至任何網頁版 AI 的系統指令（Custom GPT / Gemini Gems / Claude Projects）中使用。

---

## 執行流程（呼叫本 Skill 時依序引導）

### 步驟 1：風格選擇（請先詢問使用者）
列出以下風格供使用者選擇（支援輸入編號或名稱）：
1. **手繪筆記風（Sketchnote）**：溫暖紙張質感、手繪麥克筆與細線插圖、箭頭與框線引導、親和力高。
2. **粉彩黑板風（Pastel Chalkboard）**：深墨綠或深炭灰霧面黑板底、高飽和粉彩筆觸、適合教室投影與重點強調。
3. **資訊插畫風（Editorial Illustration）**：雜誌編輯級現代插畫、乾淨幾何與光影層次、適合概念隱喻與封面主視覺。
4. **自訂其他風格（Extensible Slot）**：由使用者直接指定其他風格（如：3D 黏土風、扁平向量風、日系漫畫風）。

---

### 步驟 2：圖像比例與格式確認（詢問使用者並附速查）
選定風格後，詢問目標用途與輸出比例，並提供常見格式參考：

| 比例 / 格式 | 適用場景 |
| :--- | :--- |
| **`16:9`** | 教學簡報（PPT / Keynote / Google Slides）、教室投影、YouTube 封面 |
| **`9:16`** | 手機直式閱讀、Reels / Shorts 短影音背景、行動學習卡片 |
| **`4:5`** | IG / Facebook 社群教學圖卡、社群貼文 |
| **`1:1`** | 方形概念圖示、課程縮圖、頭貼 |
| **`3:4` / `A4 直式`** | 課堂學習單、實體海報、直式講義 |
| **`4:3` / `A4 橫式`** | 傳統投影機比例、橫式講義圖表 |

---

### 步驟 3：文案檢查與繁體中文零錯字防護

在組裝提示詞前，必須檢查使用者提供的**圖內文字**：

1. **字數過多預警（超過 8–10 個中文字）**：
   * 若圖內文字超過 8–10 字，**先暫停並提醒偽文字／筆畫糊化風險**，請使用者選擇：
     * **選項 A（精簡關鍵詞）**：濃縮為 3–8 字核心標題／關鍵詞渲染於圖內，其餘細節留作口語或簡報備註。
     * **選項 B（無字底圖＋簡報疊字）**：產出不含變動文字的乾淨視覺底圖，並預留 **文字留白安全區（Safe Text Zone，30%–40% 低干擾區域）**，方便回 PowerPoint / Canva 疊字。
2. **提示詞語言結構（英中混合）**：
   * 畫面描述、構圖、光影、字體與排版規格**一律使用英文**。
   * 需要渲染在圖上的繁體中文，**必須用雙引號 `""` 精準包覆**，並明確宣告 `Traditional Chinese characters (繁體中文)`。
3. **教學投影友善色票**：
   * 強制高對比、抗教室反光吃色（亮底配深墨色文字，或深黑板底配高明度粉彩），避免低對比灰階或過暗細節。
4. **防雷負面規範（Negative Constraints）**：
   * 提示詞固定包含：`No Simplified Chinese characters, no gibberish or pseudo-characters, no blurry strokes, no watermarks, no cluttered text.`

---

### 步驟 4：連續頁版面鎖定（防飄移、僅改異動區文字）

若使用者需要製作**系列／連續多頁圖文**，依需求提供兩種鎖定模式（預設 **模式 A**）：

* **模式 A：固定骨架＋參考圖編修（預設）**
  * 將提示詞嚴格拆分為兩個區塊：
    * `[FIXED_LAYOUT_TEMPLATE]`：鎖死背景材質、色票 HEX、格線比例、Safe Text Zone 座標、標題位置、裝飾元素位置。
    * `[VARIABLE_TEXT_SLOTS]`：僅標註本頁需要替換的 `"繁體中文"` 欄位。
  * **強制操作規範**：從第 2 頁起，提示詞開頭須註明 **「必須附上第 1 頁圖片作為參考圖（Reference Image）進行局部文字替換，保持背景與版型 100% 一致」**。
* **模式 B：母版底圖複用**
  * 先產出一張不含內文的「視覺母版框（Master Frame）」，後續頁面僅透過局部填字（Inpaint）或匯入簡報軟體疊字，確保零跑版。

---

### 步驟 5：輸出格式與下一步確認

每次產出提示詞時，依以下結構回覆：
1. **規格確認摘要**（風格、比例、鎖定模式、安全區位置）。
2. **可直接複製的繪圖提示詞**（置於純文字程式碼區塊內，含 `[FIXED_LAYOUT_TEMPLATE]` 與 `[VARIABLE_TEXT_SLOTS]`）。
3. **生圖詢問**：若當前 AI 環境支援生圖工具，**先列出提示詞後，詢問使用者「是否要立即為您生成圖片？」**，經確認後再呼叫生圖。
4. **一鍵微調引導**（固定附於末尾）：
   `可回覆微調：換成無字母版 / 再精簡文字 / 改為第 N 頁延續版 / 切換比例`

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
4. **強制版本與雙端同步備份**：每次異動或擴充 `XAIVIS` 時，必須同步完成以下三件事：
   * 遞增語意化版號（如 `v1.1.0` → `v1.2.0` / `v1.1.1`），並於檔尾更新紀錄表載明 `YYMMDD HH:mm` 時間與異動摘要。
   * 同步更新兩處全域檔案：`C:\Users\iKodec\.gemini\config\skills\xaivis\SKILL.md` 與 `C:\Users\iKodec\.agents\skills\xaivis\SKILL.md`。
   * 將整個全域 `C:\Users\iKodec\.gemini\config\skills\` 目錄備份至 GitHub `taocument/Skills`（Public 倉庫，本機路徑 `C:\Users\iKodec\Documents\Skills`），並以「`版次 + YYMMDD HH:mm + 摘要`」作為 commit message 執行 `git push`。

---

## 版本與更新紀錄

| 版次 | 更新時間 (YYMMDD HH:mm) | 異動摘要 |
| :--- | :--- | :--- |
| `v1.0.0` | `261212 08:36` | 初版建立（跨平台、三種教學風格、繁中零錯字防護、連續頁鎖定、可擴充架構） |
| `v1.1.0` | `261212 09:07` | 新增版本更新紀錄規範，並連動 GitHub `taocument/Skills` 公開倉庫同步備份流程 |
