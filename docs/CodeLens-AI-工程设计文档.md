# CodeLens AI 工程设计文档

**文档类型：** 工程化设计说明  
**状态：** 可进入实现拆解  
**日期：** 2026-03-22  
**目标版本：** VS Code 扩展 MVP

---

## 1. 文档目的

这份文档只回答工程实现问题，不再重复产品宣传语。

它重点说明：

- 系统要拆成哪些模块
- 每个模块负责处理什么问题
- 核心类与数据结构应该怎样设计
- 一次 Trace 请求在系统内如何流转
- 为什么要采用当前架构边界

如果产品评审关心“解决什么痛点、用户看到什么效果”，应阅读需求文档；如果工程评审关心“代码怎么落、类怎么拆、链路怎么控”，应阅读本文件。

---

## 2. 工程目标与边界

### 2.1 要解决的工程问题

CodeLens AI 的工程实现不是“做一个会解释代码的 AI 插件”，而是要稳定解决下面这组系统问题：

1. 在编辑器里定位目标函数，并生成稳定的函数身份标识。
2. 在执行前判断函数是否满足受控 Trace 条件。
3. 对可 Trace 的函数生成最小、可插桩、可执行的 Trace bundle。
4. 在受限执行环境中运行 bundle，并回收结构化 TraceEvent。
5. 在不可运行时降级到静态或推断模式，且不伪装成运行时事实。
6. 将 `Measured / Simulated / Inferred` 三种结果统一渲染到 Sidebar。

### 2.2 非目标

MVP 不解决以下工程问题：

- 通用 JS/TS 运行时沙箱
- 组件级 React / Vue 运行时还原
- 第三方依赖执行与依赖安装
- 任意异步语义还原
- 增量编译式 Trace 重算
- 真实线上数据采集与回放

### 2.3 技术栈选型决策

这一节用于明确 MVP 的实现栈，避免后续在脚手架阶段再次反复。

当前推荐技术栈如下：

| 层次 | 推荐技术 | 作用 |
| --- | --- | --- |
| 扩展主机 | `TypeScript + VS Code Extension API + Node runtime` | 命令注册、Provider、Sidebar 编排、Runner 调用 |
| Sidebar UI | `React + TypeScript + WebviewView` | 渲染 Flow、Output、Evidence Bar、Await Mock UI |
| 静态分析 | `TypeScript Compiler API + Language Service` | 函数定位、类型/调用方信息、工程级 import 解析 |
| 插桩与代码生成 | `Babel parser + traverse + generator` | 生成内部 Trace bundle、注入 instrumentation |
| 受控执行 | `child_process.fork() + IPC` | 独立进程执行 bundle、暂停/恢复、超时与强杀 |
| 构建 | `esbuild`（扩展/runner） + `Vite`（webview） | 快速构建扩展侧与浏览器侧 |
| 测试 | `node:test + @vscode/test-electron`，必要时补 `Playwright` | 单元测试、扩展集成测试、UI 流程测试 |
| 配置与密钥 | `VS Code settings + SecretStorage` | Provider 配置、API key 管理 |
| 缓存 | 文件缓存 | MVP 阶段保存 Trace、LLM、Mock 历史产物 |

#### 2.3.1 为什么选择这套栈

这套栈的核心判断不是“哪个技术更流行”，而是“哪个技术最贴近本产品的能力边界”。

当前产品的关键工程能力包括：

- VS Code 内复杂 Sidebar 交互
- JS/TS 工程级静态分析
- 本地 import 解析与依赖闭包裁剪
- 受控执行与独立进程隔离
- async `await` 暂停与恢复
- Flow / Output / Evidence 的富交互展示

在这些约束下，推荐方案的理由如下：

1. `TypeScript + VS Code Extension API` 是主栈。
   这是 VS Code 扩展最自然的实现方式，类型系统、协议模型、前后端共享 DTO 的成本最低。

2. 采用桌面优先的 Node Extension，而不是 Web Extension 优先。
   本产品的 Runner、子进程执行、执行约束和受控 Trace 都依赖 Node 能力；如果先做纯 Web Extension，主能力链路会天然残缺。

3. `React Webview` 最适合当前 Sidebar 复杂度。
   这个产品的核心 UI 不是简单列表，而是需要状态管理、节点展开折叠、流程卡片、阻塞式 await mock 输入和跨区域联动。使用 React 的状态组织成本最低。

4. `TypeScript Compiler API + Language Service` 用来做“懂项目”的部分。
   这部分能力涉及函数身份、类型、调用方、导入解析、增量状态，TS 官方语义层能力比纯 AST 工具更合适。

5. `Babel` 用来做“改代码”的部分。
   TypeScript API 更适合工程语义；而插桩、节点遍历、代码重生成人类不可见的内部 bundle，Babel 的人体工学更好。MVP 最稳妥的方案是“TS 负责理解，Babel 负责变换”。

6. `child_process.fork()` 比 `worker_threads` 更适合作为 Runner。
   这个场景最重要的是进程级隔离、超时后可强杀、主扩展不被污染、IPC 清晰，而不是线程级共享内存或 CPU 并行能力。

7. 构建采用 `esbuild + Vite` 的双栈分工。
   扩展和 runner 侧更适合轻量、快速的 esbuild；webview 是典型浏览器前端，Vite 的开发体验更好。两者职责天然不同。

#### 2.3.2 与其他备选技术栈的优劣

| 方案 | 是否推荐 | 优点 | 缺点 |
| --- | --- | --- | --- |
| `TS + VS Code API + React + TS API + Babel + child_process` | 推荐 | 与当前产品能力边界最匹配，主链路完整 | 有双 AST 栈和双构建链的复杂度 |
| 纯 `Web Extension` | 不推荐作为主形态 | 将来可运行在 `vscode.dev` | 无 Node API，Runner/子进程主链路不成立 |
| 只用 `TypeScript Compiler API` | 不推荐作为首版完整方案 | 依赖更少，语义能力强 | 插桩和代码生成体验一般，变换成本高 |
| 只用 `Babel` | 不推荐 | AST 改写方便 | 缺少工程级类型、调用方和语言服务能力 |
| `worker_threads` 作为 Runner | 不推荐首版 | 线程内并行能力好 | 隔离和强终止语义不如独立子进程直接 |
| `node:vm` 作为执行边界 | 明确不推荐 | 上手看似简单 | 不能作为安全边界，容易误导产品安全承诺 |
| `webpack` 全栈打包 | 可用但不优先 | 工具统一 | 配置更重，迭代速度通常不如 esbuild/Vite |
| `Rust/SWC/WASM` | 不推荐首版 | 性能潜力高 | 工具链、调试和分发成本过高 |
| `Python sidecar` | 不推荐首版 | 某些分析脚本开发快 | 多语言分发、协议、安装和调试复杂度显著上升 |

#### 2.3.3 关键取舍

这次选型里有几个需要明确接受的取舍：

- 选择桌面优先，意味着首版不追求浏览器版完整能力。
- 选择 `TS API + Babel` 双栈，意味着多一层工程复杂度，但换来语义分析与插桩能力都更稳。
- 选择 React Webview，意味着 UI 包体略重，但换来更低的状态管理复杂度。
- 选择 `child_process`，意味着需要维护一个清晰的 IPC 协议，但换来更可靠的失败隔离。
- 选择 `esbuild + Vite`，意味着有两条构建链，但能让扩展侧和浏览器侧都保持更高开发效率。

#### 2.3.4 最终结论

在当前产品目标不变的前提下，推荐将 MVP 技术栈正式定为：

> `TypeScript + VS Code Node Extension + React Webview + TypeScript Language Service + Babel transform + child_process runner + esbuild/Vite + node:test + @vscode/test-electron`

这套方案的核心优势不是“技术先进”，而是：

- 主链路能力完整
- 与产品边界一致
- 工程风险可控
- 后续可以在此基础上继续扩展 `infer-only` Web 版或更复杂的 Trace 能力

因此，后续脚手架、目录设计、依赖选择和 PoC 都应以这套技术栈为准，而不再以 Web-first、多语言 sidecar 或伪沙箱方案为默认方向。

---

## 3. 总体架构

### 3.1 分层视图

```mermaid
flowchart LR
    User["Developer in VS Code"] --> UI["CodeLens / Hover / Sidebar"]
    UI --> App["Extension Application Layer"]
    App --> Eligibility["Eligibility Engine"]
    App --> TraceSvc["Trace Orchestrator"]
    App --> InferSvc["Inference Service"]
    App --> LS["Language Service Adapter"]
    TraceSvc --> Closure["Import Closure Resolver"]
    TraceSvc --> Transform["Trace Transformer"]
    TraceSvc --> Runner["Isolated Runner"]
    Runner --> Events["Trace Events"]
    InferSvc --> LLM["LLM Provider Adapter"]
    App --> Cache["Session + Persistent Cache"]
    App --> Secret["SecretStorage / Provider Config"]
```

### 3.2 设计原则

- `static-first`：先做静态资格判断，再决定是否进入运行链路。
- `evidence-first`：所有结果都必须带来源标签与结果类别。
- `bounded-execution`：Runner 只做受限执行，不承诺安全沙箱。
- `degrade-explicitly`：任何关键子系统不可用时必须显式降级。
- `narrow-MVP`：先支持狭窄、稳定、可验证的 AST 子集和依赖模式。

### 3.3 为什么这样分层

- UI 层只处理交互，不决定事实，避免 Hover/Sidebar 混入判断逻辑。
- Eligibility 单独成层，是为了让“能不能跑”成为可测试、可解释、可复用的确定性规则。
- Trace Orchestrator 负责编排，而不直接承担 AST 改写或执行，便于替换具体实现。
- Runner 与 Transformer 分离，是为了让“怎么改代码”和“怎么执行代码”解耦。
- Inference 独立于 Trace，是为了防止推断逻辑反向污染运行时事实。

---

## 4. 运行链路

### 4.1 一次同步 Trace 的时序

```mermaid
sequenceDiagram
    participant U as User
    participant S as SidebarController
    participant E as EligibilityEngine
    participant C as ImportClosureResolver
    participant T as TraceTransformer
    participant R as RunnerClient
    participant M as TraceEventMapper
    participant V as ViewModelBuilder

    U->>S: Trace with sample
    S->>E: evaluate(functionIdentity)
    E-->>S: EligibilityReport(eligible-sync/localdeps)
    alt eligible-sync-localdeps
        S->>C: resolveMinimalClosure(functionIdentity)
        C-->>S: ImportClosure
    end
    S->>T: buildBundle(function, closure, inputs)
    T-->>S: TraceBundle
    S->>R: execute(bundle, runtimeOptions)
    R-->>S: RunnerResult(raw events, diagnostics)
    S->>M: map(raw events)
    M-->>S: TraceResult
    S->>V: composeSession(traceResult, evidence)
    V-->>U: Render Flow / Output / Evidence Bar
```

### 4.2 一次异步模拟 Trace 的时序

```mermaid
sequenceDiagram
    participant U as User
    participant S as SidebarController
    participant E as EligibilityEngine
    participant T as TraceTransformer
    participant R as RunnerClient
    participant A as AwaitMockCoordinator

    U->>S: Trace with sample
    S->>E: evaluate(functionIdentity)
    E-->>S: EligibilityReport(eligible-async-mock)
    S->>T: buildBundle(async function)
    T-->>S: TraceBundle(await points included)
    S->>R: execute(bundle)
    R-->>S: pause(awaitPoint#1)
    S->>A: requestMock(awaitPoint#1)
    A-->>U: Auto-mock / History / Manual input
    U-->>A: provide outcome
    A-->>S: AwaitOutcome
    S->>R: resume(outcome)
    R-->>S: remaining events + final result
```

### 4.3 降级链路

```mermaid
flowchart TD
    Start["Start analysis"] --> Eval["Eligibility evaluation"]
    Eval -->|eligible-sync / localdeps| Trace["Trace pipeline"]
    Eval -->|eligible-async-mock| Async["Pause-resume async mock pipeline"]
    Eval -->|infer-only| Infer["Static + inferred pipeline"]
    Trace --> Present["Compose Sidebar session"]
    Async --> Present
    Infer --> Present
```

---

## 5. 模块拆分与职责

### 5.1 Extension Application Layer

建议作为应用编排层，包含以下对象：

| 类/模块 | 主要职责 | 设计原因 |
| --- | --- | --- |
| `ExtensionBootstrap` | 注册命令、Provider、Webview、生命周期钩子 | 让激活逻辑与业务逻辑分离 |
| `CommandRegistry` | 注册 `Trace with sample`、`Re-trace` 等命令 | 避免 VS Code API 调用散落 |
| `SessionCoordinator` | 串联 UI、Eligibility、Trace、Inference、Cache | 统一入口，便于日志和错误处理 |
| `CapabilityService` | 计算 Runner/LLM/Language Service/Cache 可用性 | Evidence Bar 需要统一能力视图 |

### 5.2 Static Analysis Layer

| 类/模块 | 主要职责 | 设计原因 |
| --- | --- | --- |
| `FunctionLocator` | 根据编辑器位置解析函数节点与符号边界 | UI 入口需要稳定的目标解析 |
| `FunctionIdentityFactory` | 生成 `FunctionIdentity` 和 `sourceHash` | 缓存与结果绑定必须可重复 |
| `EligibilityEngine` | 输出 eligibility 档位与 reason codes | 将“能不能跑”做成独立可测规则引擎 |
| `ImportClosureResolver` | 构建最小本地依赖闭包 | 让本地 import 支持可控扩展 |
| `StaticFactsExtractor` | 提取参数、返回、调用方、静态形状事实 | 为 infer-only 和辅助展示服务 |

### 5.3 Trace Pipeline

| 类/模块 | 主要职责 | 设计原因 |
| --- | --- | --- |
| `TraceOrchestrator` | 管理 Trace 请求生命周期 | 避免 UI 直接操作底层组件 |
| `TraceTransformer` | AST 改写、注入插桩、构建 bundle | 插桩逻辑高度集中，便于测试 |
| `InstrumentationEmitter` | 负责生成 hook 调用与事件封装代码 | 将“怎么记录事件”与“怎么遍历 AST”分离 |
| `AwaitPointIndexer` | 标记 await 点和恢复契约 | async-mock 需要编号与恢复协议 |
| `RunnerClient` | 启动子进程、发送 bundle、收集结果 | 执行环境和主扩展隔离 |
| `RunnerPolicy` | 描述禁网、禁写、超时、环境裁剪策略 | 让受限执行规则配置化 |
| `TraceEventMapper` | 将原始执行日志映射为统一 `TraceEvent` | UI 不应依赖 Runner 私有格式 |

### 5.4 Inference Layer

| 类/模块 | 主要职责 | 设计原因 |
| --- | --- | --- |
| `InferenceService` | 聚合静态事实、历史输入、LLM 摘要 | 让 infer-only 有完整但可控输出 |
| `ShapeInferencer` | 推导输入输出形状与轻量类型线索 | 不依赖 LLM 也能给出基础解释 |
| `IntentSummarizer` | 生成折叠态业务意图总结 | Intent 是辅助信息，不应污染主链路 |
| `LlmProviderRegistry` | 管理 provider 类型、实例化与降级 | 把 LLM 变成可插拔能力，而非核心依赖 |

### 5.5 Presentation Layer

| 类/模块 | 主要职责 | 设计原因 |
| --- | --- | --- |
| `SidebarController` | 连接 Webview 消息与应用层 | 避免 Webview 直接访问底层服务 |
| `SessionViewModelBuilder` | 将 Trace/Inference/Capability 组装为 UI 状态 | 前后端之间需要稳定 DTO |
| `EvidenceBarBuilder` | 生成能力状态、结果类别、缓存标签 | 统一证据展示，避免各区域重复判断 |
| `InputTemplateService` | 生成默认输入、调用方模板、历史模板 | 降低首次使用成本 |

### 5.6 Infrastructure Layer

| 类/模块 | 主要职责 | 设计原因 |
| --- | --- | --- |
| `TraceCacheStore` | 持久化 Trace 结果与命中元数据 | Trace 结果体量较大，需要独立管理 |
| `LlmCacheStore` | 缓存 LLM 摘要与 prompt 版本 | 防止与 Trace 缓存混淆 |
| `MockHistoryStore` | 管理短期 await mock 记录 | Simulated 结果默认只做短时复用 |
| `ProviderSettingsService` | 读取设置、SecretStorage、provider 选择 | 避免 API key 与 UI 耦合 |
| `TelemetryLogger` | 记录 reason code、耗时、降级率、失败原因 | 便于后续优化 eligibility 与 UX |

---

## 6. 推荐类图

```mermaid
classDiagram
    class SessionCoordinator {
      +startSession(target, input)
      +retrySession(sessionId)
      +explainUnavailable(target)
    }

    class EligibilityEngine {
      +evaluate(target) EligibilityReport
    }

    class TraceOrchestrator {
      +runMeasured(request) TraceResult
      +runSimulated(request) TraceResult
    }

    class InferenceService {
      +buildInference(target) InferenceResult
    }

    class SessionViewModelBuilder {
      +build(sessionState) SidebarViewModel
    }

    class RunnerClient {
      +execute(bundle, policy) RunnerResult
      +resume(token, outcome) RunnerResult
    }

    class TraceTransformer {
      +buildBundle(target, closure, options) TraceBundle
    }

    class ImportClosureResolver {
      +resolve(target) ImportClosure
    }

    SessionCoordinator --> EligibilityEngine
    SessionCoordinator --> TraceOrchestrator
    SessionCoordinator --> InferenceService
    SessionCoordinator --> SessionViewModelBuilder
    TraceOrchestrator --> ImportClosureResolver
    TraceOrchestrator --> TraceTransformer
    TraceOrchestrator --> RunnerClient
```

### 6.1 类设计说明

- `SessionCoordinator` 作为应用服务，负责一次用户请求的总控状态机。
- `EligibilityEngine` 不依赖 UI 与 Runner，必须能单测到具体 reason code。
- `TraceOrchestrator` 只负责编排，不承担解析编辑器状态或渲染 UI 的职责。
- `RunnerClient` 负责进程边界，防止执行细节渗透到主进程。
- `SessionViewModelBuilder` 统一将多来源结果整理为 Webview 可消费结构。

---

## 7. 核心数据结构

### 7.1 FunctionIdentity

```ts
interface FunctionIdentity {
  uri: string
  symbolName: string
  kind: "function" | "arrowFunction" | "method"
  range: {
    startLine: number
    startColumn: number
    endLine: number
    endColumn: number
  }
  sourceHash: string
}
```

用途：

- 标识“当前正在分析的到底是哪一个函数”
- 作为缓存键和 Trace 请求主键的一部分
- 让结果与源码版本绑定，避免旧结果误命中新代码

### 7.2 EligibilityReport

```ts
interface EligibilityReport {
  tier: "eligible-sync" | "eligible-sync-localdeps" | "eligible-async-mock" | "infer-only"
  hardRejectReasons: string[]
  notes: string[]
  awaitPoints: AwaitPointDescriptor[]
  importClosureSummary?: ImportClosureSummary
  evidence: EvidenceEntry[]
}
```

用途：

- 作为 UI 和执行层的共同契约
- 让“为什么不可用”成为结构化数据，而不是临时文案

### 7.3 TraceRequest

```ts
interface TraceRequest {
  functionId: FunctionIdentity
  inputs: Record<string, unknown>
  asyncMocks?: Record<string, AwaitOutcome>
  options: {
    includeFieldDiff: boolean
    capturePreviewDepth: number
  }
}
```

### 7.4 TraceEvent

```ts
interface TraceEvent {
  seq: number
  kind:
    | "param-bind"
    | "var-init"
    | "var-update"
    | "branch-enter"
    | "await-pause"
    | "await-resume"
    | "return"
    | "throw"
  sourceRange: {
    startLine: number
    startColumn: number
    endLine: number
    endColumn: number
  }
  codeText: string
  valuePreview?: unknown
  valueType?: string
  resultKind: "Measured" | "Simulated" | "Inferred"
  provenance: ProvenanceSource[]
  confidence?: "high" | "medium" | "low"
  metadata?: Record<string, unknown>
}
```

### 7.5 SidebarViewModel

```ts
interface SidebarViewModel {
  sessionHeader: SessionHeaderViewData
  capabilityMatrix: CapabilityStatus[]
  inputPanel: InputPanelViewData
  flowPanel: FlowNodeViewData[]
  outputPanel?: OutputViewData
  callersPanel?: CallersViewData
  intentPanel?: IntentViewData
  diagnostics: DiagnosticViewData[]
}
```

用途：

- 把复杂服务层数据压平为前端稳定 DTO
- 降低 Webview 前端对后台对象结构的耦合

---

## 8. 目录与代码组织建议

```text
src/
  extension/
    ExtensionBootstrap.ts
    CommandRegistry.ts
  application/
    SessionCoordinator.ts
    CapabilityService.ts
  domain/
    identity/
      FunctionIdentityFactory.ts
    eligibility/
      EligibilityEngine.ts
      rules/
    trace/
      TraceOrchestrator.ts
      TraceRequest.ts
      TraceResult.ts
    inference/
      InferenceService.ts
    ui/
      SessionViewModelBuilder.ts
  infrastructure/
    ast/
      FunctionLocator.ts
      ImportClosureResolver.ts
      TraceTransformer.ts
      InstrumentationEmitter.ts
    runner/
      RunnerClient.ts
      RunnerPolicy.ts
    cache/
      TraceCacheStore.ts
      LlmCacheStore.ts
      MockHistoryStore.ts
    llm/
      LlmProviderRegistry.ts
    vscode/
      SidebarController.ts
      HoverProvider.ts
      CodeLensProvider.ts
```

这样拆分的原因：

- `domain` 放规则和契约，便于测试和复用。
- `infrastructure` 放 AST、Runner、VS Code API 这种实现细节。
- `application` 负责编排，不承担底层格式转换。

---

## 9. Eligibility 规则引擎设计

### 9.1 规则评估顺序

```mermaid
flowchart TD
    A["Resolve target function"] --> B["Check file type"]
    B --> C["Check supported function form"]
    C --> D["Check unsupported syntax / semantic risks"]
    D --> E["Check side-effect risk"]
    E --> F["Check async model"]
    F --> G["Check import pattern"]
    G --> H["Emit tier + reason codes"]
```

### 9.2 为什么要顺序化评估

- 可以尽早失败，减少无意义 AST 工作。
- 能稳定产出 first-failure reason，利于 UX 解释。
- 便于统计“最常见不可 Trace 原因”。

### 9.3 规则实现建议

- 每条规则实现为独立的 `EligibilityRule`。
- 规则输出统一的 `RuleResult`，包含 `pass/fail/notes/reasonCode/evidence`。
- `EligibilityEngine` 负责聚合，并决定最终 tier。

示意接口：

```ts
interface EligibilityRule {
  evaluate(context: EligibilityContext): RuleResult
}
```

---

## 10. Import Closure 设计

### 10.1 要解决的问题

真实业务函数常常调用本地 helper；如果仅因有 import 就拒绝 Trace，会导致覆盖率过低。

### 10.2 处理策略

`ImportClosureResolver` 应执行以下步骤：

1. 解析目标函数直接引用的本地导入符号。
2. 校验导入是否位于工作区且可解析到源码文件。
3. 判断目标模块是否有顶层副作用、循环依赖或未支持结构。
4. 计算最小依赖闭包，限制最大深度为 1。
5. 将裁剪后的依赖描述交给 `TraceTransformer` 打包。

### 10.3 为什么单独成模块

- import 问题天然复杂，后续很可能单独演进。
- 便于单测“哪些 import 允许，哪些 import 必须拒绝”。
- 避免 Eligibility 引擎承担 AST 裁剪与依赖图遍历的细节。

---

## 11. Trace Transformer 设计

### 11.1 输入与输出

- 输入：函数 AST、可选 import closure、插桩选项、async-mock 配置
- 输出：`TraceBundle`

### 11.2 主要职责

1. 把目标函数与依赖裁剪成最小可执行单元。
2. 在安全子集内插入 instrumentation hook。
3. 对 await 点做编号并暴露恢复协议。
4. 将事件输出格式规范化，便于 Runner 回传。

### 11.3 为什么不把插桩写死在 Runner 里

- AST 改写是编译问题，不是执行问题。
- Transformer 可以独立做快照测试。
- 同一个 bundle 未来可以被不同 Runner 复用。

---

## 12. Runner 设计

### 12.1 角色定位

Runner 是“受限执行器”，不是“安全沙箱”。

### 12.2 组成建议

| 模块 | 作用 |
| --- | --- |
| `RunnerClient` | 扩展侧调用入口 |
| `RunnerProcessHost` | 启动/管理子进程 |
| `RunnerPolicy` | 环境裁剪、超时、禁用能力配置 |
| `RunnerProtocol` | 主进程与子进程消息协议 |

### 12.3 协议示意

```ts
type RunnerMessage =
  | { type: "execute"; bundle: string; policy: RunnerPolicy }
  | { type: "pause"; awaitPointId: string; descriptor: AwaitPointDescriptor }
  | { type: "resume"; awaitPointId: string; outcome: AwaitOutcome }
  | { type: "complete"; result: RunnerResult }
  | { type: "fail"; diagnostic: RunnerDiagnostic }
```

### 12.4 为什么要协议化

- 主扩展与执行子进程需要明确边界。
- 异步 mock 的暂停/恢复天然需要双向消息。
- 后续替换执行宿主时，上层编排代码可以保持稳定。

---

## 13. Sidebar ViewModel 设计

### 13.1 目标

不要把后台服务对象直接扔给 Webview，而要先做“面向展示”的整理。

### 13.2 核心分区

- `sessionHeader`
- `capabilityMatrix`
- `inputPanel`
- `flowPanel`
- `outputPanel`
- `callersPanel`
- `intentPanel`
- `diagnostics`

### 13.3 为什么要 ViewModel Builder

- 能在一处实现 `Measured / Simulated / Inferred` 视觉标签映射。
- 能在一处处理 cache、mock、diagnostics 展示规则。
- 能避免前端自己判断“这个 panel 是否应出现”。

---

## 14. 缓存设计

### 14.1 缓存分层

```mermaid
flowchart LR
    LS["Language Service Facts Cache"] --> VM["ViewModel Builder"]
    Trace["Trace Cache"] --> VM
    LLM["LLM Cache"] --> VM
    Mock["Mock History"] --> VM
```

### 14.2 为什么必须分层

- Trace 缓存强调源码绑定与输入指纹。
- LLM 缓存强调 prompt/version/provider。
- Mock 历史强调 session 级短期复用。
- 把它们混在一起会让结果来源不透明。

### 14.3 缓存键建议

至少包含：

- workspace path
- file path
- function identity
- source hash
- eligibility tier
- input fingerprint
- mock fingerprint
- engine version
- provider / prompt version

---

## 15. 错误处理与降级模型

### 15.1 状态机建议

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Evaluating
    Evaluating --> InferOnly: hard reject
    Evaluating --> PreparingTrace: eligible
    PreparingTrace --> Running
    Running --> AwaitPaused: await mock required
    AwaitPaused --> Running: resume
    Running --> Completed
    Running --> Failed
    Failed --> InferOnly: fallback allowed
    InferOnly --> Completed
```

### 15.2 关键规则

- Runner 失败时，不得显示假的运行时 Flow。
- Language Service 失败时，只隐藏 Callers，不影响其他区域。
- LLM 失败时，Intent/摘要区域显示不可用，不得影响主体验。
- 缺失 await mock 时，必须停在 `AwaitPaused`，不能自行猜测继续执行。

---

## 16. 非功能性要求

### 16.1 可解释性

- 每个 hard reject 必须有稳定 reason code。
- 每个结果值必须有 provenance。
- 每次 cache hit 必须可见时间戳与源码 hash。

### 16.2 可测试性

- Eligibility 规则必须可做纯单元测试。
- Transformer 输出必须可做 AST/快照测试。
- Runner 协议必须可做集成测试。
- ViewModel Builder 必须可做条件组合测试。

### 16.3 可演进性

- import 支持、async-mock、更多 AST 节点支持都应通过新增规则或模块扩展，而不是重写主链路。

---

## 17. 工程实施顺序建议

### M0 壳层

- `ExtensionBootstrap`
- `CommandRegistry`
- `SidebarController`
- `FunctionLocator`

### M1 资格判断

- `FunctionIdentityFactory`
- `EligibilityEngine`
- 基础 reason codes
- `infer-only` 首屏展示

### M2 同步 Trace

- `TraceTransformer`
- `RunnerClient`
- `TraceEventMapper`
- `Measured` 流程闭环

### M3 Sidebar 数据闭环

- `SessionViewModelBuilder`
- `EvidenceBarBuilder`
- `InputTemplateService`
- `Output` 和 `Flow` 联动

### M4 调用方与缓存

- `StaticFactsExtractor`
- `TraceCacheStore`
- `Language Service Adapter`

### M5 LLM 与配置

- `LlmProviderRegistry`
- `ProviderSettingsService`
- `IntentSummarizer`

### M6 异步模拟

- `AwaitPointIndexer`
- `AwaitMockCoordinator`
- `MockHistoryStore`

### M7 本地 import

- `ImportClosureResolver`
- `eligible-sync-localdeps`

---

## 18. 工程验收口径

工程实现完成后，至少应满足：

1. `.js/.ts` 纯函数能稳定产出 `Measured` Trace。
2. `EligibilityEngine` 能输出确定性 tier 和 reason code。
3. `TraceEvent` 可稳定表达参数绑定、变量变化、分支命中、返回值。
4. `Runner`、`Language Service`、`LLM` 的失败彼此隔离，不出现“假完整”。
5. `SidebarViewModel` 能明确区分 `Measured / Simulated / Inferred`。
6. 本地 import 支持只允许可裁剪、可证明安全的直接依赖。

---

## 19. 工程结论

当前最合适的工程形态，不是“一个大而全的智能解释器”，而是一条边界清晰的受控流水线：

- `Eligibility` 决定能不能进入运行链路
- `Transformer` 负责把目标函数变成可观测 bundle
- `Runner` 负责受限执行
- `Inference` 负责兜底解释
- `ViewModel Builder` 负责把证据化结果交给 UI

这套拆分的核心价值，不是模块看起来完整，而是每个模块都对应一个真实工程风险：

- Eligibility 处理误执行风险
- Runner 处理执行隔离风险
- Cache 处理旧结果污染风险
- Evidence Bar 处理用户误信风险
- Inference 隔离 LLM 过度扩张风险

因此，这份工程设计的目标不是“让系统尽量聪明”，而是“让系统先做到稳定、诚实、可实现”。
