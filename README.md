# ARS-Codex 安装说明

本仓库用于记录 ARS（Academic Research Skills）的安装入口与使用说明。**ARS-Codex 不能只复制单个 `SKILL.md` 文件**：完整技能还依赖同目录下的 `ars/` 工作流、提示词、模板和参考资料。

## 官方来源

- ARS-Codex（Codex 适配版）：https://github.com/Imbad0202/academic-research-skills-codex
- ARS 原版（Claude Code）：https://github.com/Imbad0202/academic-research-skills

## 在 Codex CLI 中安装

在电脑终端运行：

```bash
codex plugin marketplace add Imbad0202/academic-research-skills-codex --ref main
codex plugin add ars-codex@ars-codex
```

安装后，在新的 Codex 对话中输入 `/skills`，确认出现 ARS 的 `academic-research-suite` 技能。

## 在 Codex Desktop 中安装

1. 打开 Codex 的 Plugins（插件）管理页面。
2. 添加 Marketplace source：
   `https://github.com/Imbad0202/academic-research-skills-codex.git`
3. Branch/ref 选择 `main`。
4. 从该 Marketplace 安装 `ARS-Codex`。

## 主要工作流

- Deep Research：深度研究、文献综述、系统综述与 Meta-analysis
- Academic Paper：论文构思、提纲、摘要、写作与修改
- Academic Paper Reviewer：模拟同行评审与审稿意见
- Academic Pipeline：研究到论文的分阶段工作流
- Study Screening：文献筛选
- Experiment Agent：实验规划与可复现性检查

## 说明

GitHub 仓库用于保存项目文件；把仓库链接发给 ChatGPT，并不会自动把技能安装到本机 Codex。真正启用技能，需要在 Codex 中通过 Marketplace 安装，或按官方仓库说明进行本地安装。

本仓库目前保留官方项目的安装入口，不复制不完整的技能文件。请以官方仓库的最新版本和说明为准。
