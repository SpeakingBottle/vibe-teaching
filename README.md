# vibe-teaching

[English](README_en.md) | 中文

一个跨 Agent 的动手式教学 skill：AI 不只讲，也不替你写完，而是带你用一个小项目把一项技术真正用起来。

> 当前在 `C:\Users\Deki\Desktop\vibe-teaching` 中开发，尚未安装到任何 Agent。

## 它怎么工作

1. **访谈**：优先用当前 Agent 的结构化提问/选项机制，了解想学什么、为什么学、相关基础和想做的项目；没有这类机制时用自然对话。不出题、不填表。
2. **立项**：给出分「核心课」和「进阶课」的大纲，确认后写入项目根目录的 `AGENTS.md`。核心课按能用的项目里程碑组织，不按语法点逐条铺课；进阶课只列标题和一句收益，选了再展开。课数随实际情况定，核心课全部学完后由学员选修进阶课。
3. **逐课循环**：`讲解 → 动手 → 检查 → 运行验证`。
   - AI 只讲本次动手必需的概念，用逐行解释的最小示范带一遍，讲清就交给学员动手；一课的步骤较多时，可以讲一点、做一点，不必全部讲完才让学员碰代码。讲解保持清晰完整，删的是旁支和重复，不是必要的解释。练习是同概念、不同场景的任务，默认由学员自己写。
   - AI 读学员真实代码，指出对的、要修的 Bug 和值得改进的地方。
   - 学员自己把项目跑起来验证；接口用 curl，界面用真实操作与截图，其他技术各有对应的验证方式。
   - 学员想要答案、想跳过或让 AI 代写时，直接按他的意思办，并在进度里如实记录。
4. **自动沉淀**：每课收尾自动追加 `Teaching-Notes.md`：概念、关键代码、踩过的坑和真实运行证据；视觉内容按实际需要来——值得画的结构或流程用 Mermaid 画示意图，能直观展示的界面放真实截图，接口和命令行保留真实输出，简单内容不硬凑图。同时更新 `AGENTS.md` 的大纲状态和当前进度。

不设自测题和考试，不估算学习时长。中途离开后再次触发会从 `AGENTS.md` 和 `Teaching-Notes.md` 续学。

## 目录

```
vibe-teaching/
├── SKILL.md                          # 入口：教学基调、两种入口、完整流程
├── README.md                         # 中文说明
├── README_en.md                      # 英文说明
├── references/
│   ├── interview.md                  # 访谈与项目选题
│   ├── coaching.md                   # 大纲设计、每课各步细则
│   ├── verification.md               # 各类技术的验证方式
│   └── notes.md                      # 纪要结构、Mermaid 图示与截图规范
└── assets/
    ├── AGENTS.template.md            # 教学约定 + 大纲 + 进度
    ├── Teaching-Notes.template.md    # 纪要文件头部
    └── lesson-note.template.md       # 单课纪要区块
```

`SKILL.md` 保持精简；细则放在 `references/`，由 Agent 按需读取。只使用通用的文件读写、对话与命令执行能力，不依赖某个 Agent 的专有工具；截图在没有自动化能力时回退为请学员提供。

## 使用

目前未安装。安装时把整个 `vibe-teaching/` 目录放进所用 Agent 的 skills 目录即可；不同 Agent 的安装位置以其文档为准。之后对新 Agent 说“教我某项技术”或显式调用 `vibe-teaching`，它会在你的项目里创建并维护 `AGENTS.md` 与 `Teaching-Notes.md`。

## 许可证

[MIT License](LICENSE) © 2026 SpeakingBottle
