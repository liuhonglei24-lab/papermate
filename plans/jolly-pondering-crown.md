# PaperMate 桌面工作台 — 实施计划

## Context

当前前端是手机优先的单栏设计（max-w-md），只支持对话/截止日期/灵感等辅助功能，没有真正的文档编辑器。科研人员主要在电脑上工作，核心需求是**写作与AI同屏协作**。本次构建桌面三栏工作台：左侧项目树 + 中间TipTap编辑器 + 右侧Companion对话面板，AI输出可直接"插入文档"。移动端布局完全保留，md以上断点自动切换到桌面工作台。

---

## 架构总览

```
md以下 → 现有移动端 Layout（不变）
md以上 → WorkspaceLayout（新建）
           ├── Sidebar (w-60)        ← 项目/论文树
           ├── EditorPane (flex-1)   ← TipTap + 自动保存
           └── CompanionPanel (w-80) ← 对话 + 插入文档
```

---

## Phase 1：后端

### 1.1 `db/models.py` — 新增 Project + Paper 模型

在 `CustomPersona` 之后追加：

```python
class Project(Base):
    __tablename__ = "projects"
    id          = Column(Integer, primary_key=True, index=True)
    user_id     = Column(Integer, ForeignKey("users.id"), nullable=False)
    name        = Column(String(256), nullable=False)
    description = Column(Text, nullable=True)
    created_at  = Column(DateTime, default=datetime.utcnow)
    user    = relationship("User", back_populates="projects")
    papers  = relationship("Paper", back_populates="project", cascade="all, delete-orphan")

class Paper(Base):
    __tablename__ = "papers"
    id         = Column(Integer, primary_key=True, index=True)
    project_id = Column(Integer, ForeignKey("projects.id"), nullable=False)
    user_id    = Column(Integer, ForeignKey("users.id"), nullable=False)
    title      = Column(String(512), nullable=False)
    content    = Column(Text, default="")   # TipTap HTML
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    project = relationship("Project", back_populates="papers")
    user    = relationship("User", back_populates="papers")
```

同时在 `User` 添加：
```python
projects = relationship("Project", back_populates="user", cascade="all, delete-orphan")
papers   = relationship("Paper",   back_populates="user", cascade="all, delete-orphan")
```

`init_db()` 已调用 `Base.metadata.create_all()`，重启后自动建表，无需迁移脚本。

### 1.2 `db/crud.py` — 新增 CRUD 函数

```python
# Project
create_project(db, user_id, name, description) -> Project
get_projects(db, user_id) -> list[Project]
get_project(db, project_id, user_id) -> Project | None
update_project(db, project_id, user_id, **fields) -> Project | None
delete_project(db, project_id, user_id) -> bool

# Paper
create_paper(db, project_id, user_id, title, content="") -> Paper
get_papers(db, project_id, user_id) -> list[Paper]
get_paper(db, paper_id, user_id) -> Paper | None
update_paper(db, paper_id, user_id, **fields) -> Paper | None  # title/content
delete_paper(db, paper_id, user_id) -> bool
```

`update_paper` 须手动 `paper.updated_at = datetime.utcnow()`，参照 `update_custom_persona` 写法（SQLite onupdate 不可靠）。

### 1.3 `api/routers/workspace.py` — 新建路由

```
GET    /projects?user_key=       列出用户所有项目
POST   /projects                 创建项目 (201)
PUT    /projects/{id}            更新项目名/描述
DELETE /projects/{id}?user_key=  删除项目 (204, 级联删除论文)

GET    /projects/{id}/papers?user_key=  列出项目下所有论文
POST   /projects/{id}/papers            创建论文 (201)
GET    /papers/{id}?user_key=           获取单篇论文（含 content）
PUT    /papers/{id}?user_key=           更新标题/正文（自动保存端点）
DELETE /papers/{id}?user_key=           删除论文 (204)
```

所有路由校验用户所有权（`project.user_id == user.id`），不匹配则 404。
`PUT /papers/{id}` 接受 partial update（只传 content 不需要传 title）。

### 1.4 `api/main.py` — 注册路由

```python
from api.routers import workspace
app.include_router(workspace.router, prefix="/api", tags=["workspace"])
```

---

## Phase 2：前端类型与API客户端

### 2.1 `frontend/src/types/api.ts` — 新增类型

```typescript
export interface Project {
  id: number; user_id: number; name: string
  description: string | null; created_at: string
}
export interface Paper {
  id: number; project_id: number; user_id: number
  title: string; content: string
  created_at: string; updated_at: string
}
export interface ProjectCreate { name: string; description?: string; user_key?: string }
export interface PaperCreate   { title: string; content?: string; user_key?: string }
export interface PaperUpdate   { title?: string; content?: string }
```

### 2.2 `frontend/src/api/client.ts` — workspace 命名空间

在 `api` 对象末尾追加 `workspace: { listProjects, createProject, updateProject, deleteProject, listPapers, createPaper, getPaper, updatePaper, deletePaper }` — 参照 `api.deadlines` 的写法。

---

## Phase 3：安装 TipTap

```bash
npm install @tiptap/react @tiptap/pm @tiptap/starter-kit @tiptap/extension-placeholder
```

- `@tiptap/starter-kit`：含 Bold/Italic/Heading/BulletList/OrderedList/Blockquote/Code/History
- `@tiptap/extension-placeholder`：空编辑器占位文本

---

## Phase 4：前端 Zustand Stores

### 4.1 `frontend/src/stores/workspaceStore.ts`

```typescript
interface WorkspaceState {
  activeProjectId: number | null
  activePaperId:   number | null
  setActiveProject: (id: number | null) => void
  setActivePaper:  (id: number | null) => void
}
```

用 `persist` 中间件持久化（name: `'papermate-workspace'`）。

### 4.2 `frontend/src/stores/documentStore.ts`

```typescript
export type EditorRef = { insertContent: (html: string) => void }

interface DocumentState {
  isDirty:     boolean
  isSaving:    boolean
  lastSavedAt: Date | null
  editorRef:   EditorRef | null        // Editor.tsx 挂载时注册

  markDirty:    () => void
  markSaved:    () => void
  setIsSaving:  (v: boolean) => void
  setEditorRef: (ref: EditorRef | null) => void
}
```

不持久化。`editorRef` 是 Editor→CompanionPanel 的 Zustand 桥接：Editor 挂载时 `setEditorRef`，CompanionPanel 读取后调用 `insertContent()`，无需 prop drilling。

---

## Phase 5：前端组件

### 5.1 `features/workspace/WorkspaceLayout.tsx`

根节点 className：`hidden md:flex h-full w-full overflow-hidden bg-white`
- Sidebar: `w-60 flex-shrink-0 border-r border-gray-100 flex flex-col`
- EditorPane: `flex-1 flex flex-col overflow-hidden`
- CompanionPanel: `w-80 flex-shrink-0 border-l border-gray-100 flex flex-col`

### 5.2 `features/workspace/Sidebar.tsx`

- `useQuery(['projects'])` + `useQuery(['papers', activeProjectId])`
- 本地 `Set<number>` 管理展开状态
- 点击论文前若 `isDirty` → 立即 saveMutation，再 `setActivePaper`
- "新建项目/论文" → 内联 input + 回车确认
- 删除：`group-hover:visible` 显示 Trash2 按钮

### 5.3 `features/workspace/Editor.tsx`

**TipTap 初始化：**
```typescript
useEditor({
  extensions: [StarterKit, Placeholder.configure({ placeholder: '开始写作...' })],
  content: '',
  onUpdate: ({ editor }) => { markDirty(); debouncedSave(editor.getHTML()) }  // 1500ms
})
```

**关键 useEffect：**
```typescript
// 切换论文时更新内容
useEffect(() => {
  if (editor && data) editor.commands.setContent(data.content ?? '')
}, [activePaperId, data?.content])

// 挂载时注册 editorRef
useEffect(() => {
  if (!editor) return
  setEditorRef({ insertContent: (html) => editor.commands.insertContent(html) })
  return () => setEditorRef(null)
}, [editor])
```

**工具栏：** Bold / Italic / H1 / H2 / H3 / BulletList / OrderedList / Undo / Redo
激活色用 `var(--persona-color)`。

**标题输入框：** 编辑器上方一行 `<input>`，blur 时 `updatePaper(id, { title })`。

**自动保存指示器（右上角）：**
- `isDirty && !isSaving` → 灰点 "未保存"
- `isSaving` → 旋转图标
- `!isDirty && lastSavedAt` → "已保存 HH:MM"

**无活动论文：** 居中显示 "从左侧选择或新建一篇文档"。

### 5.4 `features/workspace/CompanionPanel.tsx`

复用 `useChat()` hook，在 `academic_output` 消息下方追加"插入文档"按钮：

```tsx
<button
  onClick={() => editorRef?.insertContent(markdownToTiptapHtml(msg.content))}
  disabled={!activePaperId || !editorRef}
>
  <FileInput size={12} /> 插入文档
</button>
```

**`markdownToTiptapHtml()`**（专为 TipTap 生成合法段落 HTML，不用 `simpleMarkdown()`）：
```typescript
function markdownToTiptapHtml(md: string): string {
  return md.split(/\n\n+/)
    .map(para => `<p>${para
      .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
      .replace(/\*(.+?)\*/g, '<em>$1</em>')
      .replace(/`([^`]+)`/g, '<code>$1</code>')
      .replace(/^#{1,3}\s+/gm, '')
      .replace(/\n/g, ' ')
    }</p>`)
    .join('')
}
```

面板：full-height flex column，顶部 persona 头像 + 情绪标签，可滚动消息列表，底部输入框。

---

## Phase 6：`App.tsx` 修改

```tsx
export default function App() {
  const { currentPersonaId } = usePersonaStore()
  // 提升至 App 级，桌面端也生效
  useEffect(() => { document.body.dataset.persona = currentPersonaId }, [currentPersonaId])

  return (
    <QueryClientProvider client={queryClient}>
      <div className="md:hidden flex h-full max-w-md mx-auto w-full flex-col">
        <MobileLayout />   {/* 原 Layout 重命名 */}
      </div>
      <WorkspaceLayout />  {/* 自身 className 含 hidden md:flex */}
    </QueryClientProvider>
  )
}
```

---

## Phase 7：CSS（`frontend/src/index.css`）

追加 ProseMirror 编辑器样式（padding、标题、列表、blockquote、code）。
所有颜色尽量用 `var(--persona-color)` 和 `var(--persona-color-mid)` 保持主题一致性。

---

## 实施顺序

1. 后端：models → crud → workspace router → main.py 注册
2. 前端：types/api.ts + client.ts workspace 命名空间
3. `npm install @tiptap/react @tiptap/pm @tiptap/starter-kit @tiptap/extension-placeholder`
4. Zustand stores：workspaceStore + documentStore
5. WorkspaceLayout 脚手架 + App.tsx 响应式切换
6. Sidebar（项目列表 → 论文子列表）
7. Editor（TipTap + toolbar + autosave + editorRef 注册）
8. CompanionPanel（复用 useChat + 插入文档按钮）
9. CSS ProseMirror 样式

---

## 验收标准

- ≥768px → 三栏工作台；<768px → 移动端（现有功能不变）
- 左侧可新建项目/论文，切换论文后中间加载内容
- 编辑后 1.5s 自动保存，指示器显示"已保存 HH:MM"
- 对话框 academic_output 出现"插入文档"按钮，点击追加到编辑器光标处
- 切换角色后三栏主题色同步更新
Phase 3 目标：构建 React Web 前端，让用户通过浏览器使用 PaperMate，并实现：
- 聊天对话（companion气泡 vs academic卡片视觉区分）
- 5角色切换 + 主题色联动
- 截止日期看板（紧迫度色阶）
- 灵感板（瀑布流，可搜索）

---

## 技术栈确认

- **框架**: Vite + React 19 + TypeScript
- **样式**: Tailwind CSS v4（CSS-first，`@tailwindcss/vite` 插件，无 tailwind.config.js）
- **组件库**: shadcn/ui（与 Tailwind v4 + React 19 兼容）
- **状态**: Zustand v5
- **数据获取**: TanStack Query v5
- **动画**: `motion`（Framer Motion 品牌更名，`import { motion } from "motion/react"`）
- **位置**: `frontend/`（在 papermate 根目录下的 `frontend/`）

---

## 文件结构

```
frontend/
├── src/
│   ├── types/
│   │   └── api.ts              ← 所有 TypeScript 接口（匹配后端 Pydantic 模型）
│   ├── api/
│   │   └── client.ts           ← 类型化 fetch/WS 封装
│   ├── stores/
│   │   ├── chatStore.ts        ← 消息列表、session_key、WebSocket 状态
│   │   ├── personaStore.ts     ← 当前角色 ID，写 data-persona 到 body
│   │   └── uiStore.ts          ← 侧边栏激活页、modal 开关
│   ├── features/
│   │   ├── chat/
│   │   │   ├── ChatWindow.tsx        ← 消息列表 + 输入框
│   │   │   ├── MessageBubble.tsx     ← companion=气泡 / academic_output=卡片
│   │   │   └── hooks/
│   │   │       └── useChat.ts        ← WebSocket 管理，重连逻辑
│   │   ├── deadlines/
│   │   │   ├── DeadlineList.tsx      ← 紧迫度色阶列表
│   │   │   └── AddDeadlineModal.tsx  ← 表单 modal
│   │   ├── inspiration/
│   │   │   └── InspirationBoard.tsx  ← masonry 瀑布流 + 搜索
│   │   └── persona/
│   │       └── PersonaSelector.tsx   ← 5 角色卡片
│   ├── styles/
│   │   └── persona-themes.css  ← CSS custom properties，200ms 过渡
│   ├── App.tsx                 ← 侧边栏布局，data-persona 驱动主题
│   └── main.tsx
├── vite.config.ts              ← @tailwindcss/vite + API proxy
├── tsconfig.json
└── package.json
```

---

## 后端 API 关键合约（供参考）

### POST /api/chat
```ts
// Request
{ user_key: string, session_key: string|null, message: string, mode?: string }
// Response
{ session_key, response, message_type: "companion"|"academic_output"|"system",
  emotion, mode_used, skill_used: string|null, ask_save_progress: boolean }
```

### WebSocket /api/ws/{session_key}?user_key=default
- 连接后收到 `{ type: "connected", session_key }`
- 发送 `{ message, mode? }`
- 收到 `{ type: "message", response, message_type, emotion, mode_used, skill_used, ask_save_progress }`

### GET /api/deadlines/{user_key}
返回 `{ deadlines: [{ id, name, deadline_date, deadline_type, days_remaining, urgency, emoji, is_completed }] }`
urgency: `"overdue"|"today"|"critical"|"warning"|"normal"`

### Personas（来自 data/personas.json）
5个：warm_senior(#6B8CAE), caring_partner(#8B7BAE), intellectual_mentor(#4A7C59), energetic_senior(#C4895A), ai_assistant(#5B7FA6)

---

## 关键设计决策

### 1. Persona 主题系统
`styles/persona-themes.css` 定义 CSS 变量，`App.tsx` 监听 personaStore 并写 `document.body.dataset.persona`：
```css
[data-persona="warm_senior"]  { --persona-color: #6B8CAE; ... }
[data-persona="intellectual_mentor"] { --persona-color: #4A7C59; ... }
/* 所有 color 属性用 var(--persona-color) 驱动，transition: 200ms */
```

### 2. MessageBubble 视觉区分
- `message_type === "companion"` → 圆角气泡，`bg-[var(--persona-color)]/15`，无边框
- `message_type === "academic_output"` → 卡片样式，白底，`border shadow-sm`，monospace 段落，顶部有技能标签（`skill_used`）
- user 消息 → 右对齐深色气泡

### 3. useChat WebSocket Hook
- 连接到 `ws://localhost:8000/api/ws/{sessionKey}?user_key=default`
- 断线自动重连（指数退避，最多 5 次）
- 连接失败降级到 REST POST /api/chat
- 返回 `{ messages, sendMessage, isConnected, isLoading }`

### 4. DeadlineList 紧迫度色阶
urgency → Tailwind 颜色（配合 persona 主题叠加）：
- overdue → `text-red-600 bg-red-50`
- today → `text-red-500`
- critical → `text-orange-500`
- warning → `text-yellow-600`
- normal → `text-green-600`

### 5. InspirationBoard
- TanStack Query 获取 `/api/memory/inspirations/default`
- 本地搜索（过滤 content 字段）
- CSS columns（2列）实现 masonry，Framer Motion 入场动画
- 点击卡片展开全文

---

## 实施顺序

1. **脚手架** — `npm create vite@latest frontend -- --template react-ts`，安装所有依赖，配置 vite proxy
2. **Tailwind v4 + shadcn 初始化** — 插件配置，`npx shadcn@latest init`
3. **types/api.ts** — 所有 TypeScript 接口
4. **api/client.ts** — fetch wrapper + WebSocket 工厂
5. **stores/** — chatStore, personaStore, uiStore
6. **styles/persona-themes.css** — 5 套 CSS 变量
7. **App.tsx** — 三栏布局（侧边栏导航 | 聊天 | 面板）
8. **useChat.ts** — WebSocket hook with reconnect
9. **ChatWindow + MessageBubble** — 核心聊天界面
10. **PersonaSelector** — 角色卡片选择
11. **DeadlineList + AddDeadlineModal** — 截止日期管理
12. **InspirationBoard** — 灵感瀑布流
13. **集成测试** — 启动后端 + 前端，验证 golden path

---

## 验证方式

1. 启动后端：`.venv/bin/uvicorn api.main:app --reload --port 8000`
2. 启动前端：`cd frontend && npm run dev`（Vite proxy 转发 `/api` 到 `:8000`）
3. 验收清单：
   - 输入消息 → 气泡出现，academic 输出显示为卡片
   - 切换角色 → 主题色 200ms 过渡
   - 添加截止日期 → 列表按紧迫度着色
   - 灵感搜索 → 实时过滤
   - 关闭/重开浏览器 → session 恢复
