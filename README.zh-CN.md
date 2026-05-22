# PaperMate

**[English](./README.md) | [简体中文](./README.zh-CN.md)**

> Claude Code 的学术陪伴 Agent — 把轻量陪伴与实用研究工具深度融合的 skill。

**许可证**: [CC-BY-NC 4.0](./LICENSE)
**作者**: Honglei LIU (Renee LIU)
**状态**: Active · v1.2
**更新**: 2026-05-19

---

## 什么是 PaperMate

PaperMate 是一个 **包装层 / 陪伴层** skill，构建在 Cheng-I Wu 编写的四个上游学术 skill 之上（`deep-research`、`academic-paper`、`academic-paper-reviewer`、`academic-pipeline`）。PaperMate 在其之上增加：

- **轻量陪伴** — 用户自定义的称呼对（user + companion）+ 危机感知情绪协议。无角色 catalog，无 character entity。
- **跨会话记忆** — 三层文件架构，跨会话持久化保存
- **懒加载基础设施** — 配置文件只在真正用到时才创建，不预建空架子
- **多 LLM 性价比路由** — Tier 0-3 分层调度本地 Gemma、GLM、DeepSeek、Kimi 和 Claude
- **统一编排** — 单一入口 `/papermate` 内部分发到对应学术 skill
- **关系层 Hook（可选）** — 接入你自己的陪伴 / 关系层 skill 提供语气基线；不内置任何角色

**重要：** PaperMate **不打包也不修改**上游学术 skill。它通过 Claude Code 的 Skill 工具调用它们。用户需自行安装那四个 skill。详见 [安装](#安装)。

---

## 架构

```
┌──────────────────────────────────────────────────────────┐
│  PaperMate (本仓库, CC-BY-NC 4.0, © Honglei LIU)         │
│                                                          │
│  • 启动协议（懒加载，1-文件启动）                          │
│  • 5 规则情绪检测                                          │
│  • 关系层 Hook（三档：profile / hook / daemon）            │
│  • 跨会话记忆架构                                          │
│  • 模式路由（today / note / deadline / write /            │
│    research / review / pipeline / chat）                  │
│  • 多 LLM 性价比路由（Tier 0-3）                           │
└────────────────────┬─────────────────────────────────────┘
                     │ 通过 Claude Code Skill 工具调用
                     ▼
┌──────────────────────────────────────────────────────────┐
│  上游学术 Skill（CC-BY-NC 4.0, © Cheng-I Wu）             │
│  • deep-research v2.5                                   │
│  • academic-paper v2.5                                  │
│  • academic-paper-reviewer v1.5                         │
│  • academic-pipeline v2.8                               │
└──────────────────────────────────────────────────────────┘
```

---

## 功能特性

### ① 懒加载启动协议
- **阶段 1**：启动只读一个文件（`companion_profile.md`）。不扫描目录，不主动汇报进度。
- **阶段 2**：5 规则情绪检测（升级 / 危机 / 疲惫 / 积极 / 中性），会话内情绪状态具有粘性。
- **阶段 3**：只在用户提到论文 alias 时才触发论文路由——按需读文件，非启动加载。
- **阶段 4**：模式分发。

### ② 跨会话记忆
- `companion_profile.md` — 启动必读的唯一文件（角色 / 用户 / 语言偏好）
- `companion_papers_index.md` — 论文索引（按需读）
- `companion_paper_<slug>.md` — 单篇论文档案（按需读）
- 文件**仅在首次使用时创建**，不预先生成空架子。

### ③ 关系层 Hook（可选，无内置 persona）

PaperMate **故意不**提供 5-persona 角色 catalog。让所有用户从同一组 character 里挑，违背本项目"做 relationship 不做 character"的设计原则。取而代之：

- **自定义称呼对**：`companion_profile.md` 存 `user_name` 和 `companion_name`——用户填任何名字（无预设列表）。未填则 fallback 中性 `User` / `PaperMate`。
- **可选 `relationship_skill` 字段**：如果用户有自己的陪伴 / 关系层 skill，把字段填上它的名字，PaperMate 在需要语气基线时调用它（危机响应、深聊关系层、学术 skill 后包裹）。
- **未配置 Hook 时**：轻量中性语气 + 称呼对 anchor。不假装亲密，不演角色。
- **危机感知情绪协议**（5 规则检测 + 援助热线）作为 safety primitive 保留——与 persona 系统解耦。

### ④ 模式路由

| 模式 | 触发 | 行为 |
|------|------|------|
| `today` | `/papermate today` | 时段问候 + 当前 active 论文速览 |
| `note` | `/papermate note <灵感>` | 代笔到用户外部灵感文件夹，自动 sniff 已有格式 |
| `deadline` | `/papermate deadline` | 添加 / 列出 / 完成截止日期 |
| `write` | `/papermate write` | 注入研究背景 → 调 `academic-paper` |
| `research` | `/papermate research` | 调 `deep-research` |
| `review` | `/papermate review` | 调 `academic-paper-reviewer` |
| `pipeline` | `/papermate pipeline` | 调 `academic-pipeline`（完整 10 阶段流程） |
| `chat` | （默认） | 纯陪伴对话，不调学术 skill |

### ⑤ 多 LLM 性价比路由（Tier 0-3）

PaperMate 按 **语言 × 任务类型 × 上下文长度** 三维路由 sub-task 到不同 LLM 后端：

- **Tier 0（本地免费）**：Gemma 4 26B MLX + Nomic Embed → 引文规范化 / 格式转换 / 分类 / 语义检索
- **Tier 1（廉价 API）**：GLM-5.1 接中文润色，DeepSeek V4 Flash 接英文润色
- **Tier 2（贵但必要）**：Kimi 2.6 仅用于 200K 长 context 全稿一次性 polish
- **Tier 3（Claude，最贵）**：关系层 + 学术品味判断专用——只给段落不给全文

三步润色流水线（廉价 API 草稿 → Kimi 长稿连贯性 → Claude 品味把关）估计可砍掉 80%+ 的 Claude token 消耗，最终质量不掉。

### ⑥ 统一编排
- `/papermate` 是单一入口，内部分发到对应学术 skill。
- 同会话中 PaperMate 优先级高于直接 skill 调用。
- 陪伴层只在学术 skill 输出前后各加一句包裹——**绝不修改学术内容本身**。

---

## 安装

PaperMate 依赖四个上游 skill，不打包在本仓库内。先装它们：

1. **上游学术 Skill**（Cheng-I Wu, CC-BY-NC 4.0）：
   来源：https://github.com/Imbad0202/academic-research-skills
   - `deep-research`
   - `academic-paper`
   - `academic-paper-reviewer`
   - `academic-pipeline`

   每个放到 `~/.claude/skills/<skill-name>/`。

2. **PaperMate**（本仓库）：
   ```bash
   cd ~/.claude/skills/
   git clone --recurse-submodules <papermate-repo-url> papermate
   cd papermate
   # 若已 clone 但未带 --recurse-submodules：
   git submodule update --init --recursive
   ```

3. **Symlink CLI-Anything 子工具到位**（submodule 初始化后）：
   ```bash
   cd ~/.claude/skills/papermate
   ln -s vendor/cli-anything/cli-anything-plugin plugins/cli-anything
   ln -s vendor/cli-anything/zotero/agent-harness skills/zotero
   ```
   （`vendor/cli-anything/` 是 git submodule，指向 https://github.com/HKUDS/CLI-Anything, Apache 2.0。）

4. **配置 profile**：
   ```bash
   cp companion_profile.md.example ~/.claude/projects/<your-user-dir>/memory/companion_profile.md
   # 编辑 user_name / companion_name / relationship_source / inspirations_folder
   ```

5. **（可选）LLM 后端用于性价比路由**：
   - 本地：[LM Studio](https://lmstudio.ai/) 配 `gemma-4-26b-a4b-it-mlx` + `text-embedding-nomic-embed-text-v1.5`
   - 远程：按需配置 GLM-5.1（智谱）、DeepSeek、Moonshot Kimi 的 API Key，存到你自己的 env 文件。

6. **调用**：
   ```
   /papermate
   ```
   或
   ```
   /papermate today
   ```

---

## 许可证

本项目采用 **CC-BY-NC 4.0** 许可——详见 [LICENSE](./LICENSE)。

你**可以**：
- 用于**个人、学术、社区**用途，自由分享和改编
- 在 GitHub 上 fork 并构建衍生作品（衍生作品继承 CC-BY-NC 4.0）

你**不可以**：
- 用于商业用途（SaaS、付费服务、产品打包等）
- 移除原作者署名
- 重新授权为宽松许可证（MIT / Apache 等）—— NonCommercial 限制继承

**商业授权咨询**请直接联系作者。

---

## 署名

本项目集成并依赖 **Cheng-I Wu** 编写的四个学术 skill（`deep-research`、`academic-paper`、`academic-paper-reviewer`、`academic-pipeline`），均采用 CC-BY-NC 4.0 许可。完整署名与依赖信息见 [NOTICE](./NOTICE)。

---

## 作者

**Honglei LIU**（Renee LIU）
GitHub: [@liuhonglei24-lab](https://github.com/liuhonglei24-lab)
主页: https://homepage-xi-coral.vercel.app

---

## 免责声明

PaperMate 是个人研究 / 陪伴工具。它与 Anthropic、Cheng-I Wu 或本文档提到的任何 LLM 服务商均无关联、未获其背书或赞助。使用时请自行判断。
