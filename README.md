<div align="center">
  <h1>meetpoint｜跨城见面计划</h1>
  <p>散在几座城的朋友，这次在哪儿见？</p>
  <p>Cross-City Meetup &amp; Midpoint City Planner for 2–6 People</p>
  <p>
    <a href="https://www.meetpoint.space"><strong>立即在线体验 · https://www.meetpoint.space</strong></a>
  </p>
  <p>
    <a href="https://www.meetpoint.space"><img src="https://img.shields.io/badge/Live%20Demo-meetpoint.space-6968d9?style=flat-square" alt="Live Demo: meetpoint.space" /></a>
    <img src="https://img.shields.io/badge/Next.js-16.2-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16.2" />
    <img src="https://img.shields.io/badge/React-19.2-149eca?style=flat-square&logo=react&logoColor=white" alt="React 19.2" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5" />
    <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3ecf8e?style=flat-square&logo=supabase&logoColor=white" alt="Supabase PostgreSQL" />
    <img src="https://img.shields.io/badge/AI-DeepSeek%20Multi--Agent-7f70d4?style=flat-square" alt="AI: DeepSeek Multi-Agent" />
    <img src="https://img.shields.io/badge/Tests-Vitest%204-6e9f18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest 4" />
  </p>
</div>

**meetpoint（跨城见面计划）** 是一个专为 **2–6 人跨城见面** 设计的开源在线规划工具。

当朋友、家人或同事分散在不同城市时，决定去哪座城市见，往往需要大家分别查机票、火车票，再在群里反复比较时间和费用。**meetpoint** 用一个共享链接收集所有人的出发城市与交通偏好，结合**确定性地理中点基准**与**真实航班/列车票价核验**，为大家选出合适的见面城市，并在真实数据查全并通过核验后生成「省钱方案」与「省时方案」。

> **TL;DR (English Overview)**: **meetpoint** is an open-source, cross-city meetup and midpoint city planner built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **Supabase (PostgreSQL)**, and **DeepSeek Multi-Agent orchestration**. Designed for 2–6 people spread across cities in China, it collects departure cities and transport preferences (flight, high-speed rail, regular train) via a single shareable link, persists a deterministic geographic midpoint baseline city, queries live flight and train fares through an isolated travel gateway, and publishes verified **Lowest Cost (省钱方案)** and **Fastest (省时方案)** schemes—with zero hallucinated prices or fake routes.

---

## 在线体验与界面预览

立即访问线上体验版：[https://www.meetpoint.space](https://www.meetpoint.space)

<p align="center">
  <a href="https://www.meetpoint.space">
    <img src="./docs/images/home-desktop.png" alt="meetpoint 首页桌面端预览" width="100%" />
  </a>
</p>

<table>
  <tr>
    <td align="center" width="68%">
      <img src="./docs/images/create-desktop.png" alt="meetpoint 创建见面计划界面" width="100%" /><br />
      <sub>创建跨城见面计划（30 秒填写计划名称、到达日期与参与人数）</sub>
    </td>
    <td align="center" width="32%">
      <img src="./docs/images/home-mobile.png" alt="meetpoint 移动端浏览器自适应界面" width="240" /><br />
      <sub>手机浏览器自适应体验（免安装直接访问）</sub>
    </td>
  </tr>
</table>

---

## 为什么选择 meetpoint？与传统跨城约见方式对比

| 维度 | 传统群聊手动查票 / 普通地图中点 | meetpoint（跨城见面计划） |
| --- | --- | --- |
| **多人信息收集** | 群聊接龙散乱、每个人各自查完发截图，难以对齐日期与预算 | **一个共享邀请链接**收集所有参与者的出发城市与可接受交通方式 |
| **票价与路线真实性** | 仅算直线几何中心忽略交通可达性，或用模糊估价误导决策 | **真实机票、高铁/动车与普速火车核验**；数据未查全时绝不用估算价格或虚构路线补齐 |
| **方案对比与兜底** | 需要自己手动汇总每个人的车次、耗时和总开销 | 自动先给出**确定性中点基准城市**；真实数据核验通过后同步生成**省钱方案**与**省时方案** |
| **备选城市切换** | 换个备选城市相当于全部重查一遍 | 支持**备选城市私密预览**（发起人/请求者可见）及**发起人原子替换**已发布方案 |
| **使用门槛** | 需要安装多个 App 或强制注册登录 | **手机与电脑浏览器打开即用**，无需安装 App，本机自动保存最近参与记录 |

---

## 三步完成安排

1. **创建计划**：发起人填写计划名称、计划到达日期与参与人数上限（2–6 人），生成专属邀请链接。
2. **群内收集**：将链接发到群里，每位参与者填写姓名、出发城市（支持内置枢纽城市库与高德地级市补全）以及可接受的交通方式（飞机 / 高铁动车 / 普速火车）。
3. **查看方案**：人齐后点击「开始见面」，查看推荐见面城市，以及数据完整核验后的「省钱方案」「省时方案」和每个人的出发/到达时间、行程时长与票价。

### 适用场景
- **异地朋友 / 老同学聚会**：散落在不同城市，想找一个大家交通都折中、总价或总耗时更优的城市见面。
- **跨城家庭团聚**：长辈与家人从各自城市出发，对比直达高铁/普速与航班组合。
- **分布式团队 / 同事线下见面**：2–6 人小团队快速确定线下碰头城市。

---

## 核心能力一览

| 模块 | 核心能力 | 说明 |
| --- | --- | --- |
| **协同收集** | 共享邀请链接 | 2–6 人无需登录即可各自填报出发城市与交通偏好 |
| **中点兜底** | 确定性基准城市 | 基于服务端规范坐标、地理中点与枢纽城市库自动生成，实时查票期间立即可见 |
| **真实核验** | 机票 + 高铁/动车 + 普速 | 仅在真实票价与路线覆盖完整且通过策略回放校验后发布推荐方案 |
| **双维方案** | 省钱方案 & 省时方案 | 展示团队总开销、每人交通方式、起止时间、行程时长与数据新鲜度 |
| **备选城市** | 私密预览与原子替换 | 支持搜索备选城市发起私密预览，由发起人确认后原子替换共享结果 |
| **本地记录** | 最近参与计划（`/records`） | 在当前设备保存最近参与过的见面计划，方便随时回看 |
| **跨端访问** | 响应式 Web 应用 | 手机与桌面浏览器直接访问，无需下载安装客户端 |

---

## 系统架构与可靠性设计

meetpoint 采用分层解耦的服务端架构，兼顾响应速度与结果可信度：

- **两层可靠性保障**：
  - **确定性基准层**：每次自动运行先基于服务端规范坐标（含高德地级市坐标）、地理中点与内置枢纽城市库持久化基准推荐城市，确保实时查询尚未完成或部分失败时仍有清晰可看的城市建议，且不夹带虚构票价。
  - **已核验方案层**：只有当所有参与者的真实路线与票价覆盖完整、并通过数据库侧策略回放校验后，才正式发布「省钱方案」与「省时方案」。
- **Multi-Agent 编排与后台 Worker**：通过有界持久化状态机（`run-orchestrator`）、推进租约（advance lease）与独立后台 `run-worker` 协同推进任务；DeepSeek 模型边界采用严格本地 Schema 校验、超时重试与确定性下游守卫。
- **隔离出行数据网关**：`services/travel-provider-gateway/` 作为独立的内部 Node 服务封装航班与列车查询，内置缓存、重试、并发控制与熔断机制，且不向外部供应商传递任何参与者身份信息。
- **双部署拓扑**：支持 Vercel Services（[vercel.json](vercel.json)）与阿里云 ECS Docker Compose 三服务部署（[deploy/aliyun/compose.yaml](deploy/aliyun/compose.yaml)：`frontend` + `travel-gateway` + `run-worker`）。

更多技术细节请查阅：
- [架构说明（docs/architecture.md）](docs/architecture.md)
- [接入与部署指南（docs/integration-guide.md）](docs/integration-guide.md)

---

## 技术栈与目录结构

- **前端与全栈框架**：Next.js `16.2.10`（App Router）· React `19.2.4` · TypeScript `5` · Tailwind CSS `4`
- **数据与校验**：Supabase / PostgreSQL · Zod `4`
- **AI 与出行网关**：DeepSeek（`openai` SDK）· 独立 Node 出行网关（WebSocket / HTTP）
- **测试**：Vitest `4`（单元测试与 PostgreSQL 集成测试）

```text
meetpoint/
├── src/
│   ├── app/              # Next.js App Router 页面与 API Route Handlers（/、/create、/p/[id]、/records）
│   ├── components/       # 计划填报、状态展示、省钱/省时方案卡片与备选城市流程组件
│   ├── lib/              # 领域逻辑、Multi-Agent 编排、基准算法、校验策略与内存 fallback 存储
│   └── worker/           # 独立推荐任务后台轮询 Worker
├── services/
│   └── travel-provider-gateway/  # 隔离的出行供应商网关服务
├── supabase/             # PostgreSQL Schema 与数据库迁移
├── deploy/               # 阿里云 Docker Compose 等部署配置
├── docs/                 # 架构说明、接入部署指南与预览截图
└── tests/                # Vitest 测试套件
```

---

## 本地开发与运行

### 环境要求
- Node.js `>= 20`
- npm

### 快速启动

```sh
# 1. 安装依赖
npm install

# 2. 复制环境变量模板（未配置 Supabase 时会自动使用本地内存 fallback 存储进行冒烟测试）
cp .env.example .env.local

# 3. 启动本地开发服务器
npm run dev
```

### 常用脚本

```sh
npm test                  # 运行 Vitest 单元测试
npm run test:postgres     # 运行 PostgreSQL 集成测试
npm run lint              # 运行 ESLint 检查
npm run build             # 构建生产版本
npm run worker:recommendation  # 启动本地推荐任务 Worker
```

---

## 使用说明与常见问题（FAQ）

> **使用说明**：meetpoint 用于帮助大家选择见面城市和比较出行方案，不直接提供订票、支付、酒店或市内路线服务。票价和班次可能随时间变化，请以购票平台的最终信息为准。只有在真实票价和路线数据查询完整并通过核验后，页面才会显示「省钱方案」和「省时方案」；如果数据不完整，页面仅提供基础城市建议，不会用估算价格或虚构路线补齐结果。

1. **当前支持哪些地区和交通方式？**
   支持中国境内 2–6 人单程跨城见面规划，覆盖飞机、高铁/动车和普速火车。
2. **为什么有时候只看到推荐城市，没有显示具体票价？**
   为了避免“假价格”误导大家，只有当所有参与者的真实航线/车次票价查询完整并通过核验后，才会发布「省钱方案」和「省时方案」。
3. **需要下载 App 或注册账号吗？**
   不需要。手机和电脑浏览器直接打开 [https://www.meetpoint.space](https://www.meetpoint.space) 即可使用，最近参与过的计划会自动保存在当前设备浏览器中。
4. **如何自己部署或接入外部出行数据源？**
   请参考 [接入与部署指南](docs/integration-guide.md) 与 [架构说明](docs/architecture.md)，支持 Vercel 与 Docker Compose 部署。
