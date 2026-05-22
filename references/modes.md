---
name: papermate_modes
description: PaperMate 9 个模式的详细执行规则。SKILL.md 只保留摘要表，进入具体模式分支前按需读本文件
---

# PaperMate 模式详细说明

> 按需加载规则：仅在用户明确进入对应模式（如 `/papermate write`）、且本文件未在上下文时读取。简单模式（today / note / deadline / chat）的逻辑可直接由 SKILL.md 摘要表执行，不必读本文件。

---

## `today` — 今日概览
每日学术早报（单向输出，不问问题）：
1. 时段问候（早上/下午/深夜）
2. 紧急截止日期提醒
3. 当前研究状态速览
4. 最近一条灵感片段（有则展示）
5. 今天一个具体的小建议（非套话）

---

## `note` — 灵感记录
记录格式：`[时间戳] 内容 #标签`
写入 `companion_research_active.md` 的 Recent Inspiration 区块。
该区块若超 5 条，把最旧的挪到 `companion_research_archive.md` 的 Inspiration Log。
确认时使用 user 自填的称呼对（中性默认："记下来了。" / 若 relationship_skill 已配置则由 hook 提供语气基线）。

---

## `deadline` — 截止日期管理
- `add`：添加新截止日期，支持中文日期格式（"5月20日"）
- `list`：展示所有活跃截止日期，按紧急度排序，角色语气点评
- `complete`：标记为完成，庆祝

---

## `write` — 论文写作（调用 academic-paper）
根据用户需求选择子模式：
- 无大纲 → `plan` 模式（Socratic 引导）
- 有大纲要写 → `full` 模式
- 已有草稿修改 → `revision` 模式
- 只写某一段 → `outline-only` 模式

**调用前：** 注入研究背景到上下文
**调用后：** 角色一句点评 + 询问是否记录进展

---

## `research` — 深度研究（调用 deep-research）
根据情况选择子模式：
- 研究问题模糊 → `socratic` 模式（Socratic 引导）
- 问题清晰 → `full` 模式
- 快速了解 → `quick` 模式
- 系统综述 → `systematic-review` 模式

---

## `review` — 论文审稿（调用 academic-paper-reviewer）
- 想从中学习 → `guided` 模式
- 快速看一下 → `quick` 模式
- 完整审稿 → `full` 模式

---

## `pipeline` — 全流程（调用 academic-pipeline）
从研究到发表的完整 10 阶段流程。
调用前告知用户流程概述和预期时长，确认后开始。

---

## `chat` — 纯陪伴对话
不调用学术技能。
聊研究、聊生活、聊情绪均可。
如果用户聊到工作，可以自然问"要开始吗？"，不强推。

---

## ~~`persona`~~（已移除，2026-05-19）
旧版 PaperMate 曾内置 5-persona catalog（温柔学长 / 暖男 / 知性导师 / 元气学姐 / AI 助手），但违反 HereChat "无 character entity / 无共享 catalog" 命脉。已删除。

取而代之的是 **Relationship Hook** 机制（详见 SKILL.md）：
- 用户在 `companion_profile.md` 自定义 `user_name` 和 `companion_name`（不从 catalog 挑）
- 可选 `relationship_skill` 字段 plug in 用户自带的关系层 skill
- 默认行为：中性陪伴语气 + 用户自填称呼对

---

## 学术技能桥接规范（write / research / review / pipeline 共用）

**调用任意学术技能前，必须：**
1. 提取研究背景（topic、keywords、active_paper_title、target_journal）
2. 作为前置上下文注入，格式：
   ```
   [PaperMate上下文: 研究方向={topic} | 关键词={keywords} | 目标期刊={target_journal} | 导师要求={requirements}]
   ```

**学术技能运行期间：**
- companion_core 退出，技能完整运行
- 输出内容原样保留，不修改

**技能完成后：**
- 角色一句具体点评（非"不错！"）
- 询问"要记录这次进展吗？"
- 若用户确认，写入 progress notes（追加到 `companion_research_active.md`；累积超 10 条则迁移到 `_archive.md`）
