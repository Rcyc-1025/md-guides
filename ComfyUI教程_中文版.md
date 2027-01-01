# ComfyUI 教程（初学者详尽版）

## 总目录

- [ComfyUI 教程（初学者详尽版）](#comfyui-教程初学者详尽版)
  - [导读](#导读)
  - [如何阅读本文](#如何阅读本文)
- [第一篇 安装与首次运行](#第一篇-安装与首次运行)
  - [1.1 运行形态与硬件门槛](#11-运行形态与硬件门槛)
  - [1.2 Comfy Desktop 安装](#12-comfy-desktop-安装)
  - [1.3 Windows 便携版与手动安装](#13-windows-便携版与手动安装)
  - [1.4 目录结构与模型放置](#14-目录结构与模型放置)
  - [1.5 第一个文生图工作流](#15-第一个文生图工作流)
  - [1.6 保存、导出与复用工作流](#16-保存导出与复用工作流)
- [第二篇 界面与核心机制](#第二篇-界面与核心机制)
  - [2.1 界面分区](#21-界面分区)
  - [2.2 节点解剖与数据类型](#22-节点解剖与数据类型)
  - [2.3 添加节点、连线与快捷键](#23-添加节点连线与快捷键)
  - [2.4 执行模型：拓扑排序、缓存与部分执行](#24-执行模型拓扑排序缓存与部分执行)
  - [2.5 校验、错误状态与问题面板](#25-校验错误状态与问题面板)
- [第三篇 模型生态与加载方式](#第三篇-模型生态与加载方式)
  - [3.1 一体化权重与分离式权重](#31-一体化权重与分离式权重)
  - [3.2 文件格式与数值精度](#32-文件格式与数值精度)
  - [3.3 提示词编码与权重语法](#33-提示词编码与权重语法)
  - [3.4 LoRA 与风格叠加](#34-lora-与风格叠加)
  - [3.5 VAE 与解码质量](#35-vae-与解码质量)
- [第四篇 采样与画质控制](#第四篇-采样与画质控制)
  - [4.1 潜空间与扩散链路](#41-潜空间与扩散链路)
  - [4.2 KSampler 参数全解](#42-ksampler-参数全解)
  - [4.3 采样器与调度器选型](#43-采样器与调度器选型)
  - [4.4 分辨率、宽高比与批量](#44-分辨率宽高比与批量)
  - [4.5 KSampler Advanced：分段控制](#45-ksampler-advanced分段控制)
- [第五篇 实用工作流配方](#第五篇-实用工作流配方)
  - [5.1 按模型家族调整文生图骨架](#51-按模型家族调整文生图骨架)
  - [5.2 图生图（Img2Img）](#52-图生图img2img)
  - [5.3 局部重绘（Inpaint）](#53-局部重绘inpaint)
  - [5.4 高清修复与放大](#54-高清修复与放大)
  - [5.5 ControlNet 结构引导](#55-controlnet-结构引导)
  - [5.6 区域构图与条件组合](#56-区域构图与条件组合)
  - [5.7 批量生成与队列](#57-批量生成与队列)
  - [5.8 视频、音频、三维与 API 节点](#58-视频音频三维与-api-节点)
- [第六篇 扩展、自动化与协作](#第六篇-扩展自动化与协作)
  - [6.1 ComfyUI Manager](#61-comfyui-manager)
  - [6.2 自定义节点的安装边界与安全](#62-自定义节点的安装边界与安全)
  - [6.3 子图、编组与应用模式](#63-子图编组与应用模式)
  - [6.4 工作流 JSON、API 格式与本地脚本调用](#64-工作流-jsonapi-格式与本地脚本调用)
  - [6.5 本地优先与离线实践](#65-本地优先与离线实践)
- [第七篇 性能调优与故障排查](#第七篇-性能调优与故障排查)
  - [7.1 显存预算与加载策略](#71-显存预算与加载策略)
  - [7.2 启动参数速查](#72-启动参数速查)
  - [7.3 常见错误诊断矩阵](#73-常见错误诊断矩阵)
  - [7.4 系统化排查流程](#74-系统化排查流程)
  - [7.5 性能实测方法](#75-性能实测方法)
- [附录 A 术语、误区与练习](#附录-a-术语误区与练习)
  - [A.1 术语对照](#a1-术语对照)
  - [A.2 常见误区](#a2-常见误区)
  - [A.3 学习检查清单](#a3-学习检查清单)
  - [A.4 自测题](#a4-自测题)
- [附录 L 版本脉络与参考资料](#附录-l-版本脉络与参考资料)
  - [L.1 能力与形态演进](#l1-能力与形态演进)
  - [L.2 官方文档索引](#l2-官方文档索引)
  - [参考文献](#参考文献)

## 表目录

- 表 0-1 ComfyUI 的三种运行形态
- 表 1-1 硬件配置与可用模型档位（经验参考）
- 表 1-2 `ComfyUI/models/` 常用子目录与对应节点
- 表 1-3 最小文生图工作流的节点与职责
- 表 2-1 ComfyUI 工作区分区
- 表 2-2 核心数据类型的颜色与含义
- 表 2-3 常用快捷键
- 表 3-1 常见模型家族与加载方式
- 表 3-2 常见权重精度与取舍
- 表 4-1 `KSampler` 参数与调节口径
- 表 4-2 常见采样器特征与适用情形
- 表 4-3 常用宽高比与像素尺寸（8 的倍数）
- 表 5-1 两种放大路线对比
- 表 6-1 三种安装形态对应的依赖安装命令
- 表 6-2 常用本地 HTTP 与 WebSocket 接口
- 表 7-1 显存不足时的处置顺序
- 表 7-2 高频启动参数
- 表 7-3 症状、根因与首轮修复
- 表 A-1 核心术语对照
- 表 L-1 ComfyUI 关键能力脉络
- 表 L-2 官方资料入口

---

## 导读

ComfyUI 是面向视觉生成的开源节点式界面与推理引擎。图像、视频、音频与三维内容的生成过程被拆成若干节点，节点之间以带类型的连线传递模型、文本条件、潜变量、像素图像与遮罩，整张图以 JSON 形式保存。工作流既是可运行的程序，也是可复现、可分享的实验记录。

与把全部参数集中在一页表单里的界面不同，ComfyUI 把每一步显式摆在画布上：加载哪个模型、提示词怎样编码、从哪一步开始采样、解码后是否放大，均由连线决定。代价是初次上手需要理解数据流；收益是同一套骨架可以直接替换模型、插入 ControlNet 或局部重绘，而无需重建整个流程。

ComfyUI 采用客户端—服务端架构。Python 服务端负责模型加载、显存管理与扩散计算；浏览器中的前端负责画布编辑与任务提交。本地部署时数据与模型留在用户自己的磁盘上，默认不向外部服务发送生成内容。

**表 0-1 ComfyUI 的三种运行形态**

| 形态 | 运行位置 | 安装成本 | 环境控制 | 离线能力 | 适用情形 |
|------|----------|----------|----------|----------|----------|
| ComfyUI 开源版（手动／Portable） | 本机 GPU | 需配置 Python、Git 与依赖，或解压便携包 | 完全自控，可固定版本与依赖 | 完整支持 | 长期本地创作、定制节点、批量自动化 |
| Comfy Desktop | 本机 GPU，亦可切换云端 | 安装一个应用，内部自动配置运行环境 | 由应用管理多个构建与快照 | 本地构建支持 | 希望少折腾环境、多版本并存 |
| Comfy Cloud | 托管 NVIDIA GPU | 无需安装，浏览器打开 | 平台托管，标准构建与自定义构建 | 需联网 | 本机显存不足、临时试用模板 |

三种形态共用同一套画布、节点与 JSON 工作流。模板库中的工作流可在本地与云端之间迁移，迁移时需要保证对应模型与自定义节点可用。

本教程的约定：界面菜单以英文原名为准，附中文说明；命令在 Bash／PowerShell 中均可执行，Windows 便携版用 `python_embeded\python.exe` 替代 `python`；节点名使用英文原名，避免不同汉化版本造成歧义；涉及具体版本变化的特性均标明版本前提。

## 如何阅读本文

第一篇解决「装得上、跑得通」，包含硬件判断、三种安装路径、目录规范与第一个文生图工作流。第二篇解释界面与执行机制，使排错有据可依。第三至五篇围绕模型、采样与具体任务配方展开，可直接按任务跳转。第六篇处理自定义节点与 API 自动化。第七篇集中列出显存、参数与故障矩阵。附录提供术语表、误区、自测题与官方资料索引。

只求生成第一张图时，读 1.1、1.4、1.5 与 4.2 即可；需要稳定产出与批量复用时，再补读第二、三、五、六、七篇。

---

# 第一篇 安装与首次运行

## 1.1 运行形态与硬件门槛

ComfyUI 的算力消耗集中在扩散模型的前向推理与 VAE 解码。显存容量决定「能否装下模型与潜变量」，显存带宽与算力决定「每秒能走多少步」。模型权重在运行期可以在显存与内存之间动态卸载，因此小显存并非完全不可用，但卸载次数增加会明显拉长生成时间。

**表 1-1 硬件配置与可用模型档位（经验参考）**

| 显存 | 可行档位 | 典型分辨率 | 关键措施 |
|------|----------|------------|----------|
| 4–6 GB | SD 1.5 全精度／SDXL 量化或低显存模式 | 512×512 至 768×768 | 动态显存与异步卸载、`--lowvram`、`--cpu-vae`、分块 VAE |
| 8–10 GB | SD 1.5 批量、SDXL、部分 6B–12B FP8 模型 | 768×768 至 1024×1024 | 控制 `batch_size`，分离式加载，避免同时挂多组 ControlNet |
| 12–16 GB | SDXL 高分辨率、FLUX 类 12B FP8、轻量视频模型 | 1024×1024 及以上 | 可用增强型采样与二次放大，适当留 1–2 GB 显存余量 |
| 24 GB 及以上 | 20B 级模型、长视频、多模型串联 | 1536×1536 及以上 | 可启用 `--highvram` 减少重复加载 |

显卡后端方面：NVIDIA 使用 CUDA，生态与算子覆盖最完整；AMD 在 Linux 上通过 ROCm、在 Windows 上通过对应 PyTorch 包使用；Intel Arc 与带 Arc 显卡的 Core Ultra 使用 XPU；Apple Silicon 通过 MPS。安装 PyTorch 时必须与后端匹配，Intel 平台不能安装 CUDA 版 wheel。

系统盘与模型盘需预留充足空间。单个大模型权重常为数 GB，合并模型、LoRA、放大模型与视频模型叠加后达到数十乃至数百 GB 属常见情况。

## 1.2 Comfy Desktop 安装

Comfy Desktop 把 ComfyUI 主线、Python 环境、ComfyUI-Manager 与依赖收进一个应用，适合初次接触或需要多版本并存的用户。

1. 从官方渠道下载对应 Windows、macOS 或 Linux 的安装包并完成安装。
2. 首次启动时，设置界面会询问本地构建与 Comfy Cloud。选择本地构建，由设置界面下载并安装 ComfyUI 运行环境；只打算使用云端时跳过此步。
3. 进入主页后可在 **Builds** 中查看已安装的构建，每个构建拥有独立版本、目录与启动参数。
4. 在顶部胶囊菜单的 **Storage** 页可以设置共享模型目录，多个构建共用同一批权重，避免重复下载。
5. 更新构建前应用会先创建快照；新版本出现问题时可通过快照回滚。

桌面版默认自带 ComfyUI-Manager，安装自定义节点不需要额外克隆 Manager 仓库。桌面版在 Windows 上的日志与配置目录为 `C:\Users\<用户名>\AppData\Roaming\ComfyUI\logs` 与同级的 `ComfyUI` 文件夹；macOS 对应 `~/Library/Application Support/ComfyUI`。

## 1.3 Windows 便携版与手动安装

手动安装适用于需要精确控制 Python 版本、依赖与启动参数的场景。官方流程分为四步：创建独立虚拟环境、克隆仓库、安装后端依赖与 ComfyUI 依赖、启动服务。

**步骤 1：创建虚拟环境**

```bash
conda create -n comfyenv python=3.12
conda activate comfyenv
```

使用 Miniconda 或 venv 均可，目的是避免 ComfyUI 依赖污染系统 Python。

**步骤 2：克隆代码仓库**

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
cd ComfyUI
```

Windows 若缺少 Microsoft Visual C++ Redistributable，需先安装最新运行库。

**步骤 3：安装与显卡匹配的 PyTorch**

NVIDIA 显卡按官方当前稳定渠道安装 CUDA 版：

```bash
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130
```

AMD Linux 使用 ROCm 渠道，Intel Arc 使用 XPU 渠道，Apple Silicon 可使用 PyTorch nightly 渠道：

```bash
# AMD Linux
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm7.2

# Intel Arc / XPU
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/xpu
```

安装后验证后端是否被识别：

```bash
python -c "import torch; print(torch.cuda.is_available(), torch.version.cuda)"
# Intel 平台改为：python -c "import torch; print(torch.xpu.is_available())"
```

**步骤 4：安装 ComfyUI 依赖并启动**

```bash
pip install -r requirements.txt
python main.py
```

终端显示 `Starting server` 与本地地址 `http://127.0.0.1:8188` 即启动成功。浏览器打开该地址即可看到画布。停止服务在终端按 `Ctrl+C`。

Windows 便携版把 Python 与依赖打包在 `ComfyUI_windows_portable` 中，双击 `run_nvidia_gpu.bat` 即可启动，无需单独安装 Python 或 Git。为便携版安装插件依赖时，必须使用内置的 `python_embeded\python.exe`，不能直接调用系统 `python`：

```bash
python_embeded\python.exe -m pip install -r ComfyUI\custom_nodes\<节点目录>\requirements.txt
```

**更新手动安装版本**

```bash
cd ComfyUI
git pull
pip install -r requirements.txt
```

更新前建议记录当前 commit（`git rev-parse HEAD`），以便依赖冲突时回退。

## 1.4 目录结构与模型放置

程序本体与模型权重分离存放。模型文件不会被安装包附带，需要自行获取并放入对应子目录。

**表 1-2 `ComfyUI/models/` 常用子目录与对应节点**

| 子目录 | 存放内容 | 典型加载节点 |
|--------|----------|--------------|
| `checkpoints` | 一体化扩散模型权重，含 UNet／DiT、文本编码器与 VAE | `Load Checkpoint` |
| `diffusion_models`（旧版 `unet`） | 分离式扩散主干权重 | `UNETLoader`／`Load Diffusion Model` |
| `clip` | 文本编码器权重，如 CLIP-L、CLIP-G、T5-XXL | `CLIPLoader`／`DualCLIPLoader`／`TripleCLIPLoader` |
| `clip_vision` | 视觉编码器，供 IP-Adapter 等使用 | `Load CLIP Vision` |
| `vae` | 图像编解码器 | `VAELoader` |
| `loras` | LoRA 微调权重 | `LoraLoader` |
| `controlnet` | ControlNet 条件引导权重 | `ControlNetLoader` |
| `upscale_models` | ESRGAN、SwinIR 等超分模型 | `UpscaleModelLoader` |
| `embeddings` | Textual Inversion 嵌入 | 提示词中按文件名引用 |
| `style_models` | 风格迁移模型 | `StyleModelLoader` |

此外，根目录还有 `custom_nodes`（自定义节点）、`input`（`Load Image` 读取的输入图）、`output`（`Save Image` 写出的结果）、`temp` 与 `user`。把文件拷入模型目录后，在画布按 `R` 刷新节点与模型列表；仍不可见时重启 ComfyUI。

多个 ComfyUI 实例或与其他界面共用模型时，可复制根目录的 `extra_model_paths.yaml.example` 为 `extra_model_paths.yaml`，写入额外搜索路径：

```yaml
shared_models:
    base_path: D:\AI\Models
    checkpoints: checkpoints
    loras: loras
    vae: vae
    controlnet: controlnet
    diffusion_models: diffusion_models
    upscale_models: upscale_models
```

Comfy Desktop 在胶囊菜单的 **Storage** 页添加共享模型目录，配置文件位于 `C:\Users\<用户名>\AppData\Roaming\ComfyUI\extra_models_config.yaml`，修改前先备份。保存后需重启生效。

## 1.5 第一个文生图工作流

这一节从空白画布搭出 SD 1.5 的最小文生图链路，共 7 个节点、9 条连线。先下载 `v1-5-pruned-emaonly-fp16.safetensors`，放入 `ComfyUI/models/checkpoints`。

**表 1-3 最小文生图工作流的节点与职责**

| 节点 | 所在分类 | 职责 |
|------|----------|------|
| `Load Checkpoint` | `model > loaders` | 载入权重，输出 `MODEL`、`CLIP`、`VAE` 三路 |
| `CLIP Text Encode (Prompt)` ×2 | `model > conditioning` | 把正向与负向提示词编码成 `CONDITIONING` |
| `Empty Latent Image` | `model > latent` | 生成指定尺寸的空白潜变量 |
| `KSampler` | `model > sampling` | 在潜空间执行去噪采样 |
| `VAE Decode` | `model > latent` | 把潜变量还原为像素图像 |
| `Save Image` | `image` | 预览并保存 PNG |

搭建顺序如下：

1. 点击左上 ComfyUI 徽标（**Menu**）→ **New**，打开空白画布。
2. 在空白处右键 → **Add Node** → `model` → `loaders` → `Load Checkpoint`，在 `ckpt_name` 下拉框选择已放入的 SD 1.5 权重。
3. 按 `N` 打开节点库，搜索 `KSampler` 并点击画布放置；把 `Load Checkpoint` 的 `MODEL` 连到 `KSampler` 的 `model`。
4. 添加两个 `CLIP Text Encode (Prompt)`：正向填写 `beautiful scenery nature glass bottle landscape, purple galaxy bottle`，负向填写 `text, watermark`。把 `Load Checkpoint` 的 `CLIP` 同时连到两个文本编码节点的 `clip`；再把正向节点的 `CONDITIONING` 连到 `KSampler` 的 `positive`，负向连到 `negative`。
5. 添加 `Empty Latent Image`，设 `width = 512`、`height = 512`、`batch_size = 1`，把 `LATENT` 连到 `KSampler` 的 `latent_image`。
6. 添加 `VAE Decode`，把 `KSampler` 的 `LATENT` 连到 `samples`，把 `Load Checkpoint` 的 `VAE` 连到 `vae`。
7. 从 `VAE Decode` 的 `IMAGE` 输出拖到空白画布释放，在搜索框中选 `Save Image`，连线自动建立。
8. 未选中任何节点时按 `.` 缩放至全图可见；点击 **Run** 或按 `Ctrl+Enter`（macOS 为 `Cmd+Enter`）提交任务。

运行结束后，图像出现在 `Save Image` 节点中，同时写入 `ComfyUI/output/ComfyUI_00001_.png`。左侧 **Assets** → **Generated** 可查看历史输出。若提示 `KSampler is missing a required input: latent_image`，按提示补上对应连线即可。

**连线规则**需要记住三条：一个输出可连接多个输入；一个输入只接受一条连线，新连线会替换旧连线；只有颜色一致（数据类型相同）的端口才能相连。

## 1.6 保存、导出与复用工作流

工作流的持久化有三种途径。

- 保存 JSON：菜单 **File** → **Save**（或 **Save As**），得到独立的工作流文件，适合版本管理与团队共享。
- 输出图内嵌：由 `Save Image` 写出的 PNG 默认把生成它的工作流写入元数据。把这张 PNG 拖回画布，即可还原整张图。
- 导出工作流图片：在工作流标签菜单选择 **Export (Workflow Image)**，生成一张内嵌工作流的 PNG 画布截图，便于直接阅读与传阅；该功能需要 ComfyUI frontend 1.61.4 或更新版本。

打开他人分享的工作流时，右侧面板的 **Issues** 标签会列出 **Missing Nodes** 与 **Missing Models**。模型缺失行显示目标目录，部分行带 **Download** 按钮；缺少自定义节点可由 ComfyUI-Manager 的 **Install Missing Custom Nodes** 处理。下载目录不对或安装了不匹配的自定义节点，是复用工作流失败的两类主要原因。

---

# 第二篇 界面与核心机制

## 2.1 界面分区

**表 2-1 ComfyUI 工作区分区**

| 区域 | 位置 | 主要用途 |
|------|------|----------|
| 左侧栏 | 最左竖条 | Comfy 菜单、Assets、Node Library、Model Library、Workflows、Apps，启用 QPOV2 后另有 Job History |
| 画布 | 中央 | 摆放节点、连线、编组与子图 |
| 运行条 | 画布顶部浮动 | 批次数、Run、队列模式、取消、活动任务数 |
| 右侧面板 | 顶栏开关呼出 | 当前选中项参数、节点文档（Info）、设置、错误与问题（Issues） |
| 顶栏 | 上方 | 工作流标签、打开与运行控制、账户入口 |
| 底部区 | 左下与右下 | 帮助中心、日志／快捷键／终端，以及平移、小地图、缩放、适配画布 |

语言切换位于 **Settings** → `Comfy` → `Locale`，支持中文、英文、俄文、法文、日文与韩文。菜单与节点名在社区教程中普遍使用英文，掌握英文原名有助于检索资料。

运行条中的队列模式提供三档：**Run** 仅在点击时提交；**Run (On Change)** 在工作流改动后自动重新提交；**Run (Instant)** 在当前任务结束后立刻重跑。调试阶段使用 **Run**，批量探索参数时可切到后两档。按住 `Shift` 点击 **Run** 会把任务插到队列最前；**Cancel** 停止正在执行的任务。

## 2.2 节点解剖与数据类型

每个节点由四部分组成：左侧输入端口（输入点）、右侧输出端口（输出点）、节点内部的控件（widget，如文本框、数值框、下拉菜单）以及标题栏。端口颜色代表数据类型，连线只能在同色端口之间建立。

**表 2-2 核心数据类型的颜色与含义**

| 数据类型 | 端口颜色 | 含义 |
|----------|----------|------|
| `MODEL` | 淡紫 | 扩散模型主干 |
| `CLIP` | 黄 | 文本编码器 |
| `VAE` | 玫红 | 图像潜空间编解码器 |
| `CONDITIONING` | 橙 | 编码后的条件（提示词、区域、ControlNet 注入结果） |
| `LATENT` | 粉 | 潜空间张量 |
| `IMAGE` | 蓝 | 像素图像批次 |
| `MASK` | 绿 | 灰度遮罩，取值 0–1 |
| `INT`／`FLOAT` | 灰 | 数值 |
| `MESH` | 亮绿 | 三维网格（常见于三维自定义节点） |

部分控件支持转换为输入端口：把连线拖到控件上，该控件变为可接收外部数据的输入，适合做参数扫描或由其他节点动态计算步数、种子等。

## 2.3 添加节点、连线与快捷键

添加节点有三种方式：画布右键 → **Add Node** 逐级选择分类；按 `N` 打开节点库搜索；从已有输出端口拖到空白处释放，直接创建并连接兼容节点。释放时按住 `Shift` 弹出上下文菜单而不是搜索框，可在 **Settings → Lite Graph → Link Release** 中调整默认行为。

右键连线可 **Hide Link**（隐藏线条但保留连接）、**Delete**、**Add Reroute**（增加绕线点）或 **Add Node**。画布工具栏可一键隐藏全部连线，也可在设置中把连线渲染为曲线、直角或直线。

**表 2-3 常用快捷键**

| 快捷键 | 作用 |
|--------|------|
| `Ctrl+Enter`／`Cmd+Enter` | 提交工作流 |
| `N` | 打开节点库 |
| `R` | 重新扫描模型与节点目录 |
| `.` | 缩放至全部节点可见 |
| `Ctrl+C`／`Ctrl+V` | 复制／粘贴选中节点 |
| `Ctrl+Z`／`Ctrl+Y` | 撤销／重做 |
| `Shift+拖动` | 框选多个节点 |
| 中键拖动／`Space+拖动` | 平移画布 |
| 滚轮 | 缩放画布 |

快捷键可能随前端版本调整，以底部面板的 **Shortcuts** 页为准。

## 2.4 执行模型：拓扑排序、缓存与部分执行

ComfyUI 服务端把工作流当作有向无环图执行。提交后先做校验，再按依赖关系做拓扑排序：只有某节点的全部必需输入就绪时才会执行。当一个输出连接多个下游时，结果只计算一次并复用。

**部分执行（Partial Execution）** 是 ComfyUI 的核心效率来源。服务端比较每个节点的输入与参数缓存，未发生变化的节点直接复用上次结果。改动负向提示词时，只有对应的 `CLIP Text Encode` 及其下游 `KSampler`、`VAE Decode` 重算，`Load Checkpoint` 与 `Empty Latent Image` 保持缓存。固定 seed 时，改动 `Save Image` 之前的处理链仍能快速复现中间结果。

缓存行为受启动参数影响：`--cache-none` 关闭复用，每次全图重算，适合排除缓存干扰；`--cache-lru N` 限制缓存节点数；`--cache-classic` 使用较早的激进缓存策略；默认的 RAM pressure 缓存按内存压力回收。调试时若怀疑「改了参数却出图不变」，优先检查 seed 是否固定、上游是否误命中缓存，再考虑以 `--cache-none` 重启验证。

**Group** 用于视觉归类，**Subgraph** 把一组节点折叠成可复用的子图节点，适合把「加载模型＋编码提示词」或「放大与锐化」打包成独立模块。二者不改变执行语义，只改善可读性与复用度。

## 2.5 校验、错误状态与问题面板

节点有四种常见状态：正常、执行中、出错、缺失。出错节点以红色标出，点击任务弹窗的 **Show report** 或在右侧 **Issues** 面板查看完整报错。缺失状态多由版本升级后核心节点改名，或工作流引用了未安装的自定义节点造成。

排错顺序建议固定为：读报错中的节点名与输入名 → 检查必需输入是否连线 → 检查模型文件是否位于对应目录 → 检查自定义节点是否安装且依赖完整 → 用默认工作流交叉验证是否为核心故障。

---

# 第三篇 模型生态与加载方式

## 3.1 一体化权重与分离式权重

早期 Stable Diffusion 1.5／SDXL 常把扩散主干、文本编码器与 VAE 打包进单个 checkpoint，由 `Load Checkpoint` 一次拆出 `MODEL`、`CLIP`、`VAE`。FLUX、SD3 及许多新模型体积更大，常用分离式文件：扩散主干放 `models/diffusion_models`，文本编码器放 `models/clip`，VAE 放 `models/vae`，再由 `UNETLoader`、`CLIPLoader`／`DualCLIPLoader`／`TripleCLIPLoader` 与 `VAELoader` 分别载入。

分离式的优势是同一组文本编码器可搭配多个主干，换模型时不必重复下载大体积编码器；代价是搭图步骤更多，且文件搭配错误更容易出现隐性质量下降。

**表 3-1 常见模型家族与加载方式**

| 模型家族 | 常见加载组合 | 文本编码器 | 备注 |
|----------|--------------|------------|------|
| SD 1.5 | `Load Checkpoint` | CLIP-L | 512×512 基准，显存需求低 |
| SDXL | `Load Checkpoint` 或分离式 | CLIP-L + CLIP-G（双编码） | 1024×1024 基准 |
| FLUX.1 类 | `UNETLoader` + `DualCLIPLoader` + `VAELoader` | CLIP-L + T5-XXL | 常用 FP8 权重降低显存占用 |
| SD3 类 | `UNETLoader` + `TripleCLIPLoader` + `VAELoader` | CLIP-L + CLIP-G + T5-XXL | 三编码器并行，编码器显存占比高 |
| 视频与多模态模型 | 依模板而定 | 差异较大 | 优先使用官方模板确认节点与文件配对 |

判断某个新模型是否被原生支持，最直接的办法是查看内置模板库中是否有对应模板。模板给出的节点图与下载链接代表当前版本验证过的文件组合；没有模板的模型通常依赖社区自定义节点，需要按对应项目 README 操作。

## 3.2 文件格式与数值精度

优先使用 `.safetensors` 或 `.sft` 格式。与 `.ckpt`／`.pt` 的 pickle 序列化相比，safetensors 只存张量数据，不执行任意代码，加载更快且安全性更好。ComfyUI 不原生支持 GGUF 量化格式，使用 GGUF 需安装社区自定义节点；官方性能排查建议优先采用原生格式（如 FP8 或原生低比特权重）而非 GGUF，以避免额外转换开销。

**表 3-2 常见权重精度与取舍**

| 精度 | 显存占用 | 画质与稳定性 | 适用情形 |
|------|----------|--------------|----------|
| FP16 | 中等 | 通用基线 | 大多数 SD1.5／SDXL 权重 |
| BF16 | 中等 | 动态范围比 FP16 宽，不易溢出 | 新一代大模型、Ada 及更新显卡 |
| FP8 e4m3fn | 约为 FP16 的一半 | 精度与范围均衡 | Ada Lovelace 及更新 GPU 上的大模型权重 |
| FP8 e5m2 | 约为 FP16 的一半 | 范围更宽、尾数更少 | 数值幅度差异大的权重 |
| FP32 | 约为 FP16 的两倍 | 数值最稳，速度最慢 | VAE 解码兜底、排错验证 |

精度既存在权重文件本身，也可由启动参数覆盖（`--fp16-unet`、`--bf16-unet`、`--fp8_e4m3fn-unet`、`--fp32-vae` 等）。组内参数互斥，一次只用一个；`--fp16-vae` 有产生黑图的风险，排错时应优先尝试 `--fp32-vae` 或 `--cpu-vae`。

## 3.3 提示词编码与权重语法

`CLIP Text Encode (Prompt)` 把文本转换成 `CONDITIONING`。正向提示词描述期望内容，负向提示词抑制常见缺陷（如 `text, watermark, blurry, low quality`）。负向提示词并非必需，对 FLUX 等采用无分类器引导之外训练范式的模型，负向栏常常留空，CFG 也设得更低。

常用权重语法是在词或短语后加冒号与系数，例如 `(glass bottle:1.3)` 加强、`(watermark:0.7)` 减弱、`[detail:0.8]` 按步数衰减。多编码器模型会为每个编码器分别编码，编码长度受各编码器上下文上限约束；提示词过长时超出部分会被截断，需把关键描述前置。

`CLIP Set Last Layer` 可调整 CLIP 取用哪一层特征，影响提示词对风格与细节的敏感程度；`Conditioning (Combine)` 与 `Conditioning (Average)` 则用于把多路提示词合并，例如把全局风格条件与局部主体条件拼接。

## 3.4 LoRA 与风格叠加

LoRA 是低秩微调权重，体量通常只有几十到几百 MB，用于注入画风、人物、服装或概念。链路为 `Load Checkpoint`（或分离式主干与 CLIP）→ `LoraLoader` → 下游采样与编码，其中 `LoraLoader` 同时输出修改后的 `MODEL` 与 `CLIP`：

```text
Load Checkpoint.MODEL ──> LoraLoader.model ──> KSampler.model
Load Checkpoint.CLIP  ──> LoraLoader.clip  ──> CLIP Text Encode.clip
```

`strength_model` 控制主干影响强度，`strength_clip` 控制文本编码器影响强度，两者可分别调节。常见起点是两者同为 `0.8–1.0`；风格过强导致画面崩坏时先下调 `strength_model`，概念不生效时检查触发词是否正确写入提示词以及 `strength_clip` 是否为 0。

多个 LoRA 串联时按顺序依次连接 `MODEL` 与 `CLIP`，顺序会影响最终融合结果；叠加过多会占用额外显存并增加加载耗时。LoRA 与基础模型的兼容性取决于训练底座：SD 1.5 的 LoRA 不能直接用于 SDXL 或 FLUX。

## 3.5 VAE 与解码质量

扩散过程在潜空间进行，`VAE Decode` 把 `LATENT` 还原为 `IMAGE`。多数 checkpoint 自带匹配的 VAE；分离式模型需显式加载对应 VAE，错配会出现偏色、过曝、细节糊化或纯黑图。

大分辨率解码时 VAE 容易触发显存不足。缓解办法按代价从低到高排列：降低输出尺寸；启用分块 VAE 解码（Tiled VAE，通常需要自定义节点）；以 `--cpu-vae` 把 VAE 放到内存执行；以 `--fp32-vae` 排除 FP16 数值溢出导致的黑图。更换 VAE 后先用固定 seed 跑一张基准图对比色偏，再进入批量生成。

---

# 第四篇 采样与画质控制

## 4.1 潜空间与扩散链路

扩散模型并非直接在像素上迭代，而是在由 VAE 压缩得到的潜空间中逐步去噪。SD 1.5／SDXL／FLUX 的潜空间相对像素通常按 8 倍压缩：512×512 的像素图对应 64×64 的潜变量，1024×1024 对应 128×128。因此分辨率翻倍，潜变量面积与计算量约增至四倍。

`Empty Latent Image` 负责生成纯噪声起点，`batch_size` 决定一次采样的并行张数；`KSampler` 按 `steps` 次调用模型去噪；`VAE Decode` 完成最后一次解码。理解这一链路后，许多现象可以直接定位：显存在采样阶段爆掉，多半是分辨率或 batch 过大；显存在解码阶段爆掉，则应处理 VAE 而非采样器。

## 4.2 KSampler 参数全解

**表 4-1 `KSampler` 参数与调节口径**

| 参数 | 作用 | 常见起点 | 调节方向 |
|------|------|----------|----------|
| `seed` | 噪声起点编号 | 任意整数 | 固定 seed 用于对照实验；`control_after_generate` 可设为 `increment`、`decrement`、`randomize` 或 `fixed` |
| `steps` | 去噪迭代次数 | SD1.5／SDXL：20–30；FLUX 类：20–28 | 过低欠收敛，过高收益递减且耗时线性增长 |
| `cfg` | 条件引导强度 | SD1.5／SDXL：5–8；FLUX 类：1–3.5 | 越高越贴合提示词，过高易过饱和、烧焦或构图僵硬 |
| `sampler_name` | 更新方程 | `euler`、`euler_ancestral`、`dpmpp_2m`、`dpmpp_2m_sde` | 决定噪声更新策略与随机性 |
| `scheduler` | 噪声水平衰减曲线 | `normal`、`karras`、`exponential`、`simple`、`beta` | `karras` 常在低步数下保留更多细节 |
| `denoise` | 本次采样的噪声注入比例 | 文生图 `1.0`；图生图 `0.3–0.7` | 越低越保留原图，越高越接近重新生成 |
| `model`／`positive`／`negative`／`latent_image` | 必需输入 | 由上游节点提供 | 缺任一输入都会报 `Required input missing` |

参数之间存在耦合：低 `steps` 配合 `karras` 调度常能获得可接受质量；高 `cfg` 与高 `denoise` 叠加容易破坏原图结构；带 `ancestral` 或 `sde` 字样的采样器在每个 seed 下仍可能带有额外随机性，做严格对照时尽量选用确定性采样器（如 `euler`、`dpmpp_2m`）。

## 4.3 采样器与调度器选型

**表 4-2 常见采样器特征与适用情形**

| 采样器 | 类型 | 特征 | 适用情形 |
|--------|------|------|----------|
| `euler` | 一阶确定性 | 稳定、快速、细节保守 | 基准测试、ControlNet 叠加、需要稳定构图 |
| `euler_ancestral` | 一阶随机 | 每步注入噪声，变化丰富 | 探索创意变体、配合较低 steps |
| `dpmpp_2m` | 二阶多步 | 收敛快、细节与速度均衡 | 通用首选之一，20–30 步表现稳定 |
| `dpmpp_2m_sde` | 二阶随机微分方程 | 纹理细腻，带随机性 | 高分辨率精修、写实质感 |
| `dpmpp_3m_sde` | 三阶随机微分方程 | 计算更重，平滑度较好 | 显存与时间充裕时的精修 |
| `uni_pc`／`uni_pc_bh2` | 伪数值方法 | 低步数收敛快 | 追求 10–20 步快速出图 |
| `ddim` | 确定性 | 老牌稳定，插值可控 | 图生图与潜在空间插值 |

调度器决定每一步的 sigma 序列：`normal` 是通用基线；`karras` 把更多步数分配到低噪阶段，适合低步数；`exponential` 与 `beta` 改变噪声衰减形状，对特定模型和采样器组合有细微影响。更换模型家族时，优先沿用模板中的采样器与调度器组合，再逐项替换比较。

## 4.4 分辨率、宽高比与批量

SD 1.5 以 512×512 为训练基准，直接生成 1024×1024 容易出现重复物体或结构崩坏，正确做法是先在 512×512 出图，再走高清修复。SDXL 与 FLUX 类以约 1024×1024 为基准，可适度偏离。

**表 4-3 常用宽高比与像素尺寸（8 的倍数）**

| 比例 | SD 1.5 档 | SDXL／FLUX 档 |
|------|-----------|---------------|
| 1:1 | 512×512 | 1024×1024 |
| 3:2 横 | 768×512 | 1216×832 |
| 2:3 竖 | 512×768 | 832×1216 |
| 4:3 横 | 640×512 | 1152×896 |
| 16:9 横 | 896×512 | 1344×768 |
| 9:16 竖 | 512×896 | 768×1344 |

宽高取 8 的倍数可避免潜空间尺寸取整带来的轻微形变。`batch_size` 增大显存占用近似线性增长；生成多张不同种子时，可把 `control_after_generate` 设为 `increment` 配合运行条批次数，而不必无限加大单批 `batch_size`。

## 4.5 KSampler Advanced：分段控制

`KSampler Advanced` 把采样拆成 `add_noise`、`start_at_step`、`end_at_step`、`return_with_leftover_noise` 等参数，用于把一个去噪过程切成两段或多段，典型用途有三类：

1. **分段采样**：第一段 `start_at_step = 0`、`end_at_step = 12`、`return_with_leftover_noise = enable`，输出半成品潜变量；第二段从 `start_at_step = 12` 继续至结束，可在两段之间插入 ControlNet、区域条件或换提示词。
2. **先文生图后局部重绘**：在两段之间替换条件或叠加遮罩，控制变化发生的去噪区间。
3. **精细化调度**：低噪阶段单独提高或降低 CFG，抑制过曝或补足细节。

注意 `KSampler Advanced` 的 `steps` 表示总步数尺度，`start_at_step` 与 `end_at_step` 都落在这个尺度内；两个采样器的调度器与采样器最好保持一致，否则噪声水平不连续。

---

# 第五篇 实用工作流配方

## 5.1 按模型家族调整文生图骨架

第一篇的 7 节点骨架适用于 SD 1.5。迁移到 SDXL 时，主要变化是使用带双文本编码器的 checkpoint，`CLIP Text Encode` 仍可照旧连接，但分辨率提高到约 1024×1024，CFG 常见区间下调到 5–7。

迁移到 FLUX 类分离式模型时，骨架分叉为三条加载链：

```text
UNETLoader.MODEL          ──> KSampler.model
DualCLIPLoader.CLIP       ──> CLIP Text Encode.clip
VAELoader.VAE             ──> VAEDecode.vae
Empty Latent Image.LATENT ──> KSampler.latent_image
```

FLUX 类模型常用 `cfg = 1.0–3.5`，负向提示词可留空，文本编码器常见组合为 `clip_l` 与 `t5xxl_fp8_e4m3fn`，类型选择 `flux`。具体文件配对以内置模板为准，不同量化版本可能需要调整 `weight_dtype`。

## 5.2 图生图（Img2Img）

图生图把已有图片编码成潜变量，注入部分噪声后再去噪，适合风格迁移、局部改色与构图微调。

```text
Load Image.IMAGE ──> VAE Encode.samples   (VAELoader.VAE ──> VAE Encode.vae)
VAE Encode.LATENT ──> KSampler.latent_image
KSampler.denoise = 0.35 ~ 0.65
KSampler.LATENT ──> VAE Decode ──> Save Image
```

`denoise` 是核心旋钮：`0.2–0.35` 只做轻微润色与质感统一；`0.4–0.6` 允许明显改动画风与局部元素；`0.7` 以上原图结构快速瓦解，接近重新生成。输入图尺寸通过 `Load Image` 后接 `Image Scale` 或 `ImageRescaleToDimension` 统一到目标分辨率，避免与 `VAE Encode` 后下游条件尺寸冲突。

## 5.3 局部重绘（Inpaint）

局部重绘只在遮罩覆盖区域重新生成，其余像素保持不变。ComfyUI 提供两条常见路径。

**路径 A：一体化重绘模型。** 使用专门的 inpaint checkpoint，在 `Load Image` 后接 `Load Image As Mask` 或画布遮罩编辑器绘制掩码，再由 `VAE Encode (for Inpaint)` 同时接收图像与遮罩，把结果送入 `KSampler` 与 `VAE Decode`。

**路径 B：通用模型＋遮罩潜变量。** 用普通 checkpoint，先 `VAE Encode` 整图，再通过 `Set Latent Noise Mask` 把 `MASK` 接到潜变量上，使采样只改写掩码区域；也可使用 `InpaintModelConditioning` 节点把原图、遮罩与条件打包给普通模型，细节保留通常更连贯。

遮罩质量决定接缝是否自然。编辑遮罩时边缘略微外扩 2–4 像素并配合柔和羽化，能减轻边界色差；`denoise` 常从 `0.6–0.85` 起调，过低改不动内容，过高容易在边界产生新物体。重绘区域较大时，适当降低 `cfg` 并保持与原图相近的提示词。

## 5.4 高清修复与放大

低分辨率出好构图后再放大，是兼顾质量与显存的常规策略。两条路线各有侧重：

1. **潜空间放大＋二次采样。** `LatentUpscaleBy` 或 `Upscale Latent` 把 `LATENT` 放大 1.5–2 倍，再接第二个 `KSampler`，`denoise` 设 `0.35–0.55`、`steps` 设 10–20。优点是补出符合提示词的新细节，画面协调；缺点是耗时较长，参数不当会改变主体细节。
2. **像素超分模型。** `VAE Decode` 后接 `Upscale Image Using Model`（加载 `RealESRGAN_x4plus` 等模型）或 `Image Scale By` 配合 `Image Sharpen`。优点是快、稳定、不改变构图；缺点是不会创造新语义细节，过度锐化会出现伪影。

**表 5-1 两种放大路线对比**

| 维度 | 潜空间放大＋二次采样 | 像素超分模型 |
|------|----------------------|--------------|
| 语义细节 | 可生成新细节 | 只做插值与纹理增强 |
| 耗时 | 较高 | 较低 |
| 显存峰值 | 较高，需留意潜变量尺寸 | 主要在解码与超分阶段 |
| 风险控制 | 控制 denoise 与 seed | 控制放大倍数与锐化强度 |

超高分辨率（如 2K 以上）解码或超分时，可分块处理再拼合，避免一次性把整张图塞进显存；相关分块节点多由自定义节点包提供。

## 5.5 ControlNet 结构引导

ControlNet 通过额外条件约束空间结构，常用形态包括线稿（Canny／Lineart）、深度（Depth）、姿态（OpenPose）、法线与语义分割。核心链路为：

```text
Load Image ──> 预处理器（如 Canny）──> Apply ControlNet.control_net
Load ControlNet Model ─────────────────> Apply ControlNet.control_net
CLIP Text Encode.CONDITIONING ─────────> Apply ControlNet.conditioning
Apply ControlNet.CONDITIONING ─────────> KSampler.positive
```

`Apply ControlNet` 的关键参数：`strength` 控制整体引导力度，`start_percent` 与 `end_percent` 控制引导生效的去噪区间。起点可设 `strength = 0.7–1.0`、`start_percent = 0.0`、`end_percent = 1.0`；画面被参考图束缚过死时下调 `strength` 或提前结束引导；结构不听话时提高 `strength` 或检查预处理器参数（如 Canny 的高低阈值）是否提取出清晰边缘。

ControlNet 权重必须与主干模型家族匹配：SD 1.5 的 ControlNet 不能用于 SDXL 或 FLUX，SDXL 各变体之间也需确认兼容性。ControlNet 会额外占用显存，多路并联时优先降低分辨率或启用动态卸载。

## 5.6 区域构图与条件组合

单一正向提示词难以精确约束多主体位置。可用 `Conditioning (Set Area)` 把某段条件限定到矩形区域，再用 `Conditioning (Combine)` 或 `Conditioning (Average)` 与全局条件合成；区域坐标采用归一化比例或潜空间坐标，按节点说明填写。

**Conditioning (Set Area) 的典型用途**：在左半区绑定「红衣人物」，右半区绑定「蓝色背景建筑」，全局条件负责画质与光照。区域之间可能出现属性串扰，解决方式是先保证全局提示词不含冲突主体词，再适度提高 `cfg` 或使用更明确的区域边界。

提示词调度（Prompt Scheduling）通过 `Conditioning (Set Area)` 之外的时间控制节点，让某些词只在去噪前段或后段生效，例如前段锁定构图、后段加强材质细节。

## 5.7 批量生成与队列

批量产出有四个层次：

- 单批并行：提高 `Empty Latent Image` 的 `batch_size`，适合小分辨率与充足显存。
- 任务队列：提高运行条 **Batch count**，同一工作流按 `control_after_generate` 依次换 seed 排队执行。
- 输入批处理：`Load Image Batch` 或 `Batch Images` 把多张输入图合并成 `IMAGE` 批次，供图生图流水线逐张处理。
- 参数扫描：用数值节点或自定义循环节点遍历 seed、CFG、LoRA 强度，一次生成对照矩阵。

队列模式中的 **Run (Instant)** 适合边调参边出图，但会持续占用 GPU；批量任务结束前记得切回 **Run**，避免误触发大量任务。

## 5.8 视频、音频、三维与 API 节点

模板库已覆盖图像之外的视频、音频与三维工作流，例如图生视频、文生视频与图像转三维。这类模型对显存与时序长度更敏感，帧数、时长与采样步数都会放大计算量；初次运行应先选官方模板给出的最低档时长与分辨率，确认链路跑通后再加长。

**API 节点**把第三方云端模型以节点形式接入画布，覆盖部分大语言模型、视频、三维与图像服务。其运行依赖网络、账户登录与积分扣费，属于显式联网功能；本地优先的工作流不需要启用，也不应把 API 节点当作默认链路。企业环境若限制出站连接，需先核对所需域名，再决定是否使用。

---

# 第六篇 扩展、自动化与协作

## 6.1 ComfyUI Manager

ComfyUI-Manager 现已纳入 Comfy Org 维护，桌面版默认安装，便携版与手动安装可通过 `git clone https://github.com/Comfy-Org/ComfyUI-Manager.git` 放入 `ComfyUI/custom_nodes` 后重启。它提供五项常用能力：从注册表搜索与安装自定义节点、检测并一键安装工作流缺失节点、更新或禁用已有节点、管理模型下载、保存更新前快照。

导入外部工作流后，点击 Manager 的 **Install Missing Custom Nodes**，选择对应的频道，安装完成按提示重启 ComfyUI。版本回滚通过 Manager 的节点版本切换完成，或进入对应节点目录用 `git tag` 与 `git checkout <tag>` 切换后重装依赖。以 ZIP 方式手工安装的节点不带 Git 历史，无法用这种方式回滚。

多节点依赖冲突是常见问题：更新 ComfyUI 或某个节点包后，若出现 `ImportError` 或 `No module named ...`，先看报错中的包名属于哪个节点，再在正确的 Python 环境中补装或降级该依赖，必要时用快照恢复整体环境。

## 6.2 自定义节点的安装边界与安全

自定义节点由社区作者开发，代码在工作流执行时于本机 Python 进程中运行。安装原则如下：

1. 优先通过 ComfyUI Manager 或 Comfy Registry 获取，核对作者、仓库地址与更新时间。
2. 手动安装时先确认 Git 可用（`git --version`），克隆到 `ComfyUI/custom_nodes`，再安装该节点 `requirements.txt` 中的依赖。
3. 依赖必须装入 ComfyUI 自身环境：手动安装用虚拟环境内的 `pip`，便携版用 `python_embeded\python.exe -m pip`，桌面版使用应用内终端。装进系统 Python 会导致依赖「看似装了却仍报缺失」。
4. 安装后重启 ComfyUI，用该节点的最小工作流验证；出问题时先禁用全部自定义节点、以默认工作流复测，以区分核心故障与扩展故障。

**表 6-1 三种安装形态对应的依赖安装命令**

| 形态 | Python 解释器 | 依赖安装命令示例 |
|------|---------------|------------------|
| 手动安装（conda／venv） | 已激活环境的 `python` | `pip install -r custom_nodes/<节点名>/requirements.txt` |
| Windows 便携版 | `python_embeded\python.exe` | `python_embeded\python.exe -m pip install -r ComfyUI\custom_nodes\<节点名>\requirements.txt` |
| Comfy Desktop | 应用内集成终端 | 由 Manager 自动处理，或在对应构建的终端中执行应用自带解释器 |

## 6.3 子图、编组与应用模式

画布规模增大后，可用 **Group** 把相关节点框选归类，改变的是视觉组织；**Subgraph** 把一组节点转换为带输入输出端口的子图节点，可以作为独立模块反复插入不同工作流，并可把常用子图加入节点库。

**App Mode** 把工作流包装成线性表单界面，隐藏节点与连线，只暴露需要填的输入项，适合交付给不熟悉节点图的协作者。内部仍然执行同一份工作流 JSON，具备同样的可复现性。

节点文档可在右侧面板 **Info** 页查看；把鼠标悬停在端口或控件上可读取类型与取值范围。养成在复用他人节点前先读 Info 的习惯，能避免大量参数误用。

## 6.4 工作流 JSON、API 格式与本地脚本调用

画布保存的 JSON（UI 格式）包含节点坐标、尺寸、颜色、编组与连线信息，面向编辑器。**API 格式** 只保留执行所需的节点类、输入连接与控件值，面向服务端提交。二者通过菜单 **File → Export (API)** 相互转换；用脚本提交任务前必须先导出 API 格式，不能直接把 UI 格式 POST 给服务端。

服务端主要接口如下：

**表 6-2 常用本地 HTTP 与 WebSocket 接口**

| 接口 | 方法 | 用途 |
|------|------|------|
| `/prompt` | POST | 提交 API 格式工作流，返回 `prompt_id` |
| `/history/{prompt_id}` | GET | 查询执行历史与输出文件名 |
| `/view` | GET | 读取生成的图像或预览，参数含 `filename`、`subfolder`、`type` |
| `/upload/image` | POST | 上传输入图像或遮罩 |
| `/ws` | WebSocket | 接收执行进度、节点状态与完成事件 |

以下示例用 Python 标准库把一份 API 格式工作流提交给本机服务并轮询结果，不依赖第三方库，也不发出外网请求：

```python
import json
import time
import urllib.request

BASE = "http://127.0.0.1:8188"


def post_json(path, payload):
    data = json.dumps(payload).encode("utf-8")
    req = urllib.request.Request(
        BASE + path, data=data, headers={"Content-Type": "application/json"}
    )
    with urllib.request.urlopen(req, timeout=30) as resp:
        return json.loads(resp.read().decode("utf-8"))


def get_json(path):
    with urllib.request.urlopen(BASE + path, timeout=30) as resp:
        return json.loads(resp.read().decode("utf-8"))


def run_workflow(api_json_path):
    with open(api_json_path, encoding="utf-8") as f:
        prompt = json.load(f)
    result = post_json("/prompt", {"prompt": prompt})
    prompt_id = result["prompt_id"]
    while True:
        history = get_json("/history/" + prompt_id)
        if prompt_id in history:
            outputs = history[prompt_id].get("outputs", {})
            return [(node_id, item.get("images", []))
                    for node_id, item in outputs.items() if item.get("images")]
        time.sleep(0.5)
```

调用前需保证 ComfyUI 已在本机 `8188` 端口运行，且 `api_json_path` 指向由 **Export (API)** 导出的文件。返回的 `images` 条目含 `filename`、`subfolder`、`type`，拼接 `/view?filename=...&subfolder=...&type=...` 即可取回图像。生产环境中建议改用 `/ws` 监听进度与错误，避免高频轮询。

## 6.5 本地优先与离线实践

ComfyUI 的开源版本在设计上可以在完全断网的环境运行：模型权重预先下载到 `models/`，自定义节点从受控来源安装并固定版本，工作流以本地 JSON 管理，生成结果写入 `output/`。安装包本身不联网上传生成内容；联网行为主要来自模板下载、模型链接、Manager 注册表查询与显式的 API 节点。

在需要严格离线或数据不出内网的场景，可按以下边界配置：

- 使用本地模型文件，不启用从 Hugging Face 或 Civitai 在线拉取的节点；
- 不在工作流中放置 API 节点、在线字体或远端资源引用；
- 固定 ComfyUI 与自定义节点版本，先在内网环境验证依赖完整性；
- 远程访问仅绑定内网地址（`--listen 192.168.x.x`），不直接暴露到公网；需要外网访问时叠加反向代理与鉴权。

---

# 第七篇 性能调优与故障排查

## 7.1 显存预算与加载策略

一次运行的显存占用由四部分构成：扩散主干权重、文本编码器权重、VAE 权重，以及采样期间的激活张量与潜变量。动态 VRAM 与异步权重卸载会在支持的 NVIDIA／AMD 设备上默认启用，按需把暂时不用的权重移到 CPU 内存，减少常驻显存。

**表 7-1 显存不足时的处置顺序**

| 顺序 | 措施 | 代价 | 适用阶段 |
|------|------|------|----------|
| 1 | 降低分辨率或 `batch_size` | 输出规模变小 | 采样前 |
| 2 | 关闭其他占用 GPU 的进程 | 无 | 全程 |
| 3 | 使用分离式加载与 FP8／BF16 权重 | 可能轻微影响细节 | 模型加载 |
| 4 | `--reserve-vram 2` 为系统预留显存 | 可用显存略减 | 启动参数 |
| 5 | `--lowvram`／`--novram` | 卸载增加，速度下降 | 启动参数 |
| 6 | `--cpu-vae` 或分块 VAE 解码 | 解码变慢 | 解码阶段 |
| 7 | `--cache-none`／`--disable-smart-memory` | 重复计算增多 | 启动参数 |
| 8 | `--cpu` | 速度极慢，仅作兜底 | 无 GPU 时 |

VRAM 模式参数 `--gpu-only`、`--highvram`、`--lowvram`、`--novram`、`--cpu` 彼此互斥，一次只能选一个。动态 VRAM 已启用时 `--lowvram` 不产生额外效果；`--novram` 用于 `--lowvram` 仍不足的情形。`--fp16-vae` 有黑图风险，排查黑图时改为 `--fp32-vae` 或 `--cpu-vae`。

## 7.2 启动参数速查

**表 7-2 高频启动参数**

| 参数 | 作用 |
|------|------|
| `--listen [IP]` | 监听地址；不写 IP 时监听全部 IPv4／IPv6 接口，可供局域网访问 |
| `--port 8188` | 指定端口，默认 8188 |
| `--disable-auto-launch` | 启动时不自动打开浏览器，适合服务器模式 |
| `--lowvram`／`--novram`／`--highvram`／`--cpu` | 显存运行模式，互斥 |
| `--reserve-vram 2` | 为操作系统预留 2 GB 显存 |
| `--fp16-unet`／`--bf16-unet`／`--fp8_e4m3fn-unet` | 扩散主干精度，组内互斥 |
| `--fp32-vae`／`--cpu-vae` | VAE 精度与放置位置，常用于黑图与解码 OOM |
| `--preview-method auto` | 采样预览方法，可选 `none`、`auto`、`latent2rgb`、`taesd` |
| `--cache-none`／`--cache-lru N`／`--cache-classic` | 缓存策略，互斥 |
| `--use-split-cross-attention` | 使用手写 split attention，绕开特定平台的 SDPA／cuDNN 问题 |
| `--cuda-device all` | Windows 多卡环境下恢复所有可见 GPU |
| `--output-directory PATH`／`--models-directory PATH` | 覆盖默认输出与模型目录 |

完整列表以本地 `python main.py --help` 为准。社区流传的「一键加速参数」往往适得其反；官方性能排查建议只保留网络与显存适配所必需的少量参数，优先通过更新 PyTorch 与显卡驱动获得收益。

## 7.3 常见错误诊断矩阵

**表 7-3 症状、根因与首轮修复**

| 症状 | 常见根因 | 首轮修复 |
|------|----------|----------|
| `CUDA out of memory` 或系统冻结 | 分辨率、batch 或模型栈超出显存 | 降分辨率与 batch，关闭其他 GPU 程序，启用低显存模式 |
| `Required input missing` | 节点必填输入未连线 | 按报错中的节点名与输入名补齐连线 |
| `Can't Find Custom Node`／红色缺失节点 | 自定义节点未安装、已更名或 ComfyUI 版本过旧 | Manager 一键安装缺失节点；同步更新核心与扩展 |
| `xxx.safetensors is missing` | 权重不在对应分类目录，或文件名不一致 | 放入报错所指目录，按 `R` 刷新或重启 |
| 生成纯黑图或偏色 | VAE 与模型不匹配、FP16 VAE 溢出、条件链错误 | 换匹配 VAE，试 `--fp32-vae`／`--cpu-vae`，临时绕过超分节点 |
| `Torch not compiled with CUDA enabled` | PyTorch wheel 与显卡后端不匹配 | NVIDIA 重装 CUDA 版 wheel；Intel 改装 XPU 版，勿装 CUDA 包 |
| GPU 未被识别 | 驱动过旧、多卡可见性限制或后端未就绪 | `nvidia-smi` 核查驱动，升级 PyTorch，Windows 多卡试 `--cuda-device all` |
| Blackwell 显卡首个 attention 层报错 | PyTorch 默认 SDPA 选中 cuDNN 且无有效执行计划 | 确认 CUDA 12.8+ PyTorch，启动加 `--use-split-cross-attention` |
| 生成明显变慢 | 频繁权重卸载、缓存被关、GGUF 转换开销、驱动过旧 | 更新 PyTorch 与驱动，移除 GGUF 节点与模型，减少同时加载的模型数 |
| 改动参数后出图不变 | seed 固定且上游命中缓存、连线未接到实际生效控件 | 检查连线与 `control_after_generate`，以 `--cache-none` 重启验证 |

## 7.4 系统化排查流程

遇到运行失败时，按固定顺序缩小范围，可避免盲目重装：

1. 点击报错弹窗的 **Show report**，记录异常类型、涉及节点名与缺失输入／文件名。
2. 用内置默认工作流跑一张图。默认工作流通过，说明核心与后端正常，问题集中在模型或自定义节点。
3. 暂时禁用全部自定义节点后重跑原工作流。禁用后恢复，逐个排查扩展及依赖版本；禁用后仍失败，转向核心与模型。
4. 核对模型文件所在目录、文件名与加载节点类型，确认模型家族与节点匹配。
5. 查看启动终端与浏览器控制台（F12 → Console）的完整报错，必要时提供最小可复现工作流 JSON。

提交问题报告前应准备：操作系统、ComfyUI 版本、Python 与 PyTorch 版本、GPU 型号与驱动、安装形态、复现步骤、终端完整报错与工作流 JSON。核心问题报至 ComfyUI 仓库，桌面版问题报至 Comfy-Desktop 仓库，前端问题报至 ComfyUI_frontend 仓库，自定义节点问题联系对应作者。

## 7.5 性能实测方法

对比优化效果需要控制变量，否则显存缓存与随机性会掩盖真实差异。可复现的实测流程如下：

1. 固定工作流 JSON、模型文件、分辨率、`steps`、`cfg`、`sampler_name`、`scheduler` 与 `seed`；把 `control_after_generate` 设为 `fixed`。
2. 服务重启后先跑一次预热，让模型加载与缓存进入稳定状态，再记录后续 3–5 次运行时间。
3. 分别记录排队等待、模型加载、采样执行与 VAE 解码耗时；ComfyUI 终端与右侧面板的节点执行信息可辅助定位瓶颈。
4. 用系统监控记录峰值显存与峰值内存，区分采样 OOM 与解码 OOM。
5. 每次只改变一个变量（例如精度、启动参数或 VAE），在相同输入下比较耗时与画质，避免多参数同时变动造成误判。

---

# 附录 A 术语、误区与练习

## A.1 术语对照

**表 A-1 核心术语对照**

| 术语 | 含义 |
|------|------|
| 节点（Node） | 完成单一处理步骤的模块，含输入、输出与控件 |
| 连线（Link） | 在同色端口之间传递特定类型数据的有向连接 |
| 工作流（Workflow） | 由节点与连线组成的有向无环图，可序列化为 JSON |
| 检查点（Checkpoint） | 把扩散主干、文本编码器与 VAE 打包在一起的权重文件 |
| 潜变量（Latent） | VAE 压缩后的低维表示，扩散采样实际作用的对象 |
| 条件（Conditioning） | 提示词经文本编码器转换后的张量，可叠加区域或 ControlNet |
| 采样器（Sampler） | 按给定方程逐去噪更新潜变量的算法 |
| 调度器（Scheduler） | 决定各步噪声水平 sigma 的序列 |
| CFG | Classifier-Free Guidance，条件引导强度系数 |
| Denoise | 图生图或二次采样中重新注入噪声的比例 |
| VAE | Variational Autoencoder，负责像素图与潜变量之间转换 |
| LoRA | Low-Rank Adaptation，以低秩增量微调主干与文本理解的小型权重 |
| ControlNet | 以边缘、深度、姿态等空间条件约束生成的附加网络 |
| 部分执行 | 只重算输入或参数发生变化的节点及其下游的机制 |
| API 格式 | 去除坐标与样式信息、供 `/prompt` 提交的精简工作流 JSON |

## A.2 常见误区

**「分辨率越高画质越好」。** 超出模型训练基准分辨率直接生成，常导致主体重复与结构松散。先按基准分辨率定构图，再做潜空间二次采样或超分，质量更稳定。

**「CFG 越大越贴合提示词」。** 过高的 CFG 会造成过饱和、纹理烧焦与构图僵硬；FLUX 类模型通常在 1–3.5 区间工作，沿用 SDXL 的 7–8 反而劣化。

**「seed 固定就一定能复现」。** 采样器若带随机性（如 `euler_ancestral`、`dpmpp_2m_sde`），或工作流中混用了未固定 seed 的节点，复现仍会漂移；缓存策略与驱动版本变化也可能带来细微差异。

**「装了模型却下拉框里看不到」。** 文件放错分类目录、扩展名不受支持、ComfyUI 未刷新或模型文件损坏，均会导致列表缺失。按 `R` 刷新并核对目录与文件名。

**「自定义节点报缺失就是 ComfyUI 坏了」。** 多数导入工作流报错来自第三方节点未安装或版本不匹配。先用默认工作流验证核心，再处理扩展。

**「GGUF 是官方原生支持的省显存格式」。** ComfyUI 不原生支持 GGUF，需要额外自定义节点；官方性能建议优先使用原生 FP8 等格式。

## A.3 学习检查清单

- 能分别说明 `MODEL`、`CLIP`、`VAE`、`CONDITIONING`、`LATENT`、`IMAGE`、`MASK` 七类数据的来源与去向。
- 能从空白画布独立搭出 7 节点文生图工作流，并解释每条连线的作用。
- 能按显存大小选择分辨率、精度与卸载策略，定位 OOM 发生在采样还是解码阶段。
- 能区分一体化 checkpoint 与分离式加载，正确摆放各类模型文件。
- 能搭建图生图、局部重绘与高清修复，并解释 `denoise` 在三处的取值差异。
- 能为 ControlNet 选择匹配模型家族的权重，并调节 `strength` 与生效区间。
- 能导出 API 格式工作流，通过本机 `/prompt` 接口提交并取回结果。
- 能按「默认工作流 → 禁用自定义节点 → 查报错 → 最小复现」的顺序排障。

## A.4 自测题

1. 文生图工作流中，为什么 `KSampler` 的输出不能直接接 `Save Image`？
2. 只改动负向提示词并重新运行，哪些节点会重算，哪些会命中缓存？
3. `denoise = 0.5` 出现在图生图与高清修复二次采样中，两者的语义是否相同？
4. 把 SD 1.5 的 ControlNet 权重放进 `models/controlnet` 后用于 SDXL，会出现什么问题？
5. 分辨率从 512×512 提到 1024×1024，潜变量面积与采样计算量约变为多少倍？
6. API 格式与 UI 格式的工作流 JSON 有什么区别？直接 POST UI 格式会发生什么？
7. 生成纯黑图，且已确认提示词与 seed 正常，应按什么顺序排查？
8. 在 Windows 便携版中为自定义节点安装 `requirements.txt`，为什么不能用系统 `python`？

答案要点：1. `KSampler` 输出的是 `LATENT`，需经 `VAE Decode` 转成 `IMAGE`。2. 负向 `CLIP Text Encode` 及其下游 `KSampler`、`VAE Decode`、`Save Image` 重算；`Load Checkpoint`、`Empty Latent Image` 与正向编码命中缓存。3. 数值含义相同（噪声注入比例），但作用对象不同：图生图作用于原图编码后的潜变量，高清修复作用于放大后的潜变量。4. 架构不匹配，轻则引导失效、画面异常，重则加载报错。5. 潜变量边长翻倍，面积与计算量约增至四倍。6. API 格式不含坐标与样式并采用节点输入映射；直接 POST UI 格式通常校验失败。7. 核对 VAE 匹配 → 试 `--fp32-vae`／`--cpu-vae` → 临时绕过超分与自定义后处理 → 检查条件链与模型文件完整性。8. 便携版使用自带解释器 `python_embeded\python.exe`，装进系统 Python 对便携版运行环境无效。

---

# 附录 L 版本脉络与参考资料

## L.1 能力与形态演进

**表 L-1 ComfyUI 关键能力脉络**

| 阶段 | 代表性能力 | 使用提示 |
|------|------------|----------|
| 早期 | 节点式 SD 1.5 管线：`Load Checkpoint`＋双 `CLIP Text Encode`＋`KSampler`＋`VAE Decode` | 理解这一骨架即可迁移至多数新模型 |
| 扩展期 | 社区自定义节点生态、ComfyUI-Manager、ControlNet、AnimateDiff 与各类后处理包 | 依赖安装必须使用 ComfyUI 自身 Python 环境 |
| 多模型期 | SDXL 双编码器、分离式 UNet／CLIP／VAE、LoRA 叠加、FP8 权重 | 以官方模板确认文件配对 |
| 平台化 | Comfy Desktop、Comfy Cloud、内置模板库、API 节点、Subgraph 与 App Mode | 本地与云端共用工作流 JSON，联网功能按任务显式启用 |
| 工程化 | 动态 VRAM 与异步卸载、`extra_model_paths.yaml`、API 部署与工作流元数据 | 多版本共存时优先使用快照与固定依赖 |

ComfyUI 的界面与参数迭代较快，具体菜单名、快捷键和启动参数以当前版本的官方文档与 `python main.py --help` 为准。

## L.2 官方文档索引

**表 L-2 官方资料入口**

| 主题 | 入口 |
|------|------|
| 文档首页与中文入口 | `https://docs.comfy.org/zh` |
| 手动安装与启动参数 | `https://docs.comfy.org/installation/manual_install`、`https://docs.comfy.org/development/comfyui-server/startup-flags` |
| Comfy Desktop | `https://docs.comfy.org/zh/installation/desktop/overview` |
| 第一个工作流 | `https://docs.comfy.org/get_started/first_generation` |
| 工作流、节点与连线 | `https://docs.comfy.org/basic-concepts/workflow`、`https://docs.comfy.org/basic-concepts/links` |
| 模型与自定义节点 | `https://docs.comfy.org/basic-concepts/models`、`https://docs.comfy.org/basic-concepts/custom-nodes` |
| 界面总览 | `https://docs.comfy.org/interface/overview` |
| 故障排查 | `https://docs.comfy.org/troubleshooting/overview` |

## 参考文献

[1] Comfy Org. ComfyUI 官方文档：工作流、节点与连线. https://docs.comfy.org/basic-concepts/workflow

[2] Comfy Org. Your First Image in ComfyUI: Build a Text-to-Image Workflow. https://docs.comfy.org/get_started/first_generation

[3] Comfy Org. Install ComfyUI Manually (Windows, macOS, Linux). https://docs.comfy.org/installation/manual_install

[4] Comfy Org. Comfy Desktop Overview. https://docs.comfy.org/zh/installation/desktop/overview

[5] Comfy Org. Comfy Cloud: run ComfyUI in your browser. https://docs.comfy.org/get_started/cloud

[6] Comfy Org. ComfyUI Interface Overview. https://docs.comfy.org/interface/overview

[7] Comfy Org. ComfyUI Links: How Node Connections Work. https://docs.comfy.org/basic-concepts/links

[8] Comfy Org. ComfyUI Models: Files, Folders, and Loader Nodes. https://docs.comfy.org/basic-concepts/models

[9] Comfy Org. Custom Nodes. https://docs.comfy.org/basic-concepts/custom-nodes

[10] Comfy Org. Startup Flags reference. https://docs.comfy.org/development/comfyui-server/startup-flags

[11] Comfy Org. Troubleshooting Overview. https://docs.comfy.org/troubleshooting/overview

[12] Comfy-Org. ComfyUI 源代码仓库. https://github.com/Comfy-Org/ComfyUI

[13] Comfy-Org. ComfyUI-Manager 仓库. https://github.com/Comfy-Org/ComfyUI-Manager

[14] Comfy-Org. ComfyUI_frontend 仓库. https://github.com/Comfy-Org/ComfyUI_frontend
