# 狐哇狐哇Gallery

一个只属于你的本地创作收藏馆：把生成的图片、OC 档案、提示词和配方都收进来。界面是奶油系二次元绘本风，所有内容保存在本机，不需要账号，也无需联网。

Windows 桌面版，单文件 exe，双击直接打开桌面窗口（内嵌系统 Edge WebView2，不打开浏览器、没有命令行黑框）。本仓库用于发布安装包与预览图。

## 下载

前往 [Releases](https://github.com/chenr5934-tech/M8-Local-Gallery/releases) 下载最新版：

- 压缩包：`HuwahuwaGallery-v1.0.0-win64.zip`（约 33 MB）
- 解压后得到总文件夹 `huwahuwa_gallery\`，里面包含 `狐哇狐哇Gallery.exe`、`使用说明.txt` 和 `models\` 目录（含 `放置说明.txt`）
- 进入 `huwahuwa_gallery\` 双击 `狐哇狐哇Gallery.exe` 即可使用；首次启动会在 exe 同级目录创建空的 `data\` 文件夹
- 后续下载的模型和 Python 环境都请放在这个 `huwahuwa_gallery\` 文件夹里面（`models\` 与 `.venv-tagger\`），不要安装到系统 Python 或其它目录
- 系统要求：Windows 10 / 11 x64，需要 Microsoft Edge WebView2 Runtime（Windows 11 已内置）

> 安装包不包含任何画作、OC、提示词、配方、API Key 或本机设置，也无需从原项目复制任何文件。下面预览图中的画作、OC 与暂存记录均为演示用原创素材，不随安装包附带。

## 功能预览

### 首页（日间 / 夜间）
![首页日间](docs/previews/home-day.png)

![首页夜间](docs/previews/home-night.png)

### 画廊与 OC 角色
![画廊](docs/previews/gallery.png)

![OC 角色](docs/previews/characters.png)

### 生图控制台（本地 ComfyUI / NovelAI）
支持 Checkpoint 标准文生图与扩散模型文生图，可挂载 LoRA、查看降噪过程预览；生图结果单独保存在生图区，选好分级后手动推送到画廊。

![生图控制台](docs/previews/generate.png)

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

## 主要功能

- **画廊**：瀑布流画作卡片、内容分级（健全 / PG-13 / R18 / R18G）、收藏、OC / 标签 / 自定义目录筛选、卡片大小调节；配方并入画廊顶部切换。
- **OC 角色档案**：配色、萌点、标签与多个提示词版本（各有特征词和预览图），可关联画作。
- **提示词与配方**：提示词小纸条、配方参数记录、一键复制；支持导入带元数据的配方（C站生成数据 JSON、A1111 文本、带元数据的 PNG / JPG）。
- **生图控制台**：本地 ComfyUI 与 NovelAI 接口，后台任务、降噪预览、配方套用与 LoRA 挂载。
- **生图暂存与超分放大**：生图与画廊隔离，原图区 / 超分结果区双区管理；独立超分页与结果 / 对比模式。
- **站外画廊**：Danbooru / Gelbooru / 法典图鉴 / 原典AI图鉴。
- **AI 反推与扩写**：本地 PixAI Tagger v1.0 反推打标；任意 OpenAI 兼容 LLM 扩写与一键起名。
- **语义互补搜索**：本地 Qwen3-Embedding-0.6B 按意思补充搜索画作、OC、提示词和配方。
- **个性化**：日间 / 夜间主题、预设与自定义背景、侧栏 9 个入口自定义排序、移动端底部导航。
- **数据都在本机**：画作、OC、提示词、配方、API Key 与设置只保存在 exe 同级的 `data\` 文件夹，可整体复制用于备份或迁移。

## 可选 AI 组件（不随安装包附带）

以下组件体积较大，安装包不包含；程序会自动在 `huwahuwa_gallery\` 目录内查找。缺少时只影响对应的 AI 功能，其余功能照常使用。后续下载的模型和 Python 环境请统一放在 `huwahuwa_gallery\` 文件夹里，不要安装到系统 Python 或其它目录；首次进入时的弹窗和「AI 设置」里的「下载可选模型」都提供同样的下载地址与放置路径。

| 组件 | 用途 | 大小 | 国内镜像 | 放置位置（在 `huwahuwa_gallery\` 内） |
| --- | --- | --- | --- | --- |
| 语义搜索模型 Qwen3-Embedding-0.6B | 按意思搜索画作、OC、提示词和配方 | 约 1.2GB | [ModelScope](https://modelscope.cn/models/Qwen/Qwen3-Embedding-0.6B) / [hf-mirror](https://hf-mirror.com/Qwen/Qwen3-Embedding-0.6B) | `models\embedding\Qwen3-Embedding-0.6B\` |
| PixAI Tagger v1.0 | 画作详情里的本地 AI 反推打标 | 约 1.9GB | [ModelScope](https://modelscope.cn/models/pixai-labs/pixai-tagger-v1.0) / [hf-mirror](https://hf-mirror.com/pixai-labs/pixai-tagger-v1.0) | `models\pixai\pixai-labs_pixai-tagger-v1.0\` |
| Python 推理环境 | 以上两项共用：Python 3.12 + CUDA 版 PyTorch，再安装 `transformers==4.57.6`、`timm` | - | pip 可优先使用 [清华镜像](https://pypi.tuna.tsinghua.edu.cn/simple) | `.venv-tagger\` |

模型目录需要保留仓库中的全部文件（语义模型至少包含 `config.json`、`model.safetensors`、`tokenizer.json` 等；PixAI Tagger 至少包含 `config.json`、`model.safetensors`、`tagger_pipeline.py` 等）。放好后在弹窗里点「重新检测」即可识别，无需重装。

## 使用说明与注意事项

- 详细操作见压缩包内的 `使用说明.txt`。
- 生图控制台需要本机已启动 ComfyUI（默认 `http://127.0.0.1:8188`）或填写 NovelAI API Key；超分放大使用 ComfyUI 的 `models/upscale_models` 放大模型。
- API Key 只保存在本机数据目录，不会回显到页面，也不会写入日志。
- exe 没有代码签名，如果 Windows 弹出 SmartScreen 提示，点「更多信息」→「仍要运行」。
- 本仓库只发布安装包与预览资料，不包含程序源码。

## 素材与许可

- 贴纸：11 枚 OpenMoji 贴纸，CC BY-SA 4.0。
- 字体：ZCOOL KuaiLe 与 Fredoka，SIL Open Font License 1.1，自托管打包，离线可用。
- 图标：Phosphor Icons，MIT。
- 预览插画：使用图像生成工具为界面预览新生成的演示素材，不随安装包附带。
- 你上传的图片、OC、提示词与配方：版权归你所有，只保存在本机数据目录。
