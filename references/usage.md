---
name: papermate_usage
description: PaperMate 用户文档 — 命令参考、触发关键词、版本历史。Claude 启动不读，只在用户问"我能怎么用 papermate"时读
---

# PaperMate 用户指南

> 将轻量陪伴交互与实用学术工具深度融合的学术工作流系统。
> 不是另一个冷冰冰的学术工具，也不是只会说"加油！"的情感 bot。
> 陪你并肩工作：记得你的研究、知道你的截止日期、在你崩溃的时候先聊聊、在你状态好的时候直接开干。
> 称呼对（user_name / companion_name）由你在 `companion_profile.md` 自填，没有预制角色 catalog。

---

## 快速开始

```
/papermate                          # 打开，进行日常签到
/papermate today                    # 今日概览
/papermate note 因果推断在这个领域...    # 记录灵感（写入用户外部灵感文件夹）
/papermate deadline                 # 截止日期管理
/papermate write                    # 启动论文写作助手
/papermate research                 # 启动深度研究
/papermate review                   # 论文审稿
/papermate pipeline                 # 全流程
/papermate chat                     # 纯陪伴对话
```

---

## 关键词触发（用户不输 /papermate 也能拉起）

**中文：** 学术陪伴、陪我写论文、研究搭档、帮我推进论文、记录灵感、今天状态不好、写不下去了、陪伴模式、写不下去、好累、烦死了
**英文：** papermate, paper companion, academic companion, research buddy

## 不触发 PaperMate 的情况

- 直接调用 `/deep-research`、`/academic-paper` 等单独技能 → 直接执行该技能
- 用户明确说"不用陪伴，直接帮我写" → 直接调用对应学术技能
- PaperMate 与直接技能调用同一会话中同时出现：**PaperMate 优先**

---

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.0 | 2026-04-12 | 初始版本：5 persona catalog、9 模式、持久记忆、学术技能桥接 |
| 1.1 | 2026-05-13 | 启动瘦身：拆 research_active 为论文索引 + 单论文文件；启动只读 profile；移除 deadline 扫描；明确 relationship hook 桥接规则 |
| 1.2 | 2026-05-19 | 删 5-persona catalog（反 character.ai 范式 + 同 HereChat "无 character entity / 无共享 catalog" 命脉）；改为三档 Relationship Hook 接口（profile / hook / daemon）；加多 LLM 性价比路由（GLM-5.1 中文 / DeepSeek 英文 / Kimi 长 context / Gemma local 短结构化 / Claude 品味把关）；开源 license CC-BY-NC 4.0 |
