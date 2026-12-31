# Jot

**实测校准的极简实时排版工作台 + 配套 AI 排版 Skill（`x-format`）** · Crafted by [Josh (@ohmyjosh_ai)](https://x.com/ohmyjosh_ai)

👉 **在线直接使用**：https://ohmyjoooooosh-commits.github.io/jot/

---

## 为什么做 Jot？

在 X 发中长推文时，发推框的字号和真实信息流对不上，发出去才发现莫名掉出 1–3 个「孤字」、段落糊成密不透风的灰墙，或者钩子掉进了「Show more」折叠线下面。

在 X 上作者改不了字体、字号和栏宽，真正能控制的只有 **留白、断行、孤字和版面灰度**。

**Jot** 把「实时像素级样张预览」和「AI 排版闭环」打通成一套零后端开源工作流：
- **普通用户**：打开网页就能边改边看，点一下 **「给 AI 精修」** 直接带实时孤字/灰墙诊断复制给 ChatGPT / Claude / Gemini / Cursor；
- **Agent 用户**：直接安装本仓库附带的 [**`x-format` Skill**](./skills/x-format/SKILL.md)，用 AI 排完后一键通过 URL Hash 传入 Jot 复核。

---

## 核心特性

- **实测物理参数校准**：
  - 桌面信息流：**`518 px`**（`15px / 20px`，`200px` 折叠线标尺）
  - 手机 App 窄栏：**`306 px`**（`15px / 20px`）
  - 帖子详情页：**`566 px`**（`17px / 24px`）
  - 长文模式：**`566 px`**（Title `34/44` · H2 `26/36` · Body `17/28`，段距 `28px`）
- **瑞士编辑部光学辅助线 (`|-| 辅助线`)**：栏宽虚线边界、基线网格、暖色 `段距 20px / 28px` 标尺带，一眼看清内紧外松。
- **版面灰度视检 (`◐ 版面灰度`)**：一键柔化字形（Squint Test），像书籍设计师眯眼看样张一样检查整篇留白节奏。
- **像素级孤字 & 灰墙实时体检 + 「给 AI 精修」联动**：自动抓取桌面和手机双端的具体孤字与灰墙位置，一键生成携带实时诊断的精修 Prompt，贴给任意 AI 秒修。
- **URL Hash 纯前端直传草稿**：支持 `https://ohmyjoooooosh-commits.github.io/jot/#text=<URL编码内容>` 直接载入草稿（纯前端解析，不经过服务器）。
- **右边缘自由拖动测折行 + 极简样张设置**：支持浅色 / 纯黑切换、4 套素雅纸面微染色、自定义预览昵称 / `@handle` 与头像徽标，自动保存在浏览器本地。

---

## 安装配套 AI Agent Skill（`x-format`）

如果你使用 **Antigravity / Claude Code / Cursor** 等支持 Agent Skills 的工具，可直接将仓库里的 [`skills/x-format`](./skills/x-format) 复制到你的本地 skills 目录（如 `~/.agents/skills/x-format`）：

```bash
git clone https://github.com/ohmyjoooooosh-commits/jot.git /tmp/jot-repo
cp -r /tmp/jot-repo/skills/x-format ~/.agents/skills/x-format
```

之后直接对你的 AI 说 `/x-format` 或「按 X 格式整理一下」即可自动应用整套排版规范。

---

## 变成 Mac / 桌面独立小窗口

1. 用 Chrome 打开 https://ohmyjoooooosh-commits.github.io/jot/
2. 点击菜单 **「投放、保存和分享 → 安装页面为应用」**
3. 即可固定在程序坞里，作为无地址栏、秒开零常驻内存的独立排版窗口使用。

## 致谢与协议

排版哲学与部分交互灵感致敬 [Cuvii Typography Notes](https://cuvii.dev/notes/zh/typography/)。

本项目采用 [MIT License](./LICENSE) 开源。
