# dsh-review-gate · 写入前的边界门

[![ci](https://github.com/AiLunSin/dsh-review-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/AiLunSin/dsh-review-gate/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@ailunsin/dsh-review-gate?label=npm)](https://www.npmjs.com/package/@ailunsin/dsh-review-gate)
[![dsh](https://img.shields.io/badge/dsh-0.2.2--rc.5-4f46e5.svg)](./package.json)
[![node](https://img.shields.io/badge/node-%3E%3D22-339933.svg)](./package.json)
[![tests](https://img.shields.io/badge/tests-151-2ea44f.svg)](README.md#开发)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

> **给 DeepSeek Harness 加一道写入前的确定性边界，再把一轮改动排成审查顺序。**
>
> *Deterministic pre-write scope gate and review sequencing for DeepSeek Harness.*

**现状**：`0.3.7`，P0 + P1 + P2 已实现。151 个单元测试 + 真实 DSH `0.3.0-rc.2` headless 冒烟通过；P1 侧栏「审查顺序」页签已在 Desktop profile 注册。发布名为 `@ailunsin/dsh-review-gate`——npm 上无 scope 的 `dsh-review-gate` 已被无关项目占用，认准 scope。

**它不是又一个 diff 查看器。** DSH 已经能看 diff 了，缺的是三个答案：这次改动**越界**了吗？删掉的**是安全校验**吗？我**该先看哪个**文件？

---

## 它解决什么

| 场景 | 没有 review-gate | 有 review-gate |
|---|---|---|
| 你只让 AI 修 `src/auth/`，它顺手改了 `src/utils/` | 你事后在 diff 里发现 | 写入前判定：范围内静默，越界 `ask` 或 `deny` |
| 重构时删掉了 `if (!user.hasPermission(...))` | 靠人肉逐行比对 | 确定性规则命中，阻断或询问 |
| 事后被问“这条删除为什么放行” | 无法举证 | 一行一条审计：规则 ID、路径、决策、耗时 |
| 一轮改了 12 个文件 | 平铺列表，先看哪个？ | **3–5 个审查单元，入口优先，上/下一组** |

## 该不该装

| 你的情况 | 结论 |
|---|---|
| 只让 AI 改 `src/auth/`，它常顺手改别处 | **装**。越界默认 `ask`；`scope.strict: true` 直接 `deny` |
| 重构删掉了鉴权/校验语句，只能人肉比对 | **装**。确定性规则命中即阻断或询问 |
| 事后要举证“这条删除为什么放行” | **装**。一行一条 JSONL，含规则 ID、路径、决策、耗时 |
| 一轮 12 个文件，不知道从哪看起 | **装**。装成 3–5 个审查单元，入口文件优先 |
| 想要更好的 diff 渲染、并排对比 | **不用装**。本插件跳转内置 `changes-review` 页签，不重绘 diff |
| 想拦住 `bash` 里的 `rm -rf` | **不适用**。不拦 shell，硬边界请用 DSH 沙箱模式 |
| 想要 LLM 帮忙评审代码质量 | **不做**。判断全部是确定性规则，不调模型 |

## 安装

```text
# npm（latest 仍是 0.3.5；0.3.7 尚未发布）
dsh plugin add @ailunsin/dsh-review-gate@0.3.5

# 0.3.7（适配 DSH 0.3.0-rc.2）：从本地目录装，或链接仓库
dsh plugin add C:\Users\11403\Desktop\xiangmu\dsh-plugins\dsh-review-gate
```

> `engines.dsh` 是**精确锁定**。当前 npm 上的 0.3.5 锁 rc.3，在 0.3.0-rc.2 运行时会被判为不兼容而**静默不加载**；要跑 0.3.7 必须用上面的本地目录方式。

装完在新会话里检查 **Plugins** 中的 **Review gate** 行；改配置后按 DSH 提示重启或让 HMR 生效。GitHub tag/Release 见 [发布](#发布)。

## 快速开始

一条命令划范围，之后不用再管：

```text
/review-scope src/auth/**  !src/**/*.test.*
```

声明之后：

- 写 `src/auth/login.ts` → 静默放行
- 写 `src/utils/helper.ts` → 审批弹窗（默认 `ask`）。拒绝后 Agent 收到
  `Error: [review-gate] ...`；如果当前会话审批策略是 `never`，按
  `onApprovalUnavailable` 处理（默认 `deny`）
- 删除含 `hasPermission(` / `if (!` / `validate(` 的行 → 命中规则，默认 `ask`；规则可配成 `block`
- `/review-scope` → 回显当前范围；`/review-scope clear` → 清除

**未声明范围 = 放行但审计**（`unscoped=true`）。这是刻意选择：装上就处处弹窗的插件没人用。

### 审查顺序页签

右栏 guide（右侧栏 “+” / guide 页）里有 **审查顺序** 入口。打开后：

- 读取当前会话最近一次 `workspace/changes`（第 N 轮），拉取 Host 的改动摘要；
- 优先用 Host 认证路由 `api/review-gate.units`：解析相对 import、按入口可达的连通分量分组，并把命中的 ADR/CLAUDE.md/`@decision` 作为**建议性决策提示**；
- 路由不可用时回退到目录分组（更少数据、无决策提示）；
- 按目录/入口启发式分成 **3–5 个审查单元**，入口文件优先；
- 上/下一组切换；点击文件跳到内置 **changes-review** 页签，不重绘 diff；
- 顶部显示当前 `/review-scope` 范围；没有改动时显示空状态。

数据只读、无正文；决策提示只引用决策文本，不把被删代码写回页面。

## 这条门不做什么

- **不拦 shell。**`bash` / `pwsh` / MCP 工具直接写文件不受约束；`fs/*-intent` 安全网只覆盖主动经过该事件的文件工具。
- **未声明范围就不拦。**只审计不进审批，`/review-scope clear` 之后同理。
- **审批不带参数。**路径、范围、规则都写在插件生成的单行 `displayReason` 标题里。

完整 9 条见 [已知限制](#已知限制请先读)。

## 与 diff 类插件的分工

| | diff 类插件（含 DSH 内置改动卡） | dsh-review-gate |
|---|---|---|
| 介入时机 | 修改后 | 修改前控制 + 修改后顺序 |
| 审查对象 | 代码差异 | 边界、规则、顺序 |
| 判断方式 | 人读 / LLM | 确定性规则 + 确定性分组 |
| 渲染 diff | 自己实现 | 跳转内置 `changes-review` 页签，不重绘 |

我们不做：diff 渲染、预测 diff、确认式放行、LLM 代码质量评审、通用 hooks 运行时。

## 配置

```yaml
# ~/.dsh/profiles/<profile>/cordis.patch.yml
- id: review-gate
  name: '@ailunsin/dsh-review-gate'
  config:
    enabled: true
    locale: auto                 # auto | zh | en（Host 文案；审批标题始终带 en + zh）
    scope:
      enforce: true
      default: ['src/**']        # 没有 /review-scope 时使用；空数组 = 不拦截
      strict: false              # true: 越界直接 deny（默认 ask）
      caseSensitive: false       # Windows 默认不敏感
    rules:
      enabled: true
      disabled: [RG-VALID-003]   # 关闭单条默认规则
      ignorePaths: ['**/*.test.*', '**/fixtures/**', '**/generated/**']
      custom:
        - id: RG-AUTH-001        # 同 ID 覆盖默认规则
          title: 鉴权检查删除
          severity: block        # ask | block
          appliesTo: [edit, write, apply_patch, str_replace_editor]
          patterns: ['hasPermission\s*\(', 'isAuthori[sz]ed\s*\(']
          ignorePaths: ['**/*.test.*']
    protectedPaths: ['.git/**', '**/.git/**', '**/*.pem', '**/*.key']
    onApprovalUnavailable: deny  # deny（默认）| allow
    onInternalError: allow       # 插件自身异常：放行 + 审计 degraded
    limits:
      preExecuteMs: 80
      readFileBytes: 262144
      readFileMs: 20
      ruleMs: 5
      auditQueue: 1000
    audit:
      enabled: true
      dir: ''                    # 空 = $DSH_HOME/review-gate/audit
      maxFileBytes: 8388608
    review:
      maxUnits: 5                # 审查单元上限（1–20）
      importGraph: true          # P2：读取改动文件解析相对 import，做连通分量分组
      decisionSources:           # P2：ADR / 指令文件来源；空数组关闭
        - 'CLAUDE.md'
        - 'AGENTS.md'
        - 'docs/adr'
        - 'docs/decisions'
        - 'docs/decisions.md'
      entryPatterns:             # 入口文件启发式；仅支持 *, **, ?（{a,b}/[]/! 会被拒绝）
        - '**/index.*'
        - '**/main.*'
        - '**/app.*'
        - '**/server.*'
        - '**/cli.*'
        - '**/__init__.py'
        - '**/mod.*'
      snapshot:                  # 0.3.4+：重启后仍显示上一轮文件清单（仅元数据）
        enabled: true
        dir: ''                  # 空 = $DSH_HOME/review-gate/snapshots
```

未知字段、非法枚举、非法 glob 在插件激活时**直接报错**，不会静默忽略。

## 决策矩阵

| 情况 | 审批可用 | 审批不可用（无服务 / `never`） |
|---|---|---|
| 受保护路径 | `deny` | `deny` |
| 命中 `severity: block` 规则 | `deny` | `deny` |
| 越界（`scope.strict=false`） | `ask` | `onApprovalUnavailable`（默认 `deny`） |
| 越界（`scope.strict=true`） | `deny` | `deny` |
| 命中 `severity: ask` 规则 | `ask` | `onApprovalUnavailable` |
| 插件内部异常 / 超时 | 按 `onInternalError`（默认 `allow` + 审计 `degraded`） | 同左 |
| 范围内、无命中 | `allow` | `allow` |

优先级：`deny(protected)` > `deny(block rule)` > `deny(strict scope)` > `ask(scope/rule)` > `allow`。

## 审计

每次决策写一行 JSONL，默认 `$DSH_HOME/review-gate/audit/audit-YYYY-MM-DD.jsonl`：

```json
{"v":1,"ts":"2026-11-17T00:00:00.000Z","type":"decision","sessionId":"…","tool":"write","callId":"…","decision":"ask","reason":"scope-violation","path":"src/utils/helper.ts","scope":["src/auth/**"],"scopeSource":"command","rules":[],"deleted":0,"approval":"available","durationMs":3.1}
```

- 只存路径、规则 ID、行号、短哈希、决策和耗时；**不存文件正文、`old_string`、diff**。
- 审批实际结果另记一行 `type:"approval"`（`outcome=allowed-once|rejected|cancelled|unavailable`）。
- 队列写盘，写失败只告警一次，不影响工具调用；`audit.enabled=false` 完全关闭。

### 审查快照（0.3.4+）

页签成功取到一次改动清单后，会把 `turn/total/added/deleted/files[path,display,added,deleted,binary?,oversized?]` 写到 `$DSH_HOME/review-gate/snapshots`（原子写，保留最近 20 份，文件名是会话哈希 + 补零 seq）。DSH 重启后路由 404 时读回快照，响应带 `stale:true` 与 `capturedAt`；页签显示「Host 已重启，显示 … 的上一轮快照」、文件行不可点击、隐藏打开提示。**不存文件正文、diff、决策提示文本或 `cwd`**；`review.snapshot.enabled=false` 关闭，恢复空态。

0.3.5 起 `prune` 只把文件名匹配 `^[0-9a-f]{16}-\d{10}\.json$` 的文件计入 20 份上限并清理；`review.snapshot.dir` 指向共享目录时，其它 `.json` 文件不会被误删。

## 已知限制（请先读）

1. **不拦 shell。** `bash` / `pwsh` / MCP 工具直接写文件不受本插件约束；`fs/*-intent` 安全网只覆盖**主动经过该事件**的文件工具。需要硬边界时配合 DSH 沙箱模式。
2. **审批不携带参数。** 路径、范围、规则都写在插件生成的 `displayReason` 标题里（单行）；审批请求本身只带 toolName/reason/callId。
3. **`write` 的删除检测是行级近似**，不保证与最终落盘逐行一致；超过 `limits.readFileBytes` 或读不到旧文件时跳过删除检测（规则不产生命中记录，审计仍记录决策）。
4. **未声明范围 = 不拦截**（只审计）。`/review-scope clear` 清除后同样只审计。
5. **审批服务存在但无 answerer 时**（headless / 无 UI），`ask` 由 DSH 管道 fail-closed 成拒绝；`onApprovalUnavailable: allow` 只能覆盖“无审批服务 / 策略 never”两种可判定情形。
6. **子 Agent / fork**：`fork` 会复制父会话前缀（含 `command/run`），因此范围随 fork 继承；`spawn` 子 Agent 是新会话，scope 取自子会话自身，不自动继承父范围。全局 pre-execute 会拦子 Agent 的写入。
7. **符号链接 / `~`**：主门通过 `ctx.fs.resolve` 使用扩展后的绝对路径与后端 realpath 判定；同步 `tools.guard` 仍只能按词法路径，作为最后防线。需要符号链接级硬边界时配合 DSH 沙箱。
8. **P1/P2 审查顺序**：只取当前会话最近一次 `workspace/changes`；分组优先导入图，失败/关闭时回退目录；导入图只解析改动文件之间的相对 JS/TS/Python import，不跟 package、不做跨包图。单元排序仍以入口/改动量为主，不把敏感规则或越界状态混入。
9. **P2 决策提示是保守启发式**：只从显式 `Applies to:` 范围 + 被删行中反引号标识符命中产生；ADR/CLAUDE.md 的表述若没有结构化范围就不会提示；可能漏报，也不构成合规证明。Host 路由经 Connection 认证，读取受 40 文件/8 diff/20 决策文件上限约束。

## 兼容性

- DSH `0.3.0-rc.2`（`engines.dsh` 精确锁定；DSH 发版后同步验证升级）。
- Host 要求 profile 组成 `@deepseek-ai/dsh-session-projection`（shipped `dsh-base` 已包含）；没有该服务时插件不会激活，而不是静默降级。
- Client 页签要求 `@deepseek-ai/dsh-client-ui-sidebar-right` 与内置 `changes-review` 类型；P1 已在当前 Desktop profile 完成 Client Inspect 注册验证。
- `commands` / `fs` / `approval` 是可选服务：缺失时 `/review-scope`、fs 安全网或审批降级分别不可用，但配置默认范围与规则仍然工作。

## 开发

```text
node --test "test/*.test.js"   # 151 tests
node e2e/run.mjs               # 真实 DSH headless：never 策略 + fs 安全网
node e2e/approval.mjs          # 真实 DSH headless：ask → 拒绝 / ask → 允许 + approval 审计
node scripts/check-syntax.mjs
node scripts/build-release.mjs --name @ailunsin/dsh-review-gate
```

无构建步骤：`src/*.js` 就是运行文件，Host 半只依赖 Node 内置模块与 DSH 的公开服务。

## 发布

发布形态（D4）：GitHub + npm + 自建索引。

- GitHub：`AiLunSin/dsh-review-gate`（已推送，tag/Release 见仓库）
- npm：`@ailunsin/dsh-review-gate@0.3.5`（latest）；仓库已到 `0.3.6`，**未发布**
- 本机 profile：`link:` 本地目录，解析到 `0.3.6`
- 索引：仓库根 `index.json`，格式按 DSH 官方 `plugin-market` 校验

具体命令与当前状态见 `docs/release.md`。

## 路线图

- [x] 需求分析（v0.2，已按 DSH 0.2.2-rc.3 源码核验）
- [x] 技术方案（v0.2）
- [x] 决策定稿（D1–D4，F-13/F-14 砍掉）
- [x] M0 技术验证（6/6 关闭；第 5/6 项在 P1 落地）
- [x] M1 P0：范围门 + 敏感删除 + 审计 + 审批文案 + fs 安全网
- [x] M2 P1：审查单元与顺序导航（侧栏页签、Client 注册已验证）
- [x] M3 P2：导入图分组、决策源标注（保守启发式）

## 文档

- [需求分析报告](docs/requirements-analysis.zh-CN.md)
- [技术方案](docs/technical-design.zh-CN.md)
- [决策记录](docs/decisions.md)
- [M0 技术验证](docs/spike-m0.md)

## License

MIT
