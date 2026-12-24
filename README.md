# 狐哇狐哇Gallery

一个只属于你的本地创作收藏馆：把生成的图片、OC 档案、提示词和配方都收进来。界面是奶油系二次元绘本风，所有内容保存在本机，不需要账号，核心功能无需联网。

Windows 桌面版，单文件 exe，双击直接打开桌面窗口（内嵌系统 Edge WebView2，不打开浏览器、没有命令行黑框）。本仓库用于发布安装包、预览图与对应源码附件。

## 下载

前往 [Releases](https://github.com/chenr5934-tech/M8-Local-Gallery/releases) 下载最新版：

- 压缩包：`HuwahuwaGallery-v1.5.0-win64.zip`（约 34.7 MB）
- 对应源码：`HuwahuwaGallery-v1.5.0-source.zip`（约 16.3 MB，GPL-3.0 对应源码，同样放在该 Release 的附件里）
- 解压后得到总文件夹 `huwahuwa_gallery\`，里面包含 `狐哇狐哇Gallery.exe`、`使用说明.txt`、`LICENSE`、`THIRD_PARTY_NOTICES.md` 和 `models\` 目录（含 `放置说明.txt`）
- 进入 `huwahuwa_gallery\` 双击 `狐哇狐哇Gallery.exe` 即可使用；首次启动会在 exe 同级目录创建空的 `data\` 文件夹
- 从 v1.2.0 起，软件内置「检测更新 / 一键更新」：右上角「背景与设置 → 版本与更新」可以检查新版本并自动下载、校验、覆盖程序文件、重启；不会改动 `data\`、`models\` 和 `.venv-tagger\`。已经是 v1.2.0 / v1.3.0 / v1.4.0 / v1.4.1 的用户直接在软件里检测更新即可升级到 v1.5.0（v1.4.1 的旧更新器会更新 exe、`使用说明.txt` 与 `models\放置说明.txt`，新版说明末尾已附 GPL 许可全文；`LICENSE` 与 `THIRD_PARTY_NOTICES.md` 随新安装包和之后的更新提供）；之前下载过 v1.0.0 的用户请手动下载 v1.5.0，把 `狐哇狐哇Gallery.exe`、`使用说明.txt`、`LICENSE`、`THIRD_PARTY_NOTICES.md` 覆盖进原来的 `huwahuwa_gallery\` 文件夹即可（保留 `data\` 与 `models\`，不要删）；之后就能在软件里一键更新。
- 后续下载的模型和 Python 环境都请放在这个 `huwahuwa_gallery\` 文件夹里面（`models\` 与 `.venv-tagger\`），不要安装到系统 Python 或其它目录
- 系统要求：Windows 10 / 11 x64，需要 Microsoft Edge WebView2 Runtime（Windows 11 已内置）

> 安装包不包含任何画作、OC、提示词、配方、API Key 或本机设置，也无需从其他地方复制任何文件。下面预览图中的画作、OC 与暂存记录均为演示用原创素材，不随安装包附带。

## 功能预览

### 首页（日间 / 夜间）
![首页日间](docs/previews/home-day.png)

![首页夜间](docs/previews/home-night.png)

### 画廊与 OC 角色
![画廊](docs/previews/gallery.png)

![OC 角色](docs/previews/characters.png)

### 生图控制台（本地 ComfyUI / NovelAI）
支持 Checkpoint 标准文生图与扩散模型文生图，可挂载 LoRA、查看降噪过程预览；本地 ComfyUI 还支持可选的双采放大（ComfyUI 原生 LatentUpscale 节点）：勾选后可调放大倍率、二采重绘幅度、二采步数与放大方式，两种工作流都可用，不依赖外部插件。生图结果单独保存在生图区，选好分级后手动推送到画廊。本地 ComfyUI 的输出会归档到 ComfyUI 的 `output\huwahuwa-gallery\YYYY-MM-DD\` 下，并按「直出 / 双采 / 超分」分文件夹。

![生图控制台](docs/previews/generate.png)

### ComfyUI 输出归档（v1.4.1）
本地 ComfyUI 的输出不再平铺在 `output` 根目录，而是统一放到 ComfyUI 的 `output\huwahuwa-gallery\YYYY-MM-DD\` 下，再按类型分「直出」「双采」「超分」：
- 直出：`直出\huwahuwa_<任务ID>`
- 双采：`双采\huwahuwa_2pass_<任务ID>`
- 超分：`超分\huwahuwa_up_<任务ID>`

ComfyUI 会自动追加 `_00001_` 这类序号；之前已经平铺在 `output` 根目录的旧文件不会被自动移动，程序自己的 `data\` 目录也不受影响。

### 元数据管理（v1.5.0）
左侧新增「元数据管理」入口（排在「混淆图」后面）：把本地放 AI 图片的文件夹当作图库扫描，读取图片里自带的生成参数（NovelAI、ComfyUI、WebUI / A1111 / Forge、SwarmUI、Fooocus、InvokeAI、Draw Things、Easy Diffusion、Midjourney，以及 NovelAI 像素隐写），按来源、模型系列、子文件夹、时间、星标筛选，支持 `pink hair, -nsfw`、`"完整标签"` 搜索语法和正 / 负向范围；可找相似图（含旋转 / 翻转，可调阈值）、相同的图（没有参数的图会借用同图参数）、同提示词分组、小番茄混淆图自动还原显示、占位规则过滤、回收站（1 天内可还原）、星标、常用筛选、拖入图片看参数并找相似图、导出带参数 PNG。搜索框可在关键词与语义之间切换，语义检索复用本机 Qwen3-Embedding-0.6B 模型，元数据向量索引单独保存。详情里每条 LoRA 都能在 CivArchive（civitaiarchive.com）一键检索并跳转到匹配模型页；全部在本机处理，不改动原图或画廊数据。

![元数据管理](docs/previews/metadata.png)

### LoRA 卡片库与 NovelAI 增强（v1.1.0）
- **LoRA 卡片库**：在生图控制台「LoRA 挂载」标题栏打开，读取 ComfyUI-Lora-Manager 插件已经整理好的 `.metadata.json`、预览图和 LoRA 配方；卡片页支持搜索、只看收藏、标签 / 触发词 / 备注 / Civitai 链接，左侧有按本地 LoRA 目录树展示的目录索引（可展开折叠、按目录筛选）；「LoRA 配方」页可套用整套配方（提示词、LoRA、底模 / 扩散模型、步数、CFG、尺寸、采样器）或只带入 LoRA，再返回生图页。没有安装 ComfyUI-Lora-Manager 时只提示在 ComfyUI 里安装启用并扫描，程序不替用户安装插件，原先生图页的简易 LoRA 搜索仍可用。
- **NovelAI 画风 / 角色参考**：NovelAI 模型下方可上传画风参考（Vibe Transfer，V3 / V4 / V4.5，最多 16 张）与角色参考（Precise Reference，仅 V4.5 Full / Curated，最多 4 张，可选角色 + 画风 / 仅画风 / 仅角色）；支持强度、保真度和参考图库管理，两类参考互斥，V5 不支持参考图。
- **NovelAI 剩余额度监控**：生图页顶部显示 Anlas 余额、V5 配额剩余百分比、快速生成次数、订阅到期与训练步数；生成结束自动刷新，读取不消耗 Anlas。

### 独立反推页与提示词推送（v1.3.0）
左侧栏新增「反推」入口：上传、拖入或 Ctrl+V 粘贴一张图片即可，图片只在本次处理中使用，**不会存入画廊**。先用本地 PixAI Tagger v1.0 输出标签，需要时再用 AI 扩写；标签和扩写结果都可复制。结果区点「推送到生图创作区」可选 **本地 ComfyUI** 或 **NovelAI**，把当前正向提示词（有扩写结果优先用扩写，否则用反推标签）带入生图控制台并切换到对应渠道，只替换正向提示词，其他草稿设置保持不变。

![独立反推页](docs/previews/tag.png)

### 图片工坊、混淆图与 APNG 动图合成（v1.4.0）
- **图片工坊**：左侧「图片工坊」内置五个即用图片小工具：分段裁剪、分段遮挡、宫格拼图、贴纸遮挡与文字画笔。贴纸遮挡内置 7 张贴纸（含默认贴纸），也支持导入贴纸图片取色抠图后存入贴纸库；全部在浏览器本地处理，不上传、不改动原图或画廊，结果下载为 PNG。
- **混淆图**：左侧「混淆图」内置两个标签页：**小番茄**（混淆 / 解混淆，无密钥无参数，沿 Gilbert 曲线循环移位）与 **APNG 动图合成**（首图定尺寸与第一帧，后续帧自动缩放；可调每帧停留 1 到 10 秒、缩放方式、输出尺寸和循环次数，合成并保存 PNG 动图）。全程在本机完成。

![图片工坊 · 贴纸遮挡](docs/previews/workshop.png)

![混淆图 · 小番茄](docs/previews/obfuscate.png)

![APNG 动图合成](docs/previews/apng.png)

### 生图暂存（原图区 / 超分结果区）
生图暂存和画廊分开，分成原图区与超分结果区，各自支持待决定 / 已推送 / 全部筛选；未推送的图不会进入画廊、搜索或收藏。

![生图暂存](docs/previews/staging.png)

### 超分放大（独立页面）
从生图暂存选图（优先展示刚生成的图片），作为独立的超分任务运行，默认放大 1.5 倍；完成后可在结果模式 / 对比模式之间切换，拖动分割线对比源图与超分结果，结果进入生图暂存的超分结果区。

![超分放大对比模式](docs/previews/upscale.png)

![超分设置与图源选择](docs/previews/upscale-settings.png)

### 可选 AI 组件下载引导与三项状态
语义搜索与 PixAI 本地反推为可选组件，不随安装包附带。首次进入时如果缺少组件会自动弹窗提示下载，优先提供 ModelScope / hf-mirror 国内镜像与放置路径；「AI 设置」顶部的「本地可选组件状态（三项）」也会分别列出语义搜索模型、PixAI Tagger 模型和 Python 推理环境的状态，并可点「下载可选模型」重新打开弹窗。下载和安装的东西都请放在 `huwahuwa_gallery\` 目录里，不要安装到系统或其它目录。

![下载可选 AI 组件](docs/previews/optional-models.png)

![AI 设置中的三项组件状态](docs/previews/ai-settings.png)

### 版本与更新（v1.2.0）
在右上角「背景与设置 → 版本与更新」里可以查看当前版本、检测 GitHub Releases 最新正式版并一键更新。更新会先下载并校验 SHA256，然后自动关闭软件、替换程序文件和 `使用说明.txt`、重新打开新版本；只动程序文件，不会碰 `data\`、`models\` 和 `.venv-tagger\`。新版本启动失败会自动恢复旧版；直连 GitHub 失败时可在「网络与代理（可选）」里填写本地代理，API 限流时会自动改用 Releases 网页读取更新信息。

![版本与更新](docs/previews/update.png)

## 主要功能

- **画廊**：瀑布流画作卡片、内容分级（健全 / PG-13 / R18 / R18G）、收藏、OC / 标签 / 自定义目录筛选、卡片大小调节；配方并入画廊顶部切换。
- **OC 角色档案**：配色、萌点、标签与多个提示词版本（各有特征词和预览图），可关联画作。
- **提示词与配方**：提示词小纸条、配方参数记录、一键复制；支持导入带元数据的配方（C站生成数据 JSON、A1111 文本、带元数据的 PNG / JPG）。
- **生图控制台**：本地 ComfyUI 与 NovelAI 接口，后台任务、降噪预览、配方套用与 LoRA 挂载；本地 ComfyUI 支持可选的双采放大（原生 LatentUpscale 节点，不依赖外部插件）；支持 LoRA 卡片库（含目录索引与配方套用）。
- **NovelAI 增强**：画风参考 / 角色参考（Precise Reference）与剩余额度监控。
- **生图暂存与超分放大**：生图与画廊隔离，原图区 / 超分结果区双区管理；独立超分页与结果 / 对比模式。
- **ComfyUI 输出归档**：本地 ComfyUI 输出按日期与「直出 / 双采 / 超分」分类存到 `output\huwahuwa-gallery\` 子文件夹。
- **元数据管理**：本地图片文件夹扫描与生成参数读取（NovelAI / ComfyUI / WebUI / 其它 AI / 隐写参数），提示词搜索、模型系列 / NAI 生成方式 / 文件夹 / 时间 / 星标筛选，相似图、相同的图借参数、同提示词、小番茄混淆图还原、占位图过滤、回收站、常用筛选、拖入识别、带参数 PNG 导出；LoRA 在 CivArchive 一键检索与跳转；语义检索复用本机 Qwen3-Embedding-0.6B。
- **图片工坊**：分段裁剪、分段遮挡、宫格拼图、贴纸遮挡（7 张内置贴纸 + 导入抠图）、文字与画笔；在浏览器本地处理，不上传、不改动原图或画廊。
- **混淆图与 APNG 动图合成**：小番茄混淆 / 解混淆（与原版算法逐字节互通）；APNG 动图合成（首图定尺寸，后续帧自动缩放，可调停留时间 / 缩放方式 / 输出尺寸 / 循环次数）。
- **版本与更新**：设置页内置检测更新、一键更新、SHA256 校验、自动重启与失败回滚；个人数据与模型不会被覆盖。
- **站外画廊**：Danbooru / Gelbooru / 法典图鉴 / 原典AI图鉴。
- **AI 反推与扩写**：本地 PixAI Tagger v1.0 反推打标；任意 OpenAI 兼容 LLM 扩写与一键起名；独立「反推」页即用即走、不存入画廊，可把正向提示词一键推送到本地 ComfyUI 或 NovelAI。
- **语义互补搜索**：本地 Qwen3-Embedding-0.6B 按意思补充搜索画作、OC、提示词和配方；元数据管理也支持用同一个模型按意思找图。
- **个性化**：日间 / 夜间主题、预设与自定义背景、侧栏 13 个入口自定义排序、移动端底部导航。
- **数据都在本机**：画作、OC、提示词、配方、API Key 与设置只保存在 exe 同级的 `data\` 文件夹，可整体复制用于备份或迁移。

## 可选 AI 组件（不随安装包附带）

以下组件体积较大，安装包不包含；程序会自动在 `huwahuwa_gallery\` 目录内查找。缺少时只影响对应的 AI 功能，其余功能照常使用。后续下载的模型和 Python 环境请统一放在 `huwahuwa_gallery\` 文件夹里，不要安装到系统 Python 或其它目录；首次进入时的弹窗和「AI 设置」里的「下载可选模型」都提供同样的下载地址与放置路径。

| 组件 | 用途 | 大小 | 国内镜像 | 放置位置（在 `huwahuwa_gallery\` 内） |
| --- | --- | --- | --- | --- |
| 语义搜索模型 Qwen3-Embedding-0.6B | 按意思搜索画作、OC、提示词和配方 | 约 1.2GB | [ModelScope](https://modelscope.cn/models/Qwen/Qwen3-Embedding-0.6B) / [hf-mirror](https://hf-mirror.com/Qwen/Qwen3-Embedding-0.6B) | `models\embedding\Qwen3-Embedding-0.6B\` |
| PixAI Tagger v1.0 | 画作详情与独立「反推」页的本地 AI 反推打标 | 约 1.9GB | [ModelScope](https://modelscope.cn/models/pixai-labs/pixai-tagger-v1.0) / [hf-mirror](https://hf-mirror.com/pixai-labs/pixai-tagger-v1.0) | `models\pixai\pixai-labs_pixai-tagger-v1.0\` |
| Python 推理环境 | 以上两项共用：Python 3.12 + CUDA 版 PyTorch，再安装 `transformers==4.57.6`、`timm` | - | pip 可优先使用 [清华镜像](https://pypi.tuna.tsinghua.edu.cn/simple) | `.venv-tagger\` |

模型目录需要保留仓库中的全部文件（语义模型至少包含 `config.json`、`model.safetensors`、`tokenizer.json` 等；PixAI Tagger 至少包含 `config.json`、`model.safetensors`、`tagger_pipeline.py` 等）。放好后在弹窗里点「重新检测」即可识别，无需重装。

## 使用说明与注意事项

- 详细操作见压缩包内的 `使用说明.txt`。
- 更新版本：打开「背景与设置 → 版本与更新」→「检测更新」→「一键更新」。更新只替换程序文件和说明文档，不会删除 `data\` 里的画作与设置，也不会覆盖 `models\` 与 `.venv-tagger\`；更新失败会自动恢复旧版本。
- 生图控制台需要本机已启动 ComfyUI（默认 `http://127.0.0.1:8188`）或填写 NovelAI API Key；超分放大使用 ComfyUI 的 `models/upscale_models` 放大模型。
- API Key 只保存在本机数据目录，不会回显到页面，也不会写入日志。
- exe 没有代码签名，如果 Windows 弹出 SmartScreen 提示，点「更多信息」→「仍要运行」。
- 本仓库发布安装包、预览资料与 Release 附件中的对应源码。程序按 GPL-3.0 分发，对应源码以 `HuwahuwaGallery-v1.5.0-source.zip` 形式附在 Release 中；`LICENSE` 与 `THIRD_PARTY_NOTICES.md` 也随安装包附带。

## 素材与许可

- 贴纸：11 枚 OpenMoji 贴纸（CC BY-SA 4.0），另有 1 张内置默认贴纸。
- 字体：ZCOOL KuaiLe 与 Fredoka，SIL Open Font License 1.1，自托管打包，离线可用。
- 图标：Phosphor Icons，MIT。
- 预览插画：使用图像生成工具为界面预览新生成的演示素材，不随安装包附带。
- 许可：本项目按 GPL-3.0 分发；元数据管理的部分功能与规则移植 / 改编自 Kokomi-AI-Image-Finder（https://github.com/kokomichanchan/Kokomi-AI-Image-Finder ，Copyright kokomichanchan，GPL-3.0），未复制其图标或图片素材。
- 你上传的图片、OC、提示词与配方：版权归你所有，只保存在本机数据目录。
