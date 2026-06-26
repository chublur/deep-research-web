# Deep Research Web

> 深度研究 Agent 的前端界面：赛博朋克风格 UI + SSE 流式展示研究进度、任务清单、来源与最终报告。  
> 配套后端仓库：[langgraph-deepsearch](https://github.com/chublur/langgraph-deepsearch)

[![Vue](https://img.shields.io/badge/Vue-3.5-42b883)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178c6)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0-646cff)](https://vitejs.dev/)

---

## 项目亮点（面试速览）

| 维度 | 说明 |
|------|------|
| **流式交互** | 基于 Fetch API + ReadableStream 消费 SSE，实时更新 UI |
| **状态驱动** | 单页 `App.vue` 管理任务清单、进度条、来源解析、报告展示 |
| **事件协议** | 与后端 `streaming/schemas.py` 严格对齐的 TypedDict 事件类型 |
| **视觉设计** | 赛博朋克主题：霓虹渐变、扫描线、全屏分栏布局 |
| **可取消** | AbortController 支持中途取消长时间研究任务 |

### 界面流程

```
┌─────────────────────────────────────┐
│  输入研究主题 → 点击「开始研究」       │
└─────────────────┬───────────────────┘
                  ▼
┌──────────────┐  ┌──────────────────────────────┐
│  左侧边栏     │  │  右侧结果区                    │
│  · 主题信息   │  │  · 流程时间线                  │
│  · 进度条     │  │  · 任务清单 + 详情             │
│  · 新研究     │  │  · 来源链接 + 任务总结         │
└──────────────┘  │  · 工具调用记录 + 最终报告      │
                  └──────────────────────────────┘
```

### 核心文件

```
src/
├── App.vue              # 主界面：表单 + 流式状态机 + 结果展示
├── services/api.ts      # SSE 客户端，POST /research/stream
├── style.css            # 全局 CSS 变量与主题
└── main.ts              # 入口
```

---

## 快速开始

### 前置条件

- Node.js 18+
- 后端 API 已启动（默认 http://localhost:8001）

### 安装与运行

```powershell
cd frontend
copy .env.example .env.local
npm install
npm run dev
```

浏览器访问：**http://localhost:5174**

### 环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `VITE_API_BASE_URL` | 后端 API 地址 | `http://localhost:8001` |

`.env.local` 示例：

```env
VITE_API_BASE_URL=http://localhost:8001
```

---

## 与后端联调

1. 克隆并启动后端 [langgraph-deepsearch](https://github.com/chublur/langgraph-deepsearch)

```powershell
# 后端目录
uv sync
.\run.ps1
# 确认 http://localhost:8001/healthz 返回 ok
```

2. 本仓库配置 `.env.local` 指向后端
3. `npm run dev` 启动前端
4. 输入研究主题，观察右侧实时进度

---

## SSE 事件处理

`api.ts` 通过 `fetch` + `ReadableStream` 解析 `text/event-stream`，`App.vue` 按 `event.type` 分发：

| 事件类型 | UI 行为 |
|----------|---------|
| `todo_list` | 渲染任务清单，激活第一个任务 |
| `task_status` | 更新任务状态（pending → in_progress → completed） |
| `sources` | 解析并展示来源链接与摘要 |
| `task_summary_chunk` | 流式追加任务总结 |
| `tool_call` | 展示 Agent 工具调用记录 |
| `final_report` | 高亮显示最终 Markdown 报告 |
| `error` | 展示错误提示 |

事件结构与后端 `streaming/schemas.py` 一一对应。

---

## 构建生产版本

```powershell
npm run build
npm run preview    # 本地预览 dist/
```

生产环境需在构建前设置 API 地址：

```powershell
# .env.production
VITE_API_BASE_URL=https://your-api-domain.com
npm run build
```

---

## 面试演示建议（3 分钟版）

1. **30 秒 — 定位**  
   「这是深度研究 Agent 的前端，负责接收用户主题，通过 SSE 实时展示 Agent 的规划、搜索、总结全过程。」

2. **60 秒 — 技术点**  
   打开 `src/services/api.ts`：「用 Fetch ReadableStream 手写 SSE 解析，不依赖 EventSource，因为需要 POST 请求体。」  
   打开 `src/App.vue` 的 `handleSubmit`：「按事件类型驱动 UI 状态机，任务清单、来源、报告分区展示。」

3. **60 秒 — 交互亮点**  
   - 研究开始后全屏分栏布局，左侧进度 + 右侧实时结果  
   - `AbortController` 支持取消  
   - 来源解析 `parseSources()` 兼容多种后端文本格式

4. **30 秒 — 联调**  
   「前后端通过 SSE 事件协议解耦，后端换 LangGraph 编排不影响前端；仓库分开维护，API 地址通过环境变量配置。」

**建议演示截图（放入 `docs/screenshots/`）：**

- 初始输入页
- 研究中：任务清单 + 来源
- 完成：最终报告

---

## 技术栈

- Vue 3 + TypeScript
- Vite 6
- 原生 Fetch API（SSE 流式）
- CSS 变量主题（无 UI 框架依赖）

---

## 相关仓库

| 仓库 | 说明 | 默认端口 |
|------|------|----------|
| [langgraph-deepsearch](https://github.com/chublur/langgraph-deepsearch) | LangGraph 后端 | 8001 |
| **本仓库** | Vue 前端 | 5174 |

---

## License

MIT
