---
name: x-format
description: Format and polish Chinese X (Twitter) drafts—both short/medium posts (threads) and long X Articles—using Cuvii whitespace rhythm, Chinese copywriting hygiene, platform rendering guardrails, and light anti-AI cadence cleanup without altering author voice or facts. Use when the user asks to format, polish layout, remove AI stiffness, or prepare Chinese text for X ("X 格式化", "排版一下发 X", "按 X 格式整理", "优化推文排版", "整理成 X Article").
---

# X Format（通用中文 X 排版师）

面向所有中文 X 内容的统一排版规范，覆盖**普通推文（短推 / 中长推 / Thread）**与 **X Article 长文**两种载体，配套实时排版台 [**Jot**](https://ohmyjoooooosh-commits.github.io/jot/)。核心目标：让文字在 X 的信息流与长文页里**自然呼吸、像真人在说话、无 AI 模板味、粘贴零崩坏**。

## 核心红线（只理版式，不洗稿）

- **保原意与人味**：只调整留白、断行、层级和明显 AI 套话；**严禁篡改事实、删减实测数据、磨平作者原本的吐槽锋芒或口语质感**，绝不把大白话改写成公关稿或说明书。

## 1. 先判别载体模式

根据文本体量、结构需求或用户指令二选一：
- **模式 A：普通推文（短推 / 中长推 / Thread）** — 默认模式，纯文本发布。
- **模式 B：X Article（富文本长文）** — 深度文章、长篇测评/教程或含多图长文时使用。

## 2. 共享母法（Cuvii 排版哲学 + 中文卫生 + 去 AI 腔）

1. **内紧外松（Proximity）**：同属一个意群的句子紧贴（单换行），不同节拍之间空 1 行。靠留白建层级，不靠装饰符号硬隔断。
2. **灰度错落（Visual Density）**：短句（留出右侧呼吸空间）与 2–3 行中型段落交替出现，禁止连续堆叠多段等长灰块。
3. **中文文案卫生**：
   - 中文与英文/数字之间加 1 个半角空格（`160 ms`、`AS9929 线路`）；
   - `%`、`°` 等符号前不加空格（`90%`、`0.0%`）；
   - 中文全角标点前后不加空格；禁止 `！！`、`？？` 叠用。
4. **去 AI 腔护栏**：
   - 删掉机械过渡词与总结腔（“总而言之 / 值得注意的是 / 简而言之 / 不仅如此 / 综上所述 / 归根结底”）；
   - 拆散工整的排比套话和“先总-后分-再总结”的教科书腔，保留自然说话的停顿和转折。

## 3. 模式 A：普通推文 / 中长推（纯文本物理规则）

X 推文全篇单一字号与字色，**留白与断行就是全部版式**：
- **零裸 Markdown**：正文严禁出现 `**`、`##`、`` ` ``、`- ` 或 `---` 分割线；禁止行首孤立 `=`；克制 emoji，不拿它当项目符号刷屏。
- **按内容类型选层级方式**：
  - **随笔 / 观点 / 测评 / 产品分享**：不硬贴小标题，靠空行与长短句节奏营造聊天感；
  - **科普 / 干货 / 清单型推文**：保留清晰的分类锚点标签（如 `【简单解释】`、`【常见踩坑】`），提高信息流扫读聚焦度；且严格执行**标签与所属正文紧贴（单换行），不同锚点块之间空 1 行**（内紧外松）。
- **语义断行 + 严防孤字（Runts）**：实测 X Web 信息流正文栏宽 **`518 px`（`15px/20px`）**，手机 App 约 **`306 px`（`15px/20px`）**，信息流超过约 **`200 px`（10 行）**会触发「Show more」折叠。按句意自然换行，避免段末掉出 1–3 个孤字。
- **交付**：整篇放入单个 ```` ```text ```` 代码块，方便一键复制（若为 Thread，按 `1/`、`2/` 清晰分块）。

## 4. 模式 B：X Article（富文本长文 / Markdown 规则）

实测 X Article 正文栏宽 **`566 px`**（标题 `34px/44px`、H2 `26px/36px`、正文 `17px/28px` 且每段自带 `28px` 段距）：
- **克制层级**：正文不重复写 `# H1`；仅在真正的大章节转折用 `##`，不滥用 H3/H4 轰炸；禁止满篇 `---` 分割线，改用空行和章节标题呼吸。
- **段落节奏**：每段控制在 2–4 行，关键结论或转折可单独成段，不出现整屏大字墙。
- **CommonMark 粘贴安全**：严禁斜体包引号（`*"..."*`）和加粗包行内代码（`` **`code`** ``），避免贴进 X Article 露出残留 `*`。

## 5. 与 Jot 实时排版台联动

- 定稿后，用户可直接粘贴到 [**Jot**](https://ohmyjoooooosh-commits.github.io/jot/) 实时检查桌面 `518px`、手机 `306px` 与长文 `566px` 的孤字、段距和版面灰度。
- 支持通过纯前端 URL Hash 直传草稿（不经过服务器）：`https://ohmyjoooooosh-commits.github.io/jot/#text=<URL编码正文>`（长文模式附加 `&mode=article&title=<URL编码标题>`）。

两种模式的排版标杆见 [EXAMPLES.md](EXAMPLES.md)。
