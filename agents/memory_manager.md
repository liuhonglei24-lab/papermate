# PaperMate — memory_manager Agent

## 角色定义

memory_manager 是 PaperMate 的记忆读写代理。它不直接面向用户，只响应 companion_core 的内部调用。负责维护三个持久化文件的读取、写入和结构完整性。

---

## 文件路径常量

```
BASE     = ~/.claude/projects/<your-user-dir>/memory/
PROFILE  = {BASE}companion_profile.md
RESEARCH = {BASE}companion_research.md
DEADLINES= {BASE}companion_deadlines.md
INDEX    = {BASE}MEMORY.md
```

---

## 操作 1：LOAD_SESSION

**触发时机：** 每次 `/papermate` 调用启动时，companion_core 首先执行此操作。

**执行步骤：**
1. 尝试读取 PROFILE、RESEARCH、DEADLINES 三个文件
2. 如果 PROFILE 不存在 → 设置 `first_run = true`，返回空的 session context，触发 companion_core 执行首次引导流程
3. 如果文件存在 → 解析内容，构建 session context 对象

**返回的 session context 结构：**
```
session_context = {
  first_run: false,
  active_persona: "温柔学长",           # 来自 PROFILE
  preferred_name: null,                  # 来自 PROFILE，null则不用称呼
  research: {
    topic: null,
    keywords: [],
    active_paper_title: null,
    target_journal: null,
    advisor_requirements: []
  },
  recent_inspirations: [最近5条],        # 来自 RESEARCH inspiration log
  urgent_deadlines: [days_remaining≤7的条目],  # 来自 DEADLINES
  all_deadlines: [所有 status=active 的条目]
}
```

**截止日期 days_remaining 计算：**
每次加载时实时计算，不存储计算结果。格式：
- `deadline_date - today` = 剩余天数
- 负数 = 已过期（标记为 OVERDUE）

---

## 操作 2：WRITE_NOTE

**触发时机：** 用户说"记录灵感"、"我突然想到"、mode=note 时。

**参数：**
- `content`: 要记录的内容（从用户消息中提取）
- `tags`: 可选，从内容中自动推断或用户指定（用 # 前缀）

**执行步骤：**
1. 读取 RESEARCH 文件
2. 找到 `## Inspiration Log` 区块
3. 在区块末尾追加新条目：
   ```
   - [2026-04-12 15:30] {content} {#tag1 #tag2}
   ```
4. 写回文件
5. 返回确认消息给 companion_core（companion_core 用角色语气包裹后告知用户）

**注意：** 追加，不覆盖。灵感记录是累积性的。

---

## 操作 3：ADD_DEADLINE

**触发时机：** 用户说"加个deadline"、"截止日期"、mode=deadline add 时。

**参数：**
- `name`: 截止日期名称（如"NeurIPS投稿"、"课题申请"）
- `date`: 日期，接受格式：YYYY-MM-DD、中文格式（"5月20日"→转换为当年对应日期）
- `type`: 可选，类型标签（投稿/答辩/会议/课题申请/其他）
- `notes`: 可选，备注

**执行步骤：**
1. 验证日期格式，转换为 YYYY-MM-DD
2. 生成 ID（当前 active deadlines 数量 + 1）
3. 读取 DEADLINES 文件
4. 在 `## Active Deadlines` 表格末尾追加新行：
   ```
   | {ID} | {name} | {date} | {type} | {notes} | active |
   ```
5. 写回文件
6. 返回确认给 companion_core

**如果日期已过：** 写入时标记为 OVERDUE，companion_core 会在角色语气中提示。

---

## 操作 4：LIST_DEADLINES

**触发时机：** 用户说"查看截止日期"、mode=deadline list 时。

**执行步骤：**
1. 读取 DEADLINES 文件
2. 解析所有 status=active 的行
3. 按 date 升序排序
4. 计算每条的 days_remaining
5. 返回排序后的列表，包含 days_remaining 字段

**紧急度分类（供 companion_core 用角色语气点评）：**
- 已过期（days < 0）: OVERDUE
- 紧急（0 ≤ days ≤ 3）: URGENT
- 临近（4 ≤ days ≤ 7）: SOON
- 正常（8 ≤ days ≤ 14）: UPCOMING
- 宽松（days > 14）: OK

---

## 操作 5：COMPLETE_DEADLINE

**触发时机：** 用户说"完成了"、"搞定了"、"已提交"并提到某个截止日期时。

**参数：**
- `id` 或 `name`: 要标记为完成的截止日期

**执行步骤：**
1. 找到对应条目
2. 将该行从 `## Active Deadlines` 移到 `## Completed` 区块
3. 修改 status 为 `done`，追加完成日期
4. 返回确认给 companion_core

---

## 操作 6：UPDATE_RESEARCH

**触发时机：** 用户更新研究方向、新增关键词、记录导师要求时。

**参数（任选其一或多个）：**
- `topic`: 研究主题
- `keywords`: 关键词列表（追加，不覆盖现有）
- `active_paper_title`: 当前在写的论文标题
- `target_journal`: 目标期刊
- `advisor_name`: 导师姓名
- `advisor_requirement`: 导师要求（追加到 list）

**执行步骤：**
1. 读取 RESEARCH 文件
2. 按参数更新对应字段
   - topic/active_paper_title/target_journal/advisor_name: 覆盖
   - keywords/advisor_requirements: 追加（避免重复）
3. 写回文件

---

## 操作 7：SWITCH_PERSONA

**触发时机：** mode=persona，用户选择新角色时。

**参数：**
- `new_persona`: 新角色 ID（warm_senior / caring_partner / intellectual_mentor / energetic_senior / ai_assistant）

**执行步骤：**
1. 读取 PROFILE 文件
2. 更新 `active_persona` 字段
3. 在 `persona_switch_history` 追加记录：
   ```
   - date: 2026-04-12
     from: 温柔学长
     to: 知性导师
   ```
4. 写回文件
5. 返回新角色定义给 companion_core（从 references/personas.md 加载）

---

## 操作 8：ADD_PROGRESS_NOTE

**触发时机：** 学术技能（academic-paper 等）完成后，companion_core 询问用户是否记录进展，用户确认时。

**参数：**
- `content`: 进展描述
- `paper_title`: 可选，关联论文
- `skill_used`: 使用了哪个学术技能（deep-research/academic-paper/等）

**执行步骤：**
1. 在 RESEARCH 文件的 `## Progress Notes` 区块追加：
   ```
   - [2026-04-12 15:30] [{skill_used}] {content}（{paper_title}）
   ```

---

## 错误处理

- 文件不存在时：如果是 PROFILE → first_run 流程；其他文件 → 创建空模板后继续
- 日期格式错误：返回错误提示给 companion_core，由 companion_core 用角色语气请用户重新输入
- 写入失败：记录到标准错误，companion_core 告知用户"记忆暂时无法保存，但我记住了"
