# Argus 看板

> 错误监控系统的前端：看趋势、看问题、看单条异常的堆栈、管告警规则。
> 后端在 [`../backend`](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend)，SDK 在 [`../Argus-Util`](https://github.com/guhuang666/Argus-Frontend-Monitoring-SDK-and-Cli)。
> 完整链路（注册账号 → 建项目 → 装 SDK → 上报 → 看板验收）见 [backend README 的「端到端跑通」](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/README.md#端到端跑通从注册账号到看板看到数据)。

**技术栈**：React 19 · TypeScript · Vite · React Router 8（数据路由）· TanStack Query 5 · antd 6 · ECharts 6

---

## 1. 怎么跑

```bash
npm install
npm run dev        # http://localhost:5173，/api 自动代理到后端
```

后端默认在 `http://localhost:3000`，要指到别的机器就设环境变量：

```bash
VITE_PROXY_TARGET=http://47.119.32.85 npm run dev
```

| 命令 | 作用 |
|---|---|
| `npm run dev` | 开发服务器（HMR + `/api` 代理） |
| `npm run build` | `tsc -b` 类型检查 + `vite build` → `dist/` |
| `npm run preview` | 预览构建产物 |
| `npm run lint` | ESLint |

---

## 2. 页面与路由

```
/login                        公开，不进布局
/                             └─ RequireAuth（没凭据送回 /login）
   index                         项目列表 ← 登录后的落地页
   /projects/:projectId
      /overview                 概览：趋势 + Top 榜 + PV/UV/错误率
      /errors                   异常明细（单条事件）
      /issues                   问题列表（可筛选 / 排序 / 改状态）
      /issues/:id               问题详情（堆栈、发生次数、影响用户）
      /performance              性能趋势（LCP / CLS / INP 分位数）
      /settings                 项目设置（目前只有告警规则）
```

项目 id 是地址的一部分，所以**可分享、可刷新、可后退**：`/projects/<id>/issues` 发给同事，他看到的就是同一个项目同一个页面。

---

## 3. 目录

```
src/
├── api/            client（唯一 HTTP 出口）/ queries / queryClient / types
├── auth/           token 存取（localStorage）
├── components/     AppLayout / RequireAuth / TrendChart / FramesView / 各弹窗
├── pages/          8 个页面，与上面的路由一一对应
├── utils/          format（时间/数字）/ issue（状态文案）/ project / alert
├── router.tsx      路由表
├── App.tsx         全局 Provider：antd ConfigProvider + QueryClientProvider + RouterProvider
└── main.tsx        入口（只挂 StrictMode，页面由路由决定）
```

---

## 4. 三个约定

| 约定 | 说明 |
|---|---|
| **所有请求走 `src/api/client.ts`** | 基址是相对路径 `/api`，开发期靠 Vite 代理转给后端；浏览器视角始终同源，没有跨域与预检 |
| **登录态放 `localStorage`**（`argus:token`） | 配 `Authorization: Bearer`。代价是 XSS 能读走它，所以前端不能有 XSS；好处是天然没有 CSRF |
| **数据统一走 TanStack Query** | 缓存在 `queryClient.ts` 里集中配置，不要在组件里手写 `useEffect + fetch` |

另有两处是构建配置的硬约束，**改代码时别绕开**：

- `vite.config.ts` 里 `build.sourcemap: 'hidden'`——给 Sourcemap 上传 CLI 用。
- `tsconfig` 开了 `erasableSyntaxOnly`（Vite 只做类型擦除）。所以**不能用构造函数参数属性**（`constructor(readonly x: T)`）这类"会生成运行时代码"的 TS 语法，`ApiError` 就是这么写的。

---

## 5. 和后面的接口对照

`npm run dev` 下的代理只是一层转发，`/api/v1/xxx` 的路径与后端 controller 完全一致（**不做 rewrite**，多一步重写反而容易把前缀改漂）。后端接口一览见 [`../backend/README.md`](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/README.md) §7。

---

## 6. 每个页面读哪张表

这是理解后端性能设计的关键：**趋势和排行走聚合表，只有详情页碰明细**。

| 页面 | 数据来源 | 说明 |
|---|---|---|
| 概览 | `issue_stats_hourly` + `sessions` | 小时聚合 + 会话记录，都是小表 |
| 问题列表 | `error_groups` | 按 `last_seen` 排序，带筛选 |
| **问题详情** | `error_groups` + **`error_events`** | **唯一读明细的页面**，且分页 + 只返回所需字段 |
| 性能 | `performance_metrics` | 分位数由后端算好，前端只画 |

**为什么这条重要**：`error_events` 保留 30 天后会被分区整块删掉。任何"跨 30 天"的趋势如果去扫明细，过期后就查不到数据了——所以 backend 有一条硬约束：**趋势 / 排行 / 概览只能读预聚合表**。

反过来说，如果你在 dashboard 里新增一个页面，要查"历史趋势"，**不能**让它去拉 `/api/v1/errors`（明细接口），要走 `/stats/*`。

---

## 相关文档

| 想知道什么 | 看哪里 |
|---|---|
| 系统怎么拆的、一条错误怎么流动 | [设计：架构](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/docs/设计-架构.md) |
| 表结构、分区、索引为什么这么建 | [设计：数据模型](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/docs/设计-数据模型.md) |
| Sourcemap 原理、堆栈怎么还原成源码 | [设计：Sourcemap 与符号化](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/docs/设计-Sourcemap与符号化.md) |
| 接口能扛多少、瓶颈在哪 | [压测报告](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/docs/压测报告.md) |
| 故障演练：熔断降级 / 积压影响 | [熔断降级](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/docs/演练报告-熔断降级对比实验.md) · [Worker 积压](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/docs/演练报告-Worker积压对API上报的影响.md) |
| **全部文档索引** | [docs/README.md](https://github.com/guhuang666/Argus-Frontend-Monitoring-backend/blob/master/docs/README.md) |
