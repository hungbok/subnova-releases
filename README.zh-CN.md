<p align="center"><img src="https://raw.githubusercontent.com/hungbok/subnova-releases/main/icon.png" width="96" alt="SubNova"></p>

<h1 align="center">SubNova</h1>

<p align="center">
  <a href="README.md">한국어</a> · <a href="README.md#english">English</a> · <a href="README.ja.md">日本語</a> · <b>简体中文</b> · <a href="README.zh-TW.md">繁體中文</a>
</p>

<p align="center"><a href="https://github.com/hungbok/subnova-releases/releases/latest"><b>⬇ 下载最新版本</b></a></p>

---

**SubNova** 是一款专注于直观编辑 ASS 字幕的现代 Windows 字幕编辑器。
可以直接在视频上用鼠标编辑位置、旋转、裁剪和绘图，并以与实际播放器完全相同的画面 (libass) 查看结果。

## 主要功能
- **与实际一致的预览** — 使用 mpv 等播放器所用的 libass 渲染字幕，并可按中文名称查找已安装的字体
- **视频上的可视化编辑** — 位置、移动、旋转、缩放、裁剪、绘图（含填充颜色），以及用参考网格贴合视频中平面的**平面透视工具**
- **快速标签工具** — 字体、颜色和不透明度、边框/阴影/模糊、旋转/倾斜、淡入淡出、对齐，点几下即可完成
- **自由的面板布局** — 视频、字幕列表、字幕设置、字幕内容、时间轴、标签、平移时间面板可放在任意位置；可保存和加载布局，窗口大小、位置和面板大小在下次启动时保持不变
- **翻译** — 使用翻译服务和 AI（DeepL、Google、Azure、Papago、OpenAI、Claude、Gemini，以及无需密钥的免费服务）自动翻译，或逐行复制到任意翻译工具再把结果粘贴回来；可替换原文，或在原文下方添加译文行
- **日语语音生成字幕** — 在本机识别视频中的日语对白（音频不会发送到外部），生成与声音同步的字幕。可逐行试听并修改，然后作为新文档打开、替换现有对白、只添加到没有字幕的地方，或只把现有日语字幕的时间对齐到语音
- **时间轴** — 自动显示音频波形，可调整块高度，拖动即可修改时间，实时平移时间面板
- **字幕与视频自动关联** — 自动加载同名视频（`name.zh.ass` → `name.mkv`）或以前一起使用过的视频
- **几乎支持所有视频和音频** — 内置 ffmpeg。AVI、TS、WMV、FLV 以及 AC3/DTS 音频等播放器无法打开的文件会自动转换以供播放，数小时的视频也能快速显示波形
- **载入视频内嵌字幕** — 先打开视频时自动载入其中的字幕，有多条时可以选择
- **自动优化可读性** — 均匀整理过长或换行过多的字幕，并按长度分配时间拆分过长字幕
- **多种格式** — 打开、保存、批量转换 ASS/SSA、SRT、WebVTT、SAMI、TTML、SBV、MicroDVD、SCC、EBU STL、JSON/CSV 等；蓝光/DVD 图像字幕可通过文字识别 (OCR) 导入（支持日语注音假名和竖排）
- **图像字幕 AI 识别** — 除内置 OCR 外，还可用 AI 识别蓝光/DVD 图像字幕：无需显卡的轻量网络，或本地语言模型，并会推荐适合本机配置的模型。模型在首次使用时下载，识别全部在本机完成
- **从 URL 打开视频** — 获取视频文件或流链接、视频网站地址中的视频，像本地文件一样使用（包括波形和日语语音生成字幕）
- **同步工具** — 平移时间、帧率转换、速度变更、两点同步、以其他字幕为基准同步
- 深色/浅色主题、多窗口、自动更新、文件关联，支持한국어、English、日本語、简体中文、繁體中文

## 安装
1. 从 [Releases](https://github.com/hungbok/subnova-releases/releases/latest) 下载 `SubNova-Setup-<版本>.exe` 并运行
2. 程序为所有用户安装，因此会出现一次管理员确认 (UAC)
   - 如果出现 Windows SmartScreen 警告，请选择“更多信息”→“仍要运行”

## 更新
SubNova 会自动检查并下载新版本。点击“重启并更新”，或在退出程序时自动安装。也可以通过“帮助 → 检查更新”手动检查。

---

<p align="center">开发者：HungBok</p>
