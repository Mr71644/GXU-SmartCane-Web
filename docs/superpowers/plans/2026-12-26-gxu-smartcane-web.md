# 西智蔗纯前端 Web 应用 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 `GXU-SmartCane-Web` 中交付一个可独立运行并自动部署到 GitHub Pages 的纯前端「西智蔗」科研工作台：本地演示账户、四类专业助手的分领域结构化演示结果、多助手协作、模拟资料库、任务记录与智能体偏好全部可用，服务层可在未来无痛替换为真实后端。

**Architecture:** 新建 Vite + React + TypeScript 单页应用，按 `pages / components / domain / services / mocks / stores` 分层。页面只依赖 `services/contracts.ts` 的接口；本地实现使用 `localStorage`、`sessionStorage` 和确定性模拟生成器。路由使用 React Router，状态使用 Zustand，持久化数据用 Zod 校验。

**Tech Stack:** React、TypeScript、Vite、React Router、Zustand、Zod、lucide-react、Tailwind CSS v4、Vitest + React Testing Library + user-event、Playwright、ESLint；GitHub Actions 构建并部署 GitHub Pages。

**Spec:** `docs/superpowers/specs/2026-12-26-gxu-smartcane-web-design.md`（每个任务开始前先读该文档相关章节；两者冲突时以设计文档为准并停下来说明）

## Global Constraints

- 纯前端：运行时除静态资源外不发出任何业务 / 跨域网络请求；所有业务数据走本地模拟服务层。
- 单一研究者角色；演示账号固定 `demo@xizhizhe.cn` / `xizhizhe-demo`（昵称“演示用户”），预置 2 条已完成示例任务；新注册账户任务为空。密码仅做本地 PBKDF2-SHA256（默认 120000 次迭代 + 随机盐），不是真实安全认证。
- 所有模拟内容必须明确标注“流程演示 / 示例数据 / 示例资料 / 非科研结论”；示例命名固定用“桂糖示例1号 / 桂柳示例2号 / 粤糖示例3号 / XZZ-Ssp v1（示例） / SspDemo… / 示例文献”；不使用真实 DOI、真实品种区试数值或真实基因记录冒充查询结果。
- 保留现有产品术语：专业智能体、意图分析、流程演示、开启新的研究、智能体管理、账户中心、资料与知识、任务记录等；界面**不渲染**英文装饰眉题、星光图标、渐变、发光、大幅 Hero、版本徽标。
- 视觉令牌：`forest #193e30`、`forest-deep #122f25`、`green #3e6b50`、`green-soft #edf3e9`、`canvas #f4f5f1`、`surface #ffffff`、`ink #253b30`、`muted #6f7c73`、`line #dfe5dc`、`gold #b4a17a`、`danger #a4453a`、`warn #9a7744`；助手色 A `#3e6b50`、B `#9a7744`、C `#6c7e46`、D `#547e88`。不引入 UI 组件库整包或图表库。
- 现有行为必须保留：意图导图与手动改派、每助手最多 1 个运行任务、附件最多 5 个（仅元信息 + 本地图片预览）、`Ctrl/⌘ + Enter` 提交、协作示例标签按实际拆解数量动态计算、复制结果及失败降级、任务记录最多 100 条、停用助手不出现在侧栏与意图分流中。
- 已确认的新规则：多助手协作时展开各分支条件并可“填入示例条件”（只填空字段）；各分支只用本分支字段与附件；协作任务归属发起助手 `from`；停用助手的历史任务可只读打开、不可继续提问。
- 不新增：任务搜索 / 删除 / 清空、结果导出、多轮追问增强、收藏、管理员后台、找回密码、深色模式、多语言。
- 数值与上限：`display_name ≤ 40`、`organization ≤ 120`、`research_direction ≤ 160`、密码 ≥ 8、`query ≤ 12000`、序列 ≤ 20000（仅 `A/T/G/C/N`，忽略空白与大小写，`U → T`）、附件 ≤ 5、任务 ≤ 100；助手版本只读展示 `0.2`；工程版本 `0.5.0`。
- 工程从零建立在新仓库根目录（`GXU-SmartCane-Web/`）。Node ≥ 22.13；包管理器 npm；不修改 `../GXU-SmartCane/` 演示包。
- GitHub Pages 项目地址：`https://mr71644.github.io/GXU-SmartCane-Web/`，构建 base 为 `/GXU-SmartCane-Web/`（仅 `GITHUB_ACTIONS` 环境），SPA 深层链接依赖 `404.html` 回退。
- 每个任务按 TDD 执行：先写失败测试 → 确认失败 → 最小实现 → 相关测试与全量回归通过 → 提交。提交信息使用常规前缀（`feat:` / `test:` / `chore:` / `docs:`），不把跳过或失败写成通过。

## Review Focus

以下五类输入 / 故障最容易被忽略但会直接伤害用户，各自测试已放入对应任务：

1. **损坏或被旧格式污染的本地数据**（`localStorage` / `sessionStorage` 中非法 JSON、缺字段、错枚举）：启动和恢复草稿时不得白屏或抛出未捕获异常，应回退安全默认值或跳过坏条目，保留其余有效数据。测试在 Task 10（账户）、Task 11（任务仓储）、Task 13（任务加载）、Task 14（草稿加载）。
2. **本地存储写入失败（配额满 / 被禁用）**：任务仍保留在当前内存和界面中，顶部状态变为“保存失败”，登录 / 注册 / 资料保存明确报错且不清空用户填写内容。测试在 Task 10、Task 13、Task 18、Task 25。
3. **另一标签页退出或切换账户时本页仍在运行任务**：立即中止运行、清空本页私有状态与草稿、丢弃迟到结果并跳转登录，不向旧账户写入。测试在 Task 14（`abortAll`/`reset`）、Task 15/16（迟到结果防护）、Task 25（`syncFromExternalSession` + storage 监听）。
4. **打开归属助手已停用的历史任务（单助手与协作）**：结果完整可见、自动进入只读查看态、输入/提交不可用、不自动跳回启用助手；点击“开启新的研究”/“新建会话”后回到启用的默认助手。测试在 Task 14、Task 23、Task 27。
5. **运行中取消、重复提交、新建会话或退出后的竞态**：每助手只产生一条任务；取消 / 新建会话后计时器清理，迟到的 Promise 结果不得复活消息或覆盖已取消状态；多标签页并发添加任务不互相覆盖。测试在 Task 9、Task 13、Task 15、Task 16、Task 27。

---

### Task 1: 工程脚手架、测试与构建基线

**Files:**
- Create: `package.json`, `package-lock.json`, `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `vite.config.ts`, `eslint.config.js`, `index.html`, `.gitignore`, `src/vite-env.d.ts`, `src/main.tsx`, `src/App.tsx`, `src/styles/index.css`, `src/test/setup.ts`, `src/App.test.tsx`

**Interfaces:**
- Produces: 可运行的 Vite + React + TypeScript 工程；导入别名 `@/` → `src/`；脚本 `dev`、`build`（`tsc -b && vite build`）、`preview`、`lint`、`typecheck`（`tsc -b`）、`test`（`vitest run`）、`test:watch`、`test:e2e`；Tailwind v4 设计令牌（`bg-forest`、`bg-forest-deep`、`bg-green`、`bg-green-soft`、`bg-canvas`、`bg-surface`、`text-ink`、`text-muted`、`border-line`、`text-danger`、`text-warn` 等，Tailwind 4 的 `@theme` 自动生成）；Vitest jsdom 环境与测试 setup。

- [ ] **Step 1: 创建工程配置文件并安装依赖**

  写入 `package.json`（`version: "0.5.0"`、`type: "module"`、`engines.node: ">=22.13.0"`、上述脚本）与各配置文件：
  - `vite.config.ts`：`base: process.env.GITHUB_ACTIONS ? '/GXU-SmartCane-Web/' : '/'`；`plugins: [react(), tailwindcss()]`；`resolve.alias['@'] = fileURLToPath(new URL('./src', import.meta.url))`；`test: { environment: 'jsdom', setupFiles: './src/test/setup.ts', globals: true, css: true, exclude: ['e2e/**', 'node_modules/**', 'dist/**'] }`。
  - `tsconfig.app.json`：`target ES2022`、`lib ["ES2022","DOM","DOM.Iterable"]`、`moduleResolution "bundler"`、`jsx "react-jsx"`、`strict true`、`noEmit true`、`types ["vitest/globals","@testing-library/jest-dom"]`、`paths { "@/*": ["./src/*"] }`。`tsconfig.json` 引用 app/node 两个项目。
  - `src/test/setup.ts`：导入 `@testing-library/jest-dom/vitest`；若 `globalThis.crypto.subtle` 不存在，用 `node:crypto` 的 `webcrypto` 定义；为 `URL.createObjectURL` / `URL.revokeObjectURL` 提供 `blob:test-*` 桩（仅缺失时）。
  - `src/styles/index.css`：`@import "tailwindcss";` + `@theme` 写入 Global Constraints 的颜色与字体栈 `--font-sans: "Noto Sans SC","Source Han Sans SC","PingFang SC","Microsoft YaHei",system-ui,sans-serif`；`@layer base` 设置 canvas 背景、ink 文字、`:focus-visible` 2px 绿色轮廓、`@media (prefers-reduced-motion: reduce)` 关闭过渡。
  - `eslint.config.js`：Vite React TS 平面配置（`@eslint/js`、`globals`、`typescript-eslint`、`eslint-plugin-react-hooks`、`eslint-plugin-react-refresh`），忽略 `dist`、`playwright-report`、`test-results`、`node_modules`。
  - `.gitignore`：`node_modules`、`dist`、`playwright-report`、`test-results`、`*.local`、`.DS_Store`、`coverage`、`*.tsbuildinfo`。

  安装命令：`npm install react react-dom react-router-dom zustand zod lucide-react`，再 `npm install -D vite @vitejs/plugin-react typescript @types/react @types/react-dom @types/node tailwindcss @tailwindcss/vite vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event eslint @eslint/js typescript-eslint eslint-plugin-react-hooks eslint-plugin-react-refresh globals @playwright/test`。

- [ ] **Step 2: 写失败冒烟测试**

  `src/App.test.tsx`：

  ```tsx
  import { render, screen } from '@testing-library/react';
  import App from '@/App';
  test('renders product name', () => {
    render(<App />);
    expect(screen.getByRole('heading', { name: '西智蔗' })).toBeInTheDocument();
  });
  ```

- [ ] **Step 3: 运行测试确认失败**

  Run: `npm test`。Expected: FAIL（`src/App.tsx` 不存在或没有标题）。

- [ ] **Step 4: 写最小实现并让基线全部通过**

  `src/App.tsx` 渲染 `<h1>西智蔗</h1>`；`src/main.tsx` 创建根节点并导入 `@/styles/index.css`。运行 `npm test`、`npm run typecheck`、`npm run lint`、`npm run build`，全部通过。

- [ ] **Step 5: 提交**

  ```bash
  git add -A && git commit -m "chore: scaffold Vite React TypeScript project"
  ```

---

### Task 2: 领域模型、助手定义、校验与持久化 schema

**Files:**
- Create: `src/domain/types.ts`, `src/domain/agents.ts`, `src/domain/validation.ts`, `src/domain/schemas.ts`, `src/domain/agents.test.ts`, `src/domain/validation.test.ts`, `src/domain/schemas.test.ts`

**Interfaces:**
- Produces（`types.ts`，字段与设计文档 7.1–7.5 一致）：
  - `AgentId = 'A'|'B'|'C'|'D'`；`CapabilityId = 'a1'|...|'d2'`；`AgentIcon = 'book'|'pest'|'sprout'|'dna'`；`AgentCapability`、`AgentDefinition`。
  - `UserProfile`、`LocalAccountRecord`、`AuthSession`、`RegisterInput = { displayName: string; email: string; password: string }`、`ProfilePatch = Pick<UserProfile,'display_name'|'organization'|'research_direction'>`、`AgentSettings = { default_agent: AgentId; enabled_agents: AgentId[] }`。
  - `InputValues = Record<string,string>`、`TaskAttachment = { name: string; size: number; type: string }`、`WorkspaceAttachment = TaskAttachment & { previewUrl?: string }`、`ImagePreview = { name: string; previewUrl: string }`。
  - 结果类型：`EvidenceRef`、`ResultSection`、`NeedsInputData`、`LiteratureHit`、`LiteratureSearchData`、`LiteratureReadingData`、`LiteratureCompareData`、`LiteratureReviewData`、`RiskAssessment`、`FieldSummary`、`PestDiagnosisData`、`PestRiskData`、`VarietyProfileData`、`VarietyCompareData`、`VarietyRecommendData`、`GeneRecordData`、`SequenceAnalysisData`、`TeamBranchResult`、`TeamSummaryData`、`AgentResultData`（以上所有 `*Data` 的判别联合，按 `type` 字段区分）、`AgentResult`。
  - 任务类型：`TaskStatus`、`TeamStepStatus`、`TeamStep`、`TeamPhase = 'planning'|'working'|'merging'|'done'`、`Task`、`AgentRunRequest = { request_id; agent_id; capability_id; query; inputs: InputValues; attachments: TaskAttachment[]; file_ids: string[] }`、`StoredDraft = { agent: AgentId; capByAgent: Partial<Record<AgentId,CapabilityId>>; drafts: Partial<Record<AgentId,string>>; inputs: Partial<Record<AgentId,InputValues>> }`、`LibraryItem`、`LibraryFilter = { domain?: AgentId|'all'; query?: string }`。说明：`AgentRunRequest.attachments` 仅传附件元信息；未来 HTTP 适配器再把它映射为请求里的 `inputs.attachment_names` 与上传后的 `file_ids`。
- Produces（`agents.ts`）：`AGENTS: AgentDefinition[]`、`ALL_AGENT_IDS: AgentId[]`、`getAgent(id): AgentDefinition`、`getCapability(agentId, capId): AgentCapability | undefined`、`DEFAULT_AGENT_SETTINGS: AgentSettings = { default_agent: 'A', enabled_agents: ['A','B','C','D'] }`。
- Produces（`validation.ts`）：`LIMITS`（Global Constraints 的数值上限）、`normalizeEmail(email): string`、`validateEmail(email): string | null`、`validateRegistration(input: RegisterInput): Partial<Record<'displayName'|'email'|'password', string>>`、`validateProfileInput(input: ProfilePatch): Partial<Record<keyof ProfilePatch, string>>`、`normalizeSequence(raw: string): { sequence: string; invalidChars: string[] }`。
- Produces（`schemas.ts`）：`authSessionSchema`、`agentSettingsSchema`、`localAccountRecordSchema`、`taskAttachmentSchema`、`taskSchema`、`libraryItemSchema`、`storedDraftSchema`（Zod；`agentSettingsSchema` 校验启用列表非空、不重复且包含默认助手；`taskSchema` 校验核心字段与枚举，损坏的 `result` 视为无效）。

- [ ] **Step 1: 写失败测试**

  - `agents.test.ts`：`AGENTS.map(a=>a.id)` 为 `['A','B','C','D']`；名称为 文献查询分析 / 病虫害识别预警 / 品种查询与推荐 / 基因组查询分析；能力标签为 a1 文献检索、a2 文献精读、a3 对比分析、a4 研究综述、b1 图片识别、b2 症状研判、b3 风险预警、c1 品种查询、c2 品种对比、c3 适种推荐、d1 基因查询、d2 序列分析；每个助手 `prompts` 长度为 4、`endpoint` 形如 `/api/agents/a/run`、`version === '0.2'`、**没有 `eyebrow` 字段**。定义数据从 `../GXU-SmartCane/source/public/adapters.js` 的 `AGENT_DEFAULTS` 抄录（省略 `eyebrow`），颜色必须等于 Global Constraints 的助手色。
  - `validation.test.ts`：
    ```ts
    expect(normalizeEmail('  Demo@XizhiZhe.CN ')).toBe('demo@xizhizhe.cn');
    expect(Object.keys(validateRegistration({ displayName: '', email: 'bad', password: '1234567' })))
      .toEqual(expect.arrayContaining(['displayName', 'email', 'password']));
    expect(validateRegistration({ displayName: '张三', email: 'a@b.cn', password: '12345678' })).toEqual({});
    expect(validateProfileInput({ display_name: 'x'.repeat(41), organization: '', research_direction: '' }).display_name).toBeTruthy();
    expect(normalizeSequence(' atgc u\nN ')).toEqual({ sequence: 'ATGCTN', invalidChars: [] });
    expect(normalizeSequence('ATGXZ').invalidChars).toEqual(['X', 'Z']);
    ```
  - `schemas.test.ts`：合法 Task / 设置 / 会话通过；`status: 'done'`、启用列表为空、默认助手不在启用列表、草稿缺 `agent` 均失败。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/domain`。Expected: FAIL（模块不存在）。

- [ ] **Step 3: 实现类型、助手定义、校验与 schema**

  全部用 `export` 暴露上述名字；校验错误信息用简洁中文（如“请输入昵称”“邮箱格式不正确”“密码至少 8 位”“昵称不能超过 40 个字符”）。`normalizeSequence` 去空白、转大写、`U→T`，返回去重后按出现顺序排列的 `invalidChars`。

- [ ] **Step 4: 运行测试与类型检查**

  Run: `npx vitest run src/domain` 与 `npm run typecheck`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/domain && git commit -m "feat: add domain types, agent definitions and validation"
  ```

---

### Task 3: 意图分流与路由判定

**Files:**
- Create: `src/domain/intent.ts`, `src/domain/routing.ts`, `src/domain/intent.test.ts`, `src/domain/routing.test.ts`

**Interfaces:**
- Produces（`intent.ts`）：
  - `IntentResult = { ids: AgentId[]; caps: Record<AgentId, CapabilityId>; hit: Partial<Record<AgentId, string[]>> }`
  - `IntentStep = { id: AgentId; cap: CapabilityId; text: string; status: 'queued' }`
  - `DecomposeResult = IntentResult & { steps: IntentStep[] }`
  - `classify(query: string): IntentResult`
  - `decompose(query: string, enabledAgents?: readonly AgentId[]): DecomposeResult`（默认全部启用；`ids` 与 `steps` 只保留启用助手）
- Produces（`routing.ts`）：
  - `ManualPick = { q: string; id: AgentId; source: AgentId; cap: CapabilityId }`
  - `SinglePlan = { id: AgentId; cap: CapabilityId; manual: boolean; reason: string[] }`
  - `RoutePlan = { q: string; ids: AgentId[]; caps: Record<AgentId,CapabilityId>; hit: Partial<Record<AgentId,string[]>>; steps: IntentStep[]; single: SinglePlan | null }`
  - `planRoute(input: { query: string; activeAgent: AgentId; activeCap: CapabilityId; picked: ManualPick | null; enabledAgents: readonly AgentId[] }): RoutePlan`

- [ ] **Step 1: 写失败测试**

  `intent.test.ts` 核心断言（规则从演示包 `../GXU-SmartCane/source/public/intent.js` 迁移并修正过滤）：

  ```ts
  const ex1 = '检索甘蔗黑穗病文献，并推荐抗病品种';
  const ex2 = '识别甘蔗叶片病斑，检索相关文献，并推荐抗病品种';
  const ex3 = '检索甘蔗黑穗病文献，评估田间发病风险，推荐抗病品种，并查询相关基因注释';
  expect(decompose(ex1, ALL_AGENT_IDS).steps.map(s => [s.id, s.cap])).toEqual([['A', 'a1'], ['C', 'c3']]);
  expect(decompose(ex2, ALL_AGENT_IDS).steps.map(s => [s.id, s.cap])).toEqual([['B', 'b2'], ['A', 'a1'], ['C', 'c3']]);
  expect(decompose(ex3, ALL_AGENT_IDS).steps.map(s => [s.id, s.cap])).toEqual([['A', 'a1'], ['B', 'b3'], ['C', 'c3'], ['D', 'd1']]);
  expect(decompose('检索甘蔗黑穗病文献', ALL_AGENT_IDS).ids).toEqual(['A']);
  expect(decompose('检索甘蔗黑穗病文献，不要推荐品种', ALL_AGENT_IDS).ids).toEqual(['A']);
  expect(decompose(ex1, ['A']).ids).toEqual(['A']);
  expect(decompose(ex1, ['B']).ids).toEqual([]);
  expect(decompose(ex1, ['B']).steps).toEqual([]);
  expect(classify('帮我写一首诗').ids).toEqual([]);
  ```

  `routing.test.ts`：空查询无方向；单方向自动识别（`manual:false`、`reason` 为命中词）；`ex1` 返回 `ids:['A','C']` 且 `single:null`；合法 `picked` 时 `ids` 只有被选手助手、`single.manual === true`、`cap` 使用手工值；`picked.q !== query` 或 `picked.source !== activeAgent` 时忽略手动选择；禁用的 `picked.id` 被忽略；无命中返回 `ids:[]`、`single:null`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/domain/intent.test.ts src/domain/routing.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现 `classify` / `decompose` / `planRoute`**

  规则、能力细分正则、分句切分、否定句跳过、按助手聚合步骤沿用演示包逻辑；在返回前按 `enabledAgents` 过滤 `ids`、`steps`。`planRoute`：先做分句拆解；有合法手动选择时只返回该助手（`steps: []`，`caps[id] = picked.cap`，`reason = hit[id] ?? []`）；否则 1 个方向时为自动单助手（`steps: []`）；多个方向时 `single: null`、`steps` 为拆解步骤；默认能力由 `classify` 给出。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/domain/intent.test.ts src/domain/routing.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/domain && git commit -m "feat: add intent classification and route planning"
  ```

---

### Task 4: 服务契约、错误类型、模拟资料库与 LibraryService

**Files:**
- Create: `src/services/errors.ts`, `src/services/contracts.ts`, `src/domain/librarySearch.ts`, `src/mocks/library.ts`, `src/services/local/libraryService.ts`, `src/domain/librarySearch.test.ts`, `src/mocks/library.test.ts`

**Interfaces:**
- Produces（`errors.ts`）：`ServiceErrorCode = 'INVALID_CREDENTIALS'|'EMAIL_TAKEN'|'VALIDATION_ERROR'|'STORAGE_UNAVAILABLE'|'NOT_AUTHENTICATED'`；`class ServiceError extends Error { constructor(public code: ServiceErrorCode, message: string) }`。
- Produces（`contracts.ts`）：
  ```ts
  interface AuthService {
    ensureDemoAccount(): Promise<UserProfile>;
    getSession(): AuthSession | null;
    getUser(userId: string): UserProfile | null;
    login(input: { email: string; password: string }): Promise<UserProfile>;
    loginDemo(): Promise<UserProfile>;
    register(input: RegisterInput): Promise<UserProfile>;
    logout(userId?: string): void;
    updateProfile(patch: ProfilePatch): Promise<UserProfile>;
  }
  interface SettingsService { load(userId: string): AgentSettings; save(userId: string, settings: AgentSettings): Promise<AgentSettings>; }
  interface TaskRepository { load(userId: string): Task[]; save(userId: string, tasks: Task[]): void; }
  interface RunAgentOptions { signal?: AbortSignal; delayMs?: number; }
  interface AgentService { run(request: AgentRunRequest, config: AgentDefinition, options?: RunAgentOptions): Promise<AgentResult>; }
  interface LibraryService { list(filter?: LibraryFilter): Promise<LibraryItem[]>; get(id: string): Promise<LibraryItem | null>; }
  ```
- Produces：`filterLibraryItems(items, filter?): LibraryItem[]`（大小写不敏感包含匹配标题 / 摘要 / 标签 / 正文标题与正文 / 要点；按 `domain` 过滤）；`LIBRARY_ITEMS: LibraryItem[]`（16 条）；`createLocalLibraryService(items = LIBRARY_ITEMS): LibraryService`。

- [ ] **Step 1: 写失败测试**

  `mocks/library.test.ts`：长度 16；每个域恰好 4 条；ID 集合等于设计文档 8.6 的 16 个（`lit-01..04`、`pest-01..04`、`variety-01..03`、`variety-04`、`genome-01..04`）；每条 `isSample === true` 且 `title` 含“示例”；每条有 `summary/source/year/tags/meta/content`。

  `domain/librarySearch.test.ts`（构造或使用真实条目）：
  ```ts
  expect(filterLibraryItems(LIBRARY_ITEMS)).toHaveLength(16);
  expect(filterLibraryItems(LIBRARY_ITEMS, { domain: 'A' })).toHaveLength(4);
  expect(filterLibraryItems(LIBRARY_ITEMS, { domain: 'A', query: '黑穗病' }).map(i => i.id)).toEqual(['lit-02']);
  expect(filterLibraryItems(LIBRARY_ITEMS, { query: '黑穗病' }).map(i => i.id)).toEqual(expect.arrayContaining(['lit-02', 'pest-01']));
  expect(filterLibraryItems(LIBRARY_ITEMS, { query: 'sspdemo01g00042' }).map(i => i.id)).toContain('genome-02');
  expect(filterLibraryItems(LIBRARY_ITEMS, { query: '不存在的关键词xyz' })).toEqual([]);
  ```
  另测 `createLocalLibraryService().list()` / `.get('lit-02')` 返回 Promise 且 `.get('missing') === null`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/domain/librarySearch.test.ts src/mocks/library.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现契约、16 条示例资料、检索函数与本地服务**

  16 条资料的 id / domain / typeLabel / 标题使用设计文档 8.6 列表（可微调正文，但必须保留“示例”命名、`isSample: true`，且 `lit-02` 与 `pest-01` 正文都必须包含“黑穗病”，`genome-02` 正文包含 `SspDemo01G00042`）。`createLocalLibraryService` 的 `list` 返回过滤后的数组副本，`get` 未命中返回 `null`。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/domain/librarySearch.test.ts src/mocks/library.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src && git commit -m "feat: add service contracts and mock library"
  ```

---

### Task 5: 模拟结果生成 — 文献（A）与病虫害（B）

**Files:**
- Create: `src/mocks/agentResults/shared.ts`, `src/mocks/agentResults/literature.ts`, `src/mocks/agentResults/pest.ts`, `src/mocks/agentResults/literature.test.ts`, `src/mocks/agentResults/pest.test.ts`

**Interfaces:**
- Produces（`shared.ts`）：`getInput(request, key): string`（trim 后的字符串）；`imageAttachments(request): TaskAttachment[]`（`type` 以 `image/` 开头）；`buildResult(request, definition, part: { title; summary; sections: ResultSection[]; evidence?: EvidenceRef[]; data: AgentResultData }): AgentResult`（填充 `request_id/agent_id/capability_id/agent_version`，`status:'completed'`、`mode:'demo'`、`generated_at: new Date().toISOString()`、`needs_input: data.type === 'needs_input'`）；`buildNeedsInputResult(request, definition, missing: {field:string;label:string}[], hint: string): AgentResult`（`title:'请补充任务信息'`，`summary` 为“建议补充：标签列表。”，`evidence: []`）。
- Produces（`literature.ts`）：`buildLiteratureResult(request, definition): AgentResult`（按 `request.capability_id` 返回 a1–a4 对应类型）。
- Produces（`pest.ts`）：`buildPestResult(request, definition): AgentResult`（b1/b2 返回 `pest_diagnosis`，b3 返回 `pest_risk`）。

- [ ] **Step 1: 写失败测试**

  测试用辅助函数构造请求：`req(agent, cap, query, inputs = {}, attachments = [])`。核心断言：

  ```ts
  // literature.test.ts
  const a1 = buildLiteratureResult(req('A', 'a1', '检索甘蔗黑穗病文献'), getAgent('A'));
  expect(a1).toMatchObject({ agent_id: 'A', capability_id: 'a1', mode: 'demo', status: 'completed' });
  expect(a1.data.type).toBe('literature_search');
  if (a1.data.type === 'literature_search') {
    expect(a1.data.items[0].libraryId).toBe('lit-02');
    expect(a1.data.searchPath.length).toBeGreaterThan(0);
  }
  expect(a1.evidence.map(e => e.libraryId)).toContain('lit-02');
  expect(a1.sections.length).toBeGreaterThanOrEqual(2);
  // a2 查询含“糖分” → literature_reading，paper.libraryId === 'lit-01'，findings/takeaways 非空
  // a3 查询含“比较…黑穗病” → literature_compare，papers.length === 2，每个 dimension.values.length === 2
  // a4 查询含“基因组…进展” → literature_review，themes.length >= 2，references 非空
  // 所有 evidence[].libraryId 都存在于 LIBRARY_ITEMS
  ```

  ```ts
  // pest.test.ts
  const empty = buildPestResult(req('B', 'b1', ''), getAgent('B'));
  expect(empty.data.type).toBe('needs_input');
  if (empty.data.type === 'needs_input') expect(empty.data.missing.map(m => m.label)).toEqual(expect.arrayContaining(['所在地区', '生育阶段', '田间照片', '症状或观察描述']));
  const b1 = buildPestResult(req('B', 'b1', '识别叶片病斑', { location: '广西崇左', stage: '伸长期' }, [{ name: 'leaf.jpg', size: 1200, type: 'image/jpeg' }]), getAgent('B'));
  expect(b1.data).toMatchObject({ type: 'pest_diagnosis', basis: 'image' });
  // 非图片附件（application/pdf）仍缺“田间照片”
  const b2 = buildPestResult(req('B', 'b2', '叶片出现黑色鞭状物', { location: '广西崇左', stage: '苗期' }), getAgent('B'));
  if (b2.data.type === 'pest_diagnosis') {
    expect(b2.data.candidates[0].name).toContain('黑穗病');
    expect(b2.data.candidates.every(c => c.confidence >= 0 && c.confidence <= 100)).toBe(true);
    expect(['低', '中', '高']).toContain(b2.data.risk.level);
  }
  expect(b3.data.type).toBe('pest_risk'); // 查询“评估田间发病风险”，填地区/阶段
  // pest_risk 的 factors 至少 2 项且 impact ∈ ['有利','不利','中性']；fieldSummary 回显输入地区与阶段
  ```

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/mocks/agentResults/literature.test.ts src/mocks/agentResults/pest.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现共享工具与 A / B 构建器**

  规则按设计文档 6.4、8.4、7.5：
  - 文献关键词映射：`黑穗|抗病 → lit-02`、`糖分|成熟|积累 → lit-01`、`干旱|耐旱|水分 → lit-03`、`基因组|组装|注释|比较基因组 → lit-04`，未命中默认取 `lit-01` 与 `lit-02`；`LiteratureHit` 从 `LIBRARY_ITEMS` 生成（`source` 用条目来源，`kind` 用 `typeLabel`，`snippet` 用摘要或正文节选，`relevance` 取 `高/中/相关`）。
  - 病虫害缺失顺序：`location`（所在地区）→ `stage`（生育阶段）→ `attachments`（田间照片，仅 b1 且无图片附件）→ `query`（症状或观察描述）。`needs_input` 的 `hint` 写明仅演示、未执行真实识别或预警。
  - 候选诊断：含“黑穗 / 黑粉 / 鞭状”优先“甘蔗黑穗病（示例）”；含“斑 / 黄化 / 条纹 / 叶斑”优先“甘蔗叶斑类病害（示例）”；含“枯心 / 蛀孔 / 螟 / 虫”优先“甘蔗螟虫危害（示例）”；其他用通用示例候选。固定返回 3 个候选，分值 0–100 递减。
  - 风险规则（确定性）：阶段为苗期 / 分蘖期 / 宿根萌发期 → 高（如 72 分）；伸长期 → 中（如 54 分）；其他 → 低（如 28 分）。`period` 用“未来 7 天（示例评估时段）”，`basis` 至少 1 条示例依据。b3 的 `factors` 至少 3 项并含“天气与监测数据（尚未接入，示例值）”。
  - `fieldSummary` 总是回显地区、生育阶段和附件数量说明；`evidence` 引用一个匹配的植保示例资料（如 `pest-01`），`sections` 含可直接复制的中文要点，所有结果页脚由 UI 统一标注演示。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/mocks/agentResults/literature.test.ts src/mocks/agentResults/pest.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/mocks/agentResults && git commit -m "feat: add literature and pest mock result builders"
  ```

---

### Task 6: 模拟结果生成 — 品种（C）、基因组（D）与总入口

**Files:**
- Create: `src/mocks/agentResults/variety.ts`, `src/mocks/agentResults/genome.ts`, `src/mocks/agentResults/index.ts`, `src/mocks/agentResults/variety.test.ts`, `src/mocks/agentResults/genome.test.ts`, `src/mocks/agentResults/index.test.ts`

**Interfaces:**
- Produces：`buildVarietyResult(request, definition): AgentResult`、`buildGenomeResult(request, definition): AgentResult`、`buildMockAgentResult(request, definition): AgentResult`（校验 `request.agent_id === definition.id` 且 `request.capability_id` 属于该助手，否则抛 `ServiceError('VALIDATION_ERROR', '能力与助手不匹配')`；按能力 ID 路由到四个构建器）。

- [ ] **Step 1: 写失败测试**

  ```ts
  // variety.test.ts
  // c3 缺字段
  const miss = buildVarietyResult(req('C', 'c3', '广西崇左旱地种什么品种'), getAgent('C'));
  expect(miss.data.type).toBe('needs_input');
  if (miss.data.type === 'needs_input') expect(miss.data.missing.map(m => m.label)).toEqual(['种植地区', '栽培条件', '选择目标']);
  // c3 完整
  const c3 = buildVarietyResult(req('C', 'c3', '推荐抗黑穗病高糖品种', { location: '广西崇左', conditions: '旱地、机械化种植', goal: '抗黑穗病、高糖' }), getAgent('C'));
  expect(c3.data.type).toBe('variety_recommend');
  if (c3.data.type === 'variety_recommend') {
    expect(c3.data.conditions.location).toBe('广西崇左');
    expect(c3.data.candidates.map(c => c.rank)).toEqual([1, 2, 3]);
    expect(c3.data.candidates.every(c => c.matchScore >= 0 && c.matchScore <= 100)).toBe(true);
    expect(c3.data.sampleNotice).toContain('示例');
  }
  // c1 → variety_profile，variety.name 为“桂糖示例1号”，libraryId 'variety-01'
  // c2 → variety_compare，varieties.length === 2，rows.length >= 5，每行 values.length === varieties.length
  ```

  ```ts
  // genome.test.ts
  const g1miss = buildGenomeResult(req('D', 'd1', '查询基因', {}), getAgent('D'));
  // needs_input.missing 标签含“参考基因组 / 版本”“基因 ID”
  const g1 = buildGenomeResult(req('D', 'd1', '查询该基因注释', { genome: 'XZZ-Ssp v1（示例）', gene_id: 'SspDemo01G00042' }), getAgent('D'));
  expect(g1.data.type).toBe('gene_record');
  if (g1.data.type === 'gene_record') {
    expect(g1.data.query).toEqual({ genome: 'XZZ-Ssp v1（示例）', geneId: 'SspDemo01G00042' });
    expect(g1.evidence.some(e => e.libraryId === 'genome-02')).toBe(true);
  }
  expect(() => buildGenomeResult(req('D', 'd2', '分析序列', { sequence: 'ATGXZ' }), getAgent('D'))).toThrowError(ServiceError);
  const g2 = buildGenomeResult(req('D', 'd2', '分析序列', { sequence: ' atgc u\n ' }), getAgent('D'));
  expect(g2.data.type).toBe('sequence_analysis');
  if (g2.data.type === 'sequence_analysis') {
    expect(g2.data.stats).toMatchObject({ length: 5, gcPercent: 20, counts: { A: 1, T: 2, G: 1, C: 1, N: 0 } });
    expect(g2.data.features.length).toBeGreaterThan(0);
  }
  // 空序列 → needs_input，missing 含“待分析序列”
  ```

  `index.test.ts`：三种前缀路由正确；`agent_id`/`capability_id` 不匹配抛 `VALIDATION_ERROR`；12 个能力在最小合法请求（b1 给图片、b2/b3 给地区/阶段、c3 给三字段、d1 给版本/基因 ID、d2 给 `'ATGC'`）下都返回 `mode:'demo'`、合法 `data.type`、且所有 `evidence[].libraryId` 存在于 `LIBRARY_ITEMS`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/mocks/agentResults/variety.test.ts src/mocks/agentResults/genome.test.ts src/mocks/agentResults/index.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现 C / D 构建器与总入口**

  - 示例品种固定 3 个（名称、编号、性状值见设计文档；性状至少含产量、糖分、宿根性、黑穗病抗性、抗倒伏、适宜区域，示例值带“（示例）”，对应资料 `variety-01/02/03`）。`c1` 根据查询词含“桂柳”→ 第 2 个、“粤糖”→ 第 3 个，否则第 1 个；`c2` 取前两个或按查询指定两个；`c3` 缺失检查顺序 location / conditions / goal，匹配度按目标关键词（高糖、抗、抗倒、旱、宿根）对示例性状确定性加减，排序后赋 `rank 1..n`。
  - `d1` 缺失检查顺序 genome / gene_id；记录用示例值，回显用户输入；`libraryId`：基因 ID 为 `SspDemo01G00042 → genome-02`、`SspDemo03G01207 → genome-03`，否则 `genome-01`。
  - `d2`：`normalizeSequence`；去空白后为空 → `needs_input`（待分析序列）；`invalidChars` 非空 → 抛 `ServiceError('VALIDATION_ERROR', '序列仅支持 A、T、G、C、N 碱基')`；否则**真实计算**长度、GC%（`(G+C)/length*100` 保留 1 位小数）与 A/T/G/C/N 计数；`features` 按规则给出至少 1 项（首个 `ATG`、首个 `TATA`，都没有则给“未发现示例基序”）；`model` 用示例名与版本，`score` 为 0–100 的确定性值，`evidence` 引用 `genome-04`；`notes` 必须说明统计为真实计算、模型与特征为示例值。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/mocks/agentResults`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/mocks/agentResults && git commit -m "feat: add variety, genome and agent result registry"
  ```

---

### Task 7: 可中止延迟、时间常量与助手调用服务

**Files:**
- Create: `src/domain/async.ts`, `src/domain/timing.ts`, `src/services/local/agentService.ts`, `src/domain/async.test.ts`, `src/services/local/agentService.test.ts`

**Interfaces:**
- Produces（`async.ts`）：`abortableDelay(ms: number, signal?: AbortSignal): Promise<void>`（中止时以 `DOMException('任务已取消','AbortError')` reject 并清除定时器与监听）；`isAbortError(error: unknown): boolean`。
- Produces（`timing.ts`）：`TIMINGS = { agentDelayMs: 850, planningMs: 450, mergingMs: 500, branchStaggerMs: 300 }`（可变对象，供测试置 0；UI 与 E2E 使用默认值）。
- Produces（`agentService.ts`）：`createLocalAgentService(): AgentService`——`run` 先 `await abortableDelay(options?.delayMs ?? TIMINGS.agentDelayMs, options?.signal)`，再返回 `buildMockAgentResult(request, config)`。

- [ ] **Step 1: 写失败测试**

  `async.test.ts`（`vi.useFakeTimers()`）：0/50ms 延迟按时 resolve；预中止或延迟中途 `abort()` 立即 reject 且 `error.name === 'AbortError'`；中止后推进计时器不再 resolve。

  `agentService.test.ts`：`TIMINGS.agentDelayMs = 0` 时 `run` 返回与 `buildMockAgentResult` 一致的 `literature_search`；设 500ms 并用假定时器，在 100ms 时 `controller.abort()` → reject AbortError；`run` 会把 `definition` 传给构建器（传错能力的定义时 `run` reject 的 `ServiceError` 原样抛出）。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/domain/async.test.ts src/services/local/agentService.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现**

  `abortableDelay` 在已中止时立刻 reject；监听 `abort` 时清 `setTimeout` 再 reject；正常结束时移除监听。`createLocalAgentService` 每次调用时读取 `TIMINGS.agentDelayMs`（以便测试修改）。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/domain/async.test.ts src/services/local/agentService.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/domain/async.ts src/domain/timing.ts src/domain/async.test.ts src/services/local && git commit -m "feat: add abortable agent service"
  ```

---

### Task 8: 字段规格与协作示例条件

**Files:**
- Create: `src/domain/fieldSpecs.ts`, `src/domain/sampleConditions.ts`, `src/domain/fieldSpecs.test.ts`, `src/domain/sampleConditions.test.ts`

**Interfaces:**
- Produces（`fieldSpecs.ts`）：`FieldSpec = { key: string; label: string; kind: 'text'; placeholder: string; maxLength: number } | { key: string; label: string; kind: 'select'; options: string[] } | { key: string; label: string; kind: 'textarea'; placeholder: string; maxLength: number }`；`STAGE_OPTIONS = ['苗期','分蘖期','伸长期','成熟期','宿根萌发期','暂不确定']`；`getFieldSpecs(agentId, capabilityId): FieldSpec[]`。
- Produces（`sampleConditions.ts`）：`SAMPLE_SEQUENCE`（60 bp，仅 A/T/G/C）；`sampleInputsFor(agentId, capabilityId): InputValues`；`createSamplePhotoAttachment(): WorkspaceAttachment`（`name: '示例田间照片.svg'`、`type: 'image/svg+xml'`、`previewUrl` 以 `data:image/svg+xml` 开头、SVG 内含“示例”文字）。

- [ ] **Step 1: 写失败测试**

  - `fieldSpecs.test.ts`：A 无字段；B 的 b1/b2/b3 都是 `location`（所在地区）+ `stage`（生育阶段 select，options 等于 `STAGE_OPTIONS`）；C 的 c1/c2/c3 都是 `location` 种植地区、`conditions` 栽培条件、`goal` 选择目标；D/d1 是 `genome` 参考基因组 / 版本 + `gene_id` 基因 ID；D/d2 只有 `sequence` 待分析序列（textarea，maxLength 20000）。B 的 location maxLength 用 200 以内合理值。
  - `sampleConditions.test.ts`：
    ```ts
    expect(SAMPLE_SEQUENCE).toHaveLength(60);
    expect(/^[ATGC]+$/.test(SAMPLE_SEQUENCE)).toBe(true);
    expect(sampleInputsFor('B', 'b2')).toEqual({ location: '广西崇左', stage: '伸长期' });
    expect(sampleInputsFor('C', 'c3')).toEqual({ location: '广西崇左', conditions: '旱地、机械化种植', goal: '抗黑穗病、高糖' });
    expect(sampleInputsFor('C', 'c2')).toEqual({});
    expect(sampleInputsFor('D', 'd1')).toEqual({ genome: 'XZZ-Ssp v1（示例）', gene_id: 'SspDemo01G00042' });
    expect(sampleInputsFor('D', 'd2')).toEqual({ sequence: SAMPLE_SEQUENCE });
    expect(sampleInputsFor('A', 'a1')).toEqual({});
    const photo = createSamplePhotoAttachment();
    expect(photo.name).toBe('示例田间照片.svg');
    expect(photo.type).toBe('image/svg+xml');
    expect(photo.previewUrl).toMatch(/^data:image\/svg\+xml/);
    ```

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/domain/fieldSpecs.test.ts src/domain/sampleConditions.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现字段与示例条件**

  `SAMPLE_SEQUENCE` 可用 `'ATGGCGTACGTAGCTAGCTAGGCTAGCATCGATCGTAGCTAGCTAGCGCTAGCTAGCTAG'`。`sampleInputsFor`：B 任意能力返回地区 + 生育阶段；C 仅 c3 返回三字段；D/d1、D/d2 对应字段；A 及 C/c1、C/c2 返回 `{}`。示例照片为内联 SVG 的 data URL，`size` 用 UTF-8 字节长度。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/domain/fieldSpecs.test.ts src/domain/sampleConditions.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/domain && git commit -m "feat: add assistant field specs and sample conditions"
  ```

---

### Task 9: 多助手协作调度与汇总装配

**Files:**
- Create: `src/domain/team.ts`, `src/domain/team.test.ts`

**Interfaces:**
- Produces：
  ```ts
  export type TeamOutcomeStatus = 'completed' | 'cancelled' | 'failed';
  export interface TeamTimings { planningMs: number; mergingMs: number; branchStaggerMs: number; agentDelayMs: number; }
  export interface CoordinateOutcome { status: TeamOutcomeStatus; result: AgentResult; }
  export interface TeamAssemblyInput {
    task: Pick<Task, 'request_id' | 'agent_id' | 'capability_id' | 'steps' | 'branch_inputs' | 'branch_attachments'>;
    agents: readonly AgentDefinition[];
    steps: TeamStep[];
    responses: (AgentResult | null)[];
    aborted: boolean;
    generatedAt?: string;
  }
  export interface CoordinateInput {
    task: Task; agents: readonly AgentDefinition[];
    run: (request: AgentRunRequest, config: AgentDefinition, options: { signal: AbortSignal; delayMs?: number }) => Promise<AgentResult>;
    signal: AbortSignal;
    onUpdate?: (phase: TeamPhase, steps: TeamStep[]) => void;
    timings?: Partial<TeamTimings>;
  }
  export function assembleTeamOutcome(input: TeamAssemblyInput): CoordinateOutcome;
  export function coordinate(input: CoordinateInput): Promise<CoordinateOutcome>;
  ```

- [ ] **Step 1: 写失败测试**

  `assembleTeamOutcome` 测试（用最小合法 `AgentResult` 夹具）：
  - 全部成功（A、B、C 三分支）→ `status:'completed'`、`result.title === '综合回答'`、`result.team === true`、`result.data.type === 'team_summary'`、`result.agent_id === task.agent_id`、`branches` 3 项且都有 `result`；`summary` 含 C+B 引导语“先明确田间症状和病害类型”；`evidence` 去重合并；`generated_at` 存在。
  - 一个分支 `null` → 仍 `completed`、标题“部分结果汇总”、该分支 `status:'failed'` 且有 `message`；全部 `null` 且未中止 → `failed`、标题“本次协作未完成”、`summary` 为“没有可用于汇总的返回结果。”；`aborted: true` → `cancelled`、标题“协作已取消”。
  - `needs_input` 分支算完成（进入汇总并把 `missing` 标签去重聚合，保持顺序）；`highlights` 含引导语（若有）与“已汇总…任务要求。”；`nextSteps` 非空且包含演示声明。
  - 目标助手能力标签取自 `agents`；`sections` 每分支一项；失败 / 取消分支正文为对应提示而非伪造结果。

  `coordinate` 测试（`TIMINGS` 置 0，或传 `timings` 全 0）：
  - **字段隔离**：task.steps = B、C；`task.branch_inputs = { B:{location:'B地'}, C:{location:'C地',goal:'高糖'} }`，`branch_attachments = { B:[图片附件], C:[] }`。假 `run` 记录入参并断言 B 请求只含 B 的 inputs/attachments、C 同理；`request_id === '${task.request_id}-${step.id}'`；`file_ids: []`；最后返回完成。
  - **阶段与状态**：收集 `onUpdate` 调用，阶段顺序包含 `planning → working → merging → done`，分支状态经过 `running → completed`。
  - **部分失败**：C 分支 reject `Error('boom')` → 结果标题“部分结果汇总”，C 分支 failed。
  - **中止**：假 `run` 返回 Promise，在 `signal` abort 时 reject `DOMException(...,'AbortError')`；开始后 `controller.abort()` → 返回 `cancelled` / “协作已取消”，未完成分支为 `cancelled`，没有未清理的计时器（假定时器下 `vi.getTimerCount() === 0`）；若在 planning 阶段中止也能立即收敛且不调用 `run`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/domain/team.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现 `assembleTeamOutcome` 与 `coordinate`**

  规则按设计文档 8.5：标题 / 状态四分支；`guidance` 优先级 C+B → C+A → D+A → A+B；摘要模板沿用 `已汇总${labels.join('、')}的任务要求。` + 缺失提示 + `当前仅演示协作流程，尚无可核实的专业结论。`；`highlights = [guidance, 已汇总句].filter(Boolean)`；`nextSteps` = 补充提示或核对提示 + `当前为流程演示，不构成真实科研结论。`；`evidence` 按 `${libraryId}|${locator}|${quote}` 去重。

  `coordinate` 复制 `task.steps` 为本地步骤，按 `TIMINGS` / `timings` 做可中止延迟：`planning` → `working`（第 i 个分支先 `abortableDelay(staggerMs * i)`，再 `run(request, config, { signal, delayMs: agentDelayMs })`；请求构建使用 `branch_inputs[step.id] ?? {}`、`branch_attachments[step.id] ?? []`）→ `merging` → 组装；每次变化调用 `onUpdate(phase, 克隆 steps)`；任何中止都收敛为取消结果并发出最终 `onUpdate('done', steps)`。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/domain/team.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/domain/team.ts src/domain/team.test.ts && git commit -m "feat: add team collaboration coordinator"
  ```

---

### Task 10: 本地存储、密码哈希与认证服务

**Files:**
- Create: `src/services/local/keys.ts`, `src/services/local/storage.ts`, `src/services/local/password.ts`, `src/mocks/demoAccount.ts`, `src/services/local/authService.ts`, `src/services/local/storage.test.ts`, `src/services/local/password.test.ts`, `src/services/local/authService.test.ts`

**Interfaces:**
- Produces（`keys.ts`）：`STORAGE_KEYS = { accounts: 'xzz:v1:accounts', session: 'xzz:v1:session', tasks: (id) => \`xzz:v1:user:${id}:tasks\`, settings: (id) => \`xzz:v1:user:${id}:settings\`, drafts: (id) => \`xzz:v1:user:${id}:drafts\` }`。
- Produces（`storage.ts`）：`StorageLike = { getItem(key): string|null; setItem(key, value): void; removeItem(key): void }`；`class MemoryStorage implements StorageLike`（`constructor(opts?: { failWrites?: boolean; initial?: Record<string,string> })`）；`getLocalStorage()`、`getSessionStorage()`、`lazyStorage(kind: 'local'|'session')`、`readJSON<T>(storage, key, schema, fallback): T`、`writeJSON(storage, key, value): void`。
- Produces（`password.ts`）：`PASSWORD_ITERATIONS = 120000`、`PasswordRecord`、`createPasswordRecord(password, iterations = PASSWORD_ITERATIONS): Promise<PasswordRecord>`、`verifyPassword(password, record): Promise<boolean>`。
- Produces（`demoAccount.ts`）：`DEMO_ACCOUNT = { email: 'demo@xizhizhe.cn', password: 'xizhizhe-demo', displayName: '演示用户', organization: '示例单位', researchDirection: '甘蔗遗传育种与植保（示例）' }`。
- Produces（`authService.ts`）：`createLocalAuthService(options?: { local?: StorageLike; session?: StorageLike; now?: () => string; seedDemo?: boolean; passwordIterations?: number }): AuthService`（默认 `seedDemo: true`、`passwordIterations: 120000`）。

- [ ] **Step 1: 写失败测试**

  `storage.test.ts`：`MemoryStorage` 读写删与 `failWrites`；`readJSON` 对非法 JSON / schema 不匹配 / `getItem` 抛错都返回 fallback；`writeJSON` 在 `failWrites` 时抛 `ServiceError` 且 `code === 'STORAGE_UNAVAILABLE'`。

  `password.test.ts`（迭代用 500 加速）：同一密码两次生成不同盐与哈希；`verifyPassword` 正确密码 true、错误密码 false；哈希结果不是明文。

  `authService.test.ts`（`beforeEach` 创建 MemoryStorage 对并传入低迭代 500；`now` 固定）：
  - `ensureDemoAccount` 幂等（重复调用仍只有 1 个账户），资料字段等于 `DEMO_ACCOUNT`，存储中不存在明文密码，`loginDemo()` 返回该资料并写入 session，`getSession()` 返回 `{ userId }`。
  - `register`：邮箱规范化（`'  New@X.CN '` → `'new@x.cn'`）；`id` 以 `usr-` 开头；写入 session；再次用大小写不同邮箱注册抛 `EMAIL_TAKEN`；非法邮箱 / 7 位密码抛 `VALIDATION_ERROR`；新账户任务为空不在此服务范围。
  - `login`：错误邮箱或密码统一抛 `INVALID_CREDENTIALS` 且消息为“邮箱或密码不正确”；正确（含大写邮箱）返回资料。
  - `updateProfile`：无会话抛 `NOT_AUTHENTICATED`；有会话可更新昵称 / 单位 / 方向并持久化，邮箱与 `created_at` 不变；空昵称抛 `VALIDATION_ERROR`。
  - `logout(userId)`：删除 session 与 `sessionStorage` 中该用户草稿键，保留 accounts 与 localStorage 中该用户任务 / 设置键；`getSession()` 为 null。
  - 损坏数据与故障：`accounts` 写入 `'not-json'` 后 `ensureDemoAccount` 重新种子并可 `loginDemo`；session 指向不存在用户时 `getSession()` 返回 null；`failWrites` 的 local 存储使 `register` / `login` 抛 `STORAGE_UNAVAILABLE`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/services/local/storage.test.ts src/services/local/password.test.ts src/services/local/authService.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现**

  - `readJSON` 捕获 `getItem` 异常与 `JSON.parse` / `schema.safeParse` 失败并返回 fallback；`writeJSON` 捕获 `setItem` 异常并抛 `ServiceError('STORAGE_UNAVAILABLE', '浏览器本地存储不可用，数据未能保存。')`；`getLocalStorage` 访问失败时抛 `ServiceError('STORAGE_UNAVAILABLE', '浏览器本地存储不可用。')`；`lazyStorage` 每次操作才解析全局存储。
  - `createPasswordRecord`：16 字节随机盐（`crypto.getRandomValues`），PBKDF2-SHA256 `deriveBits`，base64 存储；`verifyPassword` 重新派生并用常量时间比较（演示级）。使用 `btoa` / `atob` 转换字节与 base64。
  - 认证服务：账户列表逐条用 `localAccountRecordSchema.safeParse` 过滤（无效 JSON 回退空数组）；`loginDemo()` 与 `register()` 先调用 `ensureDemoAccount()` 保证演示账户存在（`loginDemo` 即使用演示凭证走 `login` 流程）；邮箱唯一按规范化后比较；`logout` 删除 session 与 `sessionStorage` 草稿键；错误统一使用 `ServiceError` 与设计文档规定的消息；`seedDemo: false` 时 `ensureDemoAccount` 不写入演示账户（仅测试用）。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/services/local/storage.test.ts src/services/local/password.test.ts src/services/local/authService.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/services src/mocks/demoAccount.ts && git commit -m "feat: add local storage, password hashing and auth service"
  ```

---

### Task 11: 设置服务、任务仓储与本地服务组合

**Files:**
- Create: `src/domain/tasks.ts`, `src/services/local/settingsService.ts`, `src/services/local/taskRepository.ts`, `src/services/local/index.ts`, `src/domain/tasks.test.ts`, `src/services/local/settingsService.test.ts`, `src/services/local/taskRepository.test.ts`, `src/services/local/index.test.ts`

**Interfaces:**
- Produces（`domain/tasks.ts`）：`normalizeInterruptedTasks(tasks: Task[]): Task[]`（`running` → `cancelled`，`notice: '页面刷新导致任务中断，请重新提交。'`，不改其他字段与顺序）。
- Produces：`createLocalSettingsService(opts?: { local?: StorageLike }): SettingsService`；`createLocalTaskRepository(opts?: { local?: StorageLike }): TaskRepository`；
  ```ts
  interface LocalServices { auth: AuthService; settings: SettingsService; tasks: TaskRepository; agents: AgentService; library: LibraryService; }
  interface LocalServicesOptions { local?: StorageLike; session?: StorageLike; now?: () => string; seedDemo?: boolean; passwordIterations?: number; }
  function createLocalServices(options?: LocalServicesOptions): LocalServices;
  const localServices: LocalServices; // 懒解析浏览器存储，模块导入时不抛错
  ```
- `localServices` 的 `library` 使用 Task 4 的本地服务，`agents` 使用 Task 7 的本地服务。

- [ ] **Step 1: 写失败测试**

  - `tasks.test.ts`：`normalizeInterruptedTasks` 将 running 改为 cancelled 并写 notice；completed / failed / cancelled 与字段不变；返回新数组不修改入参。
  - `settingsService.test.ts`：缺失 / 损坏存储 → 返回 `DEFAULT_AGENT_SETTINGS`；保存合法设置后 `load` 读回；保存空启用列表、默认助手不在启用列表、重复启用项均抛 `ServiceError`（`VALIDATION_ERROR`）；存储写失败抛 `STORAGE_UNAVAILABLE`。
  - `taskRepository.test.ts`：缺失 → `[]`；读写往返；混合 1 条合法 + 1 条非法（如缺 `query` / 错误 `status`）时只返回合法条目；整段损坏 JSON → `[]`；保存 101 条后读取只有前 100 条；写失败抛 `STORAGE_UNAVAILABLE`；**仓储 `load` 不把 running 改成 cancelled**（归一化属于 `tasksStore.load`）。
  - `index.test.ts`：`createLocalServices({ local: memory, session: memorySession, passwordIterations: 500 })` 返回五个服务；`await services.auth.loginDemo()` 成功；`await services.library.list()` 返回 16 条；`services.settings.load('u')` 返回默认值。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/domain/tasks.test.ts src/services/local/settingsService.test.ts src/services/local/taskRepository.test.ts src/services/local/index.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现**

  - `settingsService`：`load` 用 `readJSON(..., agentSettingsSchema, DEFAULT_AGENT_SETTINGS)`；`save` 用 `agentSettingsSchema.safeParse`，失败抛 `ServiceError('VALIDATION_ERROR', 首条中文提示或“配置不合法”)`，再 `writeJSON` 并返回保存值（启用顺序按输入）。
  - `taskRepository`：`load` 读取原始字符串，`JSON.parse` 失败或非数组返回 `[]`，逐条 `taskSchema.safeParse`，返回有效项；`save` 直接 `writeJSON(..., tasks.slice(0, 100))`。
  - `createLocalServices` 组装各工厂并共享同一对存储；导出单例 `localServices`（不触碰 `window`，直到实际调用方法）。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/domain/tasks.test.ts src/services/local/settingsService.test.ts src/services/local/taskRepository.test.ts src/services/local/index.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/domain/tasks.ts src/domain/tasks.test.ts src/services/local && git commit -m "feat: add settings, task repository and local services"
  ```

---

### Task 12: 演示数据种子与本地数据初始化

**Files:**
- Create: `src/mocks/demoSeed.ts`, `src/services/local/initialize.ts`, `src/mocks/demoSeed.test.ts`, `src/services/local/initialize.test.ts`

**Interfaces:**
- Produces：`buildDemoSeedTasks(nowIso: string): Task[]`（纯函数，返回 2 条已完成任务，按时间新→旧为：3 分支协作任务 `demo-task-team-001`、单助手文献检索任务 `demo-task-single-001`）；`initializeLocalData(options?: { services?: LocalServices; nowIso?: string }): Promise<void>`（默认使用 `localServices` 与 `new Date().toISOString()`）。

- [ ] **Step 1: 写失败测试**

  `demoSeed.test.ts`：返回 2 条，均 `status:'completed'` 且有 `result`；单助手任务：`agent_id:'A'`、`capability_id:'a1'`、`query` 含“黑穗病”、`result.data.type === 'literature_search'` 且证据含 `lit-02`；协作任务：`agent_id:'A'`、`agent_name:'多助手协作 · 3 项'`、`capability_label:'综合回答'`、`steps` 的 ID 为 `['B','A','C']`、`branch_inputs.B` 为 `{location:'广西崇左',stage:'伸长期'}`、`branch_inputs.C` 为 `{location:'广西崇左',conditions:'旱地、机械化种植',goal:'抗黑穗病、高糖'}`、`result.team === true`、`result.agent_id === 'A'`、`result.data.type === 'team_summary'`、3 个分支都 `completed` 且 `result.data.type !== 'needs_input'`、`data.missing` 为空；所有 `evidence[].libraryId` 存在于 `LIBRARY_ITEMS`；`created_at` 均早于 `nowIso`，协作任务比单助手任务更新。

  `initialize.test.ts`（MemoryStorage + `createLocalServices` + 低迭代）：首次调用后演示账户存在、demo 用户任务恰好 2 条（与 `buildDemoSeedTasks` 的 ID 一致）；首次初始化后再向 demo 任务列表追加 1 条，再次调用初始化后仍为 3 条（不重复、不覆盖）；已有其它账户时不影响它们。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/mocks/demoSeed.test.ts src/services/local/initialize.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现**

  `buildDemoSeedTasks(nowIso)`：单助手查询用“检索甘蔗黑穗病抗病育种相关研究”，`request_id` 即 task id，用 `buildMockAgentResult` 生成结果；协作任务查询用示例 2（“识别甘蔗叶片病斑，检索相关文献，并推荐抗病品种”），`decompose(query, ALL_AGENT_IDS)` 得 steps，按 `branch_inputs` 为每个分支构建 `AgentRunRequest` 并调用 `buildMockAgentResult`，再调用 `assembleTeamOutcome`（`aborted:false`、steps 全 completed、`steps` 仅更新为完成状态、`generatedAt: nowIso`）写入 `result`；`created_at` 分别取 `now-1h`（协作）与 `now-2h`（单助手）。`initializeLocalData`：先 `ensureDemoAccount()`，取 `demo.id`，若 `tasks.load(demo.id).length === 0` 则 `tasks.save(demo.id, buildDemoSeedTasks(nowIso))`。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/mocks/demoSeed.test.ts src/services/local/initialize.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/mocks/demoSeed.ts src/mocks/demoSeed.test.ts src/services/local/initialize.ts src/services/local/initialize.test.ts && git commit -m "feat: seed demo account tasks"
  ```

---

### Task 13: 认证、设置与任务记录状态仓库

**Files:**
- Create: `src/stores/authStore.ts`, `src/stores/settingsStore.ts`, `src/stores/tasksStore.ts`, `src/stores/authStore.test.ts`, `src/stores/settingsStore.test.ts`, `src/stores/tasksStore.test.ts`

**Interfaces:**
- Produces：
  ```ts
  // authStore
  interface AuthState {
    status: 'loading' | 'ready' | 'unauthenticated';
    user: UserProfile | null;
    bootstrap(): Promise<void>;
    login(email: string, password: string): Promise<UserProfile>;
    loginDemo(): Promise<UserProfile>;
    register(input: RegisterInput): Promise<UserProfile>;
    logout(): void;
    updateProfile(patch: ProfilePatch): Promise<UserProfile>;
    syncFromExternalSession(): void;
  }
  // settingsStore
  interface SettingsState {
    settings: AgentSettings; loaded: boolean;
    load(userId: string): void;
    save(userId: string, next: AgentSettings): Promise<void>;
    reset(): void;
  }
  // tasksStore
  interface TasksState {
    history: Task[]; saveStatus: 'saved' | 'error';
    load(userId: string): void;
    addTask(userId: string, task: Task): void;
    updateTask(userId: string, requestId: string, patch: Partial<Task>): void;
    reset(): void;
  }
  ```
- 三个 store 分别以 `useAuthStore`、`useSettingsStore`、`useTasksStore`（Zustand `create`）导出，均可通过 `useXStore.getState()` 在组件外调用。

- [ ] **Step 1: 写失败测试**（`beforeEach` 清空 `localStorage` / `sessionStorage` 并重置三个 store；直接使用 `localServices` 单例）

  - `authStore.test.ts`：
    - `bootstrap()` 在空存储下：调用演示种子（`localServices.auth.loginDemo()` 可用；demo 用户已有 2 条种子任务），最终 `status:'unauthenticated'`、`user:null`。
    - `loginDemo()` → `status:'ready'`、`user.email === 'demo@xizhizhe.cn'`、`useSettingsStore.getState().settings` 为默认、`useTasksStore.getState().history` 长度 2（含协作任务）；`logout()` → `status:'unauthenticated'`、`tasksStore.history` 为空、settings 重置，且 `localStorage` 中 accounts 与 demo 任务仍在；再次 `loginDemo()` 仍能读到 2 条任务。
    - `register` 新账户 → `status:'ready'`、`history` 为空、settings 为默认；`updateProfile` 更新昵称后 `user` 与持久化记录同步；退出后登录另一账户（如 demo）任务互不可见；新账户退出再登录仍可读到自己的资料与任务。
    - `login('demo@xizhizhe.cn', 'wrong')` reject `ServiceError`、`status` 保持 `unauthenticated`。
    - `syncFromExternalSession()`：登录后移除存储 session 再调用 → `unauthenticated`、`user:null`、tasks/settings 清空；将存储 session 改为另一用户 id 再调用 → 同样清空并退出。
  - `settingsStore.test.ts`：未存过时 `load` 返回默认并 `loaded:true`；`save` 合法值后 `settings` 更新且持久化；`save` 非法值 reject 且 `settings` 不变；`reset` 恢复默认并 `loaded:false`。
  - `tasksStore.test.ts`：
    - `load`：把 1 条 running + 1 条 completed 写入 `localServices.tasks.save` 后 `load` → running 变 cancelled 且有 notice、completed 不变、保存回存储；非法条目不出现。
    - `addTask`：按 `created_at` 倒序、最多 100，持久化；先模拟另一标签页向存储写入任务 B，再 `addTask` 任务 C → B 不丢失（合并后 3 条且无重复）。
    - `updateTask`：更新状态 / 结果并保留其它字段与其它任务，写回存储。
    - 保存失败：`vi.spyOn(Storage.prototype, 'setItem').mockImplementation(() => { throw new Error('QuotaExceededError'); })` 后 `addTask` → `history` 仍含新任务、`saveStatus === 'error'`；恢复后下一次成功保存 → `'saved'`。
    - `reset` 清空 history 并恢复 `saved`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/stores/authStore.test.ts src/stores/settingsStore.test.ts src/stores/tasksStore.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现**

  - `authStore.bootstrap`：置 `loading` → `await initializeLocalData()` → `localServices.auth.getSession()` 与 `getUser` → 无会话 / 会话无效时清理并置 `unauthenticated`（不抛错）→ 有效时 `load` 设置与任务并置 `ready`。`login/loginDemo/register` 调服务成功后加载设置 / 任务、置 `ready`；失败原样抛出且不改 `status`。`logout` 调 `localServices.auth.logout(user?.id)`，重置 settings / tasks 与自身状态（Task 14 再接 workspace）。`updateProfile` 调服务并更新 `user`。`syncFromExternalSession` 对比 `localServices.auth.getSession()` 与当前 `user?.id`，不一致 / 为空时重置 settings / tasks 与自身状态。
  - `settingsStore`：`load` 调 `localServices.settings.load`；`save` 调服务成功后更新，失败抛出不变更。
  - `tasksStore`：`load` 调仓储 → `normalizeInterruptedTasks` → 截取 100 → 如有变更写回（写失败置 `error`）；`addTask` / `updateTask` 先 `localServices.tasks.load(userId)` 取最新存储，按 `request_id` 合并（当前内存与本次变更优先），按 `created_at` 倒序去重截断 100，先更新内存再 `save`，捕获异常置 `saveStatus='error'`。`reset` 恢复初始状态。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/stores/authStore.test.ts src/stores/settingsStore.test.ts src/stores/tasksStore.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/stores && git commit -m "feat: add auth, settings and task stores"
  ```

---

### Task 14: 工作区状态、草稿、附件、协作条件与历史查看

**Files:**
- Create: `src/stores/workspaceTypes.ts`, `src/stores/workspaceStore.ts`, `src/stores/workspaceState.test.ts`
- Modify: `src/stores/authStore.ts`（登录 / 恢复后调用 `workspaceStore.loadForUser`；退出 / 外部会话变化时 `abortAll()` + `reset()`）

**Interfaces:**
- Produces（`workspaceTypes.ts`）：
  ```ts
  export type WorkspaceMessage =
    | { id: string; role: 'user'; text: string; attachmentCount: number }
    | { id: string; role: 'pending'; requestId: string }
    | { id: string; role: 'notice'; text: string }
    | { id: string; role: 'assistant'; result: AgentResult };
  export interface TeamRun { taskId: string; q: string; from: AgentId; ids: AgentId[]; steps: TeamStep[]; phase: TeamPhase; }
  export type SubmitFailureReason = 'empty' | 'needs_route' | 'busy' | 'readonly' | 'invalid_sequence' | 'confirm_transfer';
  export type SubmitResult = { ok: true; requestId: string } | { ok: false; reason: SubmitFailureReason };
  ```
- Produces（`workspaceStore.ts`，`useWorkspaceStore`）：
  - 状态：`userId: string | null`、`activeAgent: AgentId`、`viewing: { taskId: string; readOnly: boolean } | null`、`capByAgent`、`drafts`、`inputs`、`attachmentsByAgent: Record<AgentId, WorkspaceAttachment[]>`、`sessions: Record<AgentId, WorkspaceMessage[]>`、`teamRuns: Partial<Record<AgentId, TeamRun>>`、`picked: ManualPick | null`、`running: Partial<Record<AgentId, string>>`（agentId → requestId）、`imagePreviews: Record<string, ImagePreview[]>`。
  - 动作（本任务）：`loadForUser(userId, settings)`、`reset()`、`abortAll()`、`setActiveAgent(agentId)`、`setCapability(agentId, cap)`、`setDraft(agentId, text)`、`setInput(agentId, key, value)`、`addAttachments(agentId, files: File[]): { added: number; skipped: number }`、`removeAttachment(agentId, index)`、`fillSampleConditions(steps: { id: AgentId; cap: CapabilityId }[])`、`pickRoute(agentId, cap?)`、`clearPick()`、`newSession()`、`openTask(requestId): 'ok' | 'running' | 'missing'`。
  - `teamRuns` / `sessions` / `running` 以归属助手 `from` 为键；`controllers` 保存在模块级 `Map<AgentId, AbortController>`（不放进 state）。

- [ ] **Step 1: 写失败测试**

  `beforeEach` 清空存储、重置 `useSettingsStore` 为默认并 `loadForUser('usr-test', DEFAULT_AGENT_SETTINGS)`；`afterEach` 调 `reset()` / `abortAll()`。

  - 初始化与草稿：默认 `activeAgent === 'A'`、各助手能力为其第一个能力；`setDraft('A', '检索…')` 清空 `picked` 并写入 `sessionStorage` 键 `xzz:v1:user:usr-test:drafts`；重新 `loadForUser` 能恢复 agent / drafts / inputs / cap；向该键写入 `'broken'` 或字段非法的 JSON 后 `loadForUser` 不抛错并回到默认值；草稿里的 agent 被禁用时回退到 `settings.default_agent`。
  - 切换与输入：`setActiveAgent` 清空 `viewing` 与 `picked`，忽略未启用助手；`setCapability` 拒绝不属于该助手的能力，若 `picked.id === agentId` 同步更新 `picked.cap`；`setInput` 持久化到草稿。
  - 附件：一次性添加 6 个文件 → `{ added: 5, skipped: 1 }`；图片（`type: 'image/png'`）有 `previewUrl`，非图片无；`removeAttachment` 移除并释放（不报错）；已有 4 个再添加 2 个 → added 1 / skipped 1。
  - 示例条件：输入框已有 `C.location = '柳州'`，`fillSampleConditions([{id:'C',cap:'c3'}])` 后 location 保持“柳州”，conditions / goal 填入示例值；再次调用不改变已有值；B/b1 在无图片附件时添加 1 个 `示例田间照片.svg`，已有图片附件时不添加；不触碰未参与助手。
  - 路由选择：草稿为空时 `pickRoute('C')` 只切到 C、不设置 `picked`；有草稿时设置 `picked = { q, id:'C', source:'A', cap: classify(q).caps.C }`；`clearPick()` 清空。
  - `newSession`：清空当前助手 `sessions/drafts/inputs/attachmentsByAgent/picked/teamRuns`，保留其它助手；若当前助手不在 `settings.enabled_agents` 中，则切到启用的 `default_agent` / 首个启用助手并清除 `viewing`。
  - `openTask`：用 `tasksStore.setState` 准备（a）A 已完成单任务，（b）A 协作任务，（c）D 任务而 settings 只启用 A/B/C；打开（a）→ `'ok'`、`activeAgent:'A'`、`viewing.readOnly === false`、`sessions.A` 含 user + assistant、`inputs.A` 恢复；打开（b）→ 结果与 branch_inputs 恢复；打开（c）→ `'ok'`、`activeAgent:'D'`、`viewing.readOnly === true`；任务 `status:'running'` 或 `running[owner]` 存在 → `'running'`；不存在 → `'missing'`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/stores/workspaceState.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现**

  - `loadForUser`：`abortAll()` 后设 `userId`；从 `sessionStorage` 读取草稿（`readJSON(..., storedDraftSchema, null)` 失败即忽略）；`activeAgent` 取“草稿 agent（合法且启用）→ settings.default_agent（启用）→ 首个启用助手”；`capByAgent` 逐助手取合法缓存值或第一个能力；恢复 `drafts` / `inputs`（仅字符串值）；清空 `sessions/teamRuns/attachments/picked/running/viewing/imagePreviews`。
  - 草稿持久化 helper 写入 `{ agent, capByAgent, drafts, inputs }`；写入失败静默忽略（草稿不是关键数据）。`setActiveAgent` 仅接受启用助手。
  - `newSession`：若当前助手有运行中任务，先同步 `tasksStore.updateTask(userId, running[agent], { status:'cancelled', notice:'任务已取消，可重新输入问题。' })`，再中止控制器、删除 `controllers` 与 `running` 项；清空当前助手状态；按 `settings` 回退启用助手；重新持久化草稿。`abortAll` 中止全部控制器并清空 `controllers` 与 `running`（不改 tasks 存储）。`reset` 调用 `abortAll` 后恢复空初始状态。
  - `openTask`：按锁定规则恢复；为恢复的消息生成消息 id；`assistant` 或 `notice` 依据 `task.result` / `task.notice`；单助手恢复 `inputs[owner] = task.inputs`，协作把 `branch_inputs` 合并进 `inputs`（归属助手再合并 `task.inputs`）；`teamRuns[owner]` 删除；清空该助手草稿与附件并持久化草稿。`capByAgent[owner]` 取任务能力（若属于该助手，否则保持/首个能力）。
  - 修改 `authStore`：`bootstrap/login/loginDemo/register` 在 settings / tasks 加载后调用 `useWorkspaceStore.getState().loadForUser(user.id, settings)`；`logout` 与 `syncFromExternalSession` 在重置前调用 `abortAll()` 与 `reset()` 并移除 sessionStorage 草稿键（logout 的 authService 已移除；外部会话变化时由 store 移除）。在 `workspaceState.test.ts` 末尾补一条 auth 集成测试：`loginDemo` 后 `workspace.userId` 为 demo id，`logout()` 后为 null 且草稿内存清空。

- [ ] **Step 4: 运行测试与回归**

  Run: `npx vitest run src/stores`。Expected: PASS（含 Task 13 测试）。

- [ ] **Step 5: 提交**

  ```bash
  git add src/stores && git commit -m "feat: add workspace state management"
  ```

---

### Task 15: 单助手任务提交、取消与并发保护

**Files:**
- Modify: `src/stores/workspaceStore.ts`（新增 `submit(): SubmitResult`、`cancel(agentId?): void` 与单助手执行）
- Create: `src/stores/workspaceSingle.test.ts`

**Interfaces:**
- Produces：`submit(): SubmitResult`；`cancel(agentId?: AgentId): void`（默认取消当前 `activeAgent`）。`submit` 同步校验、创建任务并启动异步执行；完成状态通过 store 与 `tasksStore` 反映。
- 失败原因映射（供 UI）：`empty / needs_route / busy / readonly / invalid_sequence / confirm_transfer`。

- [ ] **Step 1: 写失败测试**（`beforeEach` 清存储、重置 stores、`loadForUser`；`TIMINGS` 全部置 0，`afterEach` 恢复默认）

  1. **成功单任务**：`setDraft('A','检索甘蔗黑穗病文献')` → `submit()` 返回 `{ ok:true }`；`await vi.waitFor` 直到 `tasksStore.history[0].status === 'completed'`；任务 `agent_id:'A'`、`capability_id:'a1'`、`result.data.type === 'literature_search'`、`result.sections[0].title === '意图分析与分流'` 且 body 含“关键词归类”“命中”“文献检索”“文献查询分析（演示）”；`sessions.A` 依次为 user（attachmentCount 0）与 assistant，没有 pending / notice；`drafts.A === ''`、`running.A` 清除；`picked` 为 null；`activeAgent` 仍为 A。
  2. **自动分流到另一助手**：`setDraft('A','查询品种')`（只命中 C）→ `submit()` ok；`await waitFor` 完成后 `activeAgent === 'C'`、`sessions.C` 有 user + assistant、`tasksStore.history[0].agent_id === 'C'`、`drafts.A === ''`。
  3. **转交确认保护**：`setActiveAgent('B')`、`setInput('B','location','广西崇左')`、`setDraft('B','检索甘蔗黑穗病文献')` → `submit()` 返回 `{ ok:false, reason:'confirm_transfer' }` 且无新任务；`pickRoute('A')` 后再 `submit()` ok，任务使用 A 的空 inputs（不携带 B 的字段），激活助手变为 A。
  4. **校验失败**：空草稿 → `empty`；`setDraft('A','今天天气怎么样')` → `needs_route`；D/d2 且 `sequence:'ATGXZ'` → `invalid_sequence` 且无新任务；只读查看态（打开禁用助手任务后）→ `readonly`。
  5. **运行中占用 / 防重复**：`TIMINGS.agentDelayMs = 30`；提交 A 后立刻 `setDraft('A','检索甘蔗糖分文献')` 并 `submit()` → `{ ok:false, reason:'busy' }`，历史仍只有 1 条；完成后再提交成功。`running.A` 在完成后清除。
  6. **取消**：`TIMINGS.agentDelayMs = 60`；提交后立刻 `cancel()` → `await waitFor` 任务为 `cancelled`、`sessions.A` 最后一条为 notice“任务已取消，可重新输入问题。”、无 result；再等待 80ms 不被迟到结果改写。
  7. **异常失败**：`vi.spyOn(localServices.agents, 'run').mockRejectedValueOnce(new Error('boom'))` 后提交 → 任务 `failed`，notice“任务未完成，请重新尝试。”。
  8. **新建会话竞态**：`TIMINGS.agentDelayMs = 40`；提交后立刻 `newSession()` → `sessions.A` 为空、`drafts.A === ''`、`running.A` 清除；`tasksStore.history[0].status === 'cancelled'`；等待 60ms 后 `sessions.A` 仍为空（迟到结果不复活消息）。
  9. **图片预览登记**：B/b1 添加图片附件后提交，`imagePreviews[requestId]` 含 `{ name, previewUrl }`；提交后 `attachmentsByAgent.B` 清空。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/stores/workspaceSingle.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现单助手流程**

  `submit` 顺序：`viewing.readOnly → readonly`；空 query → `empty`；d2 非法序列 → `invalid_sequence`；`planRoute` 无方向 → `needs_route`；单方向时检查 busy / `confirm_transfer`。通过后：生成 `task-${Date.now()}-${随机}`；任务 `inputs = {...inputs[target]}`、`attachments = strip(attachmentsByAgent[target])`；`tasksStore.addTask`；清空 `drafts[source]`、`drafts[target]`、`picked`、`viewing`、`attachmentsByAgent[target]`；若目标不同则切换 `activeAgent` 并同步 `capByAgent[target]`；写入 `imagePreviews[requestId]`（仅带 `previewUrl` 的图片）；`sessions[target]` 追加 user + pending；`running[target] = requestId` 并建 controller。

  异步执行：`localServices.agents.run(request, agent, { signal })`；成功后给 `result.sections` 头部插入“意图分析与分流”段（手动 / 关键词归类、命中词、能力标签、`${agent.name}（演示）`），更新任务 completed + result 与 session pending→assistant；`AbortError` → 任务 cancelled + notice，其他异常 → failed + notice；同时调用 `tasksStore.updateTask`。写状态前必须验证 `state.userId === userId && state.running[target] === requestId`（否则直接返回，迟到结果丢弃）。`finally` 中仅当仍归属本次运行时删除 `running[target]` 与 controller。`cancel(agentId = activeAgent)` 调用 `controllers.get(agentId)?.abort()`。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/stores/workspaceSingle.test.ts src/stores/workspaceState.test.ts`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/stores && git commit -m "feat: add single-agent task execution to workspace store"
  ```

---

### Task 16: 多助手协作提交、进度更新与取消

**Files:**
- Modify: `src/stores/workspaceStore.ts`（`submit` 的多方向分支、协作执行、`onUpdate` 更新 `teamRuns`）
- Create: `src/stores/workspaceTeam.test.ts`

**Interfaces:**
- Consumes：`coordinate`（Task 9）、`decompose/planRoute`、`fillSampleConditions`、`tasksStore`。
- Produces：多方向 `submit()` 行为；`teamRuns[owner]` 在执行中存活、结束后删除；协作任务与归属助手规则。

- [ ] **Step 1: 写失败测试**（`TIMINGS` 置 0，除进度用例外；断言）：

  1. **三助手示例完整流程**：`setDraft('A', ex2)`；`fillSampleConditions(decompose(ex2, enabled).steps)`；`submit()` ok；立即（或完成前）可见 `running.A === requestId`；最终 `await waitFor`：`history[0]` 满足 `agent_id:'A'`、`capability_id:'a1'`、`agent_name:'多助手协作 · 3 项'`、`capability_label:'综合回答'`、`status:'completed'`、`steps.map(s=>s.id)` 为 `['B','A','C']`、`branch_inputs.B.location === '广西崇左'`、`branch_inputs.C.goal === '抗黑穗病、高糖'`、`result.team === true`、`result.agent_id === 'A'`、`result.data.type === 'team_summary'`、`data.branches` 全部 completed 且无 `needs_input`、`data.missing` 为空；`sessions.A` 为 user + assistant（无 pending），`teamRuns.A` 与 `running.A` 清除，`drafts.A === ''`。
  2. **不填条件直接提交**：同样提交 ex2 但不调用 `fillSampleConditions` → 最终 `data.missing` 含 B 的“所在地区 / 生育阶段”和 C 的“种植地区 / 栽培条件 / 选择目标”；B、C 分支 `result.data.type === 'needs_input'`；汇总 `summary` 含“还需核对或补充”。
  3. **分支快照隔离**：`setInput('B','location','柳州')`、`setInput('C','goal','高糖')`、`addAttachments('B', [图片])` 后从 A 提交 ex2；任务 `branch_inputs.B` 为 `{ location: '柳州' }`、`branch_inputs.C` 为 `{ goal: '高糖' }`；`branch_attachments.B` 仅含 B 的图片、`branch_attachments.C` 长度为 0。`vi.spyOn(localServices.agents, 'run')` 可额外断言每个分支请求只拿到自己的快照（与 Task 9 一致）。
  4. **协作取消**：`TIMINGS.agentDelayMs = 60`；提交 ex2 后立刻 `cancel('A')` → `await waitFor`：任务 `status:'cancelled'`、`result.title === '协作已取消'`、`sessions.A` 最后一条为 assistant（无 pending）、`teamRuns.A` 与 `running.A` 清除；不存在迟到的“综合回答”。
  5. **运行中占用与切换助手**：`TIMINGS.agentDelayMs = 40`；从 A 提交 ex2 后再次 `setDraft('A', ex2)` 并 `submit()` → `busy` 且历史仍 1 条；运行中 `setActiveAgent('B')` 不取消任务，完成后 `sessions.A` 有结果、`sessions.B` 仍为空。
  6. **协作进度更新**：`TIMINGS.planningMs = 30; TIMINGS.agentDelayMs = 30; TIMINGS.mergingMs = 30; TIMINGS.branchStaggerMs = 0`；`vi.spyOn(localServices.agents, 'run').mockImplementation(async (req, cfg) => { await new Promise(r => setTimeout(r, 15)); return buildMockAgentResult(req, cfg); })`；提交 ex2 后立刻检查 `teamRuns.A!.phase === 'planning'` 且 steps 存在；`await vi.waitFor` 曾观察到 `teamRuns.A` 阶段进入 `working` 或 `merging`（可通过 spy `set` 或轮询 waitFor），最终完成后被删除。若时序难断言，可仅断言 `teamRuns.A` 在提交后同步存在且最终被删除 + 阶段由 coordinator 单测覆盖。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/stores/workspaceTeam.test.ts`。Expected: FAIL。

- [ ] **Step 3: 实现多助手流程**

  `submit` 的多方向分支：`from = activeAgent`，busy 检查 `running[from]`；构造 `steps = plan.steps.map(s => ({ ...s, status:'queued' }))`；深拷贝各分支 inputs（每个 step 的 `inputs[step.id] ?? {}`）与附件元信息（去除 `previewUrl`）写入 `branch_inputs` / `branch_attachments`；任务 `agent_id = from`、`capability_id = capByAgent[from]`（不在步骤中时取首个步骤能力）、`inputs = {...inputs[from]}`、`attachments = strip(attachmentsByAgent[from])`、`agent_name = '多助手协作 · N 项'`、`capability_label = '综合回答'`、`steps`；写入 `imagePreviews['${requestId}-${step.id}']`（该分支有图片附件时）；`tasksStore.addTask`；清空 `drafts[from]`、`picked`、`viewing`、各分支 `attachmentsByAgent[step.id]`；`sessions[from]` 追加 user（attachmentCount 为归属助手附件数）+ pending；设置 `teamRuns[from]`（`phase:'planning'`、`taskId`、`q`、`from`、`ids`、`steps`）与 `running[from]`。

  异步执行：`coordinate({ task, agents: AGENTS, run: (r, c, o) => localServices.agents.run(r, c, o), signal, timings: TIMINGS, onUpdate })`；`onUpdate` 仅在 `isCurrent()` 时把 `phase` 与克隆 `steps` 写入 `teamRuns[from]`（保留其它字段）。完成后（`isCurrent()` 才写）：将 session pending 替换为 `{ role:'assistant', result }`，删除 `teamRuns[from]` / `running[from]` / controller，`tasksStore.updateTask(userId, requestId, { status: outcome.status, result: outcome.result, steps: latestSteps })`。`coordinate` 抛非预期错误时：任务 failed、session pending→notice“任务未完成，请重新尝试。”、清理运行态。`newSession` / `abortAll` / `reset` 已处理中止与迟到防护；确保 `cancel('A')` 能中止协作。

- [ ] **Step 4: 运行测试与回归**

  Run: `npx vitest run src/stores`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/stores && git commit -m "feat: add multi-agent collaboration execution to workspace store"
  ```

---

### Task 17: UI 基础组件、登录 / 注册页与路由守卫

**Files:**
- Create: `src/stores/uiStore.ts`, `src/components/ui/Modal.tsx`, `src/components/ui/ToastHost.tsx`, `src/components/ui/AgentIcon.tsx`, `src/components/ui/BrandMark.tsx`, `src/components/ui/Field.tsx`, `src/pages/LoginPage.tsx`, `src/pages/RegisterPage.tsx`, `src/pages/PlaceholderPage.tsx`, `src/pages/auth.test.tsx`, `src/components/ui/ui.test.tsx`, `src/router.tsx`
- Modify: `src/App.tsx`, `src/main.tsx`（`main.tsx` 在渲染前 `void useAuthStore.getState().bootstrap()`）
- Delete: `src/App.test.tsx`（Task 1 的占位冒烟测试被 `auth.test.tsx` 与 `shell.test.tsx` 取代，避免断言已不存在的静态标题）

**Interfaces:**
- Produces（`uiStore.ts`）：`DialogName = 'guide'|'roadmap'|'contract'|'logout'`；`useUiStore` 状态 `toasts: { id: string; message: string }[]`、`dialog: DialogName | null`；动作 `pushToast(message)`（自动 3400ms 后移除）、`dismissToast(id)`、`openDialog(name)`、`closeDialog()`、`resetUi()`。
- Produces（`AppRoutes` from `src/router.tsx`，`App.tsx` 默认导出 `<BrowserRouter basename={BASE_URL 去尾部斜杠}><AppRoutes/></BrowserRouter>`）：本任务中 `RequireAuth` 渲染 `<Outlet/>`（Task 18 再包 AppShell）；受保护路由先用 `PlaceholderPage`（渲染 `<h1>{title}</h1>` 与 `<p data-testid="location">{pathname}{search}</p>`），路径 `/workspace`、`/library`、`/library/:itemId`、`/history`、`/settings`、`/account`、`*`（标题“页面未找到”）；`/login`、`/register` 受 `PublicOnly` 保护。`ToastHost` 全局渲染。
- 可访问名称约定（后续任务与 E2E 依赖）：登录页标题 `登录`、输入框标签 `邮箱` `密码`、提交按钮 `登录`、演示按钮 `使用演示账号登录`、注册链接 `还没有账户？注册`；注册页标题 `注册`、标签 `昵称` `邮箱` `密码` `确认密码`、提交按钮 `注册并进入`、登录链接 `已有账户？登录`。

- [ ] **Step 1: 写失败测试**

  `ui.test.tsx`：`Modal` 打开时 `getByRole('dialog')` 可见、按 Escape 调 `onClose`、关闭按钮可点；`ToastHost` 显示 `pushToast('已保存')` 并在推进 3400ms 后消失（假定时器）。

  `pages/auth.test.tsx`（`beforeEach`：清存储、重置 auth/settings/tasks/workspace/ui stores、`await useAuthStore.getState().bootstrap()`；用 `MemoryRouter initialEntries={[path]}` 渲染 `<AppRoutes/>`）：
  - 空表单提交登录 → 出现“请输入邮箱”“请输入密码”，不调用登录。
  - 在 `/login?redirect=%2Fhistory` 点“使用演示账号登录” → 等待 placeholder 标题“任务记录”与 `location` 为 `/history`；`useAuthStore.getState().user?.email === 'demo@xizhizhe.cn'`。
  - 错误密码提交 → 显示“邮箱或密码不正确”，停留登录页。
  - 注册：两次密码不一致 → 错误提示；合法输入（昵称、邮箱、8+ 密码）→ 等待 placeholder 标题“账户中心”且 `data-testid="location"` 为 `/account?welcome=1`；新用户 `history` 为空。
  - 守卫：未登录访问 `/settings` → 重定向登录页且之后用演示账号登录会回到 `/settings`（placeholder 标题“智能体管理”）；已登录访问 `/login` → 重定向 `/workspace`。
  - 登录页必须包含“演示账户与数据仅保存在当前浏览器，不会发送到服务器”和演示账号提示；不得出现 `ChatGPT`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/components/ui/ui.test.tsx src/pages/auth.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现 UI 基础与认证页面**

  - `Modal`：原生可访问对话框（遮罩 + `role="dialog" aria-modal="true" aria-labelledby`），打开时聚焦对话框 / 关闭按钮，Tab 焦点圈定，Esc 与点击遮罩关闭，关闭后恢复此前焦点；样式克制，无装饰英文标题。
  - `BrandMark`：复用演示包甘蔗标志 SVG path；`AgentIcon`：按 `icon` 映射 lucide `BookOpen / Bug / Sprout / Dna` 并使用 `--agent-color`。`Field` 封装 label + 控件 + 行内错误（`aria-describedby` / `role="alert"`）。`ToastHost` `role="status" aria-live="polite"`。
  - 登录 / 注册页：桌面双栏（左深森林绿品牌区含产品名、四个助手名、纯前端演示声明；右表单），窄屏单列；无英文眉题、无星光图标、无插画堆叠。表单 `noValidate`，自行校验；提交中禁用按钮；错误保留输入；登录成功按 `redirect`（仅接受以 `/` 开头且不以 `//` 开头的相对路径）跳转，否则 `/workspace`；演示登录同样处理 redirect；注册成功 `navigate('/account?welcome=1')`；`PublicOnly` 在 `ready` 用户存在时渲染 `<Navigate to="/workspace" replace/>`；`RequireAuth` 在 `loading` 时显示加载文本“正在载入…”、未登录时 `<Navigate to={`/login?redirect=${encodeURIComponent(pathname + search)}`} replace/>`。
  - `main.tsx` 在 `createRoot` 渲染前调用 `void useAuthStore.getState().bootstrap()`（避免 StrictMode 二次触发）；删除已被取代的 `src/App.test.tsx`。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/components/ui/ui.test.tsx src/pages/auth.test.tsx`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src && git commit -m "feat: add UI primitives, auth pages and route guards"
  ```

---

### Task 18: 应用外壳、导航、信息弹窗与退出流程

**Files:**
- Create: `src/stores/logoutFlow.ts`, `src/stores/reset.ts`, `src/components/layout/AppShell.tsx`, `src/components/layout/Sidebar.tsx`, `src/components/layout/Topbar.tsx`, `src/components/layout/LogoutConfirmDialog.tsx`, `src/components/dialogs/GuideDialog.tsx`, `src/components/dialogs/RoadmapDialog.tsx`, `src/components/dialogs/ContractDialog.tsx`, `src/components/dialogs/DialogHost.tsx`, `src/components/layout/shell.test.tsx`
- Modify: `src/router.tsx`（`RequireAuth` 内嵌 `<AppShell/>` 作为 layout route，所有受保护页面与 `*` 放在其 `<Outlet/>` 下）

**Interfaces:**
- Produces（`logoutFlow.ts`）：`hasUnsavedActivity(): boolean`（存在任意 `running` 或任一助手草稿 `trim()` 非空）；`requestLogout(): void`（无活动 → 立即 `useAuthStore.getState().logout()`；有活动 → `openDialog('logout')`）；`confirmLogout(): void`（关闭弹窗并 logout）。
- Produces（`reset.ts`）：`resetAllStores()`（内存重置 auth / settings / tasks / workspace / ui；测试与外壳使用）。
- 可访问名称约定：侧栏按钮 `开启新的研究`、链接 `资料与知识` `任务记录`（含数量）`账户中心` `智能体管理`、`了解能力规划`、助手按钮以其业务名称命名；顶栏按钮 `打开导航`、`打开账户菜单`、`使用指南`；账户菜单项 `账户中心` `我的任务` `个人配置` `退出登录`；弹窗关闭按钮 `关闭`、确认按钮 `知道了`；退出确认按钮 `取消` 与 `确认退出`。

- [ ] **Step 1: 写失败测试**（`shell.test.tsx`：准备 `authStore` 为 `ready` + demo 用户资料、settings 默认、`tasksStore.history` 2 条，`workspaceStore.loadForUser`；渲染 `MemoryRouter initialEntries={['/workspace']}` 的 `<AppRoutes/>`）

  - 侧栏显示品牌“西智蔗”、`开启新的研究`、`资料与知识`、`任务记录` 与数量 2、四个助手名称、`了解能力规划`、`账户中心`、`智能体管理`；不出现英文装饰眉题（如 `RESEARCH AGENTS`）。
  - `settingsStore` 启用列表不含 B 后重新渲染：侧栏不含“病虫害识别预警”；顶栏保存状态：`tasksStore.saveStatus = 'error'` 时显示“保存失败”，正常显示“本机已保存”；顶栏无 `V0.4` / `V0.5` 徽标。
  - 点击 `使用指南` → dialog 出现标题“在专业知识中，找到下一步。”；关闭后消失。点击 `了解能力规划` → 标题“专业能力，持续生长。”。通过 `useUiStore.getState().openDialog('contract')` → 标题“一个工作台，四个独立接口”且含请求 JSON 示例。指南 / 能力规划 / 接口约定文案不含 `ChatGPT`、“云端同步”，并含“演示数据”或“流程演示”说明。
  - 路由：点击 `任务记录` → placeholder 标题“任务记录”、面包屑含“任务记录”；`我的任务` / `个人配置` 菜单能导航到 `/history` / `/settings`；`账户中心` 导航到 `/account`。
  - 账户菜单：点击 `打开账户菜单` 显示昵称与邮箱及菜单项，Escape / 外部点击关闭；`aria-expanded` 正确切换。
  - 移动抽屉：点击 `打开导航` 后 `aria-expanded="true"` 且侧栏可见（加 `open` 状态类或 data 属性），点击遮罩或按 Esc 关闭。
  - 退出流：无草稿时点 `退出登录` → 变为 unauthenticated 并显示登录页标题；先 `setDraft('A','草稿')` 再点 `退出登录` → 出现 dialog 标题“退出当前账户？”，点 `取消` 后仍登录且草稿保留；再次退出点 `确认退出` → 退出且 `workspace.drafts.A === ''`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/components/layout/shell.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现外壳与弹窗**

  - `AppShell` 桌面为固定深森林绿侧栏（约 248px）+ 右上方白色顶栏 + 主内容区；`< 900px` 侧栏变抽屉（遮罩 + `aria-expanded`）；`DialogHost` 与 `LogoutConfirmDialog` 挂在根节点；主内容区最大宽度约 1100px，保持更紧凑以容纳结果。
  - `Sidebar`：`开启新的研究` 调 `workspaceStore.newSession()` 并 `navigate('/workspace')`、关闭移动抽屉；任务记录显示 `tasksStore.history.length`；助手列表过滤 `settings.enabled_agents` 且按 `AGENTS` 顺序，点击某个启用助手调 `setActiveAgent(id)`、`navigate('/workspace')` 并关闭移动抽屉；`了解能力规划` 打开 `roadmap` 弹窗；底部不放宣传卡片，只保留轻量入口与账户区。
  - `Topbar`：面包屑映射 研究工作台 / 资料与知识 / 任务记录 / 智能体管理 / 账户中心；保存状态来自 `tasksStore.saveStatus` + 已登录：“本机已保存”或“保存失败”；`使用指南` 打开 `guide`；账户菜单用 `profile.display_name` 首字作头像，不使用 `Admin` 别名；`退出登录` 调 `requestLogout()`；无版本徽标。
  - 三个信息弹窗文案按设计文档 6.10 更新（数据仅本机、四助手说明、协作说明、当前为流程演示等）；`ContractDialog` 展示设计文档 7 的请求 / 响应 JSON 示例。`LogoutConfirmDialog` 标题“退出当前账户？”，说明包含“运行中的任务”和“输入草稿”，按钮 `取消` / `确认退出`。
  - `resetAllStores()` 依次重置 auth（不调用 authService，仅清内存）、settings、tasks、workspace（先 `abortAll()` 再 `reset()`）、ui；只被测试与顶层 UI / 同步逻辑调用，任何 store 文件不得反向导入 `reset.ts`（避免循环依赖）。`authStore.logout` 自身按 Task 13/14 负责重置 settings / tasks / workspace，不依赖 `resetAllStores`。

- [ ] **Step 4: 运行测试与回归**

  Run: `npx vitest run src/components/layout/shell.test.tsx src/pages/auth.test.tsx`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src && git commit -m "feat: add app shell, navigation, dialogs and logout flow"
  ```

---

### Task 19: 结果渲染组件（四类领域、协作汇总、复制降级）

**Files:**
- Create: `src/domain/formatting.ts`, `src/domain/formatting.test.ts`, `src/components/results/ResultCard.tsx`, `src/components/results/EvidenceList.tsx`, `src/components/results/NeedsInput.tsx`, `src/components/results/LiteratureResult.tsx`, `src/components/results/PestResult.tsx`, `src/components/results/VarietyResult.tsx`, `src/components/results/GenomeResult.tsx`, `src/components/results/TeamResult.tsx`, `src/components/results/ResultCard.test.tsx`

**Interfaces:**
- Produces（`formatting.ts`）：`formatResultText(result: AgentResult): string`（开头 `[西智蔗 · 流程演示]`，依次标题、摘要、各 `sections` 的“标题\n正文”，有引用时追加 `引用来源：` 列表，结尾 `演示数据，未调用真实服务，非科研结论。`）；`formatFileSize(bytes: number): string`；`formatBeijingTime(iso: string): string`（`timeZone: 'Asia/Shanghai'`，两位月日与时分）。
- Produces（`ResultCard.tsx`）：`interface ResultCardProps { result: AgentResult; compact?: boolean; imagePreviewsByRequest?: Record<string, ImagePreview[]>; }`。默认导出 / 具名导出 `ResultCard`，组件自行渲染助手头部、主体、证据、页脚与复制按钮。
- 无英文眉题、无星光图标；标签固定包含 `流程演示` 与页脚 `演示数据 · 未调用真实服务 · 非科研结论`。

- [ ] **Step 1: 写失败测试**

  `formatting.test.ts`：文本以 `[西智蔗 · 流程演示]` 开头、包含标题 / 摘要 / section 标题与正文 / evidence 的 `label` 与 `locator`、以免责声明结尾；无 evidence 时不出现“引用来源：”；`formatFileSize(512) === '512 B'`、`formatFileSize(1536) === '1.5 KB'`。

  `ResultCard.test.tsx`（用 Task 5/6 的构建器生成真实结果，外层包 `MemoryRouter`；必要时传入 `imagePreviewsByRequest`）：
  - 公共：`getByText('流程演示')`、页脚免责声明存在；`result.title/summary` 可见；无证据结果显示“本条为流程演示，无真实证据。”；有证据的文献检索显示指向 `/library/lit-02` 的链接（`getByRole('link', { name: /黑穗病/ })` 的 `href` 为 `/library/lit-02`）。
  - 文献：a1 列表显示条目标题与相关度；a2 显示“研究问题 / 主要发现”等；a3 渲染 `<table>`（对比维度行数与列头）；a4 显示主题与参考条目。
  - 病虫害：b2 诊断卡显示候选诊断列表（含“%”置信度）、风险等级（低 / 中 / 高）、建议动作；b1 传入 `imagePreviewsByRequest: { [b1.request_id]: [{ name: 'leaf.jpg', previewUrl: 'blob:x' }] }` 时出现 `img` 且 `alt` 含“本地预览”；b3 风险卡显示影响因素（有利 / 不利 / 中性）与监测建议。
  - 品种：c1 显示示例品种名、性状表与适宜区域；c2 显示对比表（列头为示例品种名）；c3 显示排名、匹配度分数与“示例”声明。
  - 基因组：d1 显示回显的参考版本与基因 ID、注释与同源表；d2 显示长度 / GC% 统计、特征 / 基序、模型分值与示例说明。
  - 协作：team_summary 显示标题、highlights、missing（若有）、`<details>` 汇总 `查看 3 项子任务详情`；展开前分支卡片不可见，点击后可见 3 个分支内容；失败分支显示提示文本。
  - `needs_input`：显示“还需补充”及缺失标签列表，不渲染伪造表格 / 数字。
  - 复制：stub `navigator.clipboard.writeText` resolved → 点击复制按钮传入 `formatResultText(result)` 且出现 toast“已复制演示结果”；stub rejected 且无 clipboard → 出现标题“复制演示结果”的 dialog 与只读 textarea（值等于文本）。
  - 结构约束：渲染结果中不出现 `RESEARCH, ROOTED`、`SACCHARUM`、`LITERATURE` 等装饰英文。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/domain/formatting.test.ts src/components/results/ResultCard.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现结果组件**

  `ResultCard` 按 `data.type` 分发到子组件；`PestResult` 从 `imagePreviewsByRequest?.[result.request_id]` 取本地预览图（无预览时不显示破图，仅显示条件摘要）；`TeamResult` 的每个分支 `<details>` 内以 `compact` 的 `ResultCard` 递归渲染（透传 `imagePreviewsByRequest`），失败 / 取消分支显示 `message`。样式遵循设计令牌：白底细边框面板、紧凑排版、表格可横向滚动、置信度 / 匹配度 / 风险分用“文字 + 进度条”，颜色仅辅助。复制按钮用 `navigator.clipboard?.writeText`；失败或无 API 时打开本地 `Modal` 展示只读 textarea 并提示“请选择上方文字并复制”。证据列表用 React Router `Link` 跳 `/library/:itemId`。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/domain/formatting.test.ts src/components/results/ResultCard.test.tsx`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/domain/formatting.ts src/domain/formatting.test.ts src/components/results && git commit -m "feat: add structured domain result components"
  ```

---

### Task 20: 研究工作台（一）— 输入区、意图导图、协作条件、欢迎态

**Files:**
- Create: `src/pages/WorkspacePage.tsx`, `src/components/workspace/Composer.tsx`, `src/components/workspace/DomainFields.tsx`, `src/components/workspace/AttachmentChips.tsx`, `src/components/workspace/IntentGuide.tsx`, `src/components/workspace/TeamConditions.tsx`, `src/components/workspace/WelcomePanel.tsx`, `src/components/workspace/submitMessages.ts`, `src/pages/workspace-input.test.tsx`
- Modify: `src/router.tsx`（`/workspace` 指向真实 `WorkspacePage`），`src/pages/auth.test.tsx`（把“登录后重定向到 `/workspace`”的断言从 placeholder 改为真实工作台标题 `文献查询分析` 或顶栏面包屑 `研究工作台`）

**Interfaces:**
- Produces（`submitMessages.ts`）：`SUBMIT_FAILURE_MESSAGES: Record<SubmitFailureReason,string>`——`empty: '请先输入研究问题。'`、`needs_route: '请点击导图中的一个专业助手，确认本次任务方向。'`、`busy: '当前任务还在进行，请稍后再试。'`、`readonly: '该助手已停用，请先在智能体管理中启用后再继续提问。'`、`invalid_sequence: '序列仅支持 A、T、G、C、N 碱基。'`、`confirm_transfer: '已填写其他助手的专用资料。请点选目标助手确认，仅转交问题文字。'`。
- 可访问名称：组合框 `研究问题`（textarea）；按钮 `提交问题` / `取消任务`、`添加资料` 或 `添加照片`（B）、`新建会话`、`恢复自动判断`、`填入示例条件`、能力标签按钮以标签命名、助手选择按钮以助手名命名；附件移除按钮 `移除{name}`；隐藏文件输入 `type="file"`。

- [ ] **Step 1: 写失败测试**（`workspace-input.test.tsx`：helper 重置 stores、`authStore` 设为 demo 用户 ready、settings 默认、`await useWorkspaceStore.getState().loadForUser(user.id, settings)`、`tasksStore.setState({history:[],saveStatus:'saved'})`；渲染 `MemoryRouter initialEntries={['/workspace']}` 内的 `WorkspacePage`；`TIMINGS` 置 0）

  1. 显示当前助手名称“文献查询分析”、说明文字、能力标签 `文献检索 / 文献精读 / 对比分析 / 研究综述`、`新建会话`、推荐提问 4 条、`多助手协作示例` 3 条；示例标签分别为 `2 个助手`、`3 个助手`、`4 个助手`。
  2. 输入“检索甘蔗黑穗病文献，并推荐抗病品种”：意图导图出现“识别到 2 个子任务”，显示两个分支的助手名 / 能力 / 子问题文本；协作条件区出现 C 的 `种植地区 / 栽培条件 / 选择目标`，不出现 A/B/D 字段；点击某一分支（如 品种查询与推荐）后导图变为 `手动指定 · 品种查询与推荐` 且出现 `恢复自动判断`；点击恢复回到 2 个子任务。
  3. 输入示例 2（呈现 B、A、C 三个分支），在协作条件区填写 C.goal 为“高糖”，点击 `填入示例条件` → `inputs.C.location === '广西崇左'`、`conditions === '旱地、机械化种植'`、`goal` 仍为“高糖”；B 分支的 `location/stage` 被填入；输入框中的示例文本未被改动。
  4. 能力切换与专用字段：切到“病虫害识别预警”显示 `所在地区` 与 `生育阶段` 下拉（含 6 个阶段）；切到“品种查询与推荐”显示三字段；切到 D 并选“序列分析”显示 `待分析序列` textarea（`maxLength=20000`），选“基因查询”显示 `参考基因组 / 版本` 与 `基因 ID`。
  5. 附件：选择 6 个文件 → chips 5 个、出现 toast 含 `5`；点击 `移除{name}` 减少一个；B 助手按钮文字为 `添加照片`。
  6. 提交失败提示：空提交 → toast “请先输入研究问题。”；输入“今天天气怎么样”提交 → toast “请点击导图中的一个专业助手，确认本次任务方向。” 且无任务；D 序列分析输入非法序列 `ATGXZ` 和问题 → toast “序列仅支持 A、T、G、C、N 碱基。” 且无任务。
  7. 空输入导图显示“意图分析”与提示；“今日天气”类输入显示“请补充研究目标，或点选下方助手”；点选“品种查询与推荐”按钮 → 导图显示 `手动指定`。
  8. `Ctrl + Enter` 在问题框内提交（用合法单助手问题，等待 `tasksStore.history` 增加 1 条）。
  9. 禁用助手过滤：settings 启用 `['A','C']` → 意图导图和助手按钮不含 B/D；示例计数：ex2 显示 `2 个助手`，ex3 显示 `2 个助手`（A、C）。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/pages/workspace-input.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现工作台输入区**

  - 顶部紧凑标题区：`<h1>{agent.name}</h1>` + 说明 + `新建会话` 按钮；无 Hero、无装饰插画。能力标签按钮 `aria-pressed`，点击 `setCapability(activeAgent, cap)`；若草稿非空则手动选择同步（store 已处理 `picked.cap`）。`新建会话` 调 `newSession()` 并聚焦问题框。
  - `Composer`：textarea 标签 `研究问题`，值取 `drafts[activeAgent]`，`onChange` 调 `setDraft`；占位符“直接提问，例如：广西崇左的旱地适合种什么甘蔗品种？”；`maxLength=12000`；`Ctrl/⌘+Enter` 调提交函数；域名 `getFieldSpecs(activeAgent, capByAgent[activeAgent])` 渲染在 textarea 上方的专用字段区（`DomainFields`，label 使用 `htmlFor` 绑定）；附件按钮按助手切换 `添加照片` / `添加资料`，隐藏 file input 的 `accept` 为 B：`image/*`，其他：`.pdf,.txt,.md,.csv,.tsv,.fasta,.fa,image/*`；选择后 `addAttachments`，`skipped > 0` 时 toast `最多添加 5 个附件，超出部分已忽略。`；`AttachmentChips` 显示缩略图（有 `previewUrl` 且图片时）或文件图标、名称与 `移除{name}`；提交按钮：`running[activeAgent]` 存在时文字 `取消任务` 并调用 `cancel(activeAgent)`，否则 `提交问题`；提交调用 `submit()`，失败时 `pushToast(SUBMIT_FAILURE_MESSAGES[reason])`；提示行含“按问题自动分流”“流程演示”与 `Ctrl / ⌘ + Enter`。
  - `IntentGuide`：用 `planRoute({ query: draft, activeAgent, activeCap, picked, enabledAgents: settings.enabled_agents })` 派生（`useMemo`）；按设计文档 6.3 渲染单方向 / 手动 / 多方向分支条 / 无命中 / 空状态；多方向分支条按钮点击 `pickRoute(step.id, step.cap)`；单助手 / 空状态时始终显示启用助手按钮（名称 + 图标，`aria-pressed`），点击 `pickRoute(id)`。
  - `TeamConditions`：仅当 `plan.ids.length > 1` 渲染；标题“协作条件”，说明“各分支只使用自己的条件；未填写的分支会返回‘还需补充’。”；每个 `step` 若 `getFieldSpecs(step.id, step.cap)` 非空则渲染分组（`<fieldset>` + `<legend>` 助手名·能力名）复用 `DomainFields` 与 `setInput(step.id, ...)`；对 b1 提供小组内 `添加照片` 按钮与文件输入（写入 `attachmentsByAgent.B`）；顶部按钮 `填入示例条件` 调 `fillSampleConditions(plan.steps)`（`plan.steps` 为空时用 `decompose` 的 steps；由页面传入 `plan.steps`）。
  - `WelcomePanel`：仅当 `sessions[activeAgent].length === 0 && !viewing` 时渲染；左侧当前助手 4 条推荐按钮（点击 `setDraft(activeAgent, prompt)` 并聚焦问题框）；右侧“多助手协作示例”3 条：计数用 `decompose(example, settings.enabled_agents).steps.length` 动态计算，按钮显示 `${n} 个助手` 与示例文本，点击填入草稿并聚焦；支持窄屏堆叠。Task 21 之前页面底部放 `<div data-testid="results-placeholder" />`。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/pages/workspace-input.test.tsx`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src && git commit -m "feat: add workspace input, intent guide and collaboration conditions"
  ```

---

### Task 21: 研究工作台（二）— 消息、单助手结果、协作进度与汇总、只读查看

**Files:**
- Create: `src/components/workspace/MessageList.tsx`, `src/components/workspace/TeamProgress.tsx`, `src/components/workspace/ViewingNotice.tsx`, `src/pages/workspace-flow.test.tsx`
- Modify: `src/pages/WorkspacePage.tsx`

**Interfaces:**
- Produces：`TeamProgress({ run }: { run: TeamRun })`；阶段标题映射：`planning → '正在拆解任务'`、`working → '并行处理 · 已完成 k / N'`、`merging → '正在汇总各分支'`、`done → '协作结束 · 已完成 k / N'`；分支状态标签：`queued→待调用`、`running→调用中`、`completed→已完成`、`failed→失败`、`cancelled→已取消`。
- 页面内容区顺序：提示条（只读查看态）→ 消息列表 / 欢迎态 / 协作进度 → 空。只读态时全部输入控件与提交按钮禁用。

- [ ] **Step 1: 写失败测试**（`workspace-flow.test.tsx`，渲染方式同 Task 20，必要时 mock `navigator.clipboard`）

  1. **单助手展示**：输入“检索甘蔗黑穗病文献”并提交 → user 消息可见；等待结果 `article` 出现（`getByRole('article')` 或 `getByLabelText('演示结果')`），含 `文献检索`、示例文献条目与 `/library/lit-02` 链接；`任务记录` store 中任务 completed；结果头部含“流程演示”，页脚含“演示数据 · 未调用真实服务 · 非科研结论”。
  2. **取消单任务**：`TIMINGS.agentDelayMs = 60`；提交后按钮变为 `取消任务`；点击后等待出现“任务已取消，可重新输入问题。”提示行，任务 cancelled，按钮恢复 `提交问题`。
  3. **协作进度组件**：直接渲染 `TeamProgress`（构造 `TeamRun`：phase `working`、2 个分支一个 completed 一个 running、一个 queued 的三分支用例）断言“并行处理 · 已完成 1 / 3”、各分支状态文案与子问题文本；其他阶段逐一断言标题。
  4. **三助手协作端到端（UI）**：点击示例 2 → 点击 `填入示例条件` → 验证 C 的字段输入框有“广西崇左” → 点击 `提交问题`；等待汇总结果：标题含 `综合回答`、`查看 3 项子任务详情` 的 `<details>` 存在；展开后可见 3 个分支的领域内容（如“文献检索”“症状研判”“适种推荐”或对应助手名）；`tasksStore.history[0].agent_name === '多助手协作 · 3 项'`；`teamRuns` 已清空。
  5. **不填条件的汇总**：点击示例 2 直接提交 → 等待汇总摘要出现“还需核对或补充”；展开子任务详情可见 `B`、`C` 分支的“还需补充”卡片；不出现伪造的品种推荐数字（如无 `variety_recommend` 表格）。
  6. **b1 本地图片预览**：切到 B / 图片识别，添加图片文件（stub File 带 `type:'image/png'`），填写地区、阶段、问题并提交 → 结果卡出现 `img` 且 `alt` 含“本地预览”；若未添加图片（仅文字）→ `needs_input` 卡片显示“田间照片”。
  7. **只读查看禁用助手任务**：向 `tasksStore` 写入已完成 D 任务，settings 启用 `['A','B','C']`；`useWorkspaceStore.getState().openTask(id)` 后渲染 `WorkspacePage` → 页面显示结果卡（基因档案等），显示提示“该助手已停用，请先在智能体管理中启用后再继续提问”与“前往智能体管理”按钮，textarea、`提交问题` 按钮 `disabled`；点击页面顶部 `新建会话` 后回到启用助手（activeAgent 为 A，只读态消失）。
  8. **恢复历史协作任务**：种子 demo 登录（或 `openTask` 协作任务）→ 工作台显示 user 消息与 `TeamResult` 汇总（标题“综合回答”与 3 个已完成分支详情）。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/pages/workspace-flow.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现消息区与只读态**

  - `WorkspacePage` 合并 `sessions[activeAgent]`：`user` 气泡（文本 + 附件数提示 `附件 N 个 · 仅记录文件名（本地预览）`）；`pending` 若存在运行中的 `teamRuns[activeAgent]` 则紧跟 `<TeamProgress run={...}/>`（不显示单助手等待行），否则显示加载指示 + “正在整理演示任务…”；`assistant` 渲染 `<ResultCard result={msg.result} imagePreviewsByRequest={imagePreviews} />`；`notice` 渲染提示行。消息区在提交后 / 结果更新后滚动到底部（`useEffect` 依赖最后一条消息）。
  - 只读态：`viewing?.readOnly` 时显示 `ViewingNotice`（含“前往智能体管理”按钮 `navigate('/settings')`），并在 `Composer` / `DomainFields` / `TeamConditions` / 提交按钮上禁用交互；欢迎态隐藏。
  - 当没有消息、非只读、非运行中时显示 `WelcomePanel`；有消息后隐藏。结果展示不使用英文眉题 / 星光图标；整个页面在 390px 下无横向溢出（表格自身滚动）。
  - 保留顶部意图导图条可见（运行中仍显示）；提交后若自动切换到其他助手，页面跟随 `activeAgent` 更新；结果 URL links 由 `ResultCard` 处理。

- [ ] **Step 4: 运行测试与回归**

  Run: `npx vitest run src/pages/workspace-flow.test.tsx src/pages/workspace-input.test.tsx`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/pages src/components/workspace && git commit -m "feat: render workspace conversation, team progress and results"
  ```

---

### Task 22: 资料与知识（列表、搜索筛选、详情、助手入口）

**Files:**
- Create: `src/pages/LibraryPage.tsx`, `src/pages/LibraryDetailPage.tsx`, `src/pages/library.test.tsx`
- Modify: `src/router.tsx`（`/library`、`/library/:itemId` 指向真实页面）

**Interfaces:**
- 可访问名称：搜索框 `搜索示例资料`；分类按钮文本 `全部`、`文献与研究证据`、`植保与田间资料`、`品种与区域试验`、`基因组与序列数据`（可带数量如 `文献与研究证据 4`，测试用正则匹配）；卡片为链接且名称为资料标题；详情返回链接 `返回资料与知识`；关联助手按钮 `打开${agent.name}`。

- [ ] **Step 1: 写失败测试**（`library.test.tsx`：`MemoryRouter initialEntries={[path]}` 渲染含 `/library`、`/library/:itemId`、`/workspace` 占位路由的测试路由；使用真实本地 `LibraryService`，等待异步加载）

  1. `/library`：标题“资料与知识”、提示含“示例资料”；初始显示 16 个资料链接；点击 `品种与区域试验` 后只显示 4 条且均属于 C；点击 `全部` 恢复 16 条。
  2. 搜索：输入 `SspDemo01G00042` → 显示含 `SspDemo01G00042` 的条目（`genome-02`），其余隐藏；清空后恢复；选择 `文献与研究证据` 并搜 `黑穗病` → 只显示含 `lit-02` 的链接；搜索 `不存在xyz` → 显示“没有匹配的示例资料”与 `清除筛选` 按钮，点击后恢复全部。
  3. 点击 `lit-02` 卡片 → 详情显示该标题、`typeLabel` 示例文献、来源 / 年份、正文段落、标签、示例提示；按钮 `打开文献查询分析` 点击后导航到 `/workspace` 且 `workspace.activeAgent === 'A'`（若 A 未被禁用）。
  4. 直接访问 `/library/unknown-id` → 显示“未找到该示例资料”与 `返回资料与知识` 链接；点击回到 `/library`。
  5. 若当前助手被禁用（settings 启用 `['B','C','D']`，条目为 A 类）→ 关联助手按钮禁用并显示“该助手已停用”（不跳转）。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/pages/library.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现资料库页面**

  - `LibraryPage`：标题区“资料与知识”+ 说明“为专业判断整理来源，让每项研究保留依据。”；提示条含“以下均为示例资料…不代表真实文献、品种档案或数据库记录。”；`localServices.library.list({ domain, query })` 异步加载（带加载态）；搜索框受控，输入直接触发查询；分类按钮 `aria-pressed`；资料行 / 卡片 `Link` 到 `/library/:id`，展示 typeLabel 标签、标题、摘要、tags；空态 + 清除筛选。视觉：紧凑列表布局、无英文眉题、无装饰引语。
  - `LibraryDetailPage`：`useParams` → `localServices.library.get(id)`；加载态 / 未找到态；详情含返回链接、typeLabel 与示例标签、h1 标题、来源 / 年份 meta、摘要、正文 `content` 分段与 bullets、tags、示例声明；“打开{agent.name}”按钮：若助手启用，`useWorkspaceStore.getState().newSession()`? 不需要清会话；调用 `setActiveAgent(agent.id)` 后 `navigate('/workspace')`；若停用则禁用并提示。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/pages/library.test.tsx`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/pages src/router.tsx && git commit -m "feat: add mock library pages"
  ```

---

### Task 23: 任务记录页（筛选、打开、只读查看停用助手任务）

**Files:**
- Create: `src/pages/HistoryPage.tsx`, `src/pages/history.test.tsx`
- Modify: `src/router.tsx`（`/history` 指向真实页面），`src/pages/auth.test.tsx`（该页替换 placeholder 后，重定向到 `/history` 的断言改为真实页面标题“任务记录”，不再依赖 `data-testid="location"`）

**Interfaces:**
- 可访问名称：筛选按钮 `全部任务` 与四个助手名称；列表项为按钮（名称包含问题文本）；状态标签文本固定 `处理中 / 演示完成 / 部分完成 / 已取消 / 未完成`；空态按钮 `前往研究工作台`。
- `taskStatusLabel(task: Task): string` 由本页导出或放在 `domain/formatting.ts`。

- [ ] **Step 1: 写失败测试**（`history.test.tsx`：设置 auth ready + demo 用户、settings 默认、`tasksStore.history` 夹具、`workspaceStore.loadForUser`；渲染 `MemoryRouter initialEntries={['/history']}` 下的完整 `<AppRoutes/>`（此时外壳、工作台、资料库页面均已就绪）；`TIMINGS` 置 0）

  1. 空状态：显示标题“任务记录”、空态“每一次探索，都值得留下。”与 `前往研究工作台`；点击进入工作台。
  2. 列表与筛选：历史含 A 单任务（completed，query 含“黑穗病文献”）、3 分支协作任务（agent_id A、steps B/A/C、completed）、B 单任务（failed）、C 单任务（completed，steps 中一个 failed）、D 单任务（cancelled，query 含“基因”）。默认全部 5 条；点 `病虫害识别预警` → 显示 B 单任务 + 协作任务（参与分支）；点 `品种查询与推荐` → 也是这两条；点 `文献查询分析` → A 单任务 + 协作任务；状态标签分别为 `演示完成`、`部分完成`、`未完成`、`已取消`、`部分完成`（按夹具实际断言）；时间为北京时间格式（含 `:`）。
  3. 点击已完成 A 单任务 → 导航到工作台并显示其结果卡片（`article` 出现，query 文本与示例文献）；`workspace.activeAgent === 'A'`、`viewing` 为 `{ taskId, readOnly:false }`。
  4. 点击协作任务 → 工作台显示汇总结果（`综合回答`）与可展开的分支详情。
  5. 停用助手只读：settings 启用 `['A','B','C']`（D 停用），点击 D 的 cancelled 任务 → 任务列表仍显示 D 记录；打开后工作台显示提示“该助手已停用，请先在智能体管理中启用后再继续提问”、输入控件 / `提交问题` 禁用、结果 / 说明区可见；点击工作台内 `新建会话` → 回到启用助手（activeAgent 为默认 A）。
  6. 运行中任务：向 history 手动放入 `status:'running'` 的任务（对应助手无运行 controller）→ 列表显示 `处理中`；点击后出现 toast“该助手仍有任务正在运行，请稍后查看记录。”并停留 `/history`。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/pages/history.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现任务记录页**

  页面标题“任务记录”+ 说明（归属账户、最近 100 条、北京时间）；筛选按钮由 `['all', ...ALL_AGENT_IDS]` 生成，协作任务匹配 `task.agent_id === f || task.steps?.some(s => s.id === f)`；列表项为按钮，显示 `AgentIcon`、query（单行截断）、`agent_name || agent.name` 与 `formatBeijingTime(created_at)`、状态标签（协作显示 `agent_name` 已是“多助手协作 · N 项”）；点击调用 `openTask(task.request_id)`：`ok` → `navigate('/workspace')`；`running` → toast；`missing` 忽略。无搜索 / 删除 / 导出 / 收藏按钮。空态复用现有文案 + 按钮。视觉为紧凑行列表，无装饰英文眉题。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/pages/history.test.tsx`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/pages src/router.tsx && git commit -m "feat: add task history page"
  ```

---

### Task 24: 智能体管理页（偏好 + 只读服务状态）

**Files:**
- Create: `src/pages/SettingsPage.tsx`, `src/pages/settings.test.tsx`
- Modify: `src/router.tsx`（`/settings` 指向真实页面）

**Interfaces:**
- 可访问名称：标题 `智能体管理`；下拉 `默认助手`；开关 `启用${agent.name}`（`role="switch"`）；按钮 `保存偏好`、`重新载入`、`接口约定`、`能力规划`；每个助手只读展示名称、版本、能力、预留接口地址（如 `/api/agents/a/run`）与状态 `流程演示 · 未接入真实服务`。

- [ ] **Step 1: 写失败测试**（`settings.test.tsx`：auth ready、settings 默认、`tasksStore` 空、workspace load；`MemoryRouter` 下渲染含 `SettingsPage`、`AppShell` 的完整 `AppRoutes`（便于验证侧栏联动）；`localStorage` 清空）

  1. 渲染：标题“智能体管理”、顶部提示含“配置保存到当前账户”与“本服务接口…预留”（断言含“演示”/“预留”关键字即可）；4 个开关（`getByRole('switch', { name: '启用文献查询分析' })` 等）均选中；`默认助手` 选项为四个助手且当前为 A；存在 4 段只读信息：版本 `0.2`、能力标签、`/api/agents/a/run`、`流程演示 · 未接入真实服务`；**不存在**可编辑的“服务接口地址 / 版本 / 显示名称”输入框（`queryByRole('textbox', { name: /接口|版本|显示名称/ })` 为 null）。
  2. 停用 B 并保存：点击 `启用病虫害识别预警` → 取消选中；点 `保存偏好` → toast“偏好已保存”，`settingsStore.settings.enabled_agents` 为 `['A','C','D']` 且持久化；侧栏不再出现“病虫害识别预警”；随后关闭 C 的开关但不保存，点击 `重新载入` → C 的开关恢复为选中（丢弃未保存修改）。
  3. 保底一个：在只剩 A 启用时尝试关闭 `启用文献查询分析` → 开关保持选中并出现 toast“至少保留一个启用的专业助手。”，`enabled_agents` 不变。
  4. 默认助手自动切换：默认 A 时关闭 A（仍有 B/C/D 启用）→ `默认助手` 值自动变为 B（首个仍启用助手），页面出现提示“默认助手已切换为 病虫害识别预警”；保存成功且 `default_agent === 'B'`、启用列表不含 A。
  5. 保存后工作区回退：先让 `workspace.activeAgent === 'B'`；在本页停用 B 并保存后，`workspace.activeAgent` 变为 `settings.default_agent`（若 B 是默认则变为新的默认）。
  6. 弹窗：点 `接口约定` → dialog 标题“一个工作台，四个独立接口”；关闭后点 `能力规划` → dialog 标题“专业能力，持续生长。”。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/pages/settings.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现智能体管理页**

  页面状态为本地 `draft`（初始复制 `settingsStore.settings`）：开关用 `role="switch"` + `aria-checked` + 名称；关闭开关逻辑：若启用数为 1 且要关闭 → toast 阻止；否则更新 `enabled_agents` 并保持 `AGENTS` 顺序；若 `default_agent` 被移出启用 → 设为 `enabled_agents[0]` 并设置提示；`默认助手` `<select>` 选项只列启用助手。卡片：图标 + 名称 + 只读版本标签 + 状态标签 + 能力 chips + 只读 `接口地址：{endpoint}`；禁用卡片视觉弱化；无任何可编辑的名字 / 版本 / 地址输入。保存：调用 `settingsStore.save(userId, draft)`，成功 toast“偏好已保存”，如当前 `workspace.activeAgent` 不在新启用列表且不处于只读查看 → `setActiveAgent(saved.default_agent)`；失败 toast“偏好保存失败，请重试。”。`重新载入` 用 store 最新值重置 draft。弹窗通过 `useUiStore.getState().openDialog('contract' | 'roadmap')`。视觉遵循令牌、无英文眉题。

- [ ] **Step 4: 运行测试**

  Run: `npx vitest run src/pages/settings.test.tsx`。Expected: PASS。

- [ ] **Step 5: 提交**

  ```bash
  git add src/pages src/router.tsx && git commit -m "feat: add agent settings page"
  ```

---

### Task 25: 账户中心、退出入口与跨标签页会话同步

**Files:**
- Create: `src/pages/AccountPage.tsx`, `src/pages/account.test.tsx`, `src/hooks/useSessionSync.ts`, `src/hooks/useSessionSync.test.tsx`
- Modify: `src/router.tsx`（`/account` 指向真实页面），`src/App.tsx`（`AppRoutes` 调用 `useSessionSync()`），`src/pages/auth.test.tsx`（注册成功跳转断言由 placeholder 的 `data-testid="location"` 改为真实账户页标题“账户中心”+ 欢迎提示“您的个人空间已建立”）

**Interfaces:**
- Produces（`useSessionSync`）：`useEffect` 监听 `window` 的 `storage` 事件（`event.key === STORAGE_KEYS.session || event.key === null`）→ `useAuthStore.getState().syncFromExternalSession()`。
- 可访问名称：标题 `账户中心`；表单标签 `昵称` `登录邮箱` `所属单位` `研究方向`；按钮 `保存资料`、`退出登录`；侧栏链接按钮 `我的任务`、`我的智能体配置`。

- [ ] **Step 1: 写失败测试**

  `account.test.tsx`（`beforeEach` 清存储、重置 stores、`bootstrap()`、`loginDemo()`；`TIMINGS` 置 0；`MemoryRouter initialEntries={['/account']}` 渲染含 `AppRoutes`）：
  1. 概览显示昵称“演示用户”、邮箱、标签“演示账户 · 本机保存”、最近任务数 2、`4` 个助手入口；表单预填资料，`登录邮箱` 为 `readOnly`；不出现 `ChatGPT` / “云端”。
  2. 修改昵称为“李研究员”、单位“示例甘蔗研究所”、方向“抗病育种”，点击保存 → toast“个人资料已保存”，`authStore.user` 更新；`logout()` 后重新 `loginDemo()`（或直接检查 accounts 存储）昵称持久化；空昵称保存 → 行内错误“请输入昵称”，不调用更新、输入内容保留。
  3. 资料保存失败保留输入：`vi.spyOn(Storage.prototype, 'setItem').mockImplementationOnce(() => { throw new Error('quota'); })` 后修改昵称并保存 → 出现错误提示且输入框仍为修改后的值，`authStore.user.display_name` 未变。
  4. 欢迎提示：`initialEntries={['/account?welcome=1']}` 时出现“您的个人空间已建立”与“纯前端演示版本”提示；无 `welcome` 参数时不出现。
  5. 侧栏按钮：`我的任务` 导航 `/history`，`我的智能体配置` 导航 `/settings`；本页 `退出登录` 在无草稿时直接退出并显示登录页标题。
  6. 内容与 AI 痕迹：页面不出现“ChatGPT”“云端同步”“导入旧版”；没有英文装饰眉题。

  `useSessionSync.test.tsx` / store 级测试：
  7. `syncFromExternalSession`：`loginDemo()` + `setDraft('A','草稿')` + 以 `TIMINGS.agentDelayMs = 40` 提交 A 任务后立即删除存储 session（模拟另一标签页退出），调用 `syncFromExternalSession()` → `authStore.status === 'unauthenticated'`、`user === null`、`workspace.userId === null`、草稿 / 消息 / running 清空、`tasksStore.history` 为空、`settingsStore` 重置；等待 60ms 后 `workspace.sessions.A` 仍为空且无迟到写回（旧账户任务存储中 running 记录可留给下次登录加载时归一化）。
  8. 渲染 `AppRoutes`（已登录）并派发 `new StorageEvent('storage', { key: STORAGE_KEYS.session, newValue: null })`（先移除 session）→ 等待登录页标题“登录”；若把 session 改成其他 userId 也触发退出登录。
  9. `loginDemo()` 后 `workspace.userId === demo.id`、`activeAgent === 'A'`；`logout()` 后 `workspace.userId === null` 且草稿内存清空。

- [ ] **Step 2: 运行测试确认失败**

  Run: `npx vitest run src/pages/account.test.tsx src/hooks/useSessionSync.test.tsx`。Expected: FAIL。

- [ ] **Step 3: 实现账户中心与跨标签页同步**

  - `AccountPage`：标题 + 说明；欢迎提示条（`useSearchParams` 的 `welcome === '1'`）；概览（头像首字、昵称、邮箱、`演示账户 · 本机保存` 徽标、最近任务数 `tasksStore.history.length`、专业助手入口 `4`）；个人资料表单（本地 state 初始来自 `authStore.user`；`useEffect` 在 user.id 变化时重置；提交用 `validateProfileInput`，字段错误显示在对应字段下并聚焦第一个错误；通过后 `authStore.updateProfile`，成功 toast 并更新本地 state；失败保留输入并 toast“资料暂未保存，填写内容已保留，请重试。”）；右侧卡片“我的研究空间”（`我的任务` → `/history`、`我的智能体配置` → `/settings`；摘要：登录方式“演示账户（本机）”、资料建立时间 `formatBeijingTime(created_at)`、记录存储“当前浏览器本地存储”）与“账户与登录”（说明退出行为 + `退出登录` 调 `requestLogout()`）。移除旧版导入、云端同步、ChatGPT 相关全部内容。
  - `syncFromExternalSession`（`authStore`）：比较 `localServices.auth.getSession()?.userId` 与当前 `user?.id`；若当前已登录且不一致 / 为空，执行 `workspace.abortAll()` + `workspace.reset()`、删除旧用户 sessionStorage 草稿键（`STORAGE_KEYS.drafts(oldId)`）、重置 settings / tasks、关闭 dialogs、清空 user 并置 `unauthenticated`；一致则不动。
  - `src/App.tsx` 的 `AppRoutes` 顶部调用 `useSessionSync()`；注意 `useSessionSync` 不依赖 Router context，只读写 store。

- [ ] **Step 4: 运行测试与全量回归**

  Run: `npx vitest run src/pages/account.test.tsx src/hooks/useSessionSync.test.tsx`，再跑 `npm test` 确认全部通过。

- [ ] **Step 5: 提交**

  ```bash
  git add src && git commit -m "feat: add account center and cross-tab session sync"
  ```

---

### Task 26: GitHub Pages 部署、CI 与 README

**Files:**
- Create: `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`, `public/404.html`, `src/spaRedirect.ts`, `src/spaRedirect.test.ts`, `README.md`
- Modify: `src/main.tsx`（渲染前调用 `restoreSpaRedirect()`）、`.gitignore`（如缺则补 `playwright-report`、`test-results`）

**Interfaces:**
- Produces（`spaRedirect.ts`）：`SPA_REDIRECT_KEY = 'xzz:spa-redirect'`；`restoreSpaRedirect(storage = sessionStorage, history = window.history): void`——读取保存的原路径，仅当以 `/` 开头且不以 `//` 开头时 `history.replaceState(null, '', saved)`，并移除键。`public/404.html` 在 GitHub Pages 404 时把 `location.pathname + location.search + location.hash` 写入 `sessionStorage['xzz:spa-redirect']` 并 `location.replace('/GXU-SmartCane-Web/')`。

- [ ] **Step 1: 写失败测试与验证前提**

  `src/spaRedirect.test.ts`：保存 `/GXU-SmartCane-Web/history?x=1` → `replaceState` 被调用且参数为该路径、键被移除；`//evil.com` 与空值被忽略并移除键。先运行 `npx vitest run src/spaRedirect.test.ts` 看到失败。

- [ ] **Step 2: 实现 404 回退、CI 与部署工作流**

  - `src/spaRedirect.ts` + `src/main.tsx` 调用；`public/404.html` 写静态重定向脚本（含 `<meta name="robots" content="noindex">`，中文注释说明用途）。
  - `.github/workflows/ci.yml`：`on: [push, pull_request]`；`jobs.ci`：`actions/checkout@v4`、`actions/setup-node@v4`（`node-version: 22`、`cache: npm`）、`npm ci`、`npm run lint`、`npm run typecheck`、`npm test`、`npm run build`。
  - `.github/workflows/deploy.yml`：`on: push: branches: [main]` + `workflow_dispatch`；`permissions: { contents: read, pages: write, id-token: write }`；`concurrency: { group: pages, cancel-in-progress: true }`；job `deploy`，`environment: github-pages`（url 来自 `steps.deployment.outputs.page_url`）；步骤 checkout、setup-node 22 / cache npm、`npm ci`、`npm run build`（`GITHUB_ACTIONS=true` 自动生效使 base 为 `/GXU-SmartCane-Web/`）、`actions/configure-pages@v5`、`actions/upload-pages-artifact@v3`（`path: dist`）、`actions/deploy-pages@v4`。
  - `README.md`：项目说明与演示边界（纯前端、演示数据、本地账户、不上传文件）；本地启动（`npm install`、`npm run dev`、`npm run build`、`npm run preview`）；测试命令；演示账号；目录结构；模拟服务层与未来后端替换点；GitHub Pages 地址；设计 / 计划文档链接。不得声称已完成真实分析或线上认证。

- [ ] **Step 3: 本地验证构建与回退**

  Run: `npx vitest run src/spaRedirect.test.ts && npm run build && ls dist/404.html dist/index.html`。Expected: 测试 PASS、两个文件存在；确认 `dist/index.html` 的资源路径以 `/GXU-SmartCane-Web/` 开头（本地非 CI 构建为 `/` 是正常现象；用 `GITHUB_ACTIONS=true npm run build` 验证带前缀的产物后再本地构建一次）。检查 `dist/404.html` 内容与 `base` 一致。

- [ ] **Step 4: 提交、推送并启用 GitHub Pages**

  ```bash
  git add -A && git commit -m "chore: add GitHub Pages deployment, CI and README"
  ```

  先确认 / 启用 Pages 的 Actions 构建类型：`gh api repos/Mr71644/GXU-SmartCane-Web/pages --jq '.build_type'`；若接口 404 则 `gh api -X POST repos/Mr71644/GXU-SmartCane-Web/pages -f build_type=workflow`（已存在但不是 workflow 则用 `PUT` 更新）。再 `git push origin main`，用 `gh run list --workflow deploy.yml --limit 3` 与 `gh run watch <id>` 等到部署成功；用 `curl -s -o /dev/null -w "%{http_code}" https://mr71644.github.io/GXU-SmartCane-Web/` 确认 200，并检查深层路径 `/GXU-SmartCane-Web/history`（首次请求返回带跳转脚本的 404 页面，浏览器执行后进入应用；用 Playwright 打开该 URL 验证最终显示任务记录或登录页而不是 404 文本）。若失败，查看 `gh run view --log-failed` 修复后重新提交，不把失败标记为完成。

- [ ] **Step 5: 提交（若 Step 4 有修复）与验证记录**

  如有修复，重新提交并推送；在最终回复中记录实际部署 URL 与验证结果。

---

### Task 27: Playwright 端到端测试、响应式与视觉验收

**Files:**
- Create: `playwright.config.ts`, `e2e/helpers.ts`, `e2e/auth.spec.ts`, `e2e/workspace.spec.ts`, `e2e/navigation.spec.ts`, `e2e/mobile.spec.ts`
- Modify: `package.json`（`test:e2e` 为 `npm run build && playwright test`）

**Interfaces:**
- `playwright.config.ts`：`testDir: './e2e'`、`fullyParallel: true`、`use: { baseURL: 'http://127.0.0.1:4173', trace: 'retain-on-failure', screenshot: 'only-on-failure' }`、`webServer: { command: 'npm run preview -- --host 127.0.0.1 --port 4173 --strictPort', url: 'http://127.0.0.1:4173', reuseExistingServer: !process.env.CI }`；单 chromium 项目。
- 辅助函数 `loginDemo(page)`（点击 `使用演示账号登录` 并等待工作台标题）、`register(page, { name, email, password })`。

- [ ] **Step 1: 写 E2E 测试（先运行确认初版有失败或全部通过后补足缺口）**

  `e2e/auth.spec.ts`：
  - 未登录访问 `/history` → 重定向 `/login?redirect=%2Fhistory`；点演示登录 → 进入任务记录，显示 2 条预置任务（1 条单助手 + 1 条 `多助手协作 · 3 项`）。
  - 注册新账户 → 进入 `/account?welcome=1` 显示欢迎提示 → 改昵称保存 → 刷新后仍显示新昵称；退出；用新账户登录 → 昵称保留、任务为空。
  - 数据隔离：演示账号提交一条 A 查询并等待完成；退出；注册新账户 B → 任务记录为空；退出；重新登录演示账号 → 原任务仍在。退出时若有输入草稿：填写问题后点退出 → 出现“退出当前账户？” → 取消保留草稿 → 再退出并 `确认退出` → 回到登录页。
  - 刷新保持登录：已登录访问 `/history` 后 `page.reload()`，仍在任务记录。

  `e2e/workspace.spec.ts`：
  - 四助手单任务（每步先点击对应助手与能力标签，再填字段并提交，各等结果 `article`）：A 文献检索（query `检索甘蔗黑穗病文献`）→ 结果含文献条目与 `/library/lit-02` 链接；B 先切到 `症状研判`（地区 `广西崇左`、阶段 `伸长期`、query `识别叶片病斑`）→ 候选诊断与置信度 `%`；C 先切到 `适种推荐`（三字段 + query `推荐高糖抗病品种`）→ 示例品种与匹配度；D 先切到 `序列分析`（sequence `ATGGCCATTGTAATGGGCCGCTGA`，query `分析该序列`）→ 长度 / GC% 等统计；D 切到 `基因查询` 不填字段提交 → 显示“还需补充”。
  - b1 图片识别：切到 B 图片识别，用 `setInputFiles` 上传内存图片（`{ name: 'leaf.svg', mimeType: 'image/svg+xml', buffer: Buffer.from('<svg xmlns="http://www.w3.org/2000/svg" width="8" height="8"/>') }`），填写地区、阶段、query，提交 → 出现 `img` 且 `alt` 含“本地预览”、候选诊断。
  - 多助手三示例：点击示例 2 → 出现“识别到 3 个子任务”与协作条件；点击 `填入示例条件` → C 的种植地区输入框值为 `广西崇左`；提交 → 出现“综合回答”与 `查看 3 项子任务详情`；展开后可见 3 个分支内容；历史首条为 `多助手协作 · 3 项`；此过程观察到进度区（可选，若运行过快仅断言最终）。
  - 不填条件：点击示例 1 直接提交 → 汇总包含“还需核对或补充”，展开后 C 分支显示“还需补充”，无推荐表格。
  - 取消：切回 A，输入 `检索甘蔗黑穗病文献` 并提交，立刻点击 `取消任务` → 出现“任务已取消，可重新输入问题。”，历史该条状态 `已取消`。
  - 非法序列：D 序列分析输入 `ATGXZ` 与问题，提交 → 出现“序列仅支持 A、T、G、C、N 碱基。”且历史条数不增加。

  `e2e/navigation.spec.ts`：
  - 资料库：进入 `资料与知识` → 16 条；点 `品种与区域试验` → 4 条；搜索 `黑穗病` → 记录数减少；清空；打开 `lit-02` 详情 → 标题与正文；点 `打开文献查询分析` → 回到工作台且当前助手为文献查询分析。
  - 结果引用联动：A 查询后点击结果中的 `/library/lit-02` 链接 → 进入资料详情。
  - 设置：进入 `智能体管理`；停用 `病虫害识别预警` 并保存 → 侧栏不再显示“病虫害识别预警”；回工作台点示例 2 → 显示 `2 个助手`；停用默认 A → 默认助手自动切换并保存；先在 D 的 `基因查询` 提交一条任务并等完成，再到设置停用 D 并保存，从任务记录点开刚才的 D 任务 → 只读提示、输入禁用；点 `新建会话` 回到启用助手。
  - 账户中心编辑资料并保存；界面无 `ChatGPT`、无英文装饰眉题（断言 `body` 文本不匹配 `/RESEARCH, ROOTED|SACCHARUM|YOUR PERSONAL RESEARCH|RESEARCH AGENTS/`）；监听 `request`，登录后所有请求 host 为 `127.0.0.1:4173`（允许首个文档与静态资源）；监听 `pageerror` 为空。

  `e2e/mobile.spec.ts`（`test.use({ viewport: { width: 390, height: 844 } })`）：
  - 演示登录 → 点 `打开导航` → 侧栏出现 → 进入工作台；提交一条 A 查询并等结果；断言 `document.documentElement.scrollWidth <= window.innerWidth + 1`；打开资料库 / 设置各检查无横向溢出；关闭移动抽屉按钮可用。

- [ ] **Step 2: 安装浏览器并运行 E2E**

  Run: `npx playwright install chromium`（仅首次）与 `npm run test:e2e`。Expected: 全部通过；若失败按 systematic-debugging 排查实现，不修改测试来掩盖真实缺陷（选择器仅按上文的可访问名称对齐）。

- [ ] **Step 3: 截图与视觉验收**

  启动 `npm run preview`（或复用 Playwright 截图脚本）在 1440×900 与 390×844 截取：登录页、工作台初始态、单助手结果、多助手汇总、资料库列表 / 详情、任务记录、智能体管理、账户中心。用图片查看工具逐张检查：无英文眉题 / 星光 / 渐变 / 大幅 Hero / 卡片套卡片；森林绿 + 米白 + 克制品牌元素延续；信息密度与按钮层级清楚；390px 无溢出；文字对比度足够；发现的问题修复后重新截图复验。

- [ ] **Step 4: 全量验证**

  Run: `npm run lint && npm run typecheck && npm test && npm run build && npm run test:e2e`。Expected: 全部 PASS。推送 `main`，等待 GitHub Actions `deploy.yml` 成功，并再次验证 Pages 首页与深层链接（`/history` 在 Pages 上经 404 回退能进入任务记录；可用 `npx playwright test --config ...` 对线上 URL 做一次登录冒烟或手动用浏览器/curl 验证）。

- [ ] **Step 5: 提交并记录结果**

  ```bash
  git add -A && git commit -m "test: add end-to-end coverage and visual verification"
  git push origin main
  ```

  最终回复必须列出实际执行的命令与结果、发现的遗留问题（如有）、线上 Pages 地址；不得在未验证时宣称全部通过。
