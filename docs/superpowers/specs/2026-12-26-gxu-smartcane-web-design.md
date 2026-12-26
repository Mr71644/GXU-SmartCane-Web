# 西智蔗（GXU-SmartCane）纯前端 Web 应用设计

- 日期：2026-12-26
- 仓库：`https://github.com/Mr71644/GXU-SmartCane-Web`（公开）
- 参考物：`GXU-SmartCane-V0.4-Demo`（UI 演示包，仅作功能与风格参考）
- 产品版本：`0.5.0`（新前端工程版本；界面不突出显示版本号）

## 1. 背景与目标

### 1.1 为什么做

现有 V0.4 演示包已经验证了「西智蔗」的产品形态：四个甘蔗科研专业助手、意图分流导图、多助手协作、资料与知识、任务记录、智能体管理、账户中心。但它是演示件：

- 前端是全局状态 + 内联 HTML 字符串 + 事件委托，绑定 Sites / D1 账户 API，无法独立交付。
- 四个助手只返回“任务已整理”的文字说明，没有领域化的结果呈现。
- 登录依赖原平台的 ChatGPT 登录，没有独立的登录 / 注册体验。
- 「资料与知识」只是占位页；「智能体管理」让用户填写不会生效的服务接口。
- 视觉上存在展示型装饰和纵向过长的问题，功能密度不足。

本次要在新仓库里重建一个**纯前端、可独立运行和部署**的西智蔗 Web 应用：真实后端与专业服务后续接入，前端先通过可替换的服务层 + 本地模拟数据把完整体验做通。

### 1.2 目标

- 交付一个纯静态可部署（GitHub Pages）的 React + TypeScript + Vite 单页应用。
- 在浏览器本地完整实现：注册 / 登录 / 会话保持 / 退出 / 个人资料；四类专业助手任务；意图分析与手动改派；多助手并行协作与汇总；分领域结构化演示结果；模拟资料库与引用联动；任务记录；智能体偏好设置。
- 数据按账户隔离并持久化；刷新、切换账户、退出再登录后行为可预期。
- 用分层架构把「页面 / 领域逻辑 / 服务接口 / 本地模拟实现」分开，后续接真实后端只替换服务实现。
- 延续“西智蔗”的森林绿、米白纸感与克制的甘蔗品牌元素，同时**去除 AI 痕迹、功能第一**。
- 所有演示内容明确标注为演示 / 示例，不把模拟结果伪装成真实科研成果。

### 1.3 非目标

- 不接真实后端、真实模型、真实数据库、真实文献检索、图像识别或生物信息分析；运行时不发起业务网络请求。
- 不做真实文件上传、解析、识别；附件只记录元信息，图片仅在本地预览。
- 不做邮箱验证、短信、第三方登录、找回密码。
- 不做管理员后台、角色权限。
- 不新增任务搜索、删除、清空、导出、多轮追问增强、收藏等本次范围外的功能。
- 不做深色模式、多语言、PWA 离线缓存。
- 不迁移旧版 `localStorage` 记录，不模拟云端同步 / 待同步重试。

### 1.4 反面目标（即使做出来也算失败）

- 任何界面让用户以为演示数据是真实品种推荐、病虫害诊断或基因分析结论。
- 把演示包的旧 HTML / 全局事件代码照搬进新工程，导致后续无法替换后端或维护。
- 出现明显的 AI 生成式视觉套路（见 9.1），或为了装饰牺牲工作区效率。
- 为了“完整”而擅自加回未确认的功能（收藏、导出、搜索删除等）。

## 2. 已确认的决策

以下为用户明确确认的决定，开发中不得自行推翻：

| 决策点 | 结论 |
| --- | --- |
| 交付边界 | 只做前端；后端服务后续接入。所有业务数据走本地模拟服务层。 |
| 登录 / 账户 | 演示级完整账户：登录、注册、退出、会话保持、个人资料编辑；浏览器本地数据；明确标注演示账户；预留真实认证适配层。 |
| 资料与知识 | 做成可浏览的模拟资料库：四类资料、搜索、筛选、详情，并能在工作台结果中被引用；示例数据明确标注。 |
| 技术栈 | React + TypeScript + Vite，纯静态构建。 |
| 视觉方向 | 延续现有“西智蔗”风格；**只改视觉，不改现有术语**（保留“专业智能体、意图分析、流程演示、开启新的研究、智能体管理、账户中心”等叫法）；去 AI 痕迹；功能第一。 |
| 结果展示 | 四个助手使用分领域的结构化演示结果；数据结构为后续真实后端预留。 |
| 账户角色 | 单一研究者角色，无管理员后台。 |
| 智能体管理 | 改为“个人偏好 + 只读服务状态”：默认助手、启用 / 停用；名称、版本、能力、接口仅只读展示。 |
| 功能增量 | 只完善现有功能，不新增任务搜索/删除、结果导出、多轮增强、收藏等。登录、模拟资料库、分领域结果、智能体管理调整属于已确认范围。 |
| 多助手协作字段 | 识别到多个方向时，在意图导图下方展开各参与分支的必需字段/附件入口，并提供“填入示例条件”一键补齐；各分支只使用自己的字段与附件，仍缺的返回 `needs_input`。 |
| 实现路线 | 路线 A：在新仓库中从零构建独立 SPA（见第 4 节）。 |
| GitHub | 仓库 `Mr71644/GXU-SmartCane-Web`，公开；配置 GitHub Actions 自动部署到 GitHub Pages。 |

### 2.1 设计者补充的决策（可在评审时推翻）

这些不是用户逐条指定的，是为满足目标做的合理默认，集中列出便于检查：

1. **产品版本**：新工程 `package.json` 用 `0.5.0`；界面不显示 `V0.4` 之类开发版本徽标。
2. **路由**：使用 React Router 的 `BrowserRouter`；GitHub Pages 通过 `404.html` 回退保证深层链接可访问。
3. **样式方案**：Tailwind CSS v4 + 少数组件内样式 / 设计令牌；图标使用 `lucide-react`；不使用现成的“AI 风格”组件模板。
4. **状态管理**：Zustand 管理认证、工作区、记录、设置等状态；持久化通过独立的本地仓储实现。
5. **登录凭证**：邮箱 + 密码；密码使用 Web Crypto（PBKDF2 + 随机盐）后存本地，**仅为避免明文，不等于真实安全**；演示账号一键登录。
6. **演示账号预置数据**：预置账号含 2 条已完成示例任务（1 条单助手、1 条多助手），新注册账户任务为空。
7. **移除的演示项**：顶部版本徽标、云同步 / 待同步重试 / 旧版记录导入、ChatGPT 登录与相关文案、首页大幅营销式 Hero 与右侧装饰引语。
8. **改写后的状态提示**：顶部“账户加载/同步状态”改为简洁的本机保存状态（如“本机已保存 / 保存失败”）。
9. **工作台布局**：不再是“Hero + 大输入框 + 大树图 + 下方对话”的纵向堆叠；改为结果优先的紧凑工作台（见 6.3）。
10. **资料库规模**：四类各 4 条示例资料，共 16 条，足以覆盖搜索、筛选与引用。
11. **无独立“帮助中心”页面**：沿用现有“使用指南 / 能力规划 / 接口约定”三个弹窗入口，更新文案。
12. **依赖**：运行时仅使用前端库（React、React Router、Zustand、Zod、lucide-react 等），不引入 UI 组件库整包、不引入图表库（本轮结果用表格、进度条、标签等原生 HTML/CSS 呈现）。
13. **协作任务归属**：多助手协作任务归属于**发起协作的当前助手**（`from`），而不是首个分支助手；任务的会话、路由状态、并发占用、历史图标都按归属助手处理。
14. **停用助手的历史任务**：仍可在任务记录中打开，以只读方式查看结果；输入区提示“该助手已停用，请先在智能体管理中启用后再继续提问”，不可继续提交。

## 3. 约束

- 运行环境：现代 Chrome / Edge / Firefox / Safari，支持 ES2022、Web Crypto、`crypto.randomUUID`、CSS `:has` 以外的现代特性需保持保守。
- 部署在 GitHub Pages 项目子路径 `https://<user>.github.io/GXU-SmartCane-Web/`；资源路径必须适配 `base`，SPA 深层路由刷新不能 404。
- 无后端：除加载静态资源外不得发出业务请求；不得把密钥或敏感数据放入前端。
- 数据全在浏览器：`localStorage` 容量有限、可能被清理或被禁用；代码必须处理保存失败与数据损坏，不崩溃。
- 本地模拟数据必须明确标注“示例 / 演示 / 流程演示”，不得使用真实 DOI、真实品种区试数据或真实基因记录冒充专业结论。
- 不引用 `GXU-SmartCane-V0.4-Demo` 目录中的代码作为运行时依赖；可以参考视觉令牌、交互逻辑和规则思路后重写。
- 保留现有产品术语（用户明确要求“只改视觉”）。

## 4. 方案选择

| 方案 | 做法 | 取舍 | 结论 |
| --- | --- | --- | --- |
| A. 独立 SPA 重建 | 新 Vite + React + TS 工程，重写页面与领域层，service 层封装本地 mock | 前期工作量最大；分层清晰、可测试、后续换后端只改 service 实现、视觉可彻底去 AI 痕迹 | **采用** |
| B. 在现有演示包上渐进改造 | 保留 `index.html` / `styles.css` / `app.js` 主体，替换账户接口并补页面 | 起步快、视觉接近；但全局状态、字符串模板、事件委托与 Sites API 耦合深，登录/路由/多账户隔离会越改越乱 | 放弃 |
| C. Next.js 静态导出 | App Router + static export | 路由约定成熟；但纯静态前端用不到服务端能力，体积与 GH Pages 子路径配置更复杂，后端本就独立 | 放弃 |

路线 A 的内部分层：

```text
pages / components     界面与交互
domain                 纯函数与规则：意图分流、协作调度、结果生成、校验
services               接口定义 + 本地实现（认证、任务、设置、资料库、助手调用）
mocks                  示例资料库与分领域演示结果素材
stores                 会话、工作区、任务记录、设置
```

## 5. 信息架构与路由

| 路径 | 访问 | 页面 | 说明 |
| --- | --- | --- | --- |
| `/login` | 公开（已登录跳 `/workspace`） | 登录 | 邮箱密码登录、演示账号一键登录、去注册 |
| `/register` | 公开（已登录跳 `/workspace`） | 注册 | 昵称、邮箱、密码、确认密码；成功后自动登录 |
| `/` | 需登录 | — | 重定向 `/workspace` |
| `/workspace` | 需登录 | 研究工作台 | 单助手 / 多助手协作、结果、新建会话 |
| `/library` | 需登录 | 资料与知识 | 模拟资料库列表、搜索、分类筛选 |
| `/library/:itemId` | 需登录 | 资料详情 | 示例条目详情、返回列表、对应助手入口 |
| `/history` | 需登录 | 任务记录 | 全部 / 按助手筛选、打开历史任务 |
| `/settings` | 需登录 | 智能体管理 | 默认助手、启用停用、只读服务状态、接口约定、能力规划 |
| `/account` | 需登录 | 账户中心 | 个人资料、账户概览、退出登录 |
| `*` | 需登录 | 未找到 | 简单 404 + 返回工作台 |

路由守卫规则：

- 未登录访问受保护路由 → 跳 `/login?redirect=<原相对路径>`；登录后优先回到 `redirect`，否则 `/workspace`。
- 已登录访问 `/login`、`/register` → 跳 `/workspace`。
- 注册成功 → 自动进入登录态并跳到 `/account?welcome=1`，显示首次使用提示。
- 当前会话失效（另一标签页退出或切换账户）→ 当前标签页清空私有状态并跳 `/login`。

GitHub Pages 深层路由：构建时把 `index.html` 复制为 `404.html` 并在其中写入跳转脚本，把 `location.pathname + search + hash` 暂存后重定向到子路径首页，应用启动时恢复；所有资源使用 `import.meta.env.BASE_URL`。

## 6. 界面与交互设计

### 6.1 总体风格与反 AI 套路规则

**保留：** 深森林绿侧栏（`#193e30`）、米白 / 浅灰绿画布（`#f4f5f1` 附近）、克制的甘蔗标志、绿色系主按钮、各助手识别色（A `#3e6b50`、B `#9a7744`、C `#6c7e46`、D `#547e88`）。中文界面，保留所有现有产品术语。

**必须去除的 AI 痕迹：**

- 英文装饰眉题（如 `RESEARCH, ROOTED IN SUGARCANE`、`LITERATURE`、`YOUR RESEARCH JOURNAL`）——界面不展示英文装饰标签；代码内部字段 `eyebrow` 可保留但不渲染。
- 星光 / 闪光图标（`spark`）作为通用装饰、渐变文字、发光、玻璃拟态、大面积弥散阴影。
- 卡片套卡片、满屏大圆角胶囊、每个区块都加边框阴影。
- 营销口号式大标题、装饰性引语面板（如 `SACCHARUM INTELLIGENCE`）、占满首屏的 Hero 插画。
- 无意义动效、悬浮跳动、渐变按钮；动效只用于状态变化（加载、进度、展开）。
- 英文版本徽标、`V0.4`、`本地演示 · Admin` 等开发痕迹。

**视觉令牌（初始值，实现时细化）：**

| 令牌 | 值 | 用途 |
| --- | --- | --- |
| `--forest-deep` | `#122f25` | 侧栏深色底 / 悬停 |
| `--forest` | `#193e30` | 侧栏 / 品牌主色 |
| `--green` | `#3e6b50` | 主按钮、强调 |
| `--green-soft` | `#edf3e9` | 选中态、浅提示 |
| `--canvas` | `#f4f5f1` | 页面背景 |
| `--surface` | `#ffffff` | 面板 / 输入区 |
| `--ink` | `#253b30` | 主文字 |
| `--muted` | `#6f7c73` | 次要文字（对比度需 ≥ 4.5:1） |
| `--line` | `#dfe5dc` | 分隔线 / 边框 |
| `--gold` | `#b4a17a` | 少量品牌点缀（不用于关键文字） |
| `--danger` | `#a4453a` | 错误、失败、取消提示 |
| `--warn` | `#9a7744` | 中风险、需注意 |

- 字体：`"Noto Sans SC", "Source Han Sans SC", "PingFang SC", "Microsoft YaHei", system-ui, sans-serif`；正文 14–15px，行高 1.6；标题 600–700 字重。不依赖外网字体。
- 圆角：控件 6–8px，面板 10–12px；阴影仅在浮层 / 弹窗使用轻量阴影。
- 每页一个明确主操作；信息密度优先，但可点击区域高度不小于 36px。

### 6.2 应用外壳

**桌面侧栏（固定宽约 240–256px，深森林绿）：**

1. 品牌：甘蔗标志 + “西智蔗 / GXU-SmartCane”（小字副标可保留）。
2. 主操作：“开启新的研究”（点击清空当前会话草稿并回到工作台输入框；视觉上与输入框“提交问题”区分，不再抢占同等主按钮样式）。
3. 导航：资料与知识、任务记录（带数量）。
4. 分组标题：“专业智能体”——仅列出**已启用**的助手，显示图标与业务名称；当前选中高亮。
5. 底部：了解能力规划（轻量文字入口，不做宣传卡片）、账户中心、智能体管理、当前账户按钮（头像首字 + 昵称 + 小字“账户中心”）。

**顶栏（白色、细边框、高度约 56–60px）：**

- 左：移动端菜单按钮（仅窄屏）；面包屑“西智蔗 / 当前页面名”。
- 右：本机保存状态（`本机已保存` / `保存失败`，不暴露开发信息）、使用指南按钮、账户下拉菜单。
- 账户菜单：昵称 + 邮箱头部；账户中心、我的任务、个人配置（→ 智能体管理）、退出登录。

**窄屏（< 900px）：** 侧栏变为抽屉 + 遮罩；顶栏保留菜单按钮与账户菜单；所有多列布局折为单列；抽屉打开时焦点管理、Esc / 遮罩可关闭。

### 6.3 研究工作台（核心页面）

布局从“展示页”改为“工作页”，纵向顺序：

```text
[工作台标题行]  当前助手名称 · 一句话说明        [新建会话]
[能力标签页]    文献检索 | 文献精读 | 对比分析 | 研究综述   （当前助手）
[提问区]        专用字段（按助手显示） / 附件 chips
                ┌──────────────────────────────────────┐
                │ 输入研究问题……                       │
                │ 添加资料/照片   按问题自动分流  [提交问题] │
                └──────────────────────────────────────┘
                Ctrl/⌘ + Enter 提交 · 当前为流程演示
[意图导图条]    识别结果 / 手动指定 / 多方向拆解分支（可点选改派）
[内容区]        欢迎态：推荐提问 + 多助手协作示例
                或：对话消息与结构化结果（单助手）
                或：协作分支进度 + 汇总回答（多助手）
```

具体要求：

- **无 Hero、无大幅插画**。当前助手名称、说明与能力标签页组成紧凑标题区。页面最大内容宽度约 960–1080px，居中偏左对齐；避免结果区过窄。
- **能力标签页**切换当前助手的能力；若输入框已有内容，切换时同步更新意图判定（保留原演示行为）。
- **专用字段**与演示包一致：
  - B 病虫害识别预警：所在地区、生育阶段（下拉：苗期 / 分蘖期 / 伸长期 / 成熟期 / 宿根萌发期 / 暂不确定）。症状描述写在问题输入中。
  - C 品种查询与推荐：种植地区、栽培条件、选择目标。
  - D 基因组查询分析：能力为基因查询时显示“参考基因组 / 版本”“基因 ID”；能力为序列分析时显示“待分析序列”文本域（max 20,000，等宽字体）。
  - A 文献查询分析：无额外字段。
  - 字段值随账户草稿保存（`sessionStorage`），用于对应助手的结果生成。
- **附件**：按钮文案沿用“添加资料”/ B 助手“添加照片”；最多 5 个（超出提示）；chips 展示图标（图片类型显示小缩略图）、文件名、大小、移除按钮。图片用 `URL.createObjectURL` 本地预览，不读取内容、不上传；保存到任务中的只有 `{name, size, type}`。任务提交后清空当前助手附件。
- **提交与意图导图条**：
  - 输入变化时实时分析（本地规则），不请求网络；空输入时显示“输入问题后自动归类，也可以直接点选助手”。
  - 单个方向命中：显示“意图分析 · 助手名 · 能力名”，说明命中词或“手动指定”，提供“恢复自动判断”。点选其他助手即手动改派（保留原逻辑）。
  - 多个方向命中：显示“识别到 N 个子任务”，以紧凑分支条列出每个子任务（助手图标 + 名称 + 能力 + 子问题文本）。点击某一分支表示“只处理该方向”（手动单选）；另有“按全部方向协作”提示。再次提交时按当前判定执行。
  - **协作条件（用户已确认）**：当判定为多个方向时，在意图导图下方展开“协作条件”区，按参与分支列出各自需要的专用字段与附件入口（缺失规则见 7.5）：A 无需字段；B 显示所在地区、生育阶段，能力为 b1 时另显示“添加田间照片”（仅图片，最多 5 个，计入 B 附件）；C 显示种植地区、栽培条件、选择目标；D 按能力显示参考基因组/版本与基因 ID，或待分析序列。字段与当前助手输入共享同一份按助手保存的输入状态（切回单助手时已填值仍在）。
  - 协作条件区提供“填入示例条件”按钮：只填充空字段，不覆盖用户已输入内容。示例值为——B：广西崇左 / 伸长期（b1 同时生成一张名为“示例田间照片.svg”的示例图片附件）；C：广西崇左 / 旱地、机械化种植 / 抗黑穗病、高糖；D：`XZZ-Ssp v1（示例）` / `SspDemo01G00042`（d2 为一段约 60 bp 的示例序列）。示例值仅用于演示，填写后在对应字段中可见、可修改。
  - 判定变为单一方向或清空输入时，协作条件区隐藏；各助手已填内容保留在草稿中。
  - 无命中：提示“请补充研究目标，或点选下方助手”；点选某个助手即手动指定，能力取该助手默认能力。
  - 多个方向时点“提交问题”直接进入多助手协作，不需要再确认。
  - 保留原演示防护：若用户填了其他助手的专用资料/附件而准备转交给不同助手且非手动选择，提示先点选目标助手确认，避免资料被静默丢弃。
- **提交校验与按钮状态**：
  - 空问题 → 行内提示并聚焦输入框。
  - 运行中：提交按钮变“取消任务”（可中止），输入框只读；同一时间每个助手最多 1 个运行中任务。
  - `Ctrl/⌘ + Enter` 提交（`Enter` 默认换行）。
  - 取消后保留用户消息并显示“任务已取消”提示行，不生成结果。
- **欢迎态（当前会话无消息时）**：
  - 左侧或上方：当前助手的 4 条推荐提问按钮（沿用 `prompts` 文案，点击填入输入框并聚焦）。
  - 右侧或下方：**多助手协作示例** 3 条（沿用演示包示例文案）。每个示例的“N 个助手”标签必须由实际拆解结果实时计算，不写死（演示包中“识别甘蔗叶片病斑，检索相关文献，并推荐抗病品种”标成“2 个助手”与真实 3 个分支不一致，属于要修复的缺陷）。
  - 示例：
    1. 检索甘蔗黑穗病文献，并推荐抗病品种 → 2 个助手（A、C）
    2. 识别甘蔗叶片病斑，检索相关文献，并推荐抗病品种 → 3 个助手（B、A、C）
    3. 检索甘蔗黑穗病文献，评估田间发病风险，推荐抗病品种，并查询相关基因注释 → 4 个助手（A、B、C、D）
    （若某助手被停用，示例标签相应减少并且只调度启用的助手。）
  - 点击协作示例只把问题文本填入输入框，不自动提交；用户可再点“填入示例条件”补齐各分支字段，一键跑出完整的分领域协作结果。直接提交而不填字段也是允许的，缺字段的分支返回“还需补充”。
  - 有消息后欢迎态隐藏，内容区优先展示结果；需要示例时点“新建会话”回到欢迎态。
- **单助手对话**：
  - 用户消息：文本 + “附件 N 个 · 仅记录文件名（本地预览）”提示。
  - 等待行：加载指示 + “正在整理演示任务…”（保留原提示语）。
  - 助手结果：见 6.4 分领域结果；回答头部显示助手名 + 版本 + “流程演示”标签；底部“演示数据 · 未调用真实服务” + 复制按钮。
  - 连续发送会在同一会话追加消息，与现有一致；“新建会话”清空当前助手的消息与草稿，不删除历史记录。
- **多助手协作**：
  - 提交后意图导图条与进度区合一：显示整体阶段“正在拆解任务 → 并行处理（已完成 k/N）→ 正在汇总各分支 → 协作结束”，下面按分支显示助手、能力、子问题、状态（待调用 / 调用中 / 已完成 / 失败 / 已取消）。
  - 导图条在运行期间保持可见，阶段变化即时更新；用户切到其他页面再回来，任务继续运行并显示最新状态。
  - 结束后显示汇总卡片：标题（综合回答 / 部分结果汇总 / 本次协作未完成 / 协作已取消）、摘要（包含跨领域提示、已完成目标、需补充字段）、**关键要点**、**各分支结果**（可展开 / 收起，展开后直接复用该分支的分领域结果组件）、**合并后的引用来源**、复制全部。失败 / 取消分支显示原因，不计入汇总。
  - 汇总完成后，欢迎态不显示，输入框保留在顶部用于发起新问题；再次提交按新问题重新判定。查看历史协作任务时复用该汇总视图。

### 6.4 分领域结构化结果

每条结果统一由「结果外壳 + 领域数据组件」构成：

**结果外壳**（所有结果共有）：

- 头部：助手图标、助手名（协作时显示“多助手协作”）、版本、标签“流程演示”。
- 标题、摘要（纯文本）。
- 若为 `needs_input`（缺少必要信息）：显示“还需补充”清单（可读字段名）+ 说明；不显示伪造的专业结论与数据。清单只是提示，用户自行修改顶部输入/字段后重发。
- 主体：按 `data.type` 渲染分领域组件。
- 证据与来源：若有 `evidence`，列出引用条目（来自模拟资料库的跳转链接 + 定位/摘录）；无证据时显示“本条为流程演示，无真实证据”。
- 底部：免责声明“演示数据 · 未调用真实服务 · 非科研结论” + 复制按钮（复制为纯文本，包含标题、摘要、领域数据要点/分支详情、引用条目与免责声明；剪贴板失败时弹出只读文本域，沿用原降级方案）。

**四类领域的展示要求：**

| 能力 | 结果类型 | 必备视觉元素 |
| --- | --- | --- |
| A 文献查询分析 · 文献检索 `a1` | 文献列表 | 检索范围说明、命中条目（示例标题、来源、年份、类型、相关度标签、摘要片段、标签）、每条可跳转的资料库链接（若有）、检索路径简述 |
| A · 文献精读 `a2` | 单篇精读 | 论文信息、研究问题、材料与方法、主要发现（要点列表）、局限与提示、带走的结论 |
| A · 对比分析 `a3` | 对比表 | 2–3 篇示例文献列、对比维度行（研究对象、试验条件、指标、验证方式等）、一致点、差异点 |
| A · 研究综述 `a4` | 主题综述 | 主题分块（标题 + 概述 + 关联引用）、已有共识、待解决问题、参考条目 |
| B 病虫害识别预警 · 图片识别 `b1` | 诊断卡 | 本地图片预览（若有）、田间条件摘要、候选诊断列表（名称、置信度条、判断依据）、风险等级、建议动作、局限性说明 |
| B · 症状研判 `b2` | 诊断卡 | 田间条件与症状摘要、候选诊断列表（含置信度与依据）、风险等级、建议动作、局限性说明 |
| B · 风险预警 `b3` | 风险卡 | 风险等级（低/中/高 + 分数条 + 评估时段）、影响因素（有利/不利/中性 + 说明）、监测建议、田间条件摘要 |
| C 品种查询与推荐 · 品种查询 `c1` | 品种档案 | 示例品种名称/编号/选育单位/年份、性状键值表、适宜区域、注意事项、资料链接 |
| C · 品种对比 `c2` | 对比表 | 2–3 个示例品种列、性状对比行（产量、糖分、宿根性、抗病性、抗倒伏等，值明确为示例值）、综合说明、注意事项 |
| C · 适种推荐 `c3` | 推荐列表 | 条件摘要（地区/栽培条件/目标）、候选排名（匹配度、推荐理由、注意事项）、说明“未接入真实品种库” |
| D 基因组查询分析 · 基因查询 `d1` | 基因档案 | 查询条件（参考版本、基因 ID）、示例记录位置（染色体/起止/链方向）、产物与描述、注释条目（GO 术语）、表达概况（小条形）、同源信息表、资料链接 |
| D · 序列分析 `d2` | 序列分析卡 | 输入基础统计（长度、GC%、A/T/G/C/N 计数）、示例特征/基序列表、示例模型结果（分值、标签、版本）、说明；输入为空时走 `needs_input` |

统一规则：

- 所有数字、品种名、基因记录、文献条目都是**示例值**；界面上必须有“流程演示 / 示例数据”标签，关键卡片下方写明“示例数据，不代表真实品种表现 / 真实诊断 / 真实基因记录”。
- 示例名称采用明显示例化命名，例如“桂糖示例1号”“示例参考基因组 XZZ-Ssp v1”“SspDemo01G00042”“示例文献 LIT-01”；不使用真实 DOI、真实品种区试数值或真实基因 ID 冒充数据库记录。
- 用户输入的条件（地区、生育期、目标、基因 ID、序列）要真实回显到结果上下文/条件摘要中，让演示结果与输入相关；但不得把用户输入的真实品种名/基因 ID 与虚构数值绑定成“查询结果”。（例如用户查询“桂糖42号”时，仍返回示例品种档案，并在结果顶部注明“演示数据为示例品种，并非对‘桂糖42号’的真实查询结果”。）
- 表格在窄屏下允许横向滚动，不挤压溢出页面。
- 置信度、匹配度、风险分为演示数值，用文本 + 进度条双重表达，不只靠颜色。
- 复制为纯文本时，领域数据要点按可读顺序展开（表格转为“标签：值 / 值”行）。

### 6.5 资料与知识

- 顶部：标题“资料与知识”、说明“为专业判断整理来源，让每项研究保留依据。”；提示条注明“以下均为示例资料，仅用于演示资料库、检索与引用展示，不代表真实文献、品种档案或数据库记录。”
- 工具行：关键词搜索框（匹配标题、摘要、标签、正文）；分类标签页：全部 / 文献与研究证据 / 植保与田间资料 / 品种与区域试验 / 基因组与序列数据（带条目数）。
- 列表：按资料行/卡片显示类型标签、标题、摘要、标签、来源说明；点击进入 `/library/:itemId`。空搜索结果给出“没有匹配的示例资料”与清除筛选按钮。
- 详情页：返回资料与知识；标题、示例类型标签、来源与年份等元信息、摘要、正文分段（可含要点列表、对比信息）、标签、关联的专业助手入口（点击切到对应助手并回到工作台）、以及“示例资料”提示。
- 工作台结果中的引用条目跳转到对应详情页；从详情返回不强制改变工作台状态。
- 至少 16 条示例资料（A/B/C/D 各 4 条），与分领域结果里可引用的条目 ID 对应（见 7.4）。

### 6.6 任务记录

- 标题“任务记录”，说明改为如“回到之前的问题，继续探索。任务归属于当前账户，展示最近 100 条记录；时间为北京时间。”
- 筛选按钮：全部任务 / 四个助手名称（保留现有）。协作任务归属于发起协作的当前助手：按归属助手或任一参与分支助手筛选时均可见。
- 列表项：助手图标（协作任务用归属助手图标）、问题文本（单行截断）、助手名/“多助手协作 · N 项” + 时间、状态标签（处理中 / 演示完成 / 部分完成 / 部分结果 / 已取消 / 未完成；本地记录不再出现“待同步”）。协作状态与 6.3 一致。
- 点击记录打开工作台并恢复该任务结果（沿用原行为）：单助手恢复输入字段并展示一轮对话与结果；多助手恢复对应意图结构并展示汇总视图；任务仍在运行则提示稍后查看。不会重复插入历史。
- **归属助手已停用时**（设计评审补充规则，见 2.1）：历史任务照常列出且可打开；工作台切到该归属助手进入只读查看态，完整显示结果，输入区禁用并提示“该助手已停用，请先在智能体管理中启用后再继续提问”，附前往智能体管理链接。点击“开启新的研究”或“新建会话”后退出只读态并回到启用的默认/首个助手。协作任务的汇总与各分支详情仍可查看、展开与复制。
- 空状态：沿用“每一次探索，都值得留下。”+ 前往研究工作台按钮。
- 不提供搜索、删除、清空、导出、收藏。

### 6.7 智能体管理（偏好 + 只读服务状态）

- 标题“智能体管理”，说明“四个独立的专业能力，共用一个清晰的研究界面。”
- 顶部提示：说明配置保存到当前账户的本机数据；服务接口为后续接入预留，本版不调用。
- **个人偏好面板**：
  - 默认助手下拉（登录后默认进入/选中哪个助手）。
  - 四个助手卡片：启用开关；只读展示名称、版本、能力列表、预留接口地址、服务状态“流程演示 · 未接入真实服务”；停用的卡片弱化但可重新启用。
  - 至少保留 1 个启用助手：尝试停用最后一个时阻止并提示。
  - 停用当前默认助手时，界面自动把默认助手切到第一个仍启用的助手并显示提示；保存前校验“默认助手必须已启用”。
- **操作**：保存偏好（主按钮，保存成功 toast“偏好已保存”）、重新载入（放弃未保存修改，回到已保存值）、接口约定弹窗、能力规划弹窗。
- 不提供可编辑的显示名称、版本或接口地址输入框。

### 6.8 账户中心

- 标题“账户中心”，说明“管理个人资料，让任务与研究偏好随账户保存。”
- 概览：大头像（昵称首字）、昵称、邮箱、标签“演示账户 · 本机保存”、最近任务数、专业助手入口数（固定 4）。
- 首次注册进入时显示欢迎提示条：“您的个人空间已建立。当前为纯前端演示版本，资料仅保存在本机浏览器。”
- 个人资料表单：
  - 昵称（必填，≤40 字）、登录邮箱（只读）、所属单位（≤120 字）、研究方向（≤160 字）；保存后更新账户记录与界面显示，并 toast。
  - 校验失败在字段下方行内提示并聚焦；保存过程中禁用按钮。
- 侧栏卡片：
  - “我的研究空间”：我的任务、我的智能体配置入口；摘要列表：登录方式“演示账户（本机）”、资料建立时间、记录存储“当前浏览器本地存储”。
  - “账户与登录”：说明退出后会清空当前页面草稿与运行中任务，本机保存的任务/配置仍归属于该账户，其他账户无法看到；退出登录按钮。
- 不再出现 ChatGPT、云端同步、旧版记录导入相关内容。

### 6.9 登录与注册

- 布局：桌面双栏——左侧深森林绿品牌区（品牌标志、产品名、四条助手的简短说明、纯前端演示声明），右侧表单区；窄屏为顶部品牌 + 表单单列。无插画堆叠与营销口号。
- 登录表单：邮箱、密码（可切换显示/隐藏）、主按钮“登录”；错误在字段下方或表单顶部提示（如“邮箱或密码不正确”）；“还没有账户？注册”链接。
- 演示账号区：展示演示邮箱与密码 + 按钮“使用演示账号登录”；一键完成登录并进入工作台。明确文字：“演示账户与数据仅保存在当前浏览器，不会发送到服务器。”
- 注册表单：昵称、邮箱、密码（≥8 位）、确认密码；校验：必填、邮箱格式、邮箱未被占用（不区分大小写）、密码长度、两次一致；提交后自动登录并进入 `/account?welcome=1`。已登录访问 `/register` 自动跳转。
- 表单操作不做虚假网络等待；仅按钮禁用 + 简短处理中状态。Enter 提交；错误信息与 `aria-describedby` 关联。
- 本地存储不可用时，登录/注册显示明确错误，不静默失败。

### 6.10 弹窗与通用反馈

- 使用指南弹窗：更新为邮箱账户、工作台意图导图、四助手说明、多助手协作、资料与知识、演示数据边界（沿用原“使用指南”入口与内容结构）。
- 能力规划弹窗：当前（前端演示 + 账户与本地模拟资料库）、接入（四个领域服务）、增强（专业判断与证据核查）、协作（跨领域研究流程）——沿用原文案思路，去掉平台专属说法。
- 接口约定弹窗：展示请求 / 响应 JSON 示例（含新的结构化 `data` 与 `evidence`），说明“接口配置仅作预留，本版不访问任何外部地址”。
- 退出确认弹窗：存在运行中任务或非空输入草稿时弹出确认；确认后中止任务、清理草稿并退出；否则直接退出。
- 复制：成功 toast“已复制演示结果”；失败时弹窗提供只读 `textarea`。
- Toast：底部居中或右下，自动消失，`role="status"`；不用动画堆叠。

## 7. 数据模型与合同

类型集中定义在 `src/domain`（如 `types.ts`）；运行时校验用 Zod。以下为语义合同，字段名可在实现时微调但需保持分层与兼容性。

### 7.1 助手定义与能力

```ts
type AgentId = 'A' | 'B' | 'C' | 'D';
type CapabilityId =
  | 'a1' | 'a2' | 'a3' | 'a4'
  | 'b1' | 'b2' | 'b3'
  | 'c1' | 'c2' | 'c3'
  | 'd1' | 'd2';

interface AgentDefinition {
  id: AgentId;
  name: string;          // 文献查询分析 / 病虫害识别预警 / 品种查询与推荐 / 基因组查询分析
  shortName: string;     // 侧栏/紧凑展示用
  icon: 'book' | 'pest' | 'sprout' | 'dna';
  color: string;
  subtitle: string;
  description: string;
  endpoint: string;      // 只读展示，不调用
  version: string;       // 只读展示（演示适配器 0.2）
  capabilities: { id: CapabilityId; label: string }[];
  prompts: string[];     // 4 条推荐提问，沿用演示包
}
```

四助手及其能力、提示词、接口路径沿用演示包 `AGENT_DEFAULTS`；界面不显示英文 `eyebrow`。

### 7.2 账户、会话与偏好

```ts
interface UserProfile {
  id: string;                    // 'usr-' + randomUUID
  email: string;                 // 规范化小写
  display_name: string;          // 1–40 字
  organization: string;          // 0–120 字
  research_direction: string;    // 0–160 字
  created_at: string;            // ISO 时间
  updated_at: string;
}

interface LocalAccountRecord extends UserProfile {
  password_hash: string;         // PBKDF2-SHA256 派生值（base64）
  password_salt: string;         // base64 盐
  password_iterations: number;   // 例如 120000
}

interface AuthSession { userId: string; created_at: string; }

interface AgentSettings {
  default_agent: AgentId;
  enabled_agents: AgentId[];     // 至少 1 个；顺序固定 A,B,C,D
}
```

- 默认偏好：`{ default_agent: 'A', enabled_agents: ['A','B','C','D'] }`。
- 登录 / 注册错误码（service 内抛出可读错误）：`INVALID_CREDENTIALS`、`EMAIL_TAKEN`、`VALIDATION_ERROR`、`STORAGE_UNAVAILABLE`、`NOT_AUTHENTICATED`。
- 密码不落明文；会话记录仅存 `userId`。演示账号凭证固定写在种子数据模块中并在登录页展示。

### 7.3 任务与结果外壳

```ts
type TaskStatus = 'running' | 'completed' | 'cancelled' | 'failed';
type InputValues = Record<string, string>;

interface TaskAttachment { name: string; size: number; type: string; }

interface TeamStep {
  id: AgentId;
  cap: CapabilityId;
  text: string;                  // 该分支的子问题文本
  status: 'queued' | 'running' | 'completed' | 'failed' | 'cancelled';
}

interface Task {
  request_id: string;            // 'task-' + Date.now() + '-' + 随机后缀
  agent_id: AgentId;             // 单助手：该助手；协作：发起协作的当前助手（归属助手）
  capability_id: CapabilityId;   // 单助手：当前能力；协作：发起助手当时的能力（不在步骤中时取首个步骤能力）
  query: string;                 // 1–12000 字
  inputs: InputValues;           // 单助手：该助手专用字段；协作：归属助手的专用字段（可为空）
  attachments: TaskAttachment[]; // 单助手：该助手附件；协作：归属助手附件（最多 5 个，仅元信息）
  branch_inputs?: Partial<Record<AgentId, InputValues>>;          // 协作：各分支专用字段快照
  branch_attachments?: Partial<Record<AgentId, TaskAttachment[]>>; // 协作：各分支附件元信息快照
  status: TaskStatus;
  created_at: string;            // ISO
  agent_name: string;            // 协作任务：'多助手协作 · N 项'
  capability_label: string;      // 协作任务：'综合回答'
  steps?: TeamStep[];            // 协作任务保留各分支状态与子问题
  result?: AgentResult;          // 完成 / 取消后写入
  notice?: string;               // 取消 / 中断说明（如刷新时仍在运行）
}
```

- 协作任务的归属助手（`agent_id`）是**发起协作时工作台当前选中的助手**（`from`），不是首个分支助手。工作台的 `sessions` / `routes` / `running` 以及历史图标、并发占用均以归属助手为键；`steps` 始终包含发起助手自身对应的分支（若它命中）。从历史恢复时按归属助手恢复，激活的助手也切换到归属助手。
- 最近记录上限 100 条，按 `created_at` 倒序（新任务插到最前）。
- 页面刷新后仍为 `running` 的遗留记录统一改为 `cancelled` 并写入 `notice: '页面刷新导致任务中断，请重新提交。'`（避免永远“处理中”）。

### 7.4 结果合同

保持与演示包 README「最小响应合同」向后兼容，并把 `data` 从 `null` 扩展为结构化领域数据：

```ts
interface EvidenceRef {
  libraryId?: string;   // 对应模拟资料库条目
  label: string;        // 来源名称（示例文献 / 示例资料）
  locator: string;      // 定位说明（如“示例摘要”“第 2 节 示例段落”）
  quote: string;        // 示例摘录
}

interface ResultSection { title: string; body: string; } // 纯文本，用于复制与通用回退

interface AgentResult {
  request_id: string;
  agent_id: AgentId;
  capability_id: CapabilityId;
  status: 'completed';
  mode: 'demo';
  agent_version: string;       // '0.2'
  title: string;
  summary: string;
  sections: ResultSection[];   // 可读纯文本摘要（与领域数据一致）
  evidence: EvidenceRef[];
  data: AgentResultData;       // 判别联合，按 data.type 渲染
  generated_at: string;
  team?: boolean;              // true 表示协作汇总
  needs_input?: boolean;       // 纯展示便利字段；可由 data.type==='needs_input' 推导
}
```

`AgentResultData` 判别联合（每种都含 `type`）：

- `needs_input`：`{ type:'needs_input'; missing: { field: string; label: string }[]; hint: string }`
- 文献：
  - `literature_search`：`{ type; scopeNote: string; searchPath: string[]; items: LiteratureHit[] }`
  - `literature_reading`：`{ type; paper: LiteratureHit; researchQuestion: string; materialsAndMethods: string; findings: string[]; limitations: string[]; takeaways: string[] }`
  - `literature_compare`：`{ type; papers: LiteratureHit[]; dimensions: { label: string; values: string[]; note?: string }[]; agreements: string[]; differences: string[] }`
  - `literature_review`：`{ type; themes: { title: string; summary: string; libraryIds: string[] }[]; consensus: string[]; gaps: string[]; references: LiteratureHit[] }`
- 病虫害：
  - `pest_diagnosis`：`{ type; basis: 'image' | 'symptom'; fieldSummary: { label: string; value: string }[]; candidates: { name: string; confidence: number; basis: string; note: string }[]; risk: RiskAssessment; actions: string[]; caveat: string }`
  - `pest_risk`：`{ type; fieldSummary: { label: string; value: string }[]; risk: RiskAssessment; factors: { label: string; impact: '有利' | '不利' | '中性'; note: string }[]; monitoring: string[]; caveat: string }`
  - `RiskAssessment`：`{ level: '低' | '中' | '高'; score: number; period: string; basis: string[] }`
- 品种：
  - `variety_profile`：`{ type; variety: { name: string; code: string; breeder: string; year: string; traits: { label: string; value: string; note?: string }[]; regions: string[]; cautions: string[] }; libraryId?: string; sampleNotice: string }`
  - `variety_compare`：`{ type; varieties: { name: string; code: string }[]; rows: { label: string; values: string[]; highlightIndex?: number; note?: string }[]; summary: string; caveats: string[]; sampleNotice: string }`
  - `variety_recommend`：`{ type; conditions: { location: string; conditions: string; goal: string }; candidates: { rank: number; name: string; matchScore: number; reasons: string[]; cautions: string[] }[]; basisNote: string; sampleNotice: string }`
- 基因组：
  - `gene_record`：`{ type; query: { genome: string; geneId: string }; record: { chromosome: string; start: number; end: number; strand: '+' | '-'; product: string; description: string }; annotations: { term: string; description: string }[]; expression: { tissue: string; level: number }[]; homologs: { species: string; id: string; identity: string }[]; libraryId?: string; note: string }`
  - `sequence_analysis`：`{ type; stats: { length: number; gcPercent: number; counts: { A: number; T: number; G: number; C: number; N: number } }; features: { kind: string; label: string; position: string; detail: string }[]; model: { name: string; version: string; score: number; label: string }; notes: string[] }`
- 协作：
  - `team_summary`：`{ type:'team_summary'; branches: TeamBranchResult[]; highlights: string[]; nextSteps: string[]; missing: string[] }`
  - `TeamBranchResult`：`{ agentId: AgentId; capabilityId: CapabilityId; stepText: string; status: 'completed' | 'failed' | 'cancelled'; result?: AgentResult; message?: string }`
- `LiteratureHit`：`{ libraryId: string; title: string; source: string; year: string; kind: string; relevance: '高' | '中' | '相关'; snippet: string; tags: string[] }`

协作任务 `AgentResult` 额外约定：`team: true`；`agent_id`、`capability_id` 与 `Task` 的归属助手（发起协作的当前助手）及能力一致；`evidence` 为各已完成分支引用去重合并；`sections` 为各分支纯文本摘要；`data` 为 `team_summary`，每个已完成分支在 `branches[].result` 中携带自己的完整 `AgentResult`（含其领域 `data` 与 `needs_input`）。

### 7.5 输入与缺失规则

提交前只强制“问题非空且 ≤ 12000 字、序列 ≤ 20000 字、字段长度限制、附件 ≤ 5 个”；专业必需的缺失字段不阻止提交，而是返回 `needs_input` 结果（沿用原演示“请补充”行为，且更明确）。规则：

| 能力 | 必需输入（缺失 → `needs_input`） |
| --- | --- |
| a1–a4 | 无（问题为空已在提交前拦截） |
| b1 图片识别 | 附件中至少 1 张图片（`type` 以 `image/` 开头）；所在地区；生育阶段；问题文本（症状/观察描述） |
| b2 症状研判 | 所在地区；生育阶段；问题文本（症状/观察描述） |
| b3 风险预警 | 所在地区；生育阶段；问题文本（症状/观察描述） |
| c1 品种查询 | 无（问题文本作为查询对象说明；返回示例品种档案并声明非真实查询） |
| c2 品种对比 | 无（返回示例品种对比并声明非真实查询） |
| c3 适种推荐 | 种植地区；栽培条件；选择目标 |
| d1 基因查询 | 参考基因组 / 版本；基因 ID |
| d2 序列分析 | 待分析序列；且只允许 `A/T/G/C/N`（忽略空白与大小写，允许 `U` 则映射为 `T` 可选；其他字符按字段错误在提交前拦截） |

- **多助手协作的字段隔离**：每个分支只用自己的输入与附件判定缺失，不共享其他助手的字段或附件（A 无字段；B 用 B 的地区/生育阶段/图片附件；C 用 C 的种植地区/栽培条件/选择目标；D 用 D 的参考版本/基因 ID 或序列）。“填入示例条件”只写入空字段（见 6.3）；用户不填仍可提交，缺失分支返回 `needs_input`，由汇总按 8.5 合并。
- `b1` 的“照片”判定只看附件元信息（是否选了图片文件），不读取内容；没有图片附件时 `missing` 包含“田间照片”。本地预览存在与否不影响判定与结果。
- 缺失字段的中文标签统一维护，结果卡片“还需补充：种植地区、生育期、田间照片”与表单字段对应。

## 8. 本地服务层与模拟实现

### 8.1 服务接口（页面只依赖接口）

建议位于 `src/services/contracts.ts`，本地实现位于 `src/services/local/`：

```ts
interface AuthService {
  getSession(): AuthSession | null;
  login(input: { email: string; password: string }): Promise<UserProfile>;
  loginDemo(): Promise<UserProfile>;
  register(input: { displayName: string; email: string; password: string }): Promise<UserProfile>;
  logout(): void;
  updateProfile(patch: Pick<UserProfile, 'display_name' | 'organization' | 'research_direction'>): Promise<UserProfile>;
  getUser(userId: string): UserProfile | null;
}

interface SettingsService {
  get(userId: string): AgentSettings;
  save(userId: string, settings: AgentSettings): Promise<AgentSettings>;
}

interface TaskStore {
  list(userId: string): Task[];
  upsert(userId: string, task: Task): void;      // 超 100 条截断
  clearRunningOnLoad(userId: string): void;      // 刷新恢复：running → cancelled
}

interface AgentService {
  run(request: AgentRunRequest, config: AgentDefinition, options?: { signal?: AbortSignal; delayMs?: number }): Promise<AgentResult>;
}

interface LibraryService {
  list(filter?: { domain?: AgentId | 'all'; query?: string }): Promise<LibraryItem[]>;
  get(id: string): Promise<LibraryItem | null>;
}
```

- 页面与 store 不直接读写 `localStorage`，统一经过 `local/*` 服务与存储封装，便于将来替换为 HTTP 实现和便于测试。
- 未来真实后端映射：`AuthService` → 真实认证 API；`AgentService` → `POST /api/agents/{id}/run`（请求体同演示包：`request_id, agent_id, capability_id, query, inputs, file_ids`）；`LibraryService` → 资料 API；`TaskStore`/`SettingsService` → 账户 API。实现时保持结果外壳字段兼容。
- 测试可通过依赖注入使用内存存储与假定时器。

### 8.2 本地存储结构

| 存储 | 键 | 内容 |
| --- | --- | --- |
| localStorage | `xzz:v1:accounts` | `LocalAccountRecord[]`（含演示账号与注册账户） |
| localStorage | `xzz:v1:session` | `AuthSession \| null`（会话保持；退出时删除） |
| localStorage | `xzz:v1:user:<userId>:tasks` | `Task[]`，最近 100 条倒序 |
| localStorage | `xzz:v1:user:<userId>:settings` | `AgentSettings` |
| sessionStorage | `xzz:v1:user:<userId>:drafts` | `{ agent: AgentId; capByAgent: Record<AgentId, CapabilityId>; drafts: Record<AgentId, string>; inputs: Record<AgentId, InputValues> }`（仅当前标签页，退出清理） |

- 启动引导：解析并校验 `accounts`；若存储为空则写入演示账号（含 2 条预置历史任务）；读取 `session` 并恢复用户；无效 / 损坏数据回退到安全默认值并给出非阻塞提示，不抛出白屏。
- 读取任务时对 `running` 遗留记录做中断收敛（见 7.3）。
- 多标签页同步：监听 `storage` 事件；`xzz:v1:session` 被删除或 `userId` 改变时，当前标签页中止运行中任务、清空内存状态、跳转登录 / 载入新会话。写入同一账户数据时从存储重新读取最新值再合并，避免旧标签页覆盖（最低要求：session 同步 + 任务保存前重新读取）。
- localStorage 写入失败（配额 / 禁用）：内存状态继续可用，顶部显示“保存失败”并提供 toast；关键操作（注册 / 登录）明确报错。

### 8.3 认证本地实现

- 邮箱规范化：`trim().toLowerCase()`；校验格式。
- 密码哈希：Web Crypto `crypto.subtle.importKey('raw', ...)` + `deriveBits({name:'PBKDF2', salt, iterations: 120000, hash:'SHA-256'})`，base64 存储；每次注册生成 16 字节随机盐。比较时重新派生并做常量时间字符串比较即可（演示级）。
- 演示账号（种子）：邮箱 `demo@xizhizhe.cn`，密码 `xizhizhe-demo`，昵称 `演示用户`，单位 `示例单位`，研究方向 `甘蔗遗传育种与植保（示例）`。首次使用一键登录；密码明文仅作为演示提示展示在登录页，并在代码注释与 README 说明这不是安全认证。
- 注册：生成 `usr-<uuid>`、`created_at`；写入 accounts 与 session；默认偏好；空任务列表；返回资料。
- 登录：查找邮箱 → 校验密码 → 写 session → 返回资料；错误统一为“邮箱或密码不正确”（不泄露邮箱是否存在）。
- 退出：删除 session，清理当前用户的 sessionStorage 草稿与内存运行任务；不删除其 tasks / settings 记录。
- 更新资料：按会话用户更新；字段裁剪到长度上限并校验昵称必填；不得修改 email、id、created_at。
- 演示账号预置任务：2 条已完成任务，均标注演示数据——1 条 A 助手“文献检索”（如“检索甘蔗黑穗病抗病育种相关研究”），1 条 3 分支协作（示例 2，预置对应“示例条件”，三个分支均产出完整结构化结果）。两条结果均由同一套 mock 生成函数产出后固化，避免两套逻辑；该协作任务的归属助手为 A。

### 8.4 助手模拟服务

- 入口 `runAgent(request, definition, { signal, delayMs })`：校验能力 ID 属于助手；使用 `AbortSignal` 可中止的定时器模拟耗时（默认 800–1000ms 可配置）；返回 `AgentResult`。
- 结果完全由确定性函数生成：根据能力模板 + 用户问题关键词 + 输入字段选择对应示例素材；不调用 `Math.random()` 生成数值（request_id 除外），便于测试与复现。
- 结构化示例内容从 `src/mocks` 读取（文献、植保、品种、基因组四组素材与资料库条目共享 ID），生成时填充用户输入回显、缺失字段、`needs_input`、`evidence`、`sections` 等。
- 关键词映射（示例，可扩展）：
  - 文献：含“黑穗病 / 抗病” → 引用 `lit-02`；“糖分 / 成熟” → `lit-01`；“干旱 / 水分” → `lit-03`；“基因组 / 注释” → `lit-04`；未命中用默认组合。
  - 病虫害：症状含“黑穗 / 黑粉 / 鞭状” → 黑穗病候选取最高；含“斑 / 黄化 / 条纹” → 叶斑类；含“枯心 / 蛀孔 / 虫” → 螟虫类；风险等级根据输入示例规则（例如地区、生育期文本映射）稳定给出。
  - 品种：默认展示“桂糖示例1号 / 桂柳示例2号 / 粤糖示例3号”；推荐按目标关键词（高糖、抗倒伏、旱地、宿根）调整候选顺序与理由文案（示例数据，不做真实计算）。
  - 基因组：d1 回显用户参考版本与基因 ID 并生成示例记录；d2 基于用户序列计算真实的长度、GC%、碱基计数（这是前端可真实完成的统计），特征与模型结果来自示例规则；空序列 → `needs_input`。
- 错误：service 内部可抛错以表现失败状态（网络错误模拟留给测试）；UI 捕获后写入 `failed` 任务与提示行；不随机制造失败。
- 所有响应满足 7.4 类型；生成后由 Zod 校验（开发 / 测试环境），防止模拟数据与界面合同漂移。

### 8.5 意图分流与多助手协作

- 将演示包 `intent.js` 的规则迁移为 TypeScript 纯函数并补测试，接口调整为 `classify(query)` 与 `decompose(query, enabledAgents)`。
- 保留规则思路：四组关键词、能力细分规则、按分句边界拆分、否定句（“不要/不用/不必…”）跳过、复合问题分组为步骤；只保留启用助手；无命中返回空。
- 边界情况需测试：单领域问句不被误拆；含“同时/并且/以及/再/另外/分号/问号”等的多任务拆分；字符串内出现多个关键词但只属一个任务（如“检索甘蔗黑穗病文献”）不拆成 B；禁用助手后回退；仅命中被停用助手时视为无命中。
- 能力细分沿用原规则（如 A：综述→a4、比较/对比→a3、解读/精读→a2，否则 a1；B：预警/监测/风险→b3、图片/照片→b1，否则 b2；C：对比→c2、推荐/适种→c3，否则 c1；D：序列/FASTA/长 ATCG → d2，否则 d1）。
- 手动改派：`pickRoute(agentId, cap?)` 生成 `{q, id, source, cap}`；手动选择的单个方向不触发协作；输入框内容改变后清除手动选择。
- 协作调度（`domain/team.ts`，纯函数 + 回调，不依赖 React）：
  1. 发起时记录归属助手 `from`（工作台当前选中的助手），生成 `task.agent_id = from`；`branch_inputs` / `branch_attachments` 从发起时各助手输入与附件（仅元信息）深拷贝快照，供运行与历史恢复共用。阶段 `planning`（约 450ms，可中止）→ `working`；
  2. 分支 `Promise.all` 并行调用 `AgentService.run`：每个分支请求只携带本分支字段 `inputs = branch_inputs[agentId] ?? {}`，`attachment_names` 只取该助手的附件元信息，`file_ids: []`；分支起始错开约 300ms，状态 `queued → running → completed/failed/cancelled`，每次变化通过 `onUpdate` 通知 store；
  3. 全部结束 → `merging`（约 500ms）→ 生成汇总结果；
  4. 汇总规则：只合并 `completed` 分支；`aborted` → 整体 `cancelled`；无成功分支 → `failed`；部分失败/取消 → `completed` 且标题“部分结果汇总”；全部成功 → “综合回答”。`needs_input` 分支属于 `completed` 分支（调用成功但内容提示补充），照常进入汇总并把缺失字段并入 `missing`。
  5. `highlights`：跨领域组合提示（沿用原规则，如 C+B → 先明确症状再对比抗性；C+A → 先提取品种与试验条件再核对同地区记录；D+A → 对齐基因标识与参考版本；A+B → 症状与文献逐项核对；无组合则给出已完成任务的总述）；`missing` 汇总各分支 `needs_input` 的字段；`sections`、`evidence` 按分支合并去重。
  6. 可中止：任意外部 `AbortController.abort()` 后所有定时器立即清理、分支未完成标 `cancelled`，尽快返回取消结果。
- 协作进行中，用户可切换页面 / 助手；任务由 store 层驱动并写入历史，返回时恢复显示。协作运行占用归属助手 `from` 的并发槽（沿用“每助手一个运行任务”的简化约束）；归属助手的会话、路由状态、历史图标与筛选均以 `from` 为准。

### 8.6 模拟资料库

- 16 条示例资料（`src/mocks/library.ts`），字段：

```ts
interface LibraryItem {
  id: string;                    // 'lit-01' | 'pest-01' | 'variety-01' | 'genome-01' 等
  domain: AgentId;
  typeLabel: string;             // 示例文献 / 植保资料 / 品种档案 / 基因组记录 等
  title: string;
  summary: string;
  source: string;                // 如 '西智蔗示例资料库'
  year: string;                  // 示例年份
  tags: string[];
  meta: { label: string; value: string }[];
  content: { heading: string; body: string; bullets?: string[] }[];
  isSample: true;
}
```

- 初始条目（标题可微调，命名必须带“示例”且不得使用真实 DOI / 真实区试数据）：
  - 文献：`lit-01` 甘蔗糖分积累的生理机制与关键生育期（示例文献）；`lit-02` 甘蔗黑穗病抗性鉴定与抗病种质筛选（示例文献）；`lit-03` 甘蔗耐旱性状评价与水分利用效率（示例文献）；`lit-04` 甘蔗基因组组装、注释与比较基因组研究（示例文献）。
  - 植保：`pest-01` 甘蔗黑穗病症状识别与田间调查要点（示例资料）；`pest-02` 甘蔗叶斑类病害症状鉴别（示例资料）；`pest-03` 甘蔗螟虫危害特征与监测方法（示例资料）；`pest-04` 甘蔗生育期病虫害风险监测清单（示例资料）。
  - 品种：`variety-01` 桂糖示例1号品种档案（示例品种）；`variety-02` 桂柳示例2号品种档案（示例品种）；`variety-03` 粤糖示例3号品种档案（示例品种）；`variety-04` 旱地甘蔗品种筛选与区域试验方法（示例资料）。
  - 基因组：`genome-01` 示例参考基因组 XZZ-Ssp v1 概览；`genome-02` 示例基因 SspDemo01G00042 注释记录；`genome-03` 示例基因 SspDemo03G01207 注释记录；`genome-04` 甘蔗序列分析模型与结果解读说明（示例资料）。
- 搜索：按诊断分类筛选；关键词对标题、摘要、标签、正文与要点做不区分大小写包含匹配（中文直接包含；空查询返回全部当前分类）；返回 Promise（未来可换远程搜索）。
- 引用：所有 `evidence[].libraryId` 必须指向存在的条目（测试断言）；结果组件中引用可点击到 `/library/:id`。

## 9. 状态管理与页面流程

### 9.1 Store 划分

- `authStore`：`status`（`loading` / `ready` / `unauthenticated`）、`user`、`session`；动作 `bootstrap`、`login`、`loginDemo`、`register`、`logout`、`updateProfile`。监听 `storage` 会话变化。
- `settingsStore`：`settings`（当前用户）、`savedSettings`；动作 `load`、`save`、`reset`；切换账户时重新加载。
- `workspaceStore`（每个登录用户的内存态 + sessionStorage 草稿）：
  - `activeAgent`（初始为 `default_agent`；通常只在已启用助手中切换 / 回退到默认或首个启用助手；例外：打开停用助手的历史任务时进入只读查看态，此时 `activeAgent` 可指向该停用助手）
  - `viewing: { taskId: string; readOnly: boolean } | null`（打开历史任务时设置；`readOnly=true` 表示归属助手已停用，输入区禁用并提示，见 6.6）
  - `capByAgent`、`drafts`、`inputs`（按助手保存，单助手与协作条件区共用）、`attachmentsByAgent`（含 `{name,size,type,previewUrl?}`）
  - `sessions: Record<AgentId, Message[]>`（`user` / `pending` / `notice` / `assistant`；协作任务消息与汇总以归属助手为键）
  - `routes: Record<AgentId, RouteState>`（含 `picked`、多步骤状态、阶段、协作分支快照）
  - `running: Map<AgentId, { requestId; controller }>`（非持久化，以归属助手为键）
  - 动作：`setActiveAgent`、`setCapability`、`setDraft`、`setInput`、`fillSampleConditions`、`addAttachments`、`removeAttachment`、`pickRoute`、`resetRoute`、`newSession`、`submit`、`cancel`、`openTask`、`clearViewing`、`handleStorageSessionChange`。
- `tasksStore`：`history: Task[]`（当前用户）；动作 `load`、`add`、`update`；每次变更写回 `TaskStore`；持久化失败设置保存状态。
- 页面组件只通过 store / hooks 交互，不直接调 localStorage。

### 9.2 任务生命周期

1. `submit` 校验（问题非空、未超长、未在同助手运行中）→ 生成 `request_id`、`Task`（`status: 'running'`），插入历史第 1 条并持久化。
2. 单助手：`sessions[targetAgent]` 追加用户消息与 pending 占位；调用 `AgentService.run`；成功写入结果并更新历史；异常 / 取消写入 notice 与任务状态。若目标助手不是当前助手（自动分流到其他助手），切换到目标助手并恢复显示（保留原演示逻辑）。
3. 多助手：以发起时当前助手为归属助手 `from`（`task.agent_id = from`），历史任务写入 `steps`、`branch_inputs`、`branch_attachments`；调用协作调度更新 steps 状态；结束时写结果；当前视图切到归属助手的协作汇总。协作进行中用户切换页面后返回，仍从归属助手的 `sessions/routes/running` 恢复进度。
4. `finally`：清理 running、写回任务、刷新侧栏任务计数；任务保存失败仅影响持久化状态，不阻断当前演示。
5. `cancel`：中止 controller；调度与 service 清理定时器；状态码按取消落盘。
6. `newSession`：退出只读查看态；中止当前助手（或归属助手）运行中任务（沿用原逻辑）、清空当前助手消息 / 草稿 / 输入 / 附件 / 路由，聚焦输入框；若当前助手已停用，则把 `activeAgent` 切到默认 / 首个启用助手。
7. `openTask`：运行中的任务提示稍后查看；否则恢复到归属助手的会话消息与结果、输入字段（单助手为 `inputs`，协作为 `branch_inputs` 合并视图）与路由，激活归属助手并跳转工作台滚动到结果。若归属助手已停用，仍允许打开但 `viewing.readOnly = true`，输入区禁用并提示，表单字段可只读展示；切换助手或点击“开启新的研究”后清除只读态。历史任务不重复入列。

### 9.3 加载与恢复顺序

应用启动：加载认证会话（`authStore.bootstrap`）→ 若已登录，加载账户偏好、设置与历史任务（执行 `clearRunningOnLoad`）→ 有草稿则恢复当前标签页草稿，`activeAgent = default_agent`（若受路由状态影响则按页面需要）。未登录不加载任何用户任务数据。

## 10. 可访问性、响应式与文案

- 语义化 HTML：`nav`、`main`、`aside`、`header`、`form`、`button`、`label` 与控件关联；图标按钮必须有 `aria-label`；错误信息用 `aria-live` / `aria-describedby`。
- 键盘：所有功能可键盘操作；弹窗焦点圈定、Esc 关闭、关闭后焦点返回触发按钮；抽屉同；不使用仅 hover 才能看到的信息。
- 焦点可见：`outline` 至少 2px 且与背景对比明显；选中态不只依赖颜色（加 `aria-pressed` / `aria-current` 或文字/图标）。
- 对比度：正文与背景 ≥ 4.5:1；不要用浅灰绿当正文色。
- 尊重 `prefers-reduced-motion`：关闭非必要过渡。
- 响应式断点：≥ 1200px 完整桌面；900–1199px 侧栏保留但内容收窄；< 900px 侧栏改抽屉；< 640px 单列，表格横向滚动，示例按钮与筛选标签可换行或横滑；390px 宽度无横向溢出。
- 文案：中文为主，保留现有术语；警示语明确：“流程演示”“演示数据”“未调用真实服务”“非科研结论”“示例资料”；不出现“ChatGPT 登录”“云端同步”等已删除能力。

## 11. 测试与验收

### 11.1 自动化测试

- 工具：Vitest + React Testing Library + `@testing-library/user-event` + jsdom（单元与组件）；Playwright（端到端，以 Chromium 为主）。
- 单元测试重点：
  - 认证：注册校验（昵称 / 邮箱 / 密码 / 重复邮箱 / 大小写归一）、登录失败与成功、演示账号、会话保持、退出清草稿不清账户数据、资料更新长度与必填、多账户数据隔离、损坏存储回退、存储不可用报错。
  - 意图分流：三条例子的助手数量正确（2 / 3 / 4）；单任务不误拆；否定与多子句拆分；停用助手过滤；手动改派与输入变化清除手动；能力细分规则。
  - 协作调度：阶段顺序、并发启动、各分支只收到自己的字段与附件、协作任务归属发起助手（会话/路由/历史筛选/并发占用）、全部成功汇总、部分失败 / 取消、全部失败、外部中止、`needs_input` 分支并入缺失字段汇总、跨领域提示组合；使用假定时器。
  - 助手服务：每个能力的输出满足类型与 `evidence.libraryId` 存在；缺失字段返回 `needs_input`；d2 真实计算长度 / GC%（含大小写、空白、非法字符拦截）；取消会清理定时器；输入回显。
  - 资料库：分类筛选、关键词匹配字段、空结果、16 条完整性。
  - 设置：启用 / 停用、至少保留一个、默认助手自动回退与保存校验。
  - 任务仓储：倒序、100 条上限、刷新时 running 收敛为 cancelled、账户隔离、损坏 JSON。
- 组件测试重点：
  - 登录 / 注册页面校验与跳转及 redirect 参数；路由守卫。
  - 工作台单助手提交流程、取消、附件上限 / 移除、专用字段、领域结果渲染关键文本；`Ctrl+Enter`。
  - 多助手示例标签动态数量、协作条件区按分支显示、只填空字段的“填入示例条件”、不填字段直接提交出现“还需补充”、协作进度到汇总、展开分支、复制兜底。
  - 资料库列表筛选与详情跳转；历史筛选与打开任务（含停用助手只读查看与提示）；设置保存与只读状态；账户资料保存；退出确认。
- E2E（构建后 `vite preview` 或静态服务，配置 base）：
  1. 演示账号一键登录 → 工作台可见。
  2. 四类助手各提交一条完整输入 → 对应领域结构出现（表格 / 候选诊断 / 风险 / 序列统计等）且含演示标识。
  3. 6.3 三助手示例 → 点“填入示例条件” → 提交 → 3 个分支完成 → 汇总与 3 个分支详情（含各自领域结构）可展开；另验证不填条件直接提交时非 A 分支显示“还需补充”。
  4. 取消运行中任务 → 状态“已取消”且历史出现对应记录。
  5. 资料库搜索 / 分类 / 详情 → 结果引用跳转详情。
  6. 注册新账户 → 任务为空 → 提交任务 → 退出 → 登录旧账户验证数据隔离与持久化。
  7. 智能体管理停用助手 → 侧栏与意图导图不再出现 / 不再调度；其历史任务仍可打开为只读查看，输入区禁用并提示；重新启用后恢复可提问。
  8. 深层链接（如 `/history`）直接访问可用（验证 404 回退）；刷新后仍保持登录态。
  9. 移动视口（390×844）冒烟：抽屉导航、单助手提交、无横向溢出。
  10. 网络监听：页面加载后无跨域 / 业务请求。
- 提交前验证命令：`npm run lint`、`npm run typecheck`、`npm run test`、`npm run build`、`npm run test:e2e`；以实际输出为准记录结果，不把跳过写成通过。

### 11.2 手动验收清单

- [ ] GitHub Pages 线上可直接打开并走通演示账号、注册、任务、资料库、设置、退出。
- [ ] 1440px 与 390px 截图检查：无 AI 装饰、无英文眉题、无星光图标、无大幅 Hero；布局不溢出、可读。
- [ ] 四处以上明确演示标注：登录页、结果卡片、资料库、账户中心；无水印式营销文案。
- [ ] 关闭 / 刷新 / 跨标签页退出 / 切换账户行为符合 9.3、8.2。
- [ ] 无控制台错误；键盘可完成登录与提交任务；模态框焦点正常。

## 12. 工程结构、依赖与部署

### 12.1 目录结构（建议，具体文件由实现者细化）

```text
GXU-SmartCane-Web/
  .github/workflows/ci.yml, deploy.yml
  docs/superpowers/specs/2026-12-26-gxu-smartcane-web-design.md
  public/404.html, favicon.svg
  src/
    main.tsx, App.tsx, router.tsx
    styles/            # 全局样式 / 设计令牌
    pages/             # Login, Register, Workspace, Library, LibraryDetail, History, Settings, Account, NotFound
    components/        # layout, ui, results（四类领域结果组件）, workspace, library
    domain/            # types.ts, agents.ts, intent.ts, team.ts, validation.ts, formatting.ts
    services/          # contracts.ts, local/*（auth, tasks, settings, agent, library, storage）
    mocks/             # library.ts, literature.ts, pest.ts, variety.ts, genome.ts, demoAccount.ts
    stores/            # authStore.ts, settingsStore.ts, workspaceStore.ts, tasksStore.ts
    tests/             # 与源码同目录或集中
  e2e/
  tests/
  index.html, package.json, vite.config.ts, tsconfig.json, eslint.config.js, playwright.config.ts
  README.md
```

### 12.2 依赖与脚本

- 运行时：`react`、`react-dom`、`react-router-dom`、`zustand`、`zod`、`lucide-react`。
- 开发：`vite`、`@vitejs/plugin-react`、`typescript`、`tailwindcss`、`@tailwindcss/vite`、`vitest`、`jsdom`、`@testing-library/react`、`@testing-library/jest-dom`、`@testing-library/user-event`、`eslint`、`typescript-eslint`、`eslint-plugin-react-hooks`、`eslint-plugin-react-refresh`、`@playwright/test`。
- 依赖版本以创建工程时最新稳定且相互兼容为准；不需要 shadcn 组件整包或图表库。
- 脚本：`dev`、`build`（`tsc -b && vite build`）、`preview`、`lint`、`typecheck`、`test`、`test:watch`、`test:e2e`、`format`（可选）。
- Vite：根据环境设置 `base`（GitHub Actions 构建时 `/GXU-SmartCane-Web/`，本地 `/`）；构建产物 `dist/`；构建后把 `index.html` 复制为 `404.html`（或由 `public/404.html` 脚本完成，二者择一保证可行）。
- README：项目介绍、演示边界、本地启动、测试命令、目录结构、模拟服务 / 后端替换说明、GitHub Pages 地址。

### 12.3 CI 与 GitHub Pages

- `ci.yml`：push / pull_request 时安装依赖、`lint`、`typecheck`、`test`、`build`（可选跑 Playwright）。
- `deploy.yml`：推送到 `main` 时构建并部署到 GitHub Pages（`actions/configure-pages`、`actions/upload-pages-artifact`、`actions/deploy-pages`，`permissions: pages: write, id-token: write`，环境 `github-pages`）。
- 仓库 Pages 构建类型设置为 GitHub Actions；`main` 首次推送后确认 Pages 可访问并验证子路径资源与 404 回退。
- 不提交 `node_modules`、`dist`、Playwright 报告 / 截图产物、本地环境文件。

## 13. 范围之外（明确不做）

- 任何真实后端 / API / 模型 / 数据库接入与线上配置。
- 真实认证安全（邮箱验证、找回密码、会话令牌、权限）；当前仅为浏览器本地演示认证。
- 任务搜索、删除 / 清空、导出、收藏、多轮对话增强。
- 真实附件上传、解析、OCR、图像分析、序列模型计算（仅 d2 的碱基统计是前端真实计算，其余为示例）。
- 多语言、深色模式、PWA、管理员 / 团队协作。
- 修改演示包 `GXU-SmartCane-V0.4-Demo` 内的任何文件。

## 14. 留给实现者决定的事项

- 依赖的具体版本、文件/组件拆分粒度、函数命名与内部实现细节。
- 示例资料与演示结果的具体中文措辞（需满足 6.4、8.4、8.6 的命名与免责声明要求）。
- 过渡时长、间距与视觉细节的微调（需满足 6.1、10）。
- 非阻塞增强的实现方式（例如表格横向滚动、Toast 动画、复制降级等），不得改变本设计确定的行为。
- 测试用例组织形式与测试工具细节。
