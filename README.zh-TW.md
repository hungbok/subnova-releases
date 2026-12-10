<p align="center"><img src="https://raw.githubusercontent.com/hungbok/subnova-releases/main/icon.png" width="96" alt="SubNova"></p>

<h1 align="center">SubNova</h1>

<p align="center">
  <a href="README.md">한국어</a> · <a href="README.md#english">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-CN.md">简体中文</a> · <b>繁體中文</b>
</p>

<p align="center"><a href="https://github.com/hungbok/subnova-releases/releases/latest"><b>⬇ 下載最新版本</b></a></p>

---

**SubNova** 是一款專注於直覺編輯 ASS 字幕的現代 Windows 字幕編輯器。
可以直接在影片上用滑鼠編輯位置、旋轉、裁切和繪圖，並以和實際播放器完全相同的畫面 (libass) 檢視結果。

## 主要功能
- **與實際一致的預覽** — 使用 mpv 等播放器所用的 libass 繪製字幕，並可依中文名稱尋找已安裝的字型
- **影片上的視覺化編輯** — 位置、移動、旋轉、縮放、裁切、繪圖（含填色），以及用參考格線貼合影片中平面的**平面透視工具**
- **快速標籤工具** — 字型、顏色和不透明度、外框/陰影/模糊、旋轉/傾斜、淡入淡出、對齊，按幾下即可完成
- **自由的面板配置** — 影片、字幕清單、字幕設定、字幕內容、時間軸、標籤、平移時間面板可放在任意位置；可儲存和載入版面，視窗大小、位置和面板大小在下次啟動時保持不變
- **翻譯** — 使用翻譯服務和 AI（DeepL、Google、Azure、Papago、OpenAI、Claude、Gemini，以及無需金鑰的免費服務）自動翻譯，或逐行複製到任意翻譯工具再將結果貼回；可取代原文，或在原文下方新增譯文行
- **日語語音產生字幕** — 在本機辨識影片中的日語對白（音訊不會傳送到外部），產生與聲音同步的字幕。可逐行試聽並修改，再作為新文件開啟、取代現有對白、只加到沒有字幕的地方，或只把現有日語字幕的時間對齊到語音
- **時間軸** — 自動顯示音訊波形，可調整區塊高度，拖曳即可修改時間，即時平移時間面板
- **字幕與影片自動關聯** — 自動載入同名影片（`name.zh.ass` → `name.mkv`）或先前一起使用過的影片
- **幾乎支援所有影片和音訊** — 內建 ffmpeg。AVI、TS、WMV、FLV 以及 AC3/DTS 音訊等播放器無法開啟的檔案會自動轉換以供播放，數小時的影片也能快速顯示波形
- **載入影片內嵌字幕** — 先開啟影片時自動載入其中的字幕，有多條時可以選擇
- **自動最佳化可讀性** — 均勻整理過長或換行過多的字幕，並依長度分配時間拆分過長字幕
- **多種格式** — 開啟、儲存、批次轉換 ASS/SSA、SRT、WebVTT、SAMI、TTML、SBV、MicroDVD、SCC、EBU STL、JSON/CSV 等；藍光/DVD 圖像字幕可透過文字辨識 (OCR) 匯入（支援日語注音假名與直書）
- **圖像字幕 AI 辨識** — 除內建 OCR 外，還可用 AI 辨識藍光/DVD 圖像字幕：不需顯示卡的輕量網路，或本機語言模型，並會建議適合本機規格的模型。模型在首次使用時下載，辨識全部在本機完成
- **從 URL 開啟影片** — 取得影片檔或串流連結、影片網站網址中的影片，像本機檔案一樣使用（包括波形和日語語音產生字幕）
- **同步工具** — 平移時間、影格速率轉換、速度變更、兩點同步、以其他字幕為基準同步
- 深色/淺色佈景主題、多視窗、自動更新、檔案關聯，支援한국어、English、日本語、简体中文、繁體中文

## 安裝
1. 從 [Releases](https://github.com/hungbok/subnova-releases/releases/latest) 下載 `SubNova-Setup-<版本>.exe` 並執行
2. 程式會為所有使用者安裝，因此會出現一次系統管理員確認 (UAC)
   - 如果出現 Windows SmartScreen 警告，請選擇「其他資訊」→「仍要執行」

## 更新
SubNova 會自動檢查並下載新版本。按「重新啟動並更新」，或在結束程式時自動安裝。也可以從「說明 → 檢查更新」手動檢查。

---

<p align="center">開發者：HungBok</p>
