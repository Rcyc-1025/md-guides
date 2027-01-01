# Git 使用教程（零基础详尽版）

## 导读

Git 是一个「给文件拍历史照片」的工具。它把每一次保存记成一条可追溯、可回退、可分享的记录，让一个人不会把文件改丢，让多个人不会把彼此的成果覆盖掉。

这份教程从「什么是文件、什么是文件夹、怎么打开黑色命令行窗口」讲起，不预设任何计算机基础。每一条命令都给出完整写法、逐字解释和预期输出；涉及风险的操作会明确标出后果与退路。读完并按附录 A.3 练完一遍，可以独立完成本地版本管理、把项目传到网上、从网上取回项目，以及在分支上修改并合并。

**表 0-1 学完后能完成的事**

| 场景 | 对应能力 | 主要命令 |
|------|----------|----------|
| 一个人写文档、做作业、写代码 | 保存历史版本，随时回到任意一天的样子 | `git init`、`git add`、`git commit`、`git log` |
| 改坏了想反悔 | 丢弃改动、撤销提交、找回误删的提交 | `git restore`、`git revert`、`git reflog` |
| 换电脑或交给别人 | 把项目传到网站、在另一台电脑取回 | `git remote add`、`git push`、`git clone` |
| 两人同时改一个项目 | 各开一条分支，改完合并，处理冲突 | `git branch`、`git switch`、`git merge` |
| 不想敲命令 | 使用图形窗口完成同样的事 | GitHub Desktop、VS Code 源代码管理 |

### 如何阅读本教程

1. **按顺序读，不要跳。** 第一篇补的是计算机常识，跳过它会在「路径」「命令行」两处卡住。
2. **命令要一字不差地敲。** 空格、短横线数量、大小写都影响结果；`git status` 与 `git  status` 效果相同，但 `Git Status` 会报错。
3. **代码块里的 `$` 不是要输入的字符。** 它只是表示「这一行是命令」，实际只需输入 `$` 后面的内容。Windows 的 PowerShell 或 CMD 中不会出现 `$` 提示符，直接敲命令正文即可。
4. **先建练习文件夹再试。** 不要在存放重要资料的文件夹里首次尝试 `reset` 或 `clean`。附录 A.3 提供一条安全的练习路线，全程在独立临时目录中完成。
5. **看不懂报错时先跑 `git status`。** 它几乎总能说明当前处在什么状态、下一步该做什么；第八篇给出逐条对照。

---

# 第一篇 先认识电脑与文件

## 1.1 文件、文件夹与后缀名

电脑里的一切资料都以「文件」形式存放。文件有名字，名字最后一段点号后面的部分叫**后缀名**（也叫扩展名），它提示电脑该用什么程序打开。

**表 1-1 常见文件后缀名**

| 后缀名 | 类型 | 常见用途 |
|--------|------|----------|
| `.txt` | 纯文本文件 | 记事本、说明文字、Git 常用它做练习 |
| `.md` | Markdown 纯文本 | 带简单排版标记的文档，本教程就是 `.md` 文件 |
| `.py` | 纯文本代码 | Python 程序源码 |
| `.docx` | 二进制文档 | Word 文档，Git 无法逐行看出改动 |
| `.jpg` / `.png` | 二进制图片 | 照片与截图，Git 能存但看不出「改了哪一笔」 |
| `.zip` | 压缩包 | 打包后的文件，每次改动都会整体变化 |
| `.git` | 特殊文件夹 | Git 存放全部历史记录的地方，不要手动删改 |

**文件夹**（也叫目录）用来装文件和其他文件夹，形成一层套一层的结构，类似现实中的档案柜、档案盒、纸张。Windows 默认隐藏后缀名，容易把 `笔记.txt` 看成 `笔记`，也更难发现 `笔记.txt.docx` 这类误命名；在文件资源管理器的「查看」中勾选「文件扩展名」即可显示。

Git 对**纯文本文件**最有效：它能精确记录哪一行增、哪一行删、谁在何时改的。对图片、Word、压缩包这类二进制文件，Git 只能保存「整份换成了新的一份」，无法展示行级差异，也难以合并两人的修改。

## 1.2 路径：文件到底放在哪里

**路径**就是一份文件在电脑里的完整地址，像邮寄地址一样从大到小写明位置。

- Windows 示例：`D:\workplace\md\Git使用教程.md`，开头的 `D:` 叫盘符，反斜杠 `\` 分隔各级文件夹。
- macOS / Linux 示例：`/Users/Alice/Documents/note.txt`，开头的 `/` 表示整台电脑的最顶层，正斜杠 `/` 分隔各级文件夹。
- **当前所在文件夹**叫「当前目录」或「工作目录」，英文 working directory。命令行一切相对路径都从这里算起。
- `.` 表示当前目录本身，`..` 表示上一级目录，`~` 表示当前用户的主文件夹（Windows 的 `C:\Users\用户名`，macOS 的 `/Users/用户名`）。

路径里有空格或中文时，命令行容易把它拆成两段而报错。解决办法是加英文双引号，例如 `cd "D:\我的 文件夹"`。初学阶段建议练习目录只用英文字母、数字和下划线，如 `git_practice`。

## 1.3 命令行是什么，怎么打开

**命令行**（terminal / shell / 终端）是一个用文字下达指令的窗口，没有按钮和图标。它比鼠标点击更直接，也是 Git 所有教程通用的操作方式。

**表 1-2 打开终端的方法**

| 系统 | 操作步骤 | 说明 |
|------|----------|------|
| Windows 10/11 | 按 `Win + S`，输入 `PowerShell`，回车 | 推荐 PowerShell；也可输入 `cmd` 打开旧版命令提示符 |
| Windows 文件资源管理器 | 进入目标文件夹，在地址栏输入 `powershell` 后回车 | 打开后直接位于该文件夹，省去切换目录 |
| macOS | 按 `Command + 空格`，输入 `终端`（Terminal），回车 | 也可用 Spotlight 搜索「终端」 |
| Linux | 按 `Ctrl + Alt + T` | 多数发行版通用 |

打开后会看到一行提示符，等待输入命令。Windows PowerShell 通常形如 `PS C:\Users\Alice>`；macOS 通常形如 `Alice@Mac ~ %`。每敲完一条命令按回车执行，执行完再出现新的提示符。

## 1.4 三条最基础的命令行操作

**表 1-3 目录操作命令**

| 目的 | Windows PowerShell / CMD | macOS / Linux | 说明 |
|------|--------------------------|---------------|------|
| 显示当前在哪 | `pwd`（PowerShell）或 `cd`（CMD） | `pwd` | 输出完整路径 |
| 列出当前文件 | `dir` | `ls` | 加 `-a` 可看到隐藏文件（含 `.git`） |
| 进入文件夹 | `cd git_practice` | `cd git_practice` | 回到上一级用 `cd ..` |
| 回到主文件夹 | `cd ~` | `cd ~` | 两平台都支持 |
| 新建文件夹 | `mkdir git_practice` | `mkdir git_practice` | 名字不要有空格 |
| 新建空文件 | `New-Item note.txt`（PowerShell）或 `type nul > note.txt`（CMD） | `touch note.txt` | 建好后可用记事本或编辑器填写内容 |

一个完整片段（Windows PowerShell 示例，逐行输入）：

```powershell
# 按顺序逐行输入，每行敲完按回车
cd ~
mkdir git_practice
cd git_practice
pwd
dir
```

执行后 `pwd` 显示类似 `C:\Users\Alice\git_practice`，`dir` 显示空目录。若提示「无法将项识别为 cmdlet」，多半是命令打错，或把 macOS 的 `ls`、`touch` 用在了 PowerShell 中。

## 1.5 代码块怎么读：逐行、任选与整段脚本

本教程的代码块分三类，执行方式不同，动手前先看块内第一行注释或块前的说明：

1. **逐行执行型**：块内每行是一条独立命令，敲完一行按回车、等它执行结束再敲下一行。**不要把多行当成一个整体同时输入**，更不要在写着「修改文件……」「在网页操作」的地方跳过手动步骤直接往下敲。
2. **任选一条型**：块内几条命令解决同一件事的不同情况（如 Windows 与 macOS 写法、安全删除与强制删除），只执行符合自己情况的那一条，其余不要执行。
3. **整段脚本型**：只有附录 A.3 标有 `set -e` 的练习脚本可以整段复制粘贴一次运行；其余命令行代码块均按前两类逐行或择一执行。

判断技巧：看到 `# 按顺序逐行输入` 就是第一类，看到 `# 任选一条` 就是第二类；没有注释的流程块已拆成编号步骤，每个步骤单独给代码块。

## 1.6 纯文本、编码与编辑器

Git 记录的是文字内容。用 Word 保存的 `.docx` 里除了文字，还夹着字体、版式、压缩数据，Git 无法逐行比对；而 `.txt`、`.md`、`.py` 这类纯文本文件只存字符本身，Git 可以逐行记录变化。

**编码**是把字符存成字节的规则。中文经历 GBK、UTF-8 等编码，早期 Windows 记事本默认用 ANSI/GBK，常导致同一份中文文档在不同电脑上乱码。现在统一使用 **UTF-8**，它是网页与开源项目的通用编码。

写 Git 练习文件建议用支持 UTF-8 的编辑器：

- **Visual Studio Code（VS Code）**：免费，右下角可查看并切换 UTF-8，内置 Git 图形界面。
- **Windows 记事本**：Windows 10/11 已支持 UTF-8，保存时确认编码为「UTF-8」，不要选「UTF-8 with BOM」（BOM 会在文件开头多出不可见字符，少数脚本会出错）。
- **macOS 文本编辑**：在「偏好设置 → 打开和保存」中选中「纯文本」与 UTF-8。

**不要**用 Word、WPS 写 Git 要跟踪的纯文本源码或笔记；要管理 Word 文档也可以用 Git，但只能得到「文件整体版本」，不能得到逐行差异。

---

# 第二篇 Git 是什么与装好它

## 2.1 没有 Git 时的文件管理

很多人靠复制文件夹留存版本：

```text
报告.docx
报告_改完.docx
报告_最终版.docx
报告_最终版2.docx
报告_真的最终版.docx
报告_这次不改了.docx
```

问题有四层：一是不知道哪一版最新；二是不知道两版之间到底改了哪里；三是两人同时改一份文件只能靠微信互发、手工拼合；四是误删或覆盖后找不回来。

Git 把这件事换成一套统一机制：每次有意保存一次「版本」，都写清楚改了什么、什么时候改、谁改的；全部历史完整保留，任何一版都能取回；多个人的改动可以按规则合并。

**表 2-1 复制文件夹与 Git 的对照**

| 维度 | 手工复制文件夹 | Git |
|------|----------------|-----|
| 版本命名 | 靠人想名字，容易乱 | 自动编号，附提交信息与时间戳 |
| 差异查看 | 逐个打开文件肉眼比对 | 一行命令列出增删的每一行 |
| 回退 | 找到旧文件手动覆盖 | 一条命令回到任意提交 |
| 多人协作 | 互传文件、手工合并 | 分支与合并，冲突有明确标记 |
| 存储空间 | 每版一整份拷贝 | 只存变化部分与压缩快照 |
| 出错成本 | 覆盖后常无法恢复 | 只要提交过，通常能从历史找回 |

## 2.2 三个核心概念：仓库、提交、快照

- **仓库**（repository，简称 repo）：一个被 Git 管理的文件夹。里面有一个隐藏的 `.git` 子文件夹，历史记录全放在这里；删掉 `.git`，这个文件夹就只剩普通文件，不再是仓库。
- **提交**（commit）：一次「正式存档」动作，相当于按一次确认快门。每次提交生成一个独一无二的编号（40 位十六进制字符串，如 `a3f9c2e...`，日常只用前 7–8 位），并附带提交说明。
- **快照**（snapshot）：提交时 Git 记录下整个项目此刻的样子。文件没变的部分直接沿用上一次，只保存变动内容，所以既快又省空间。

把 Git 想成「带时间轴的相册」：不是给每页纸拍一张照片，而是给「整本册子当前的完整状态」拍一张；翻到任意一张，册子就恢复成那天的样子。

## 2.3 安装 Git

**表 2-2 各系统安装方式**

| 系统 | 方法 | 关键点 |
|------|------|--------|
| Windows | 下载 Git for Windows 安装包（git-scm.com），双击默认选项安装 | 安装器自带 Git Bash，可一路「Next」；编辑器可选 VS Code 或默认 Vim |
| macOS | 安装 Xcode Command Line Tools：终端输入 `xcode-select --install` 后按提示确认 | 或用 Homebrew 执行 `brew install git` |
| Linux (Debian/Ubuntu) | `sudo apt update && sudo apt install git` | 需要管理员权限 |
| Linux (Fedora) | `sudo dnf install git` | 需要管理员权限 |

安装完成后**关掉旧终端、重新打开一个新窗口**，输入：

```bash
git --version
```

看到 `git version 2.x.x`（或更高）即安装成功。若提示「不是内部或外部命令」，检查是否装完、是否重开了终端；Windows 上可重启一次电脑让环境变量生效。

## 2.4 第一次使用前的身份设置

Git 会在每次提交里写入「谁提交的」。首次安装后需要告诉它名字与邮箱，只需设置一次，之后全局生效：

```bash
# 按顺序逐行输入，每行敲完按回车
git config --global user.name "Zhang San"
git config --global user.email "zhangsan@example.com"
git config --global init.defaultBranch main
```

逐条解释：

- `git config`：修改 Git 配置；`--global` 表示对这台电脑上所有仓库生效；去掉 `--global` 则只对当前仓库生效。
- `user.name`：显示名，可用中文或拼音，写自己真实可辨识的名字即可。
- `user.email`：邮箱地址，不必与网上账号一致，但建议与托管平台注册邮箱一致，便于贡献记录归属。
- `init.defaultBranch main`：新建仓库时默认分支叫 `main`，与目前主流平台保持一致。

再设置两条减少跨平台麻烦的选项：

```bash
# 按顺序逐行输入，每行敲完按回车
git config --global core.quotepath false
git config --global core.autocrlf input
```

`core.quotepath false` 让中文文件名在输出里正常显示而不是乱码转义；`core.autocrlf input` 减少 Windows 与 macOS/Linux 换行符差异带来的整文件「被改动」误报（Windows 用户若与纯 Windows 团队协作，也可用 `true`；macOS/Linux 用 `input` 即可）。

查看当前生效配置：

```bash
git config --global --list
```

## 2.5 三个区域与四种状态

这是全篇最关键的一张图。Git 把一次保存分成三个摆放位置：

```text
你的文件夹               暂存区（待提交清单）           版本库（历史档案）
┌──────────────┐        ┌──────────────┐           ┌──────────────┐
│ 工作区        │  add   │  Stage/Index │  commit   │  .git 历史    │
│ 直接编辑的文件 │ ─────► │ 挑好的改动    │ ────────► │ 一条条提交    │
└──────────────┘        └──────────────┘           └──────────────┘
      ◄──────────────── restore ────────────────────────┘
```

**表 2-3 三个区域与对应命令**

| 区域 | 英文 | 通俗解释 | 进出命令 |
|------|------|----------|----------|
| 工作区 | working tree | 你眼睛看得到、编辑器直接改的文件夹内容 | 编辑文件即改变 |
| 暂存区 | staging area / index | 提交前的「待办清单」，只放这次想存档的改动 | `git add` 放入；`git restore --staged` 撤出 |
| 版本库 | repository / `.git` | 永久历史档案，按提交编号保存 | `git commit` 写入；`git restore` 取回 |

文件由此呈现四种状态：

1. **未跟踪（untracked）**：新文件，Git 从没见过它，尚未纳入管理。
2. **已修改（modified）**：以前提交过，现在内容变了，还没放进暂存区。
3. **已暂存（staged）**：改动已 `git add`，等待提交。
4. **已提交（committed）**：改动已存入版本库，工作区与历史一致，此时 `git status` 显示工作区干净（nothing to commit）。

为什么中间要多一个暂存区？因为可以「改了五个文件，但这次只存档其中两个」，其余留到下一次提交；也方便提交前用 `git diff --staged` 复核一遍到底要存什么。

---

# 第三篇 本地第一次提交

## 第三篇导引

下面用一条完整链路把第一份文件存进 Git。请严格按顺序执行，每一步都用 `git status` 观察变化。

## 3.1 建练习目录并初始化

```bash
# 按顺序逐行输入，每行敲完按回车
cd ~
mkdir git_practice
cd git_practice
git init
```

`git init` 输出类似 `Initialized empty Git repository in C:/Users/Alice/git_practice/.git/`。它在当前目录建立隐藏的 `.git` 文件夹，从此这里就是仓库。

查看隐藏文件夹：Windows PowerShell 用 `dir -Force` 或 `dir -Hidden`，macOS/Linux 用 `ls -a`，都能看到 `.git`。**不要手动删除或改名 `.git`。**

若 `git status` 显示 `On branch master`，说明没做 2.4 的默认分支设置，或安装的是较老版本；补跑 `git config --global init.defaultBranch main` 后，新建仓库用 `git init -b main` 显式指定分支名即可，不影响已有仓库。

若目录已经初始化过，再执行 `git init` 不会损坏历史，只会提示「Reinitialized existing Git repository」。

## 3.2 查看状态：`git status`

```bash
git status
```

空仓库输出大致如下：

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

其中 `On branch main` 说明当前在 `main` 分支；`No commits yet` 说明还没有任何提交。

用编辑器在 `git_practice` 中新建 `note.txt`，内容为两行中文：

```text
今天开始学习 Git。
第一行练习内容。
```

再跑 `git status`：

```text
On branch main
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        note.txt

nothing added to commit but untracked files present (use "git add" to track)
```

`Untracked files`（未跟踪文件）下出现 `note.txt`，表示 Git 发现了它，但还没纳入版本管理。

## 3.3 加入暂存区：`git add`

```bash
git add note.txt
```

再看 `git status`：

```text
On branch main
No commits yet
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   note.txt
```

`Changes to be committed` 表示文件已在暂存区，等待提交。常用变体：

| 写法 | 作用 |
|------|------|
| `git add note.txt` | 只添加指定文件 |
| `git add .` | 添加当前目录及子目录内所有变动（最常用，需先配好 `.gitignore`） |
| `git add -A` | 添加整个仓库内所有变动，包括被删除的文件 |
| `git add *.md` | 添加所有 `.md` 结尾的文件 |

**表 3-1 `git status` 常见输出解读**

| 输出片段 | 含义 | 下一步 |
|----------|------|--------|
| `Untracked files:` | 有新文件未被跟踪 | `git add 文件名` |
| `Changes not staged for commit:` | 已跟踪文件被改动，未放入暂存区 | `git add 文件名` 或 `git restore 文件名` |
| `Changes to be committed:` | 改动已在暂存区 | `git commit -m "说明"` |
| `nothing to commit, working tree clean` | 无待提交改动 | 无需操作 |

## 3.4 提交：`git commit`

```bash
git commit -m "第一次提交：新建 note.txt"
```

`-m` 后面是本次提交的说明文字，用英文双引号包住。成功输出类似：

```text
[main (root-commit) 4b12a9c] 第一次提交：新建 note.txt
 1 file changed, 2 insertions(+)
 create mode 100644 note.txt
```

其中 `4b12a9c` 是提交编号的前 7 位；`1 file changed, 2 insertions(+)` 表示 1 个文件变动、新增 2 行。

若执行 `git commit` 时忘了写 `-m`，Git 会打开一个文本编辑器等待输入说明并保存退出，新手容易卡在这里。按 `Ctrl + C` 退出后重新用 `git commit -m "..."` 即可；若已经误提交了空说明，用第四篇的 `git commit --amend -m "正确说明"` 补改。

## 3.5 查看历史：`git log`

```bash
git log
```

输出包含提交编号、作者、日期与说明。按 `q` 退出分页显示。更简洁的两种写法：

```bash
# 两种写法任选一条执行
git log --oneline
git log --oneline --graph --decorate
```

`--oneline` 每条提交压成一行；`--graph` 在有多个分支时画出分叉线条；`--decorate` 显示分支与标签名称。

## 3.6 修改文件、看懂差异、再提交一次

用编辑器把 `note.txt` 改成：

```text
今天开始学习 Git。
第一行练习内容。
新增第三行：提交之后仍然可以继续改。
```

先查看还没暂存的差异：

```bash
git diff
```

输出中 `-` 开头是删除的行，`+` 开头是新增的行，行首 `@@` 是位置提示。此时 `git status` 显示 `Changes not staged for commit`。

再依次执行：

```bash
# 按顺序逐行输入，每行敲完按回车
git add note.txt
git diff --staged
git commit -m "补充第三行说明"
git log --oneline
```

现在历史里有两条提交，后一条在前。`git diff` 看「工作区与暂存区」的差别，`git diff --staged` 看「暂存区与最后一次提交」的差别，`git show 提交编号` 看某次提交具体改了什么。

## 3.7 提交信息怎么写

一条好的提交说明让三个月后的自己一眼看懂当时动机。约定俗成的格式是「类型: 简短说明」，控制在 50 字以内：

| 类型 | 用途 | 示例 |
|------|------|------|
| `feat` | 新增功能或内容 | `feat: 增加第二章练习题` |
| `fix` | 修复错误 | `fix: 修正表格列数错位` |
| `docs` | 只改文档 | `docs: 补充安装常见问题` |
| `style` | 排版、空格、格式，不改语义 | `style: 统一标题层级` |
| `refactor` | 结构调整，行为不变 | `refactor: 拆分配置函数` |
| `chore` | 杂项维护 | `chore: 更新忽略规则` |

避免「改了一下」「asdf」「更新文件」这类无信息量的说明；一次提交只做一件相关的事，改动过大时拆成多次提交，回退时才不会误伤其他内容。

---

# 第四篇 撤回与后悔药

Git 的价值有一半在于「允许反悔」。不同反悔对应不同命令，选错可能把还没保存的改动永久丢掉，所以先看清楚改动目前停在哪个区域。

## 4.1 丢弃工作区里还没暂存的修改

文件改乱了，想恢复到上一次提交或暂存时的样子：

```bash
# 按目的任选一条执行，不要两条一起敲
git restore note.txt
git restore .
```

`git restore note.txt` 只恢复指定文件；`git restore .` 恢复当前目录所有已跟踪文件的未暂存改动。**这条命令不可撤销**：未提交的内容一旦被覆盖就找不回来了。执行前先用 `git diff` 确认那些改动确实不要。

旧教程中常见 `git checkout -- note.txt`，作用相同；新版本推荐语义更明确的 `git restore`。

## 4.2 把文件从暂存区撤出来

已经 `git add` 了，但反悔不想这次提交：

```bash
# 按目的任选一条执行，不要两条一起敲
git restore --staged note.txt
git restore --staged .
```

它只把暂存区清回工作区，**不会删除你在文件里写的内容**；文件仍然是「已修改」状态。等价旧写法是 `git reset HEAD note.txt`。

一个边界情况：仓库**还没有任何提交**时，`git restore --staged` 会因为找不到 `HEAD` 而报 `fatal: could not resolve 'HEAD'`。此时改用 `git rm --cached note.txt`（同样只移出暂存区、保留磁盘文件），或先做一次提交再使用 `restore`。

## 4.3 修改最后一次提交

刚提交完发现说明打错、漏加一个文件：

```bash
# 按顺序逐行输入，每行敲完按回车
git add 漏掉的文件.txt
git commit --amend -m "修正后的提交说明"
```

`--amend` 不是新增一条提交，而是把新内容合并进最后一条提交、生成新的提交编号。规则：只用于「还没推送到网上」「只有自己在用」的最后一条提交；已经推给别人后再 amend，会让别人的历史与你的对不上。

## 4.4 回退到历史提交：`git reset` 三种模式

先取提交编号：

```bash
git log --oneline
```

假设输出为：

```text
c3f9a1b 第三次提交
b2e8d4c 第二次提交
a1b2c3d 第一次提交
```

想把项目退回到 `b2e8d4c`，有三种强度：

**表 4-1 `git reset` 三种模式对照**

| 模式 | 版本库历史 | 暂存区 | 工作区文件 | 适用场景 |
|------|------------|--------|------------|----------|
| `git reset --soft b2e8d4c` | 退到目标提交 | 保留后续改动（已暂存） | 完全不动 | 撤销最近几次提交，但把改动重新整理后再提交 |
| `git reset --mixed b2e8d4c`（默认） | 退到目标提交 | 清空，改动变回未暂存 | 完全不动 | 撤销提交并重新挑选要提交的内容 |
| `git reset --hard b2e8d4c` | 退到目标提交 | 清空 | 强制改回目标提交时的内容 | 确认要彻底丢弃后续所有改动，风险最高 |

`--hard` 会覆盖工作区里未提交的改动，且这些改动**不进入历史、无法通过 reflog 找回**。执行前务必先 `git status`，必要时把重要改动复制到别处备份。

## 4.5 找回「被回退掉」的提交：`git reflog`

`git reset --hard` 之后后悔了，只要曾经提交过，仍可找回：

```bash
git reflog
```

`reflog` 记录 HEAD 指针每一次移动，包括被 `reset` 掉的提交编号。找到目标编号后：

```bash
git reset --hard c3f9a1b
```

项目恢复到 `c3f9a1b` 那一刻。注意 `reflog` 只记本地操作，未提交的内容不在其中；本地仓库被整个删除或超过清理周期（默认约 90 天）后也无法靠它恢复。

## 4.6 安全地撤销一条旧提交：`git revert`

若提交已经推送到网上、别人可能已经取用过，就不要改写历史（`reset`/`amend`），而用「再提交一条反向改动」的方式撤销：

```bash
git revert c3f9a1b
```

Git 会自动生成一条新提交，内容恰好抵消 `c3f9a1b` 的改动；原提交仍在历史中，团队协作不会错乱。若自动抵消时遇到冲突，按第六篇的冲突步骤处理后执行 `git revert --continue`，或 `git revert --abort` 放弃。

## 4.7 忽略文件：`.gitignore`

有些文件不该进仓库：临时文件、缓存、日志、编译产物、本机专属配置、含密码的配置文件。在仓库根目录新建 `.gitignore`（注意开头的点，文件名没有后缀），每行一条规则：

```gitignore
# 这是注释，井号开头
*.log
*.tmp
__pycache__/
.DS_Store
Thumbs.db
.env
build/
dist/
```

**表 4-2 `.gitignore` 常见规则写法**

| 写法 | 含义 |
|------|------|
| `*.log` | 忽略任意目录下所有 `.log` 结尾的文件 |
| `!important.log` | 例外：仍然跟踪名为 `important.log` 的文件 |
| `cache/` | 忽略任意层级名为 `cache` 的文件夹及其内容 |
| `/config.local.ini` | 只忽略仓库根目录下的这个文件 |
| `docs/*.tmp` | 只忽略 `docs/` 一层内的 `.tmp` 文件 |
| `.env` | 忽略环境变量文件，常用于防止密钥泄露 |

一个容易踩的坑：**已经被 Git 跟踪过的文件，写进 `.gitignore` 不会自动停止跟踪**。需要先从索引移除（保留磁盘文件）：

```bash
# 按顺序逐行输入，每行敲完按回车
git rm --cached 文件名
git commit -m "chore: 停止跟踪误加入的文件"
```

`git rm --cached` 只从版本管理清单里拿掉，不删你电脑上的文件；`git rm 文件名` 则会连磁盘文件一起删除，两者差别很大。

**表 4-3 后悔药速查矩阵**

| 我想做的事 | 改动位置 | 命令 | 是否可恢复 |
|------------|----------|------|------------|
| 撤销刚写、还没 `add` 的改动 | 工作区 | `git restore 文件` | 否 |
| 撤销 `git add`，保留文件内容 | 暂存区 | `git restore --staged 文件` | 是（内容还在） |
| 改最后一条提交的说明 | 版本库 | `git commit --amend -m "新说明"` | 可从 reflog 找回旧提交 |
| 退回历史版本并彻底丢弃后续 | 全部三区 | `git reset --hard 编号` | 已提交部分可用 reflog 找回 |
| 撤销已推送的旧提交 | 版本库 | `git revert 编号` | 是（再 revert 回来） |
| 找丢失的提交编号 | 引用日志 | `git reflog` | 不适用 |

---

# 第五篇 远程仓库与上网协作

## 5.1 本地与远程：两份副本怎么同步

前面所有操作都在自己电脑内完成。要把项目备份到网上或交给别人，就需要一个**远程仓库**——托管在网站上的同一份 Git 仓库。

```text
你的电脑（本地仓库）                       网站上的仓库（远程仓库）
┌──────────────────┐   git push 上传  ┌──────────────────┐
│  .git + 工作区     │ ──────────────► │  远端 .git        │
│                  │ ◄────────────── │  其他人也能访问   │
└──────────────────┘   git pull 下载  └──────────────────┘
```

- `push`（推送）：把本地的新提交上传到远程。
- `pull`（拉取）：把远程的新提交下载到本地并合并。
- `clone`（克隆）：把整个远程仓库第一次完整复制到自己电脑，自带全部历史。

**Git 本身不需要联网**；只有 `push`、`pull`、`clone`、`fetch` 这些与远程交互的命令才需要网络。

## 5.2 选择托管平台并建仓库

**表 5-1 常见代码托管平台**

| 平台 | 网址 | 特点 | 适合 |
|------|------|------|------|
| GitHub | github.com | 全球最大开源社区，生态最全 | 开源项目、国际协作 |
| Gitee（码云） | gitee.com | 国内访问快，中文界面 | 国内团队、网络条件受限时 |
| GitLab | gitlab.com 或自建 | 可私有部署，内置 CI/CD | 企业内网 |

注册账号后点击「新建仓库（New repository）」，填三项：

1. **仓库名**：如 `git_practice`，建议英文、数字、连字符，不要空格。
2. **公开 / 私有**：公开仓库任何人都能看到并下载；私有仓库只有你和受邀者可见。含私密信息一律选私有。
3. **是否勾选「初始化 README / .gitignore / license」**：如果本地已经有提交，建议**不要勾选**，否则远程会先产生一条本地没有的提交，第一次推送容易遇到「历史不相关」的报错。

创建后网页会显示仓库地址，形如 `https://github.com/你的用户名/git_practice.git`，记下它。

## 5.3 HTTPS 与 SSH：两种连接方式的差别

**表 5-2 HTTPS 与 SSH 对照**

| 维度 | HTTPS | SSH |
|------|-------|-----|
| 地址样式 | `https://github.com/用户名/仓库.git` | `git@github.com:用户名/仓库.git` |
| 身份验证 | 每次推送输入用户名与「个人访问令牌」（不是登录密码） | 配置一次密钥后免输密码 |
| 初次配置 | 零配置，复制地址即用 | 需生成密钥对并把公钥贴到网站 |
| 适合 | 刚上手、临时电脑 | 长期在自己的电脑上用 |

**HTTPS 方式的注意点**：GitHub、Gitee 等平台已不接受用账号登录密码推送，需要在网站「设置 → 开发者设置 → 个人访问令牌（Personal Access Token）」生成令牌，勾选仓库读写权限，推送时把它粘贴到密码位置。令牌只显示一次，应妥善保存，不能写进代码或提交里。

**SSH 方式的一次性配置**（以 Windows PowerShell / macOS 终端为例）：

第 1 步，生成密钥对（一路回车使用默认设置即可；若已有密钥，会询问是否覆盖，选 `n` 并跳过生成）：

```bash
ssh-keygen -t ed25519 -C "zhangsan@example.com"
```

生成两个文件：`~/.ssh/id_ed25519`（私钥，**绝不发给任何人**）与 `~/.ssh/id_ed25519.pub`（公钥，可以贴到网站）。

第 2 步，复制公钥内容到剪贴板：

```bash
# 按系统任选一条执行，不要两条一起敲
# Windows PowerShell
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
# macOS
pbcopy < ~/.ssh/id_ed25519.pub
```

第 3 步，在网站「设置 → SSH 密钥（SSH and GPG keys）→ 新建 SSH 密钥」中粘贴保存，标题写这台电脑的名字，如 `Alice-Windows`。

第 4 步，测试连接：

```bash
ssh -T git@github.com
```

看到 `Hi 用户名! You've successfully authenticated` 即成功（Gitee 把域名换成 `git@gitee.com`）。

## 5.4 关联远程仓库

在本地仓库目录内执行：

```bash
# 按顺序逐行输入，每行敲完按回车
cd ~/git_practice
git remote add origin https://github.com/你的用户名/git_practice.git
git remote -v
```

`origin` 是远程仓库的默认别名，不是固定技术词，只是约定俗成。`git remote -v` 列出已关联的远程地址及用途（`fetch` 拉取用、`push` 推送用）。如果地址写错：

```bash
git remote set-url origin 正确的地址
```

## 5.5 第一次推送

```bash
git push -u origin main
```

含义：把本地 `main` 分支的提交推到名为 `origin` 的远程仓库；`-u` 建立「上游跟踪关系」，以后在这条分支上只敲 `git push` 即可，不必再写 `origin main`。

若网站创建仓库时生成了 `README.md` 而本地没有，推送会被拒绝并提示 `Updates were rejected because the remote contains work that you do not have locally`。两种处理：

- 远程那条提交只是自动生成的 README：先 `git pull --rebase origin main` 把远程提交接到本地前面，再 `git push`。
- 两边内容完全无关且确认远程内容作废：仅在自己独占的仓库上用 `git push --force-with-lease`（比 `--force` 安全，会检查远程是否有别人新推的提交）。**多人协作时不要强推**，会抹掉别人的提交。

## 5.6 取回远程更新：`git fetch` 与 `git pull`

**表 5-3 远程同步命令速查**

| 命令 | 动作 | 是否改动工作区文件 |
|------|------|--------------------|
| `git fetch` | 只下载远程最新记录到本地，不改当前文件 | 否 |
| `git pull` | 下载并与当前分支合并，相当于 `fetch` + `merge` | 是 |
| `git pull --rebase` | 下载后把本地提交「接在」远程提交之后，历史更线性 | 是 |
| `git push` | 上传本地提交 | 否 |

建议顺序：每次开始干活前先 `git pull`，干完 `git add`、`git commit` 后再 `git push`。若本地有未提交改动，`git pull` 可能提示覆盖冲突，先提交或暂存（见第七篇 `git stash`）再拉取。

## 5.7 从零克隆别人的仓库

```bash
# 按顺序逐行输入，每行敲完按回车
cd ~
git clone https://github.com/用户名/仓库名.git
cd 仓库名
git log --oneline
```

`git clone` 会自动新建同名文件夹、完成 `git init`、关联 `origin`，并下载全部历史与文件，不需要先手动 `git init`。地址换成 SSH 形式即可用密钥克隆，例如 `git clone git@github.com:用户名/仓库名.git`。

只克隆最近若干次提交以节省时间：`git clone --depth 1 地址`（得到的是浅仓库，缺少完整历史，适合只看最新代码）。

## 5.8 换一台电脑继续工作

1. 在原电脑执行 `git push`，确认 `git status` 干净。
2. 在新电脑安装 Git、配置 `user.name` 与 `user.email`、配好 HTTPS 令牌或 SSH 密钥。
3. 执行 `git clone 仓库地址`，进入目录，继续编辑、`git add`、`git commit`、`git push`。
4. 回到原电脑继续干活前先 `git pull`，把新电脑推的改动取回来。

## 5.9 自己创建项目，让别人加入

自己建好仓库后，让别人参与有两条路径：**直接邀请为协作者**，或**开放 Fork 由对方提 PR**。选择哪条，取决于对方是熟人团队还是不特定公众。

### 5.9.1 路径 A：邀请协作者进入同一个仓库

适合小团队、私有项目、公司内网协作。对方被加入后，操作的是**你这一个仓库**，不需要另建副本。

建库并推送首版内容（在自己电脑上，按步骤逐条敲，每步结束再做下一步）：

第 1 步，进入项目文件夹并初始化仓库：

```bash
cd ~/md-guides
```

```bash
git init -b main
```

第 2 步，把所有文件加入暂存区并提交：

```bash
git add .
```

```bash
git commit -m "docs: 初始化项目"
```

第 3 步，先在网页建好空仓库，再关联远程地址并推送：

```bash
git remote add origin https://github.com/你的用户名/md-guides.git
```

```bash
git push -u origin main
```

在网页上邀请对方（GitHub 为例）：

1. 打开自己的仓库 → `Settings` → `Collaborators` → `Add people`。
2. 输入对方的用户名或注册邮箱，选择权限档位，发送邀请。
3. 对方在账号通知或邮箱里点「Accept invitation」接受后，即可 `git clone` 并推送。

Gitee 对应入口为「管理 → 仓库成员管理 → 添加成员」；GitLab 为 `Project → Members → Invite members`。

**表 5-4 常见权限档位**

| 档位 | 能做什么 | 适合 |
|------|----------|------|
| Read（只读） | 查看、克隆、下载，不能推送 | 只给评审者、利益相关方看 |
| Write（可写） | 拉取、推送分支、创建与合并 PR | 实际开发者，最常授予 |
| Admin（管理员） | 含写权限，另可管成员、改仓库设置与删除仓库 | 项目负责人，谨慎授予 |

即使给了 Write 权限，也建议给 `main` 加保护规则，避免任何人直接把未经审查的内容推上主干：仓库 `Settings → Branches → Add branch protection rule`，分支名填 `main`，勾选「Require a pull request before merging」。这样所有人（包括你自己）都只能通过 PR 合入主干，历史更可控。

### 5.9.2 路径 B：公开仓库，等别人 Fork 后提 PR

适合开源项目、教程合集、希望陌生人也能贡献的场景。**不需要知道对方是谁，也不用逐个发邀请**。

创建者需要准备的四件事：

1. 仓库设为 `Public`，写好 `README.md`，说明项目用途、目录结构与本地运行方式。
2. 写 `.gitignore`，明确排除临时文件与含密钥的配置。
3. 添加 `LICENSE`（如 MIT、Apache-2.0），写明别人可以怎样使用与再分发。
4. 可选：写 `CONTRIBUTING.md`，说明如何开分支、怎么提 PR、提交信息格式与测试命令。

对方发来 PR 后，创建者在网页 `Pull requests` 中打开它：查看 `Files changed` 逐行差异、在对应行留言、要求补充修改；对方继续在同一分支提交并推送，PR 会自动更新。确认无误后点 `Merge pull request` 合入，再删除已合并的远程功能分支。若改动不合适，点 `Close pull request` 关闭即可，不会污染仓库。

## 5.10 别人的项目，自己如何加入

对应上面两条路径，加入别人的项目也分三种情形。

### 5.10.1 情形 A：收到协作者邀请，直接参与同一个仓库

前提：对方已在仓库设置里把你加为 Write 协作者，且你已接受邀请。下面按步骤**逐条执行**，每步敲完按回车，等命令结束再做下一步。

第 1 步，把对方仓库下载到自己电脑，并进入刚生成的文件夹：

```bash
git clone https://github.com/对方用户名/项目名.git
```

```bash
cd 项目名
```

第 2 步，从当前 `main` 开一条自己的功能分支（不要直接在 `main` 上改）：

```bash
git switch -c feature-我的改动
```

第 3 步，**停下来**：用编辑器修改项目里的文件，保存后回到终端，把改动放进暂存区：

```bash
git add .
```

第 4 步，把暂存区内容存成一条提交：

```bash
git commit -m "feat: 说明这次改动"
```

第 5 步，把这条分支推到对方的仓库（`-u` 记住上游，以后这条分支只需 `git push`）：

```bash
git push -u origin feature-我的改动
```

第 6 步，如果仓库开启了分支保护，接着在网页上对这个仓库发起 PR，等待项目负责人合并；若允许直接推送且你改的正是 `main`，先执行 `git pull --rebase` 同步他人提交，再执行 `git push origin main`——这两条也要分两次敲，不能合在同一行。

### 5.10.2 情形 B：没有邀请，通过 Fork 参与公开项目

这是参与开源项目最通用的方式。你拥有的是一个**属于自己的副本（fork）**，通过 PR 把改动「申请合入」原项目。

第 1 步，在网页上打开对方仓库，点右上角 `Fork`，选自己的账号，生成 `你的用户名/项目名`。

第 2 步，克隆**自己 fork 的地址**到本地（三条命令按行依次执行，每条按回车等结束）：

```bash
# 按顺序逐行输入，每行敲完按回车
cd ~
git clone https://github.com/你的用户名/项目名.git
cd 项目名
```

第 3 步，把原项目添加为上游远程（只添加一次；第一条执行完再用第二条核对）：

```bash
git remote add upstream https://github.com/原作者/项目名.git
```

```bash
git remote -v
```

**表 5-5 Fork 场景下的两个远程别名**

| 别名 | 指向 | 用途 |
|------|------|------|
| `origin` | 你自己账号下的 fork | 推送自己的分支、发起 PR 的来源 |
| `upstream` | 原作者的仓库 | 只用来获取上游最新进度，通常无写权限 |

第 4 步，开分支改动并推到自己的 fork，分步执行：

① 创建并切换到功能分支：

```bash
git switch -c feature-我的改动
```

② **停下来**修改文件并保存，回到终端暂存改动：

```bash
git add .
```

③ 把改动存成一条提交：

```bash
git commit -m "fix: 修好某个问题"
```

④ 把这条分支推到自己的 fork：

```bash
git push -u origin feature-我的改动
```

第 5 步，在网页发起 PR：打开自己 fork 的页面，点 `Contribute → Open pull request`；或打开原仓库的 `Pull requests → New pull request → Compare across forks`，**来源选自己 fork 的功能分支，目标选原仓库的 `main`**。填写改了什么、为什么改，提交等待审查。

第 6 步，同步上游更新（避免 fork 落后导致 PR 混入无关提交），分两阶段逐条执行：

阶段一，把自己的 `main` 更新到上游最新：

```bash
git fetch upstream
```

```bash
git switch main
```

```bash
git merge upstream/main
```

```bash
git push origin main
```

阶段二，把自己的功能分支接到更新后的 `main` 之上：

```bash
git switch feature-我的改动
```

```bash
git rebase main
```

若这一步报冲突，**停下来**按 6.4 节删除冲突标记、选定内容后执行 `git add`，再执行 `git rebase --continue`；变基过程不需要再 `git commit`。冲突处理完再执行最后一条：

```bash
git push --force-with-lease origin feature-我的改动
```

`--force-with-lease` 只用于**自己专属的功能分支**，用来更新已推送的分支历史；它会在远端有别人提交时拒绝覆盖，比 `--force` 安全。**绝不要对公共主干使用强推。**

### 5.10.3 情形 C：只想下载或查看，不参与修改

直接用 `git clone 仓库地址` 获取完整历史，或在网页点 `Code → Download ZIP` 下载压缩包。只读使用不需要 GitHub 账号，也不需要 fork 或 PR。

### 5.10.4 加入别人项目时的六个常见坑

1. **克隆错了地址**：Fork 流程应克隆自己账号下的 `origin`，而不是原仓库 `upstream`；后者通常没有写权限，推不上去。
2. **PR 的目标分支选错**：目标是原仓库的 `main`，来源才是自己 fork 的功能分支。
3. **直接在 `main` 上改并提 PR**：先 `git switch -c 功能分支名`，一个 PR 只解决一件事，审查和回退都更清晰。
4. **fork 长期不更新**：提 PR 前先按 5.10.2 第 6 步同步上游，否则 PR 的差异里会夹带大量别人的历史提交。
5. **误把密钥、密码、大文件带进 PR**：公开项目的 PR 内容所有人可见，提交前用 `git status` 与 `git diff --staged` 逐项核对。
6. **把「Fork」当成「自动同步」**：Fork 只是建副本，之后上游的新提交不会自动进入你的 fork，必须手动 `git fetch upstream` 再合并。

## 5.11 两种协作入口怎么选

**表 5-6 邀请协作者与 Fork 加 PR 对照**

| 维度 | 邀请协作者（同一仓库） | Fork 后提 PR（两个仓库） |
|------|------------------------|--------------------------|
| 是否需要对方获邀 | 需要，由项目负责人逐个添加 | 不需要，公开仓库任何人可参与 |
| 对方克隆的地址 | 原项目地址 | 对方自己 fork 的地址 |
| 推送权限 | 有 Write 权限可直接推送分支 | 只能推自己的 fork，不能直推原仓库 |
| 改动进入主干 | 直接推或提 PR 后合并 | 必须通过 PR，由维护者审查合并 |
| 权限如何收回 | 项目负责人移除协作者 | 关闭 PR；不授予原仓库写权限 |
| 典型场景 | 公司团队、课程小组、私有项目 | 开源项目、教程合集、公众贡献 |

零基础场景的选择口径：熟人或固定小组一起做一个项目，用「邀请协作者 + 主干保护 + 功能分支」最直接；项目要公开给不认识的人一起完善，用「公开仓库 + Fork + PR」更安全，也不用把仓库的写权限交给陌生人。

**表 5-7 三个平台的入口名称对照**

| 动作 | GitHub | Gitee | GitLab |
|------|--------|-------|--------|
| 邀请协作者 | Settings → Collaborators | 管理 → 仓库成员管理 | Members |
| 复刻仓库 | Fork | Fork | Fork |
| 提合并申请 | Pull Request（PR） | Pull Request / 合并请求 | Merge Request（MR） |
| 上游同步 | `upstream` 远程 | `upstream` 远程 | `upstream` 远程 |

---

# 第六篇 分支与合并

## 6.1 分支是什么

一条提交历史像一条时间线；**分支**（branch）就是从某个提交点分出去的另一条时间线。两条线各自往前走，互不干扰，需要时再汇合。

```text
                 ┌── 功能分支 feature-login ── C4 ── C5 ──┐
C1 ── C2 ── C3 ──┴────────── 主干 main ────────── C6 ─────┴── 合并提交 C7
```

典型用途：主干 `main` 始终保持可交付状态；要加新功能或修 bug 时，从 `main` 开一条分支，随便试、随便提交，做完确认无误再合并回 `main`。即使做砸了，删掉这条分支即可，主干毫发无损。

分支不是复制整个文件夹，而是一个「指向某条提交的标签」，创建和切换都几乎瞬间完成、占空间极小。

## 6.2 查看、创建与切换分支

```bash
# 按目的任选一条执行，不要四条一起敲
git branch              # 列出本地分支，星号标出当前所在分支
git branch feature-a    # 从当前提交创建新分支
git switch feature-a    # 切换到该分支（新版本推荐）
git switch -c feature-b # 创建并立刻切换到新分支
```

旧写法 `git checkout feature-a` 与 `git switch feature-a` 等价；`git checkout -b feature-b` 与 `git switch -c feature-b` 等价。切换分支时，Git 会把工作区文件改写成目标分支最后一次提交的样子，因此**切换前应先提交或暂存当前改动**，否则会被拒绝或带过去造成混乱。

若想看所有分支（含远程的）：`git branch -a`；`origin/main` 表示上次与远程同步时远端 `main` 的位置。

## 6.3 在分支上工作并合并回主干

一个完整例子，分步执行：

第 1 步，创建并切到功能分支：

```bash
git switch -c feature-a
```

第 2 步，**停下来**用编辑器修改 `note.txt`，加入一段新内容并保存，再回到终端暂存并提交：

```bash
git add note.txt
```

```bash
git commit -m "feat: 在分支上增加新段落"
```

第 3 步，切回主干并合并（两条依次敲）：

```bash
git switch main
```

```bash
git merge feature-a
```

`git merge feature-a` 的含义是「把 `feature-a` 上的改动合并进当前分支（`main`）」。若两条分支改的是不同文件或同一文件的不同行，Git 通常自动生成一条「合并提交」，无需人工介入。

合并策略两种：

- **快进合并（fast-forward）**：`main` 在分叉后没有任何新提交，只需把 `main` 指针直接移到 `feature-a` 的最新提交，不产生额外合并提交，历史是一条直线。
- **三方合并（three-way merge）**：两条分支各自有新提交，Git 以共同祖先为基准合并，生成一条新的合并提交。

若希望即使在快进情况下也保留「这里做过一次合并」的记录：`git merge --no-ff feature-a`。

## 6.4 冲突：为什么会撞车，怎么一步一步解决

**冲突**（conflict）发生在两条分支修改了**同一处内容**，Git 无法替你决定留哪一版。这不是出错，而是需要人做选择。

复现一次冲突的最小步骤（可在练习目录尝试，每一步停下改完文件再敲下一条命令）：

第 1 步，切到 `main`：

```bash
git switch main
```

第 2 步，把 `note.txt` 第一行改成「主干版本」并保存，然后暂存、提交：

```bash
git add note.txt
```

```bash
git commit -m "docs: 主干修改第一行"
```

第 3 步，切到 `feature-a`：

```bash
git switch feature-a
```

第 4 步，把 `note.txt` 第一行改成「分支版本」并保存，然后暂存、提交：

```bash
git add note.txt
```

```bash
git commit -m "docs: 分支修改第一行"
```

第 5 步，切回 `main` 并尝试合并，触发冲突：

```bash
git switch main
```

```bash
git merge feature-a
```

Git 输出 `CONFLICT (content): Merge conflict in note.txt`，`git status` 显示 `Unmerged paths`。打开 `note.txt` 会看到冲突标记：

```text
<<<<<<< HEAD
主干版本
=======
分支版本
>>>>>>> feature-a
```

**表 6-1 冲突标记的含义**

| 标记 | 含义 |
|------|------|
| `<<<<<<< HEAD` | 当前分支（这里指 `main`）的内容从这里开始 |
| `=======` | 两份内容的分界线 |
| `>>>>>>> feature-a` | 被合并进来的分支内容到这里结束 |

解决步骤：

1. 用编辑器把整个冲突块替换成**最终想要的文字**，并删掉 `<<<<<<<`、`=======`、`>>>>>>>` 三行标记。例如直接写成「两版合并后的最终版本」。
2. 保存文件。
3. 告诉 Git 冲突已处理完（两条按顺序分次执行）：

```bash
git add note.txt
```

```bash
git commit -m "merge: 合并 feature-a 并解决第一行冲突"
```

4. 用 `git status` 确认干净，用 `git diff main..feature-a` 或打开文件内容复核结果。

若改到一半想退回合并前的状态：`git merge --abort`（仅在合并尚未提交完成时可用）。若冲突多、难以下手，可打开 VS Code 的源代码管理面板，它提供「接受当前 / 接受传入 / 保留两者」按钮逐块选择。

## 6.5 删除与清理分支

```bash
# 按目的任选一条执行，不要三条一起敲
git branch -d feature-a     # 删除已合并的分支（安全，未合并会拒绝）
git branch -D feature-a     # 强制删除，哪怕还没合并，风险自负
git push origin --delete feature-a  # 删除远程分支
```

合并完成后删掉临时功能分支，可让分支列表保持清爽。分支只是标签，删除分支不会删除已经并入主干的提交内容；但未合并的提交若只存在于该分支，强制删除后只能靠 `reflog` 尝试找回。

## 6.6 拉取请求与合并请求（PR / MR）

在团队或开源协作中，通常不直接往主干 `push`，而是走网页上的审核流程：

1. 把仓库 `fork`（复刻）到自己账号下，或在原仓库内开功能分支。
2. 在自己的分支上修改、提交、推送。
3. 在网站发起 **Pull Request（GitHub，简称 PR）** 或 **Merge Request（GitLab/Gitee，简称 MR）**，选择「从我的功能分支 → 合入对方主干」。
4. 网页展示逐行差异，其他人评论、审查、要求修改；继续在分支上提交，PR 会自动更新。
5. 审查通过后由维护者点击「Merge」完成合并，随后可删除远程功能分支。

这套流程的好处是：改动在进主干前有人把关，讨论留痕，自动检查（测试、格式校验）可以在合并前运行。

## 6.7 常见的分支约定

| 分支名 | 角色 | 说明 |
|--------|------|------|
| `main` | 稳定主干 | 始终处于可运行、可发布状态，不直接在此开发 |
| `feature/xxx` | 功能分支 | 从 `main` 开出，做完合并回 `main` |
| `fix/xxx` | 修复分支 | 专门修某个问题 |
| `release/x.y` | 发布分支 | 准备发版时的临时冻结分支 |

个人项目只需要 `main` 加少量功能分支即可，不必照搬复杂模型；团队人数越多，越需要统一命名和合并规则。

---

# 第七篇 每天怎么用它

## 7.1 个人项目的固定循环

不需要记忆几十条命令，个人使用只需重复这五步，按步骤逐条敲，不要整块粘贴：

第 1 步，先看当前状态：

```bash
git status
```

第 2 步，**停下来**改文件并保存，再回到终端执行第 3～5 步（每条敲完按回车，等结束再敲下一条）：

```bash
# 按顺序逐行输入，每行敲完按回车
git add .
git commit -m "feat: 说明这次改了什么"
git push
```

加上收尾前的 `git status` 确认工作区干净。养成「一小步一提交」的习惯：每完成一个可描述的改动就提交一次，比攒一整天的修改更便于回退，也更容易写出清楚的说明。

## 7.2 团队项目的固定循环

按阶段分步执行，中间在网页上的操作需要停下来完成：

阶段一，同步主干并开功能分支（三条依次敲）：

```bash
# 按顺序逐行输入，每行敲完按回车
git switch main
git pull
git switch -c feature-xxx
```

阶段二，**停下来**改文件、测试并保存，然后依次提交并推送功能分支：

```bash
git add .
```

```bash
git commit -m "feat: xxx"
```

```bash
git push -u origin feature-xxx
```

阶段三，**停下来**在网页发起 PR / MR，等待审查并合并；合并完成后回到本地清理：

```bash
# 按顺序逐行输入，每行敲完按回车
git switch main
git pull
git branch -d feature-xxx
```

两条纪律能避开绝大多数麻烦：**动手前先拉取**、**不在 `main` 上直接改并推送**（除非团队明确允许）。

## 7.3 提交前自查清单

1. `git status` 列出的文件是否都是本次想提交的？有没有把临时文件、截图、带密码的配置带进来？
2. `git diff --staged` 中的增删是否符合预期？有没有误删行或调试代码？
3. 提交说明能否让不知情的人看懂改动目的？
4. 是否有应加入 `.gitignore` 却反复出现的文件？
5. 团队项目中，本地是否落后于远程（`git pull` 是否已执行）？

## 7.4 图形界面工具与命令行对照

命令行不是唯一入口。图形界面把同样的动作做成按钮，适合不想记命令的人；两者操作的是同一份 `.git` 历史，可以混用。

**表 7-1 常见图形界面工具**

| 工具 | 平台 | 特点 | 适合 |
|------|------|------|------|
| GitHub Desktop | Windows / macOS | 界面极简，中文支持好，与 GitHub / Gitee 配合顺手 | 完全零基础入门 |
| VS Code 源代码管理 | Windows / macOS / Linux | 写文档或代码时侧边栏直接提交、看差异、解冲突 | 已经用 VS Code 编辑文件的人 |
| TortoiseGit | Windows | 集成到文件资源管理器，右键菜单操作 | 习惯 Windows 右键菜单的人 |
| Sourcetree | Windows / macOS | 分支图直观，功能较全 | 需要看清复杂分支历史的人 |

**表 7-2 同一动作的命令行与界面对照**

| 动作 | 命令 | GitHub Desktop / VS Code 中的操作 |
|------|------|-----------------------------------|
| 查看改动 | `git status`、`git diff` | 左侧「更改」列表，点文件名看红绿差异 |
| 放入暂存区 | `git add 文件` | 点文件名旁的 `+`（VS Code）或勾选文件（Desktop） |
| 提交 | `git commit -m "..."` | 填说明框，点「提交」或「Commit」 |
| 推送 | `git push` | 点「推送 / Push」或同步箭头 |
| 拉取 | `git pull` | 点「拉取 / Pull」或同步箭头 |
| 建分支 | `git switch -c 名字` | 点底部分支名，选「新建分支」 |
| 解决冲突 | 改文件后 `git add` + `git commit` | 冲突面板里点「接受当前 / 接受传入」后标记已解决 |

推荐路线：先用 GitHub Desktop 或 VS Code 建立「提交—推送」的直观感受，遇到报错再切到命令行看 `git status` 与完整报错文字，两边互相对照，理解会快很多。

## 7.5 常用补充命令

**表 7-3 补充命令速查**

| 命令 | 用途 | 注意 |
|------|------|------|
| `git stash` | 把当前未提交改动临时收起来，工作区变干净 | 用于临时切分支、先拉取远程；之后 `git stash pop` 取回 |
| `git stash list` | 查看暂存stash列表 | 可多次 stash，按编号取回 `git stash pop stash@{1}` |
| `git tag v1.0` | 给当前提交贴一个版本标签 | 常用于发布节点；推送标签用 `git push origin v1.0` |
| `git show 编号` | 查看某次提交改了哪些行 | 编号可用 `git log --oneline` 查 |
| `git cherry-pick 编号` | 把另一条分支上的某一条提交单独搬过来 | 只搬这一条，不合并整条分支 |
| `git clean -n` | 预览会删除哪些未跟踪文件 | 加 `-f` 才真正删除，**不可恢复**，执行前务必先看预览 |
| `git shortlog -sn` | 按作者统计提交次数 | 查看贡献分布 |
| `git blame 文件` | 逐行显示每行最后是谁在哪次提交改的 | 定位某句话或某行代码的来历 |

`git stash` 是新手最值得掌握的一条补充命令：改到一半被要求先处理别的事时，`git stash` 收起改动 → 切分支处理完 → 回来 `git stash pop` 继续，比硬提交一条「临时改动」干净得多。取回前先确认工作区干净，否则同一处内容两边都改过会让 `pop` 报冲突；此时按第六篇的冲突步骤处理，stash 条目在冲突解决前会保留在列表中。默认 `git stash` 不收起未跟踪的新文件，需要连新文件一起收起时用 `git stash -u`。

---

# 第八篇 报错与事故处理

## 8.1 看懂报错的三步法

终端出现红色或大段英文时，按这三步读：

1. **先读最后三行。** Git 常把最关键的原因或建议放在末尾，例如 `hint:` 开头的提示往往直接给出可用命令。
2. **认第一个关键词。** 如 `not a git repository`、`Permission denied`、`rejected`、`conflict`、`pathspec`，在 8.2 的矩阵里直接对号入座。
3. **回到 `git status`。** 它说明当前处于普通状态、合并中、变基中还是冲突未解决，避免凭感觉乱试命令。

把报错全文连同 `git status` 的输出一起复制保存，求助时效率高得多；不要只截最后一行。

## 8.2 常见报错诊断矩阵

**表 8-1 常见报错与处理**

| 报错关键词 | 根本原因 | 处理办法 |
|------------|----------|----------|
| `not a git repository` | 当前目录不是仓库，或没有 `.git` | 先 `cd` 进入正确文件夹；或在该目录执行 `git init` |
| `fatal: could not read Username` / `Authentication failed` | HTTPS 身份凭据缺失或令牌过期 | 用个人访问令牌代替密码；或改配 SSH 密钥；检查 `git remote -v` 地址是否拼错 |
| `Permission denied (publickey)` | SSH 公钥未添加到网站，或私钥路径不对 | 重做 5.3 的公钥上传；`ssh -T git@github.com` 验证 |
| `Could not resolve host` / `Failed to connect` | 网络不通、代理未配、网址写错 | 检查网址与网络；公司网络需配代理：`git config --global http.proxy http://地址:端口` |
| `failed to push some refs` / `Updates were rejected` | 远程有本地没有的提交 | 先 `git pull --rebase`，解决可能的冲突后再 `git push` |
| `refusing to merge unrelated histories` | 本地与远程各自独立初始化过 | 确认内容取舍后用 `git pull --allow-unrelated-histories origin main` |
| `Your local changes to the following files would be overwritten by merge` | 本地有未提交改动，`pull` 会覆盖 | 先 `git add` + `git commit`，或 `git stash` 收起，再 `git pull` |
| `CONFLICT (content)` | 两分支改了同一处 | 按 6.4 删除冲突标记、选定内容、`git add` 后提交 |
| `pathspec 'xxx' did not match any files` | 文件名写错、大小写不符或不在当前目录 | `git status` 复制准确文件名；注意 Windows 与 Linux 大小写差异 |
| `nothing to commit, working tree clean` | 没有可提交的改动（不是报错） | 确认文件已保存，且改动符合 `.gitignore` 规则 |
| `LF will be replaced by CRLF` | Windows 与 Unix 换行符不同（警告，非错误） | 按 2.4 配 `core.autocrlf input`；已提示时可忽略或执行 `git add --renormalize .` |
| `detached HEAD` | HEAD 直接指向某条提交，不在任何分支上 | 只是看一下旧版本可正常工作；要继续开发用 `git switch -c 新分支名` 接出分支 |
| `error: failed to push ... (fetch first)` | 同「远程有新提交」 | 同上，先拉取再推送 |
| `fatal: unable to access ... SSL certificate problem` | 系统证书或代理拦截问题 | 校对公司代理证书；仅在确认安全的环境下按网络管理员指引配置证书，不要直接全局关闭 SSL 校验 |

## 8.3 四类常见事故的急救步骤

**事故一：文件被删了或改坏了，还没提交**

先用第一条确认状态，再用第二条恢复（分两次敲）：

```bash
git status
```

```bash
git restore 文件名
```

只要该文件在上一次提交中存在，就能恢复到最后一次提交的样子。若已经 `git add` 了删除动作，先 `git restore --staged 文件名` 再 `git restore 文件名`。

**事故二：把改动提交到了错误的分支**

改动还在本地、尚未推送，按四步依次执行（每条敲完按回车，确认成功再敲下一条）：

第 1 步，切到正确分支：

```bash
git switch 正确分支
```

第 2 步，把误提交的改动摘过来：

```bash
git cherry-pick 错误提交编号
```

第 3 步，切回错误分支：

```bash
git switch 错误分支
```

第 4 步，删掉错误分支上那条误提交（先跑 `git log --oneline` 核对编号）：

```bash
git reset --hard HEAD~1
```

`HEAD~1` 表示「当前提交的上一条提交」。先确认 `git log --oneline` 中编号无误再执行 `reset --hard`。

**事故三：把密码、令牌或身份证号提交上去了**

**处理顺序不能颠倒**：

1. 立刻去对应平台**吊销、重置**泄露的密钥或令牌。只要推到过公开仓库，就应假定已被自动化程序扫走，改密码是第一步。
2. 再从历史中彻底清除该文件（如使用 `git-filter-repo` 等专项工具），而不是只删当前文件——历史提交里仍保留旧内容。
3. 清理后强推并通知协作者重新克隆；私有仓库也要清除历史，不能只靠「改私有」了事。

**事故四：误提交了大文件（视频、压缩包、安装包）**

未推送时：`git reset --soft HEAD~1` 撤回提交，把大文件移出目录并写进 `.gitignore`，再重新提交。已推送则需要清理历史（同事故三第 2 步），同时把大文件迁到专门的存储位置；Git 仓库不适合存放频繁变动的大体积二进制文件。

## 8.4 求助时怎么把问题讲清楚

把下面四条命令的输出贴给协助者（逐条执行、逐条复制输出），绝大多数问题一轮就能定位：

```bash
# 按顺序逐行输入，每行敲完按回车
git --version
git status
git remote -v
git log --oneline -5
```

再加上：你执行的**完整命令**（含引号与参数）、**完整报错文字**（不要只截一行）、**你期望发生什么**、**实际发生了什么**。避免在未弄清楚原因前连续尝试 `--force`、`reset --hard`、`clean -fd` 等破坏性命令。

---

# 附录 A 术语、误区与练习

## A.1 术语对照

**表 A-1 新手高频术语**

| 英文 | 中文 | 大白话解释 |
|------|------|------------|
| repository / repo | 仓库 | 被 Git 管理的整个文件夹，含 `.git` 历史 |
| `.git` | Git 目录 | 藏在文件夹里的历史档案库，删掉就不再是仓库 |
| commit | 提交 | 一次正式存档，带编号、作者、说明 |
| hash / SHA | 提交编号 | 提交的一串唯一编号，前 7 位即可识别 |
| working tree | 工作区 | 你正在编辑、肉眼可见的文件 |
| staging area / index | 暂存区 | 提交前的待存档清单 |
| untracked | 未跟踪 | 新文件，Git 还没见过 |
| HEAD | 当前位置 | 指向「你现在所在的分支或提交」的指针 |
| branch | 分支 | 从某条提交分出去的平行时间线 |
| main / master | 默认主干 | 新建仓库时的第一条分支，现多用 `main` |
| merge | 合并 | 把一条分支的改动并入另一条 |
| conflict | 冲突 | 两处改动撞在同一行，需要人选择 |
| remote | 远程 | 托管在网站上的另一份仓库 |
| origin | 远程别名 | 默认给第一个远程仓库起的名字 |
| push / pull | 推送 / 拉取 | 上传本地提交 / 下载远程提交 |
| clone | 克隆 | 第一次把远程仓库完整复制到本地 |
| fork | 复刻 | 在网站上把别人的仓库复制一份到自己账号 |
| PR / MR | 拉取请求 / 合并请求 | 网页上发起「请审查并合并我的改动」 |
| stash | 暂存改动 | 把未提交改动临时收起来，稍后取回 |
| `.gitignore` | 忽略规则文件 | 写明哪些文件不纳入 Git 管理 |
| reflog | 引用日志 | 记录 HEAD 移动轨迹，用于找回丢失的提交 |

## A.2 初学常见误区

1. **以为 `git add` 就是保存了。** `add` 只是放进待办清单，必须再 `commit` 才真正写进历史；关掉电脑前 `git status` 仍显示待提交，就还没存档。
2. **在原始资料文件夹里直接 `git init`。** 应先用专门的练习目录，尤其不要在安装目录、系统文件夹或存放重要照片的文件夹里试命令。
3. **把 `git reset --hard` 当「撤销」随便用。** 它会丢弃未提交改动；仅回退提交应选 `--soft`/`--mixed`，改历史前先看 `git status`。
4. **给单个文件设置全局忽略或反复 `add` 大文件。** 临时文件应写进 `.gitignore`；已在跟踪中的文件要先 `git rm --cached`。
5. **以为push 失败就反复加 `--force`。** 推送被拒通常是远程有新提交，先 `git pull`；强推可能覆盖别人的劳动成果。
6. **把密码、令牌写进配置文件再提交。** 密钥只放本机 `~/.ssh` 或用环境变量，一旦提交过就必须立刻吊销重置并清理历史。
7. **用 Word 写要逐行比对的文档。** Word 文档在 Git 里只能整体替换；需要逐行差异就用 `.md` 或 `.txt`。
8. **英文大小写混用文件名后跨平台传项目。** Windows 默认不区分大小写，Linux 区分，同一目录里建 `Note.txt` 与 `note.txt` 会在协作时出乱子。
9. **不看提示一路回车，事后找不到提交说明编辑器。** `git commit` 忘加 `-m` 会打开编辑器；初学阶段每次提交都带 `-m "说明"` 即可。
10. **以为「推到网上」等于「自动备份了未提交改动」。** `push` 只上传已提交的记录；没 `add`、没 `commit` 的内容不会上传。

## A.3 30 分钟上手练习

下面这段脚本在独立的临时目录里完整走一遍「初始化 → 提交 → 改文件 → 分支 → 冲突 → 解决 → 撤回与找回」，全程不联网、不碰系统目录、不改你的全局 Git 配置，适合先跑通一次再手工照着敲。

Windows 用户打开 **Git Bash**（开始菜单搜索 `Git Bash`），macOS / Linux 用户打开终端，把整段复制粘贴回车即可：

```bash
set -e
DIR="$HOME/git_practice_run"
if [ -e "$DIR" ]; then
  echo "练习目录已存在：$DIR，请换一个目录名再运行（本脚本不会删除已有文件）"
  exit 1
fi
mkdir -p "$DIR"
cd "$DIR"

git init -q -b main
git config user.name "Practice User"
git config user.email "practice@example.com"

printf '第一行：练习开始。\n' > note.txt
git add note.txt
git commit -q -m "feat: 新建 note.txt"

git switch -q -c feature-a
printf '第一行：练习开始。\n第二行：分支改写。\n' > note.txt
git add note.txt
git commit -q -m "docs: 分支改写第二行"

git switch -q main
printf '第一行：练习开始。\n第二行：主干新增。\n' > note.txt
git add note.txt
git commit -q -m "docs: 主干增加第二行"

set +e
git merge feature-a >/dev/null 2>&1
set -e
grep -q '<<<<<<<' note.txt && echo "已按预期触发冲突"

printf '第一行：练习开始。\n第二行：合并后的最终版本。\n' > note.txt
git add note.txt
git commit -q -m "merge: 合并 feature-a 并解决冲突"

git restore note.txt
printf '临时改动，准备撤销\n' >> note.txt
git restore note.txt
echo "工作区恢复完成"

echo "=== 最终历史 ==="
git log --oneline --graph
echo "=== 最终文件内容 ==="
cat note.txt
```

预期看到 `已按预期触发冲突`、一张带分叉与合并的提交图，以及两行最终文本。脚本只在 `$HOME/git_practice_run` 不存在时新建它，若已存在会直接退出，不删除、不覆盖任何已有文件；反复练习时把旧目录改名（如 `git_practice_run_1`）后再运行即可。

手工练习时建议再补三步：`git status` 逐条对照状态、`git reflog` 查看提交轨迹、`git branch -d feature-a` 清理分支。

## A.4 自测题与答案

**表 A-2 自测题**

| 编号 | 题目 |
|------|------|
| Q1 | 新建了一个 `hello.txt`，`git status` 显示 `Untracked files`。要让它进入历史，依次需要哪两条命令？ |
| Q2 | `git add a.txt` 之后反悔，但想保留文件内容，用哪条命令？ |
| Q3 | 已提交的改动里写错了说明，且还没推送，怎么改说明而不新增提交？ |
| Q4 | `git reset --soft`、`--mixed`、`--hard` 对工作区文件的差别是什么？ |
| Q5 | 执行 `git reset --hard` 后才想起丢了一条提交，怎么找回？ |
| Q6 | 推送时提示 `Updates were rejected`，最常见原因与标准处理顺序是什么？ |
| Q7 | 合并出现 `<<<<<<< HEAD` 标记时，完整处理步骤是什么？ |
| Q8 | 临时文件 `cache/` 不想被跟踪，如何配置？若其中某个文件已被跟踪过怎么办？ |
| Q9 | 改到一半需要临时切分支，不想为半成品写一条提交，用什么命令？ |
| Q10 | 已经推送到公开仓库的提交里含密码，第一件事是什么？为什么不能只删掉当前文件再提交？ |

**答案**

- **A1**：`git add hello.txt`，再 `git commit -m "说明"`。
- **A2**：`git restore --staged a.txt`（旧写法 `git reset HEAD a.txt`）；内容仍留在工作区。
- **A3**：`git commit --amend -m "正确说明"`。
- **A4**：三者都不改历史之外的分支指针位置，区别在于后续区域：`--soft` 保留暂存区与工作区，`--mixed` 清空暂存区但保留工作区，`--hard` 连工作区一起强制改回目标提交。
- **A5**：`git reflog` 找到丢失的提交编号，再 `git reset --hard 该编号`。
- **A6**：远程存在本地没有的提交；先 `git pull --rebase`，处理可能的冲突，再 `git push`。
- **A7**：编辑文件，删掉三行冲突标记并写定最终内容 → `git add 文件` → `git commit -m "merge: ..."`；若想放弃合并则 `git merge --abort`。
- **A8**：在 `.gitignore` 中写 `cache/`；已跟踪的先 `git rm --cached 文件路径` 再提交，`.gitignore` 不会自动停止跟踪已纳入的文件。
- **A9**：`git stash` 收起，办完事回来 `git stash pop` 取回。
- **A10**：第一步立刻吊销并重置泄露的密码或令牌。因为旧内容仍留在历史提交中，只删当前文件再提交无法清除历史里的明文，必须重写历史并让协作者重新获取。

---

# 附录 B 常用 Git 命令大全

本附录按用途汇总 140 余条常用命令与参数，供日常对照查阅。每条给出写法、作用与必要的安全边界；不展开内部原理，只讲「什么时候敲哪一条、敲完会发生什么」。零基础读者可先掌握 B.2～B.6 中的加粗命令，其余按需检索。

## B.1 读懂命令的通用约定

Git 命令统一为 `git <子命令> [选项] [参数]` 的形式，例如 `git commit -m "说明"` 中 `commit` 是子命令，`-m` 是选项，`"说明"` 是参数。

**表 B-1 命令书写符号与高频选项**

| 符号或选项 | 含义 |
|------------|------|
| `<内容>` | 必须替换成真实值的占位符，尖括号本身不输入 |
| `[内容]` | 可省略的部分 |
| `HEAD` | 当前所在分支的最新提交 |
| `HEAD~1`、`HEAD~2` | 当前提交的上一条、上上条提交；`HEAD^` 等价于 `HEAD~1` |
| `分支A..分支B` | 从 A 分叉后到 B 之间的提交范围 |
| `-m "文字"` | 直接给出提交说明，不打开编辑器 |
| `-a` / `--all` | 涉及全部、所有分支或所有改动，具体含义随子命令变化 |
| `-q` / `--quiet` | 只输出错误，隐藏成功信息 |
| `-v` / `--verbose` | 输出更详细信息 |
| `-n` / `--dry-run` | 只预览将要做的事，不真正执行，适合危险命令先试跑 |
| `--` | 分隔选项与文件路径，用于文件名以短横线开头或路径易歧义时 |

三条随查随用的帮助命令（按需要任选一条执行）：

```bash
# 按目的任选一条执行，不要三条一起敲
git --version
git help commit
git commit -h
```

`git help 子命令` 打开完整手册，`git 子命令 -h` 在终端直接列出精简参数表。任何时候拿不准一条命令的参数，先跑 `-h`，不必背。

## B.2 安装确认、配置与初始化

**表 B-2 配置与初始化命令**

| 命令 | 作用 | 示例或说明 |
|------|------|------------|
| `git --version` | 查看版本，确认安装成功 | 输出 `git version 2.x.x` |
| `git config --global user.name "名字"` | 设置全局提交者姓名，只需一次 | 只影响本机当前用户 |
| `git config --global user.email "邮箱"` | 设置全局提交者邮箱，只需一次 | 建议与托管平台注册邮箱一致 |
| `git config --global init.defaultBranch main` | 新仓库默认分支名设为 `main` | 避免老版本默认 `master` |
| `git config --global core.quotepath false` | 中文文件名正常显示 | 否则输出 escapes 形式 |
| `git config --global core.autocrlf input` | 统一换行符，减少跨平台误报 | Windows 纯 Windows 团队可用 `true` |
| `git config --global --list` | 列出全局配置 | 检查是否设置成功 |
| `git config --get user.name` | 查看某一项配置的值 | 去掉 `--global` 可看当前仓库值 |
| `git config --unset user.name` | 删除某一项配置 | 加 `--global` 删除全局项 |
| `git config --global --edit` | 用编辑器直接改配置文件 | 适合批量调整 |
| `git config --global alias.lg "log --oneline --graph --decorate --all"` | 给长命令起短别名 | 之后输入 `git lg` 即可 |
| `git init` | 在当前目录建立仓库 | 生成隐藏 `.git` 目录 |
| `git init -b main` | 初始化并显式指定分支为 `main` | 不依赖全局默认分支配置 |
| `git config user.name "名字"` | 只给当前仓库设置姓名 | 去掉 `--global` 即局部生效 |

日常首次装机只需执行表中前四项配置；之后换项目不必重复设置全局项。

## B.3 查看状态、历史、差异与搜索

**表 B-3 查看类命令**

| 命令 | 作用 | 常用变体 |
|------|------|----------|
| `git status` | 查看工作区与暂存区状态 | `git status -s` 每行一条精简输出 |
| `git log` | 按时间倒序列出提交 | 按 `q` 退出分页 |
| `git log --oneline` | 每条提交压成一行 | 显示短编号与说明 |
| `git log --oneline --graph --decorate --all` | 图形化显示全部分支历史 | 看清分叉与合并最直观 |
| `git log -n 5` | 只看最近 5 条 | 数字可改 |
| `git log --author=" Zhang"` | 按作者筛选 | 关键字不必完全匹配 |
| `git log --since="2026-01-01"` | 只看某日期之后的提交 | 可配 `--until` |
| `git log --grep="fix"` | 按提交说明搜索 | 区分大小写可加 `-i` |
| `git log --stat` | 每条提交附带改动文件与行数统计 | 快速看改动规模 |
| `git log --follow 文件名` | 追踪单个文件（含改名）的历史 | 查某份文档何时被改 |
| `git log -- 文件名` | 只看涉及该文件的提交 | 注意 `--` 不能省 |
| `git diff` | 工作区与暂存区的差异 | 不加参数最常用 |
| `git diff --staged` | 暂存区与最后一次提交的差异 | 提交前复核用；旧写法 `--cached` |
| `git diff HEAD` | 工作区与最后一次提交的全部差异 | 含未暂存与已暂存 |
| `git diff HEAD~1` | 当前工作区与上一条提交的差异 | 换成编号可对比任意历史点 |
| `git diff 分支A..分支B` | 比较两个分支的差异 | 也接受两个提交编号 |
| `git diff --stat` | 只显示改动文件与行数汇总 | 不展开逐行内容 |
| `git diff --word-diff` | 按词而不是按行显示差异 | 适合长句只改了几个字 |
| `git show 提交编号` | 查看某次提交的说明与逐行改动 | `git show HEAD` 看最近一次 |
| `git show 提交编号:文件名` | 查看历史某次提交里的文件内容 | 不改动当前工作区 |
| `git blame 文件名` | 逐行显示最后修改人与提交编号 | 定位某行是谁改的 |
| `git shortlog -sn` | 按作者统计提交次数 | `-s` 省略说明，`-n` 按次数排序 |
| `git reflog` | 查看本地 HEAD 的全部移动记录 | 找回误 reset 的提交 |
| `git grep "关键词"` | 在当前版本的文件内容里搜文字 | 比系统搜索更快且只搜受跟踪文件 |

## B.4 跟踪、暂存、提交与文件操作

**表 B-4 改动与提交类命令**

| 命令 | 作用 | 示例或边界 |
|------|------|------------|
| `git add 文件名` | 把指定文件的改动放入暂存区 | 可一次写多个文件名 |
| `git add .` | 添加当前目录及子目录的所有改动 | 先配好 `.gitignore` 再常用 |
| `git add -A` | 添加整个仓库的所有改动（含删除） | 与 `git add --all` 等价 |
| `git add -u` | 只添加已跟踪文件的改动与新删除 | 不收起未跟踪的新文件 |
| `git add -p` | 逐块询问是否暂存，可只挑一部分改动 | 改了一大段但只想提交一行时很有用 |
| `git commit -m "说明"` | 把暂存区内容正式提交 | 最常用提交写法 |
| `git commit -am "说明"` | 跳过 `git add`，直接提交已跟踪文件的改动 | 对未跟踪的新文件无效 |
| `git commit --amend -m "新说明"` | 用新说明与新暂存内容替换最后一条提交 | 仅用于尚未推送的本地提交 |
| `git commit --amend --no-edit` | 补文件到最后一条提交，保留原说明 | 先 `git add 漏掉的文件` |
| `git rm 文件名` | 从工作区删除文件并记入暂存区 | 磁盘文件会一起被删 |
| `git rm --cached 文件名` | 只停止跟踪，保留磁盘上的文件 | 把误加入的文件补进 `.gitignore` 时用 |
| `git mv 旧名 新名` | 给文件改名并记入暂存区 | 等价于 `mv` 后 `git add` 与 `git rm` |
| `git restore 文件名` | 丢弃工作区未暂存的改动 | 不可撤销，执行前先看 `git diff` |
| `git restore --staged 文件名` | 把文件从暂存区撤出，保留文件内容 | 无提交的新仓库改用 `git rm --cached` |
| `git restore --source=HEAD~1 文件名` | 用上一条提交的版本覆盖工作区文件 | 只取回单个旧文件，不改历史指针 |
| `git clean -n` | 预览将删除哪些未跟踪文件 | 加 `-d` 含未跟踪目录 |
| `git clean -fd` | 真正删除未跟踪文件与目录 | 不可恢复，绝不在重要目录使用 |

## B.5 撤销、回退、暂存与搬运提交

**表 B-5 撤销与恢复类命令**

| 命令 | 作用 | 风险与替代 |
|------|------|------------|
| `git reset --soft HEAD~1` | 撤销最后一条提交，改动留在暂存区 | 不丢内容，适合重新整理提交 |
| `git reset HEAD~1` | 默认 `--mixed`：撤销提交，改动回到未暂存 | 不丢工作区内容 |
| `git reset --hard HEAD~1` | 撤销提交并丢弃工作区与暂存区改动 | 高风险，未提交内容无法找回 |
| `git reset --hard 提交编号` | 把分支指针与工作区都退到指定提交 | 已提交部分可用 `reflog` 找回 |
| `git reset 文件名` | 把单个文件从暂存区撤出 | 等价于 `git restore --staged 文件名` |
| `git revert 提交编号` | 生成一条反向提交，抵消指定提交 | 不改已有历史，适合已推送内容 |
| `git revert --no-edit 提交编号` | 用默认说明直接完成 revert | 不打开编辑器 |
| `git revert --continue` / `--abort` | 冲突处理后继续 / 放弃 revert | 与 merge 冲突处理不同，无需手动 commit |
| `git reflog` | 列出 HEAD 移动轨迹与对应编号 | 找回被 reset 掉的提交 |
| `git stash` | 收起已跟踪文件的未提交改动 | 默认不含未跟踪的新文件 |
| `git stash push -m "临时收起"` | 带说明收起改动，便于日后辨认 | 推荐写法 |
| `git stash -u` | 连同未跟踪文件一起收起 | 不含被 `.gitignore` 忽略的文件 |
| `git stash list` | 列出全部 stash 条目 | 形如 `stash@{0}` |
| `git stash show -p stash@{0}` | 查看某条 stash 的具体内容 | 取回前先确认 |
| `git stash pop` | 取回最近一条 stash 并删除该条目 | 工作区不干净时可能冲突 |
| `git stash apply stash@{0}` | 取回指定条目但保留在列表中 | 适合同一份改动多处试用 |
| `git stash drop stash@{0}` | 删除指定 stash 条目 | 删除后无法恢复 |
| `git stash clear` | 清空全部 stash | 不可恢复 |
| `git cherry-pick 提交编号` | 把另一分支上的单条提交搬进当前分支 | 只搬这一条，不合并整条分支 |
| `git cherry-pick --continue` / `--abort` | 冲突处理后继续 / 放弃 cherry-pick | 操作前确保工作区干净 |

## B.6 远程与网络同步

**表 B-6 远程类命令**

| 命令 | 作用 | 示例或说明 |
|------|------|------------|
| `git remote -v` | 列出全部远程别名与地址 | 显示 `fetch` 与 `push` 两个地址 |
| `git remote add 别名 地址` | 添加远程仓库 | 惯例把主远程命名为 `origin` |
| `git remote set-url 别名 新地址` | 修改远程地址 | HTTPS 换 SSH 时用 |
| `git remote remove 别名` | 删除远程关联 | 只删本地配置，不删网站仓库 |
| `git remote rename 旧名 新名` | 重命名远程别名 | 例如 `origin` 改 `upstream` |
| `git remote show origin` | 查看远程分支与跟踪关系 | 排查推送目标时用 |
| `git ls-remote 地址` | 只读列出远端的分支与标签 | 不下载内容，不动本地仓库 |
| `git clone 地址` | 完整复制远程仓库到本地 | 自动完成 init 并关联 `origin` |
| `git clone 地址 目录名` | 克隆并指定本地文件夹名 | 不写目录名则用仓库名 |
| `git clone -b 分支名 地址` | 克隆后直接切换到指定分支 | 默认克隆的是远程默认分支 |
| `git clone --depth 1 地址` | 只取最近一次提交（浅克隆） | 历史不完整，不适合继续维护 |
| `git fetch` | 下载远程最新记录，不改工作区文件 | 最安全的同步第一步 |
| `git fetch --prune` | 下载并清理本地已失效的远程分支记录 | 远端删过分支时用 |
| `git fetch upstream` | 只从名为 `upstream` 的远程下载 | Fork 同步上游的标准动作 |
| `git pull` | 下载并合并到当前分支 | 等价于 `fetch` 加 `merge` |
| `git pull --rebase` | 下载后把本地提交接在远程提交之后 | 历史更线性，适合协作前同步 |
| `git pull origin main` | 指定从 `origin` 的 `main` 拉取到当前分支 | 未设置上游跟踪时常用 |
| `git push` | 上传当前分支已设置的跟踪远程 | 需先 `push -u` 建立跟踪 |
| `git push -u origin main` | 首次推送并把本地 `main` 关联到 `origin/main` | 之后直接 `git push` 即可 |
| `git push --dry-run` | 预览将要推送哪些提交，不真正上传 | 大型推送前先确认 |
| `git push --tags` | 推送全部本地标签 | 标签默认不随 `push` 上传 |
| `git push origin v1.0` | 只推送指定标签 | 发布版本时常用 |
| `git push origin --delete 分支名` | 删除远程分支 | 先确认已合并，再通知协作者 |
| `git push --force-with-lease` | 仅在远端无他人新提交时覆盖远端分支 | 替代危险的 `push --force` |

## B.7 分支、合并、变基与标签

**表 B-7 分支与标签类命令**

| 命令 | 作用 | 示例或说明 |
|------|------|------------|
| `git branch` | 列出本地分支，星号标出当前分支 | 后面加名字即创建分支 |
| `git branch -a` | 列出本地与远程全部分支 | `origin/main` 是上次同步时远端的位置 |
| `git branch -r` | 只列远程分支 | |
| `git branch -v` | 显示每条分支的最后一条提交 | 快速分辨各分支进度 |
| `git branch -d 分支名` | 删除已合并的分支 | 未合并会被拒绝，属安全删除 |
| `git branch -D 分支名` | 强制删除分支，不检查是否合并 | 未合并提交可能因此丢失 |
| `git branch -m 新名字` | 给当前分支改名 | 已推送到远程时还需同步删除旧远程分支 |
| `git branch --merged` | 列出已并入当前分支的分支 | 用于清理完成的功能分支 |
| `git branch --no-merged` | 列出尚未并入当前分支的分支 | 防止误删未合并工作 |
| `git switch 分支名` | 切换到指定分支 | 新版推荐写法 |
| `git switch -c 分支名` | 创建并立刻切换到新分支 | 最常用建分支写法 |
| `git switch -c 新分支 起点` | 从指定提交或分支开出新分支 | 如 `git switch -c fix main` |
| `git switch --detach 提交编号` | 脱离分支，直接查看某条历史提交 | 仅查看，不要在此直接提交 |
| `git checkout 分支名` | 旧版切换分支写法 | 与 `switch` 等价 |
| `git checkout -b 分支名` | 旧版创建并切换分支写法 | 与 `switch -c` 等价 |
| `git checkout -- 文件名` | 旧版丢弃工作区改动写法 | 推荐改用 `git restore 文件名` |
| `git merge 分支名` | 把指定分支合并进当前分支 | 可能触发冲突，按 6.4 节处理 |
| `git merge --no-ff 分支名` | 即使能快进也生成一条合并提交 | 保留「做过一次合并」的记录 |
| `git merge --abort` | 放弃尚未提交完成的合并 | 冲突改乱时的退路 |
| `git merge --continue` | 冲突解决并 `git add` 后继续合并 | |
| `git rebase 基线分支` | 把当前分支的提交重放到基线分支之后 | 只改写本地尚未共享的提交 |
| `git rebase -i HEAD~3` | 交互式整理最近 3 条提交（合并、改说明） | 进阶用法，不改写已推送的提交 |
| `git rebase --continue` / `--skip` / `--abort` | 冲突后继续 / 跳过当前提交 / 放弃变基 | 冲突处理后先 `git add` |
| `git tag` | 列出全部标签 | 按字母排序 |
| `git tag v1.0` | 给当前提交贴轻量标签 | 标签只是指向提交的名字 |
| `git tag -a v1.0 -m "首个正式版"` | 创建带说明与签名的附注标签 | 发布版本推荐 |
| `git tag v1.0 提交编号` | 给历史某条提交补标签 | 编号可用 `git log --oneline` 查 |
| `git tag -d v1.0` | 删除本地标签 | 远端标签需用 `push origin --delete v1.0` |
| `git worktree add ../目录 分支名` | 在另一目录同时检出另一条分支 | 不用反复 `switch` 就能并行处理两条分支 |
| `git worktree list` / `remove ../目录` | 列出 / 移除额外工作目录 | 主工作目录不受影响 |

## B.8 排查、归档与离线传递

**表 B-8 排查与工具类命令**

| 命令 | 作用 | 示例或说明 |
|------|------|------------|
| `git bisect start` | 开启二分查找，定位引入问题的提交 | 适合「以前能用、现在坏了」 |
| `git bisect bad` | 标记当前版本有问题 | 接着 `git switch` 到一个旧版本 |
| `git bisect good` | 标记当前版本正常 | Git 自动二分切换，重复标记直到定位 |
| `git bisect reset` | 结束二分查找并回到原分支 | 查找结束后务必执行 |
| `git fsck --lost-found` | 检查对象库完整性并列出悬空提交 | 极端情况下找回无引用对象 |
| `git gc` | 压缩与清理仓库内部对象 | Git 会自动执行，一般无需手动 |
| `git archive --format=zip -o out.zip HEAD` | 导出不含 `.git` 历史的干净压缩包 | 发给不需要仓库历史的人 |
| `git archive --format=tar.gz -o out.tar.gz v1.0` | 按标签导出指定版本 | 打包发布常用 |
| `git bundle create repo.bundle --all` | 把整个仓库打包成单个离线文件 | 无网络时通过 U 盘或邮件传递 |
| `git clone repo.bundle 目录` | 从 bundle 文件还原仓库 | 支持完整的提交与分支历史 |

## B.9 推荐别名与危险命令红线

每天重复输入长命令时，可用别名缩短。以下六条均为只读或低风险别名，可逐行依次配置（每行敲完按回车，敲完一条会出现新的提示符）：

```bash
# 按顺序逐行输入，每行敲完按回车
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.df diff
```

配置后 `git st` 等价于 `git status`，`git lg` 直接显示带分支图的紧凑历史。别名只改变输入长度，不改变命令行为。

**表 B-9 危险命令与安全替代**

| 高风险操作 | 可能后果 | 安全替代 |
|------------|----------|----------|
| `git reset --hard` | 未提交改动被覆盖且无法找回 | 先看 `git status`，改用 `reset --soft` 或 `git stash` |
| `git clean -fd` | 删除全部未跟踪文件，不可恢复 | 先 `git clean -n` 预览，再逐项确认 |
| `git push --force` | 覆盖远程历史，可能抹掉他人提交 | `git push --force-with-lease`，或先 `git pull --rebase` |
| 对已推送提交执行 `rebase` / `amend` | 协作者历史与远端不一致 | 已推送的撤销统一用 `git revert` |
| `git branch -D` | 丢弃尚未合并的分支提交 | 先用 `git branch -d`；确需强删前用 `git log 分支名` 确认内容 |
| 直接删除 `.git` 目录 | 全部历史瞬间消失 | 需要重新开始时先 `git bundle` 或复制整个文件夹备份 |

---

# 附录 L 命令总表与资料索引

## L.1 按场景速查

**表 L-1 常用命令一页速查**

| 场景 | 命令 |
|------|------|
| 安装确认 | `git --version` |
| 首次设置身份 | `git config --global user.name "名字"`、`git config --global user.email "邮箱"` |
| 查看配置 | `git config --global --list` |
| 新建仓库 | `git init` |
| 查看状态 | `git status` |
| 跟踪文件 | `git add 文件`、`git add .`、`git add -A` |
| 正式存档 | `git commit -m "说明"` |
| 查看历史 | `git log --oneline --graph --decorate` |
| 查看差异 | `git diff`、`git diff --staged`、`git show 编号` |
| 丢弃未暂存改动 | `git restore 文件` |
| 撤销暂存 | `git restore --staged 文件` |
| 修改最后提交 | `git commit --amend -m "新说明"` |
| 回退历史 | `git reset --soft/--mixed/--hard 编号` |
| 找回丢失提交 | `git reflog`、`git reset --hard 编号` |
| 撤销已推送提交 | `git revert 编号` |
| 忽略规则 | 编辑 `.gitignore`；已跟踪文件用 `git rm --cached 文件` |
| 关联远程 | `git remote add origin 地址`、`git remote -v` |
| 上传 | `git push`、`git push -u origin main` |
| 下载并合并 | `git pull`、`git pull --rebase` |
| 只下载不合并 | `git fetch` |
| 复制整个远程仓库 | `git clone 地址` |
| 查看分支 | `git branch`、`git branch -a` |
| 建与切分支 | `git switch -c 分支名`、`git switch 分支名` |
| 合并分支 | `git merge 分支名`、`git merge --abort` |
| 删除分支 | `git branch -d 分支名` |
| 临时收起改动 | `git stash`、`git stash pop` |
| 打版本标签 | `git tag v1.0`、`git push origin v1.0` |

## L.2 官方与推荐资料

按查阅目的排序，均为可长期对照的一手资料：

1. Pro Git 中文书（免费在线版）：从基础到内部原理，覆盖面最全。https://git-scm.com/book/zh/v2
2. Git 官方命令手册：每条命令的全部参数与行为。https://git-scm.com/docs
3. Git 官方入门指南（英文）：简明安装与首次配置。https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
4. GitHub Skills 互动课程：在浏览器里逐步练习仓库、分支与 PR。https://skills.github.com
5. GitHub Docs 中文文档：远程仓库、PR、令牌与 SSH 配置。https://docs.github.com/zh
6. Gitee 帮助中心：国内平台建库、SSH 密钥与推送指引。https://help.gitee.com
7. GitHub Desktop 官方使用说明：图形界面入门。https://docs.github.com/zh/desktop
8. Git 官方 GUI 工具列表：各平台客户端索引。https://git-scm.com/downloads/guis
9. Atlassian Git 教程：分支策略与协作流程图解（英文）。https://www.atlassian.com/git/tutorials
10. Oh Shit, Git!?!：按「我搞砸了什么」检索的急救速查（英文）。https://ohshitgit.com

## 参考文献

[1] Chacon S, Straub B. Pro Git. 2nd ed. Apress, 2014. https://git-scm.com/book/en/v2
[2] Git Project. Git Documentation: git-STATUS(1), git-RESTORE(1), git-RESET(1), git-REFLOG(1). https://git-scm.com/docs
[3] GitHub, Inc. GitHub Docs: Connecting to GitHub with SSH. https://docs.github.com/en/authentication/connecting-to-github-with-ssh
[4] GitHub, Inc. GitHub Docs: Managing personal access tokens. https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
[5] GitHub, Inc. Hello World: Creating a Pull Request. https://docs.github.com/en/get-started/using-github/github-flow
[6] Git Project. gitignore(5) — Specifies intentionally untracked files to ignore. https://git-scm.com/docs/gitignore
[7] Gitee. SSH 公钥配置与仓库推送帮助文档. https://help.gitee.com
[8] Git Project. gitattributes(5) / core.autocrlf 文档. https://git-scm.com/docs/git-config
[9] GitHub, Inc. Git Cheat Sheet（官方速查表）. https://education.github.com/git-cheat-sheet-education.pdf
[10] Git Project. git-filter-repo 项目文档（历史敏感信息清理）. https://github.com/newren/git-filter-repo

---

## 总目录

- [Git 使用教程（零基础详尽版）](#git-使用教程零基础详尽版)
  - [导读](#导读)
    - [如何阅读本教程](#如何阅读本教程)
- [第一篇 先认识电脑与文件](#第一篇-先认识电脑与文件)
  - [1.1 文件、文件夹与后缀名](#11-文件文件夹与后缀名)
  - [1.2 路径：文件到底放在哪里](#12-路径文件到底放在哪里)
  - [1.3 命令行是什么，怎么打开](#13-命令行是什么怎么打开)
  - [1.4 三条最基础的命令行操作](#14-三条最基础的命令行操作)
  - [1.5 代码块怎么读：逐行、任选与整段脚本](#15-代码块怎么读逐行任选与整段脚本)
  - [1.6 纯文本、编码与编辑器](#16-纯文本编码与编辑器)
- [第二篇 Git 是什么与装好它](#第二篇-git-是什么与装好它)
  - [2.1 没有 Git 时的文件管理](#21-没有-git-时的文件管理)
  - [2.2 三个核心概念：仓库、提交、快照](#22-三个核心概念仓库提交快照)
  - [2.3 安装 Git](#23-安装-git)
  - [2.4 第一次使用前的身份设置](#24-第一次使用前的身份设置)
  - [2.5 三个区域与四种状态](#25-三个区域与四种状态)
- [第三篇 本地第一次提交](#第三篇-本地第一次提交)
  - [第三篇导引](#第三篇导引)
  - [3.1 建练习目录并初始化](#31-建练习目录并初始化)
  - [3.2 查看状态：`git status`](#32-查看状态git-status)
  - [3.3 加入暂存区：`git add`](#33-加入暂存区git-add)
  - [3.4 提交：`git commit`](#34-提交git-commit)
  - [3.5 查看历史：`git log`](#35-查看历史git-log)
  - [3.6 修改文件、看懂差异、再提交一次](#36-修改文件看懂差异再提交一次)
  - [3.7 提交信息怎么写](#37-提交信息怎么写)
- [第四篇 撤回与后悔药](#第四篇-撤回与后悔药)
  - [4.1 丢弃工作区里还没暂存的修改](#41-丢弃工作区里还没暂存的修改)
  - [4.2 把文件从暂存区撤出来](#42-把文件从暂存区撤出来)
  - [4.3 修改最后一次提交](#43-修改最后一次提交)
  - [4.4 回退到历史提交：`git reset` 三种模式](#44-回退到历史提交git-reset-三种模式)
  - [4.5 找回「被回退掉」的提交：`git reflog`](#45-找回被回退掉的提交git-reflog)
  - [4.6 安全地撤销一条旧提交：`git revert`](#46-安全地撤销一条旧提交git-revert)
  - [4.7 忽略文件：`.gitignore`](#47-忽略文件gitignore)
- [第五篇 远程仓库与上网协作](#第五篇-远程仓库与上网协作)
  - [5.1 本地与远程：两份副本怎么同步](#51-本地与远程两份副本怎么同步)
  - [5.2 选择托管平台并建仓库](#52-选择托管平台并建仓库)
  - [5.3 HTTPS 与 SSH：两种连接方式的差别](#53-https-与-ssh两种连接方式的差别)
  - [5.4 关联远程仓库](#54-关联远程仓库)
  - [5.5 第一次推送](#55-第一次推送)
  - [5.6 取回远程更新：`git fetch` 与 `git pull`](#56-取回远程更新git-fetch-与-git-pull)
  - [5.7 从零克隆别人的仓库](#57-从零克隆别人的仓库)
  - [5.8 换一台电脑继续工作](#58-换一台电脑继续工作)
  - [5.9 自己创建项目，让别人加入](#59-自己创建项目让别人加入)
    - [5.9.1 路径 A：邀请协作者进入同一个仓库](#591-路径-a邀请协作者进入同一个仓库)
    - [5.9.2 路径 B：公开仓库，等别人 Fork 后提 PR](#592-路径-b公开仓库等别人-fork-后提-pr)
  - [5.10 别人的项目，自己如何加入](#510-别人的项目自己如何加入)
    - [5.10.1 情形 A：收到协作者邀请，直接参与同一个仓库](#5101-情形-a收到协作者邀请直接参与同一个仓库)
    - [5.10.2 情形 B：没有邀请，通过 Fork 参与公开项目](#5102-情形-b没有邀请通过-fork-参与公开项目)
    - [5.10.3 情形 C：只想下载或查看，不参与修改](#5103-情形-c只想下载或查看不参与修改)
    - [5.10.4 加入别人项目时的六个常见坑](#5104-加入别人项目时的六个常见坑)
  - [5.11 两种协作入口怎么选](#511-两种协作入口怎么选)
- [第六篇 分支与合并](#第六篇-分支与合并)
  - [6.1 分支是什么](#61-分支是什么)
  - [6.2 查看、创建与切换分支](#62-查看创建与切换分支)
  - [6.3 在分支上工作并合并回主干](#63-在分支上工作并合并回主干)
  - [6.4 冲突：为什么会撞车，怎么一步一步解决](#64-冲突为什么会撞车怎么一步一步解决)
  - [6.5 删除与清理分支](#65-删除与清理分支)
  - [6.6 拉取请求与合并请求（PR / MR）](#66-拉取请求与合并请求pr--mr)
  - [6.7 常见的分支约定](#67-常见的分支约定)
- [第七篇 每天怎么用它](#第七篇-每天怎么用它)
  - [7.1 个人项目的固定循环](#71-个人项目的固定循环)
  - [7.2 团队项目的固定循环](#72-团队项目的固定循环)
  - [7.3 提交前自查清单](#73-提交前自查清单)
  - [7.4 图形界面工具与命令行对照](#74-图形界面工具与命令行对照)
  - [7.5 常用补充命令](#75-常用补充命令)
- [第八篇 报错与事故处理](#第八篇-报错与事故处理)
  - [8.1 看懂报错的三步法](#81-看懂报错的三步法)
  - [8.2 常见报错诊断矩阵](#82-常见报错诊断矩阵)
  - [8.3 四类常见事故的急救步骤](#83-四类常见事故的急救步骤)
  - [8.4 求助时怎么把问题讲清楚](#84-求助时怎么把问题讲清楚)
- [附录 A 术语、误区与练习](#附录-a-术语误区与练习)
  - [A.1 术语对照](#a1-术语对照)
  - [A.2 初学常见误区](#a2-初学常见误区)
  - [A.3 30 分钟上手练习](#a3-30-分钟上手练习)
  - [A.4 自测题与答案](#a4-自测题与答案)
- [附录 B 常用 Git 命令大全](#附录-b-常用-git-命令大全)
  - [B.1 读懂命令的通用约定](#b1-读懂命令的通用约定)
  - [B.2 安装确认、配置与初始化](#b2-安装确认配置与初始化)
  - [B.3 查看状态、历史、差异与搜索](#b3-查看状态历史差异与搜索)
  - [B.4 跟踪、暂存、提交与文件操作](#b4-跟踪暂存提交与文件操作)
  - [B.5 撤销、回退、暂存与搬运提交](#b5-撤销回退暂存与搬运提交)
  - [B.6 远程与网络同步](#b6-远程与网络同步)
  - [B.7 分支、合并、变基与标签](#b7-分支合并变基与标签)
  - [B.8 排查、归档与离线传递](#b8-排查归档与离线传递)
  - [B.9 推荐别名与危险命令红线](#b9-推荐别名与危险命令红线)
- [附录 L 命令总表与资料索引](#附录-l-命令总表与资料索引)
  - [L.1 按场景速查](#l1-按场景速查)
  - [L.2 官方与推荐资料](#l2-官方与推荐资料)
  - [参考文献](#参考文献)

## 表目录

- 表 0-1 学完后能完成的事
- 表 1-1 常见文件后缀名
- 表 1-2 打开终端的方法
- 表 1-3 目录操作命令
- 表 2-1 复制文件夹与 Git 的对照
- 表 2-2 各系统安装方式
- 表 2-3 三个区域与对应命令
- 表 3-1 `git status` 常见输出解读
- 表 4-1 `git reset` 三种模式对照
- 表 4-2 `.gitignore` 常见规则写法
- 表 4-3 后悔药速查矩阵
- 表 5-1 常见代码托管平台
- 表 5-2 HTTPS 与 SSH 对照
- 表 5-3 远程同步命令速查
- 表 5-4 常见权限档位
- 表 5-5 Fork 场景下的两个远程别名
- 表 5-6 邀请协作者与 Fork 加 PR 对照
- 表 5-7 三个平台的入口名称对照
- 表 6-1 冲突标记的含义
- 表 7-1 常见图形界面工具
- 表 7-2 同一动作的命令行与界面对照
- 表 7-3 补充命令速查
- 表 8-1 常见报错与处理
- 表 A-1 新手高频术语
- 表 A-2 自测题
- 表 B-1 命令书写符号与高频选项
- 表 B-2 配置与初始化命令
- 表 B-3 查看类命令
- 表 B-4 改动与提交类命令
- 表 B-5 撤销与恢复类命令
- 表 B-6 远程类命令
- 表 B-7 分支与标签类命令
- 表 B-8 排查与工具类命令
- 表 B-9 危险命令与安全替代
- 表 L-1 常用命令一页速查
