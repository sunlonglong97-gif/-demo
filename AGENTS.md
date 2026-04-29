# 项目上下文

## 项目概述

**沉默的剂量** —— 放射防护课程交互学习网页。

为预防医学专业本科生设计的游戏化学习平台。叙事框架：玩家作为疾控中心调查员，调查某三甲医院核医学科放射源管理异常事件。在进入现场前，需通过"基础能力模拟系统"完成两个训练模块。

### 版本技术栈

- **Framework**: Next.js 16 (App Router)
- **Core**: React 19
- **Language**: TypeScript 5
- **UI 组件**: shadcn/ui (基于 Radix UI)
- **Styling**: Tailwind CSS 4

## 目录结构

```
├── public/                 # 静态资源
├── src/
│   ├── app/                # 页面路由与布局
│   │   ├── globals.css     # 全局样式 + 粒子动画 keyframes
│   │   ├── layout.tsx      # 根布局
│   │   └── page.tsx        # 入口（渲染 GameShell）
│   ├── components/
│   │   ├── ui/             # Shadcn UI 组件库
│   │   ├── GameShell.tsx   # 主框架：叙事/地图/HUD/结果页
│   │   ├── ConceptGame.tsx # 模块一：术语破译室
│   │   ├── RayGame.tsx     # 模块二：仪器操作室
│   │   └── KnowledgePanel.tsx # 知识点速查面板
│   ├── hooks/
│   │   ├── useGameProgress.ts   # localStorage 进度持久化
│   │   └── useGameState.ts      # 游戏核心状态（能量/分数/连击/徽章）
│   └── lib/
│       ├── utils.ts        # cn 工具函数
│       └── gameData.ts     # 放射防护核心数据（概念/射线/对比表）
├── next.config.ts
├── package.json
└── tsconfig.json
```

## 核心组件说明

### GameShell.tsx
- **职责**: 总控框架，管理 `GamePhase` 状态机（story/map/concept/ray/result/knowledge/badges）
- **叙事**: "沉默的剂量 — 辐射异常调查"，开场三段剧情动画
- **地图导航**: 模块一（术语破译室）→ 模块二（仪器操作室），完成前者解锁后者
- **HUD**: 生命值、连击、分数、提示次数
- **保留功能**: 知识点速查、调查员资质（徽章）、错题本

### ConceptGame.tsx — 术语破译室
- **核心交互**: 阅读现场调查报告 → 点击高亮术语 → 弹出交互式粒子动画演示
- **粒子动画组件**:
  - `DemoRadioactiveSubstance`: 原子核自发衰变，发射 α/β/γ 粒子动画
  - `DemoRadiation`: X光机 vs 放射性物质对比动画
  - `DemoExposure`: 可切换人体 SVG 模型（外照射/内照射/体表污染）
  - `DemoContamination`: 污染扩散 + 清洗动画，配合检测仪读数变化
- **关系图谱**: 7个概念卡片拖拽到概念网络位置，完成后自动绘制连线并判分

### RayGame.tsx — 仪器操作室
- **粒子穿透观测窗 (`ParticleBeam`)**:
  - 实时 CSS 粒子动画：α大球短距、β小球中距、γ细线长距
  - 放置不同屏障材料（纸/铝/铅/人体等）实时改变穿透率
  - 用 CSS 变量 `--angle` / `--distance` 驱动 `@keyframes particleFly`
  - 预生成随机偏移数据（`PRESET_PARTICLE_DATA`）避免 React 19 purity 规则冲突
- **射线判定**: 三个未知样品，根据穿透观测结果贴标签
- **应急推演**: 三个事故场景，从工具箱选择正确防护装备组合

### KnowledgePanel.tsx
- **用户明确认可保留**，三栏标签页：核心概念 / 射线对比 / 防护原则
- 静态数据来自 `gameData.ts`

## 游戏化机制

- **能量系统**: 答错扣 10 点，能量低于 30 时 HUD 闪烁警告
- **连击倍率**: 连续正确答题叠加分数
- **星级评定**: 每关 0-3 星
- **徽章系统**: 8 个调查员资质徽章（定义在 `useGameState.ts` 的 `BADGES`）

## 包管理规范

**仅允许使用 pnpm** 作为包管理器，**严禁使用 npm 或 yarn**。

## 开发规范

### 编码规范

- 默认按 TypeScript `strict` 心智写代码；禁止隐式 `any` 和 `as any`
- 函数参数、返回值、事件对象、`catch` 错误应有明确类型
- 清理未使用的变量和导入

### Hydration 问题防范

1. 严禁在 JSX 渲染逻辑中直接使用 `typeof window`、`Date.now()`、`Math.random()` 等动态数据。必须使用 `'use client'` 并配合 `useEffect` + `useState`
2. **禁止使用 head 标签**，优先使用 metadata

### React 19 Purity 规则（Critical）

- 渲染阶段禁止调用 `Math.random()`
- 渲染阶段禁止读取 `ref.current`
- 解决方案：
  1. 随机数据在**模块顶层**预生成（如 `PRESET_PARTICLE_DATA`）
  2. 状态变化放到 `useEffect` 或事件处理器中
  3. 用 `useState(() => ...)` 懒初始化替代 `useRef(Math.random())`

## 关键动画 CSS

位于 `src/app/globals.css`:

```css
@keyframes alphaFly    /* α粒子短距离飞出 */
@keyframes betaFly     /* β粒子中距离飞出 */
@keyframes gammaFly    /* γ射线快速远距飞出 */
@keyframes particleFly /* 通用粒子飞行动画，依赖 --angle / --distance CSS 变量 */
```

## 常见修改位置

| 需求 | 文件 |
|------|------|
| 修改叙事/剧情 | `GameShell.tsx` → `storyFrames` |
| 修改概念定义/数据 | `src/lib/gameData.ts` |
| 修改粒子动画参数 | `globals.css` keyframes + `ConceptGame.tsx` / `RayGame.tsx` |
| 修改关卡评分逻辑 | `ConceptGame.tsx` → `finish()` / `RayGame.tsx` → `calcScore()` |
| 修改徽章条件 | `useGameState.ts` → `BADGES` |
