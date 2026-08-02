# make-knowledge-cards

`make-knowledge-cards` 是一个开源 Codex skill，用于把用户粘贴的文章或本地 `.md`、`.txt` 文件转换成简洁、忠于原文的知识卡片。

## 项目解决什么问题

长文章往往包含重复表达、次要细节和多个相互交织的观点，直接做摘要又容易把多个知识点混在一起。`make-knowledge-cards` 会筛选原文中真正重要、能够独立理解的内容，并整理成适合学习和复习的卡片。

项目强调忠于输入内容：不使用外部知识补充原文，不把作者观点改写成既定事实，也不会为了达到固定数量而编造或重复内容。

## 主要功能

- 接受直接粘贴的文章，以及本地 `.md`、`.txt` 文件。
- 按重要性、解释价值、实用性和原文支持程度筛选知识点。
- 每张卡片只讲一个知识点，并删除同义重述、正反重复和次要内容。
- 每张卡片包含标题、核心知识、简明解释，以及原文例子或自测问题。
- 通常生成 5～8 张卡片；原文信息不足时生成少于 5 张，最多不超过 8 张。
- 保留原文的适用范围、限定条件、不确定性和观点归属。
- 默认使用原文语言输出，也可以按照用户要求切换语言。

暂不支持网页抓取、PDF、Anki 导出和图形界面。仅提供 URL 时，skill 会要求用户粘贴正文或提供受支持的本地文件。

## 安装方法

本项目不包含执行脚本，也不需要安装 Python 包或其他第三方依赖。只需把 skill 目录复制到 Codex 的 skills 目录。

在项目根目录使用 PowerShell 执行：

```powershell
$skillsRoot = if ($env:CODEX_HOME) {
    Join-Path $env:CODEX_HOME 'skills'
} else {
    Join-Path $env:USERPROFILE '.codex\skills'
}

$target = Join-Path $skillsRoot 'make-knowledge-cards'
New-Item -ItemType Directory -Force -Path $skillsRoot | Out-Null

if (Test-Path -LiteralPath $target) {
    throw "目标目录已存在，请先备份或移走已有 skill：$target"
}

Copy-Item -Recurse -LiteralPath '.\skills\make-knowledge-cards' -Destination $target
```

当 `CODEX_HOME` 未设置时，Windows 默认安装位置为：

```text
%USERPROFILE%\.codex\skills\make-knowledge-cards
```

安装后的目录中应包含：

```text
make-knowledge-cards/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## 使用方法

安装后，可以在 Codex 中通过 `$make-knowledge-cards` 调用。

直接粘贴文章：

```text
$make-knowledge-cards 请把下面的文章整理成知识卡片：
[粘贴文章正文]
```

读取本地 Markdown 文件：

```text
$make-knowledge-cards 请把 ./notes/article.md 转换成知识卡片。
```

读取本地纯文本文件并指定输出语言：

```text
$make-knowledge-cards 请读取 D:\notes\article.txt，并输出英文知识卡片。
```

在当前项目内开发或测试、尚未全局安装时，也可以明确指定 skill 路径：

```text
请使用 ./skills/make-knowledge-cards，把下面的文章转换成知识卡片：
[粘贴文章正文]
```

## 输入输出示例

输入：

```text
一份团队手册建议在会议前发送书面材料，让参与者先了解事实和背景。会议时间主要用来讨论仍有分歧的问题，而不是逐段朗读材料。会议结束后，负责人应记录决定、责任人和截止时间，避免讨论结果无法执行。
```

输出：

```markdown
原文只支持 3 张重要且独立的知识卡片。

## 1. 会前材料用于统一事实基础

- **核心知识：** 会议前发送书面材料，让参与者提前了解事实和背景。
- **简明解释：** 预读把基础信息的理解放在会前完成，为会议讨论做准备。
- **自测问题：** 会前书面材料要帮助参与者提前了解什么？

## 2. 会议应聚焦尚存的分歧

- **核心知识：** 会议时间主要用于讨论仍有分歧的问题，而不是逐段朗读材料。
- **简明解释：** 手册把会议的主要用途限定为处理分歧。
- **自测问题：** 根据手册，会议时间不应主要花在什么事情上？

## 3. 会后记录让决定可执行

- **核心知识：** 会后应记录决定、责任人和截止时间。
- **简明解释：** 这些记录用于避免讨论结果无法执行。
- **自测问题：** 为了让讨论结果能够执行，会后需要记录哪三项内容？
```

这个示例只有 3 个重要且独立的知识点，因此不会为了达到 5 张卡片而拆分或重复内容。

## 许可

本项目采用 [MIT License](./LICENSE)。
