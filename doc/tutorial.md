# 空气扑克（Air Poker）完整教程

> 面向"用 vibe coding 把项目做出来、但想真正读懂它"的开发者。  
> 本文所有结论都对应仓库中的真实文件与可执行代码，基线提交 `65b0da2`，写作时 `npm test` 实测 **202 个用例全部通过**（约 20 秒）。  
> 文档与代码冲突时，以 `game/` 源码和 `tests/` 为准——这也是项目自己的规矩（见 `AGENTS.md`）。

---

## 目录

<details>
<summary>展开完整目录（23 章 · 121 小节）</summary>

**第一部分 · 认识它**

- [0. 读之前：你需要什么，读完能得到什么](#0-读之前你需要什么读完能得到什么)
  - [0.1 前置知识](#01-前置知识)
  - [0.2 读完你能做到什么](#02-读完你能做到什么)
  - [0.3 四条阅读路径](#03-四条阅读路径)
- [1. 项目定位：它到底是什么](#1-项目定位它到底是什么)
  - [1.1 一句话](#11-一句话)
  - [1.2 它解决的三类技术问题](#12-它解决的三类技术问题)
  - [1.3 它明确不是什么](#13-它明确不是什么)
  - [1.4 为什么这类项目特别适合 vibe coding，也特别容易被写坏](#14-为什么这类项目特别适合-vibe-coding也特别容易被写坏)
- [2. 五分钟跑起来](#2-五分钟跑起来)
  - [2.1 环境](#21-环境)
  - [2.2 获取代码](#22-获取代码)
  - [2.3 启动](#23-启动)
  - [2.4 第一次自检](#24-第一次自检)
  - [2.5 第一次自检的预期输出](#25-第一次自检的预期输出)
  - [2.6 界面长什么样](#26-界面长什么样)
  - [2.7 三十秒玩法速记](#27-三十秒玩法速记)
  - [2.8 固定种子的黄金对局](#28-固定种子的黄金对局)
- [3. 技术形态：一个"没有构建"的静态站点](#3-技术形态一个没有构建的静态站点)

**第二部分 · 读懂核心**

- [4. 整体架构：四层 + 一条单向依赖流](#4-整体架构四层--一条单向依赖流)
  - [4.1 分层图](#41-分层图)
  - [4.2 依赖矩阵（可执行的事实）](#42-依赖矩阵可执行的事实)
  - [4.3 检查器还管什么](#43-检查器还管什么)
  - [4.4 为什么是「闭包 + 快照」，不是 class 或状态库](#44-为什么是闭包--快照不是-class-或状态库)
- [5. 目录结构：每个文件到底管什么](#5-目录结构每个文件到底管什么)
- [6. 游戏核心逐模块](#6-游戏核心逐模块)
  - [6.1 `game/data.js`：两组常量](#61-gamedatajs两组常量)
  - [6.2 `game/rules.js`：牌型与钱](#62-gamerulesjs牌型与钱)
  - [6.3 `game/cards.js`：实体牌与求解器](#63-gamecardsjs实体牌与求解器)
  - [6.4 `game/deal.js`：十个数字是怎么来的](#64-gamedealjs十个数字是怎么来的)
  - [6.5 `game/betting.js`：下注的全部数学](#65-gamebettingjs下注的全部数学)
  - [6.6 `game/breathing.js`：时间如何变成空气](#66-gamebreathingjs时间如何变成空气)
  - [6.7 `game/records.js`：让 50 罐空气可以逐笔对账](#67-gamerecordsjs让-50-罐空气可以逐笔对账)
  - [6.8 `game/engine.js`：唯一的状态机](#68-gameenginejs唯一的状态机)
  - [6.9 AI 与难度：`ai*.js`、`difficulty.js`、`opponents.js`](#69-ai-与难度aijsdifficultyjsopponentsjs)
  - [6.10 `contracts.js`：目标不是规则](#610-contractsjs目标不是规则)

**第三部分 · 表现层与流程**

- [7. 浏览器适配层](#7-浏览器适配层)
  - [7.1 `app.js`：唯一允许"产生副作用"的地方](#71-appjs唯一允许产生副作用的地方)
  - [7.2 `browser/turn-clock.js`：只调度，不判断](#72-browserturnclockjs只调度不判断)
  - [7.3 `browser/match-clock.js`：绝对时长心跳](#73-browsermatchclockjs绝对时长心跳)
  - [7.4 `browser/record-store.js`](#74-browserrecordstorejs)
  - [7.5 `browser/scene-motion.js`](#75-browserscenemotionjs)
  - [7.6 `browser/share.js`](#76-browsersharejs)
  - [7.7 `browser/visit-counter.js`](#77-browservisitcounterjs)
- [8. 渲染层：模板字符串 + 全量替换](#8-渲染层模板字符串--全量替换)
  - [8.1 `ui/render.js`：组合与焦点恢复](#81-uirenderjs组合与焦点恢复)
  - [8.2 `ui/pages.js`](#82-uipagesjs)
  - [8.3 `ui/battle.js`：五个阶段的模板](#83-uibattlejs五个阶段的模板)
  - [8.4 `ui/hand-builder.js`：草稿不是状态](#84-uihandbuilderjs草稿不是状态)
  - [8.5 `ui/tutorial.js`：一个完全独立的练习状态机](#85-uitutorialjs一个完全独立的练习状态机)
  - [8.6 `ui/review.js` 与 `ui/record.js`](#86-uireviewjs-与-uirecordjs)
  - [8.7 `ui/share.js` 与 `ui/share-qr.js`](#87-uisharejs-与-uishareqrjs)
  - [8.8 `ui/modes.js`](#88-uimodesjs)
  - [8.9 `i18n.js` 与样式](#89-i18njs-与样式)
- [9. 主要业务流程与数据流](#9-主要业务流程与数据流)
  - [9.1 启动流程](#91-启动流程)
  - [9.2 一局的状态机](#92-一局的状态机)
  - [9.3 一轮的完整数据流（以"玩家加注"为例）](#93-一轮的完整数据流以玩家加注为例)
  - [9.4 时间推进数据流](#94-时间推进数据流)
  - [9.5 结算与记账流](#95-结算与记账流)
  - [9.6 记录 → 归档 → 复盘 → 分享](#96-记录-→-归档-→-复盘-→-分享)
  - [9.7 教学流程](#97-教学流程)
- [10. 关键配置与运行方式](#10-关键配置与运行方式)
  - [10.1 `package.json` 脚本](#101-packagejson-脚本)
  - [10.2 `scripts/harness/config.js` 的四张清单](#102-scriptsharnessconfigjs-的四张清单)
  - [10.3 CI 与发布](#103-ci-与发布)
  - [10.4 部署到你自己的 Pages](#104-部署到你自己的-pages)
  - [10.5 运行时开关](#105-运行时开关)
- [11. 重要函数 / 接口速查](#11-重要函数--接口速查)
  - [11.1 引擎四个 API](#111-引擎四个-api)
  - [11.2 纯函数清单（可直接单测）](#112-纯函数清单可直接单测)
  - [11.3 UI / 浏览器工厂](#113-ui--浏览器工厂)
  - [11.4 一条完整的调用链（从点击到像素）](#114-一条完整的调用链从点击到像素)

**第四部分 · 判断与动手**

- [12. 设计决策：为什么长这样](#12-设计决策为什么长这样)
  - [12.1 规则做成纯函数，状态只有一个来源](#121-规则做成纯函数状态只有一个来源)
  - [12.2 隐私裁剪放在数据出口](#122-隐私裁剪放在数据出口)
  - [12.3 三件套编号：`sessionId` / `attemptId` / `turnId`](#123-三件套编号sessionid--attemptid--turnid)
  - [12.4 时间用绝对量](#124-时间用绝对量)
  - [12.5 记账而不是"算余额"](#125-记账而不是算余额)
  - [12.6 记录器只记事实](#126-记录器只记事实)
  - [12.7 静态站点 + AST 架构检查](#127-静态站点--ast-架构检查)
  - [12.8 表现与对局解耦](#128-表现与对局解耦)
  - [12.9 全量 `innerHTML` 渲染](#129-全量-innerhtml-渲染)
  - [12.10 不存进行中对局](#1210-不存进行中对局)
- [13. 优点与局限（诚实评估）](#13-优点与局限诚实评估)
  - [13.1 做得好的地方](#131-做得好的地方)
  - [13.2 明确的局限](#132-明确的局限)
  - [13.3 适合 / 不适合继续加什么](#133-适合--不适合继续加什么)
- [14. 常见修改场景（照着做）](#14-常见修改场景照着做)
  - [14.1 改一句界面文案](#141-改一句界面文案)
  - [14.2 调数值（罐时长、时限、轮数、底注）](#142-调数值罐时长时限轮数底注)
  - [14.3 改下注规则](#143-改下注规则)
  - [14.4 加一档难度](#144-加一档难度)
  - [14.5 调 AI 强度](#145-调-ai-强度)
  - [14.6 改界面/加页面](#146-改界面加页面)
  - [14.7 给记录加字段](#147-给记录加字段)
  - [14.8 改战报/分享](#148-改战报分享)
- [15. 扩展入口：想做更大的改动](#15-扩展入口想做更大的改动)
  - [15.1 新增一个阶段](#151-新增一个阶段)
  - [15.2 新增一种资源](#152-新增一种资源)
  - [15.3 加"进行中存档"](#153-加进行中存档)
  - [15.4 做联机](#154-做联机)
- [16. 新手最容易误解的 20 个点（外加一份风险清单）](#16-新手最容易误解的-20-个点外加一份风险清单)
  - [16.1 "25 罐 AIR 就是 25 点血"](#161-25-罐-air-就是-25-点血)
  - [16.2 "未开储备为 0 就死了"](#162-未开储备为-0-就死了)
  - [16.3 "跟注后对手还能再加注"](#163-跟注后对手还能再加注)
  - [16.4 "双方不能使用同一张牌"](#164-双方不能使用同一张牌)
  - [16.5 "成手失败会消耗牌"](#165-成手失败会消耗牌)
  - [16.6 "双方都失败就换一轮"](#166-双方都失败就换一轮)
  - [16.7 "`round` 就是第几轮"](#167-round-就是第几轮)
  - [16.8 "`getState()` 能看到全部状态"](#168-getstate-能看到全部状态)
  - [16.9 "`state.accounting` 就是账本"](#169-stateaccounting-就是账本)
  - [16.10 "`state.feed` 是界面日志"](#1610-statefeed-是界面日志)
  - [16.11 "动画播完就结算了"](#1611-动画播完就结算了)
  - [16.12 "计时是 `setInterval` 累加出来的"](#1612-计时是-setinterval-累加出来的)
  - [16.13 "改 `styles/base.css` 页面就会变"](#1613-改-stylesbasecss-页面就会变)
  - [16.14 "新增 JS 文件放进去就能用"](#1614-新增-js-文件放进去就能用)
  - [16.15 "`game/` 里用一下 `document` 没关系"](#1615-game-里用一下-document-没关系)
  - [16.16 "刷新页面能接着打"](#1616-刷新页面能接着打)
  - [16.17 "AI 在偷看我的牌"](#1617-ai-在偷看我的牌)
  - [16.18 "AI 的胜率就是模型里的 win"](#1618-ai-的胜率就是模型里的-win)
  - [16.19 "战报里应该有对手的牌"](#1619-战报里应该有对手的牌)
  - [16.20 "测试过了就没问题"](#1620-测试过了就没问题)
  - [16.21 额外风险清单（改代码时留意）](#1621-额外风险清单改代码时留意)
  - [16.22 环境故障对照表](#1622-环境故障对照表)
- [17. 从零实现：按依赖顺序写一遍](#17-从零实现按依赖顺序写一遍)
  - [17.1 第 1 步：`data.js` + `rules.js`（30 分钟）](#171-第-1-步datajs--rulesjs30-分钟)
  - [17.2 第 2 步：`cards.js`（1 小时）](#172-第-2-步cardsjs1-小时)
  - [17.3 第 3 步：`deal.js`（1 小时）](#173-第-3-步dealjs1-小时)
  - [17.4 第 4 步：`betting.js`（1 小时）](#174-第-4-步bettingjs1-小时)
  - [17.5 第 5 步：`breathing.js`（30 分钟）](#175-第-5-步breathingjs30-分钟)
  - [17.6 第 6 步：`records.js`（2 小时，最需要耐心）](#176-第-6-步recordsjs2-小时最需要耐心)
  - [17.7 第 7 步：`engine.js`（半天）](#177-第-7-步enginejs半天)
  - [17.8 第 8 步：`ui/` + `app.js`（一天）](#178-第-8-步ui--appjs一天)
  - [17.9 如果只做最小可玩版](#179-如果只做最小可玩版)

**第五部分 · 参考**

- [18. 建议阅读路径（详细版）](#18-建议阅读路径详细版)
  - [18.1 30 分钟：建立"它在干什么"的直觉](#181-30-分钟建立它在干什么的直觉)
  - [18.2 半天：读懂核心](#182-半天读懂核心)
  - [18.3 一天：读懂表现层与工程](#183-一天读懂表现层与工程)
  - [18.4 深改前：读这四份文档](#184-深改前读这四份文档)
- [19. 术语表](#19-术语表)
- [附录 A：`getState()` 快照字段表](#附录-agetstate-快照字段表)
- [附录 B：账本原因与事件类型](#附录-b账本原因与事件类型)
- [附录 C：一页纸速查](#附录-c一页纸速查)

</details>

---

## 0. 读之前：你需要什么，读完能得到什么

### 0.1 前置知识

本文不是「零基础学前端」。它假设你已经具备下面这些，否则第 4 章起会读得很痛苦：

| 能力 | 具体到什么程度 | 在哪一节会用到 |
| --- | --- | --- |
| ES modules | 会写 `import` / `export`，知道模块是**单例**、有循环依赖问题 | 全文（第 3、4 章起密集使用） |
| 闭包 | 知道 `let state` 被内层函数捕获后，外部拿不到引用 | 4.4、6.8、12.1 |
| 纯函数与副作用 | 能区分「返回值」与「改了外部东西」 | 6.2–6.7、12.1 |
| `node:test` | 跑过 `node --test`，知道 `assert.deepEqual` 这类断言 | 2.4、17.2 起每步都靠它自证 |
| 依赖图 | 能看懂「A 依赖 B，B 不依赖 A」这类箭头图 | 4.1、4.2 |

**不需要**的：TypeScript、React/Vue、构建工具、WebGL、任何数据库。项目刻意把这些全去掉了（见 1.3）。

三条可以先跳过的补充：

- **不会看 AST** 也能读 4.2 和 12.7——那里讲的是「检查器替你守住了什么」，不是让你自己写解析器。
- **没玩过扑克**不影响，6.2 会把牌型规则从零讲起（A 的双重身份是重点）。
- **不熟悉漫画原作**也不影响，1.1 已经把规则抽象成「信息受限下的资源分配」。

### 0.2 读完你能做到什么

按你投入的时间，这份文档的交付物是分层的：

| 投入 | 你能做到 | 对应章节 |
| --- | --- | --- |
| 20 分钟 | 跑起来、玩一局、说清「AIR 为什么既是筹码又是时间」 | 1、2 |
| 3–4 小时 | 改数值、改文案、加一档难度、调 AI 强度，并且知道改完要跑哪些测试 | 4、6、9、14 |
| 1–2 天 | 从零写出核心闭环（规则 → 牌 → 发牌 → 下注 → 呼吸 → 账本 → 状态机） | 17 |
| 更久 | 判断这套结构能不能搬到自己的项目上，以及搬过去要改什么 | 12、13、15 |

**读完之后你不会得到**：一个能上线的产品、一套通用的游戏框架、或者「vibe coding 一定行」的结论。13.2 会把局限逐条列出来，包括它在哪些场景下**不该**被模仿。

### 0.3 四条阅读路径

| 你的目标          | 建议路线                                               | 预计耗时   |
| ------------- | -------------------------------------------------- | ------ |
| 只想跑起来、看懂在玩什么  | 第 1 → 2 → 9.2 节，然后照着第 2 章跑一局                       | 20 分钟  |
| 想自己写一遍      | 第 17 节，按依赖顺序一步步做，每步都有断言                            | 1–2 天   |
| 想改玩法、改数值、改 AI | 第 4 → 6 → 9 → 14 节，配合 `tests/` 对照读                 | 3–4 小时 |
| 想大改架构或做联机/存档  | 全文，重点第 11、12、15 节，并读 `doc/harness/architecture.md` | 1–2 天  |

文中出现的路径都相对仓库根目录；如果你克隆到了别的位置，把示例里的 `air-poker/` 换成你自己的目录名即可。

---

## 1. 项目定位：它到底是什么

### 1.1 一句话

**《空气扑克》是一个纯静态、零运行时依赖、单机对 AI 的浏览器策略游戏**：你和对手各持 5 张私有数字牌，每轮公开一个数字，用共享的 52 张实体牌构造"点数和等于该数字"的五张成手，然后围绕一个双重身份的资源 **AIR** 交替下注，五轮后进入"耐息"，由真实存活时间决定胜负。

它不是"打牌游戏"，而是一个**信息受限下的资源分配问题**：

- 数字决定你这一手必须凑多少点，**牌型**决定摊牌强弱；
- 你手里的 AIR 既是**筹码**，也是**下一口呼吸的时间**；
- 赢下底池不等于赢下整局——把空气全压进去，可能赢了这一轮、输掉整场比赛。

### 1.2 它解决的三类技术问题

| 问题            | 项目中的答案                                    | 关键文件                                                  |
| ------------- | ----------------------------------------- | ----------------------------------------------------- |
| 规则复杂，容易写成"面汤" | 把牌型、下注、供气、结算全部抽成**无副作用的纯函数**              | `game/rules.js`、`game/betting.js`、`game/breathing.js` |
| 隐藏信息容易被界面"看见" | 隐私裁剪做在**数据出口**：`getState()` 深拷贝并抹掉对手未公开信息 | `game/engine.js`                                      |
| 浏览器计时器不可靠     | 引擎只接受**绝对对局毫秒数**，一次长恢复与多次短推进结果必须相同        | `game/engine.js` 的 `elapse()`                         |

### 1.3 它明确**不是**什么

- 不是漫画《噬谎者》的 1:1 复刻。上下层角色被合并给单名玩家，自动换罐、60 秒构造、10 秒缺氧宽限、双无解转耐息都是**数字版约定**（见 `doc/rules/current.md` 的"与原作的边界"）。
- 不是联机游戏，没有服务端、没有账号、没有排行榜。
- 不是"能恢复进度"的游戏：刷新页面不会续上未完成的对局。
- 不是商业产品：MIT 代码许可，原作与第三方素材权利另计（`LICENSE`）。

### 1.4 为什么这类项目特别适合 vibe coding，也特别容易被写坏

适合，是因为它有**可判定的对错**：一手牌合不合法、账目是否守恒、超时是否只结算一次——这些都能写成断言。

容易被写坏，是因为 AI 生成代码时有三个典型倾向，而这个项目恰好都踩在雷区上：

1. **把状态散落在 DOM 里**（"按钮上写着 18，就当余额是 18"）。本项目用单一闭包状态 + 快照渲染来对抗。
2. **用 `setInterval` 累加时间**（后台切走就丢时间）。本项目用绝对 `elapsedMs` 推进。
3. **为了跑通而放宽校验**（"反正界面不会传错"）。本项目让引擎对每个动作做阶段 + 编号校验，并用 202 个测试兜底。

所以这份教程的重点不是"逐个文件念一遍"，而是让你建立**一条能自我验证的心智模型**：

> 状态只有一个来源；动作必须带身份；时间用绝对量；钱要能逐笔重放；界面只读快照。

后面所有模块，都是这条模型的具体实现。

---

## 2. 五分钟跑起来

### 2.1 环境

- Node.js **≥ 22**（`package.json` 的 `engines`；CI 用 Node 24）
- 支持 ES modules 的现代浏览器（项目用 `import`/`export`，必须通过 HTTP 加载，不能双击 `file://` 打开）。实际下限由三处依赖决定：`structuredClone`（Chrome/Edge 98+、Safari 15.4+、Firefox 94+）、`:has()`（Chrome 105+、Safari 15.4+、Firefox 121+）、`<dialog>.showModal`（Chrome 37+、Safari 15.4+）。取交集即 **Chrome/Edge ≥ 105、Safari ≥ 15.4、Firefox ≥ 121**。
- 运行时**零第三方依赖**；`acorn`、`prettier`、`@playwright/test` 只用于开发校验

### 2.2 获取代码

本文不假设你已经有一份副本。仓库是 <https://github.com/wychmod/air-poker>：

```sh
git clone https://github.com/wychmod/air-poker.git
cd air-poker
```

没有 git 时也可以在仓库页面点「Code → Download ZIP」解压，后续命令在解压出的 `air-poker-main/` 目录里执行。

**关于基线版本**：文中所有行数、用例数、依赖矩阵都以提交 `65b0da2` 为准。想逐字复现这些数字，可以切到那个提交：

```sh
git checkout 65b0da2
```

注意这个提交**不包含本文档本身**（`doc/tutorial.md` 是在其后补交的），所以别在切换后回仓库里找它。日常跟着读不必切换——只要 `npm test` 的用例数和文中一致，就说明你没踩到时序差异。

### 2.3 启动

```sh
npm ci
npm start
# AIR POKER: http://127.0.0.1:4180
```

端口可用环境变量覆盖：`AIR_POKER_PORT=5000 npm start`。

`scripts/serve.js` 是一个 46 行的极简静态服务器，有两个关键行为：

1. **白名单**：只放行 `index.html`、`en.html`、`motion-demo.html`、`app.js`、`i18n.js`、`styles.css`，以及 `assets/`、`game/`、`browser/`、`ui/`、`styles/` 前缀下的文件；其余一律 404。这模拟了线上"只发布运行文件"的边界。
2. **动态生成 `en.html`**：读取 `index.html` 后交给 `scripts/share-metadata.js` 的 `englishEntry()` 替换语言与 SEO 元信息，不维护两份 HTML。

### 2.4 第一次自检

```sh
npm test          # 202 个 node:test 用例
npm run check     # 语法 → 架构 → 测试 → 格式 → 构建 → 体积 → HTTP 冒烟，任一步失败即停
npm run build     # 只生成 dist/site/
```

`npm run check` 的报告写到 `output/harness/latest.json`（已 gitignore）。真实浏览器回归需要先 `npx playwright install chromium`，再 `npm run check:browser`。三条命令各自「跑对了长什么样」见 2.5。

### 2.5 第一次自检的预期输出

以下输出来自 `65b0da2` 上的实跑，你的用例数与时序会有一点点出入，但**关键行必须对得上**。对不上就说明环境有问题，先去 16.22 查报错对照表，别急着读后面的代码分析。

**`npm test`** —— 末段会长这样：

```
1..202
# tests 202
# suites 0
# pass 202
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 20917.5361
```

判据只有一条：`# fail 0`。`duration_ms` 在快机器上可能是 12 秒，慢机器 30 秒，都不算异常。

**分步命令的输出更短，适合定位问题：**

```
$ npm run check:syntax
Syntax OK: 111 JavaScript files.

$ npm run check:architecture
Architecture OK: 35 browser modules, 22 layers, no cycles.
```

`111` 和 `35` 这两个数字会随着你新增文件而变化，但 `no cycles` 和 `Syntax OK` 是硬要求。

**`npm run check` 全绿时，七个步骤依次打印：**

```
[syntax] → [architecture] → [tests] → [format] → [build] → [asset-budget] → [http-smoke]
...
Asset budgets OK: runtime 1751220 bytes; public site 2405963 bytes.
HTTP smoke OK: 56 local resources, / and /air-poker/, correct MIME.
...
Harness passed. Report: output/harness/latest.json
```

体积两个数字是软预算，随资源改动浮动；`Harness passed` 才是结论。任一步失败会立刻 `break`，报告里 `status` 变成 `failed`，并且只包含跑到的那几步——**这是判断「哪一步坏掉」的最快线索**。

**`npm run build` 只有一行：**

```
Static site staged: dist/site/
```

构建后 `dist/site/` 里应该有 `index.html`、`en.html`、`app.js`、`i18n.js`、`styles.css`、`styles/`、`game/`、`browser/`、`ui/`、`assets/`。如果少了 `en.html`，说明 `scripts/share-metadata.js` 的 `englishEntry()` 出错了。

### 2.6 界面长什么样

下面这些图都不是设计稿，是用 `e2e/helpers.js` 同一个种子（427）在 Chromium 1440×900 下实跑截的；`reducedMotion: 'reduce'` 让动效停在稳定帧，方便比对。八张图按真实操作顺序排列。

**首页**——三个难度按钮、开始对局、最近完成局入口。注意 `25 AIR × 2` 与「最高五轮结算」这两个约束直接写在页脚里：

![首页：难度选择与开始对局](assets/tutorial/01-home.png)

**构牌阶段**（`phase === 'upper'`）——上方是目标数字与剩余时间，中间是五张草稿槽，下面是 52 张牌池。点了「推荐」之后草稿被填满，此时 `[data-hand-draft] [data-card-id]` 恰好 5 个：

![构牌阶段：目标数字、五张草稿槽与 52 张牌池](assets/tutorial/02-upper.png)

**下注阶段**（`phase === 'bet'`）——应跟、加注输入与五种动作。这一帧里可点的动作是 `call / fold / raise` 三个，`check` 不可用（因为已经有应跟额），`all-in` 也不可用（`allInCost - toCall > maxRaise`，全押不能绕过半池上限）：

![下注阶段：应跟、加注与五种动作](assets/tutorial/03-bet.png)

**摊牌阶段**（`phase === 'showdown'`）——双方成手、牌型、实体重叠与烧毁结果。这一帧的重点是「本轮已结算，但阶段不是终点」，必须点「下一轮」才推进：

![摊牌阶段：双方成手与结算结果](assets/tutorial/04-showdown.png)

**结算页**——本局是 `defeat`（一直弃牌，空气耗尽先于对手）。页面列出完成轮次、对局时长、实际烧毁与契约达成情况：

![结算页：完成轮次、对局时长与实际烧毁](assets/tutorial/05-result.png)

**完整记录**——逐轮事实、逐笔账本、事件时间线。这是 `isCompletedRecord()` 校验通过之后才会渲染的内容：

![完整记录：逐轮、逐笔账本与事件时间线](assets/tutorial/06-review.png)

**战报**——只保留玩家自己的公开行动与最终成手，对手牌面在模型层就被丢掉：

![战报：1080×1440 的中英双语分享卡](assets/tutorial/07-share.png)

**手机端构牌**（390×844，`deviceScaleFactor: 2`）——同一套模板换布局，草稿槽与牌池改为纵向堆叠：

![手机端构牌界面（390×844）](assets/tutorial/08-mobile.png)

复现这些图不需要额外工具，只要 `npm run build` 后起一个静态服务，用 Playwright 按同样顺序点一遍即可——`e2e/helpers.js` 的 `startHand()` / `fillRecommendation()` / `completeMatch()` 已经把这条路径封装好了。

### 2.7 三十秒玩法速记

1. 首页选难度（新手 / 中等 / 困难）→「开始对局」。
2. **选数字**：从 5 张私有数字里选一张，确认后公开。
3. **构牌**：从 52 张实体牌里选 5 张，点数和等于该数字；可点推荐快速填入，也可逐张改。
4. **锁定**：双方各付 `min(回合数, 双方未开 AIR)` 的底注，进入下注。
5. **下注**：过牌 / 跟注 / 加注 / 弃牌 / 全押。**跟注即摊牌**；只有加注才让对手继续回应；连续两次过牌也结束。
6. **摊牌**：比牌型；若双方用了同一张实体牌且分出胜负，败者额外"烧毁" AIR。
7. 五轮结束或无法继续下注 → **耐息**，可快进到生存结果。

### 2.8 固定种子的黄金对局

「整局靠 `Math.random`」听起来不可复现，但引擎把随机源做成了注入参数。只要换成一个确定性 LCG，发牌、对手选择、同数首动全部可复现——`e2e/helpers.js` 就是这么做的（种子固定为 427）。

这段脚本不需要浏览器、不需要 `npm test`，直接跑：

```js
// golden.js —— 放在仓库根目录，node golden.js
import { createGame } from './game/engine.js';

function lcg(seed) {
  let state = seed;
  return () => {
    state = (Math.imul(1664525, state) + 1013904223) >>> 0;
    return state / 4294967296;
  };
}

const random = lcg(427);
const game = createGame({ random, dealRandom: random });

const first = game.getState();
console.log(first.targets, first.playerAir, first.deck);
```

`createGame` 的 `random` 管对手决策与首动随机，`dealRandom` 管发牌；**两者传同一个 LCG 实例**才能和 e2e 完全对齐（它先花掉随机数在发牌上，再花在 AI 上，顺序固定）。

第一段输出的黄金值（种子 427）：

| 字段 | 值 | 说明 |
| --- | --- | --- |
| `sessionId` | `1` | 每 `reset()` 递增 |
| `phase` | `'lower'` | 开局就在选数字阶段 |
| `targets` | `[33, 37, 29, 31, 48]` | 玩家 5 个数字，**互不相同** |
| `targetSolvable` | `[true, true, true, true, true]` | 十组证明成手保证开局全部可解 |
| `playerAir` / `aiAir` | `24` / `24` | 25 罐里已各自动开 1 罐供气 |
| `breathSpent` | `2` | 开局自动开的两罐 |
| `deck` | `52` | 尚未弃牌 |
| `accounting` | `{player:24, ai:24, pot:0, breathing:2, burned:0, balanced:true}` | 五账户合计 50 |

接着走一手，能一次验证「动作要带身份」这条核心约束：

```js
game.dispatch({ type: 'choose-target', index: 0 });   // 选第 0 张，即 33
const afterTarget = game.getState();
console.log(afterTarget.playerTarget, afterTarget.aiTarget, afterTarget.upper.attemptId);
// → 33 30 1

console.log(afterTarget.candidates[0].hand.map((c) => c.id));
// → [ '1-0', '8-1', '8-2', '8-3', '8-0' ]  ← A♠ 8♥ 8♦ 8♣ 8♠，四条

game.dispatch({ type: 'confirm-hand', attemptId: afterTarget.upper.attemptId });
const afterHand = game.getState();
console.log(afterHand.phase, afterHand.pot, afterHand.playerAir);
// → bet 2 23
```

四个可以直接对答案的点：

- **`aiTarget` 是 `30`**，而玩家的 `targets` 里没有 30——对手的数字来自它自己那 5 张，玩家看不到。这正是「隐私裁剪在数据出口」的可见证据：`aiTarget` 只在**你选完之后**才出现。
- **底注是 `1`**：`min(round=1, playerAir=24, aiAir=24) = 1`，所以 `pot = 1 × 2 = 2`、双方各扣 1。第一轮底注永远是 1。
- **`candidates[0]` 是四条**：目标是 33，这手是 `A♠`（当 1）+ 四张 8，合计 1 + 8×4 = 33。顺带说明 A 的双重身份——求和按 1 算，比牌时按 14 算。推荐按牌力从强到弱排，第一条就是最强牌型。
- **重复确认返回 `false`**：拿同一个 `attemptId` 再 `dispatch({type:'confirm-hand'})` 一次，状态不变、返回 `false`。这就是「动作必须带身份」的兜底。

这段黄金对局不只是「跑通」，它同时覆盖了发牌确定性、隐私出口、底注公式、求解器排序、过期动作拒绝五件事。你改完任何一块，重跑它就能立刻看出有没有破坏原有行为——**比读 202 个用例的失败信息快得多**。

---

## 3. 技术形态：一个"没有构建"的静态站点

| 维度   | 事实                                                                 |
| ---- | ------------------------------------------------------------------ |
| 语言   | 原生 JavaScript（ES modules），无 TypeScript、无 JSX、无框架                   |
| 入口   | `index.html` → `<script type="module" src="app.js">`               |
| 样式   | `styles.css` 用 `@import` 串起 7 个分层 CSS；`styles/` 实有 11 个文件（见 8.9） |
| 构建   | 没有打包、没有转译；`npm run build` 只是**按白名单复制**到 `dist/site/`               |
| 后端   | 没有。全部逻辑在浏览器本地                                                      |
| 运行依赖 | 0                                                                  |
| 运行源码 | 约 **9,105 行**（`app.js` + `i18n.js` + `game/` + `browser/` + `ui/`） |
| 测试   | 202 个 `node:test` 用例 + Playwright 真机回归（390 / 320 / 1280 三种视口）      |

这意味着：**你改完文件刷新浏览器就能看到效果**，没有 `npm run dev` 的编译等待。代价是浏览器会缓存模块，调试时多用硬刷新。

---

## 4. 整体架构：四层 + 一条单向依赖流

### 4.1 分层图

```mermaid
flowchart TD
  App["app.js<br/>入口：事件 / 页面 / 存储 / 时钟编排"]
  subgraph Platform["浏览器适配层 browser/"]
    Clock["turn-clock.js<br/>match-clock.js"]
    Store["record-store.js"]
    Motion["scene-motion.js"]
    BShare["share.js"]
    Visit["visit-counter.js"]
  end
  subgraph View["渲染层 ui/"]
    Render["render.js"]
    Pages["pages / battle / tutorial"]
    Review["review / record / recap"]
    SUI["share.js / share-qr.js"]
    HB["hand-builder.js"]
    Modes["modes.js"]
  end
  subgraph Core["游戏核心 game/（无 DOM / 网络 / 存储 / 计时器）"]
    Engine["engine.js<br/>唯一状态机"]
    Rules["rules.js"]
    Cards["cards.js"]
    Deal["deal.js"]
    Betting["betting.js"]
    Breath["breathing.js"]
    Records["records.js"]
    AI["ai.js → ai-planning / ai-betting"]
    Diff["difficulty.js / opponents.js / contracts.js / ai-observation.js"]
  end
  I18n["i18n.js"]

  App --> Clock
  App --> Store
  App --> Motion
  App --> BShare
  App --> Visit
  App --> Render
  App --> SUI
  App --> Engine
  App --> I18n
  Render --> Pages
  Pages --> HB
  Pages --> Modes
  Review --> SUI
  Engine --> Rules
  Engine --> Cards
  Engine --> Deal
  Engine --> Betting
  Engine --> Breath
  Engine --> Records
  Engine --> AI
  AI --> Diff
  Store --> Records
```

### 4.2 依赖矩阵（可执行的事实）

真正说了算的不是上面这张图，而是 `scripts/harness/config.js` 里的 `LAYERS`。它被 `scripts/harness/architecture.js` 用 Acorn 解析 AST 后强制执行：**谁 import 谁，必须在这张表里被允许，否则 `npm run check` 直接失败。**

| 层              | 文件                        | 允许依赖                                                                    |
| -------------- | ------------------------- | ----------------------------------------------------------------------- |
| data           | `game/data.js`            | 无                                                                       |
| rules          | `game/rules.js`           | 无                                                                       |
| betting        | `game/betting.js`         | 无                                                                       |
| breathing      | `game/breathing.js`       | 无                                                                       |
| records        | `game/records.js`         | 无                                                                       |
| contracts      | `game/contracts.js`       | 无                                                                       |
| difficulty     | `game/difficulty.js`      | 无                                                                       |
| ai-observation | `game/ai-observation.js`  | 无                                                                       |
| cards          | `game/cards.js`           | data、rules                                                              |
| deal           | `game/deal.js`            | cards                                                                   |
| ai-planning    | `game/ai-planning.js`     | cards、deal、difficulty                                                   |
| ai-betting     | `game/ai-betting.js`      | cards、deal、rules、ai-planning、difficulty、ai-observation                  |
| ai             | `game/ai.js`              | ai-planning、ai-betting                                                  |
| opponents      | `game/opponents.js`       | ai、deal、difficulty                                                      |
| engine         | `game/engine.js`          | rules、cards、deal、ai、betting、breathing、records、ai-observation            |
| archive        | `browser/record-store.js` | records                                                                 |
| browser        | `browser/` 其余             | 无（只能碰平台 API）                                                            |
| i18n           | `i18n.js`                 | 无                                                                       |
| share-qr       | `ui/share-qr.js`          | 无                                                                       |
| share-ui       | `ui/share.js`             | records、share-qr                                                        |
| ui             | `ui/` 其余                  | ui、share-ui、data、rules、cards、engine、breathing、i18n、contracts、difficulty |
| app            | `app.js`                  | engine、browser、archive、ui、share-ui、i18n、opponents、contracts、difficulty  |

### 4.3 检查器还管什么

`checkModule()` 除了层级，还会拒绝：

- **非字面量 / 非相对路径的 import**（禁止计算模块路径、禁止裸包名）；
- **缺失的浏览器模块**（import 了不存在的文件）；
- **平台 API 泄漏进 `game/`**：`window`、`document`、`localStorage`、`fetch`、`setTimeout`、`requestAnimationFrame` 等（名单在 `GAME_SIDE_EFFECTS`）；
- **Node 全局**：`process`、`Buffer`、`require`、`__dirname` 等（`NODE_GLOBALS`）；
- **依赖环**（`findCycles()` 做 DFS 找环）；
- **`index.html` 里的内联事件**（`onclick=` 之类，要求事件委托）。

这条约束的意义：`game/` 可以在**纯 Node 环境**里 `import` 并跑完一整局，不需要 jsdom。这正是 `tests/engine.test.js`、`tests/strategy-simulation.test.js` 能存在的前提。

### 4.4 为什么是「闭包 + 快照」，不是 class 或状态库

**`createGame()` 内部用 `let state` 持有私有状态，只暴露 4 个方法。没有 class、没有 Redux、没有 Proxy。**

- **好处：外部拿不到可变引用，`getState()` 必须深拷贝；动作只能走 `dispatch`，校验点唯一。**
- **代价：调试时不能直接看 `game.state`；要加日志只能改源码或在 `feed` 里加条目。**
- **注意：整个项目没有 class，全是工厂函数返回对象字面量（`createGame`、`createRenderer`、`createTurnClock`、`createRecorder`…）。读代码时不要找 `new`。

---

## 5. 目录结构：每个文件到底管什么

```
air-poker/
├─ index.html              唯一 HTML 入口：静态骨架 + 5 个 <dialog> + 挂载点
├─ app.js                  浏览器入口：事件委托、页面切换、时钟编排、存储、分享
├─ i18n.js                 中英文案（I18N / PAGE_COPY）与 translate()
├─ styles.css              @import 7 个分层样式
├─ motion-demo.html        独立动效演示页（不参与正式对局）
├─ game/                   纯游戏核心（可在 Node 里直接 import）
│  ├─ data.js              花色与点数常量
│  ├─ rules.js             牌型判定、比较、结算
│  ├─ cards.js             实体牌、judgeHand、候选/推荐求解器
│  ├─ deal.js              十组证明成手 → 十个目标数字 → 5/5 平衡分配
│  ├─ betting.js           下注合法性与纯状态转换
│  ├─ breathing.js         供气、开罐、缺氧宽限
│  ├─ records.js           事件、逐笔账本、轮次、完成记录校验
│  ├─ engine.js            状态机：阶段、动作、时间推进、结算
│  ├─ ai.js                策略统一出口（re-export）
│  ├─ ai-planning.js       构牌规划与有限前瞻
│  ├─ ai-betting.js        下注估值模型
│  ├─ ai-observation.js    公开下注统计（困难档适应）
│  ├─ difficulty.js        三档策略参数
│  ├─ opponents.js         难度 / 旧人格装配
│  └─ contracts.js         不弃牌 / 翻盘 / 全胜目标判定
├─ browser/                浏览器适配（不持有权威对局状态）
│  ├─ turn-clock.js        行动 / 构造倒计时调度
│  ├─ match-clock.js       对局绝对时长心跳
│  ├─ record-store.js      最近完成局的 localStorage 读写
│  ├─ scene-motion.js      Canvas + Web Animations 场景动效
│  ├─ share.js             SVG→PNG、下载、系统分享
│  └─ visit-counter.js     hits.sh 访问计数图片
├─ ui/                     快照渲染（只读，不结算）
│  ├─ render.js            组合页面模板、维护焦点
│  ├─ pages.js             首页 / 介绍 / 规则 / 入场 / 结算页
│  ├─ battle.js            对战五个阶段 + 资源栏 + 供气更新
│  ├─ hand-builder.js      构牌草稿的纯视图操作
│  ├─ tutorial.js          四步独立教学
│  ├─ review.js            复盘界面
│  ├─ record.js            完整记录正文
│  ├─ recap.js             终局三格"漫画回顾"
│  ├─ modes.js             难度 / 契约文案与结果
│  ├─ share.js             战报有限模型 + SVG 生成
│  └─ share-qr.js          固定试玩链接与 QR 矩阵
├─ styles/                 11 个 CSS：7 个被 styles.css 引用 + motion-demo.css
│                          + 3 个未被引用的遗留文件（base/game/pages，见 16.13）
├─ scripts/                本地服务、构建、格式化、策略评估、素材生成
│  ├─ serve.js             开发服务器（4180）
│  ├─ stage-site.js        白名单复制到 dist/site/
│  ├─ harness/             语法/架构/测试/格式/体积/HTTP 校验
│  ├─ strategy/            策略模拟器
│  └─ promo/               宣传片流水线（不属于游戏运行）
├─ tests/                  202 个 node:test 用例
├─ e2e/                    Playwright 真实浏览器回归
├─ doc/                    规则、架构、实施记录、历史提案
├─ assets/runtime/         6 张 WebP 场景图（发布）
├─ assets/share/           中英分享封面 + favicon（发布）
└─ assets/generated/       设计源图与历史素材（不发布）
```


**一条重要规则**：新增任何运行目录或文件，必须同时改三处——`scripts/harness/config.js` 的发布/检查清单、`scripts/serve.js` 的公开路径、以及真实浏览器加载验证。少一处，本地能跑、线上 404。

---

## 6. 游戏核心逐模块

这一节按"被依赖的顺序"讲，从最底层的常量一路走到状态机。建议对照源码读。

### 6.1 `game/data.js`：两组常量

```js
export const SUITS = [{ symbol: '♠', red: false }, { symbol: '♥', red: true },
                      { symbol: '♦', red: true }, { symbol: '♣', red: false }];
export const RANKS = [{ label: 'A', value: 1 }, ... { label: 'K', value: 13 }];
```

只提供数据，不含逻辑。`value` 是**求和用的值**：A=1，J/Q/K=11/12/13。这一点决定了后面所有"数字"的含义。

### 6.2 `game/rules.js`：牌型与钱

三个导出：`rankHand(hand)`、`compareHands(a,b)`、`settleBets({...})`。

#### `rankHand` 的两个关键设计

```js
if (!Array.isArray(hand) || hand.length !== 5 || new Set(hand.map(c => c?.id)).size !== 5)
  return noHand();                       // { key:'noHand', category:-1, tie:[], score:-100 }
const value = card.value === 1 ? 14 : card.value;   // A 在比牌时算 14
```

1. **必须先校验再比较**：不足 5 张、或实体 id 重复，直接返回 `noHand`，绝不"去掉一张再排一次"。这是为了防止"用 4 张牌也能比大小"的漏洞。
2. **A 的双重身份**：求和时 A=1，比牌时 A=14。`wheel`（A2345）被识别为顺子，但 `straightHigh = 5`，所以它是**五高顺**，不是"宽顺"。

返回结构 `{ key, category, tie, score }`：

- `category` 0–8：高牌、一对、两对、三条、顺子、同花、葫芦、四条、同花顺/皇家同花顺；
- `tie` 是**逐项比较向量**（先比组内点数，再比踢脚），`compareArrays()` 按位相减；
- `score = category*100 + tie[0]` **只用于展示/粗略排序，不能用来判胜负**（`ai-planning.js` 的注释专门警告过这一点）。

#### `settleBets`：先还钱，再烧钱

```js
if (winner === 'tie') return { playerAir: playerAir + playerBet, aiAir: aiAir + aiBet, burned: 0 };
const loss = winner === 'player' ? aiBet : playerBet;
const reserve = winner === 'player' ? aiAir : playerAir;
const burned = calamity ? Math.min(reserve, loss) : 0;
```

语义是：空气**已经进了底池**，这里只计算"谁拿回多少"。灾厄只烧**败者剩余未开储备**，上限是"本轮投入"与"剩余储备"的较小值，且只记实际 `burned`。

### 6.3 `game/cards.js`：实体牌与求解器

#### `card()` / `createDeck()`

每张牌有 `{ rank, value, suit, red, id }`，`id` 形如 `"1-0"`（A♠）。`id` 是**实体身份**：`4♠` 和 `4♥` 点数相同，但是两张不同的牌。整个项目"重叠/已用"的判断都基于 `id`。

#### `judgeHand(hand, target, discard)`：五道闸门

```js
if (!Array.isArray(hand) || hand.length !== 5) return { valid:false, reason:'incomplete' };
const canonical = hand.map(next => deck.get(next?.id));
if (canonical.some(next => !next)) return { valid:false, reason:'unknown-card' };
if (new Set(...).size !== 5) return { valid:false, reason:'duplicate' };
if (canonical.some(next => discard.some(used => used.id === next.id)))
  return { valid:false, reason:'used-card' };
if (sum !== target) return { valid:false, reason:'wrong-sum' };
// 最后还要逐字段比对：传进来的对象不能伪造 rank/suit/red
```

注意它返回的是**规范化后的牌对象**（`canonical`），不是调用方传进来的对象。这是防止"前端传个假牌面"的关键一步。

#### `makeCandidates` / `makeRecommendations`：一个求解器，两种口径

```js
export function makeCandidates(target, discard = [], limit = 3) {
  return collectCandidates(target, discard, limit, false);
}
export function makeRecommendations(target, discard = []) {
  return collectCandidates(target, discard, 3, true);
}
```

`collectCandidates` 的思路值得单独讲，因为它是全项目最"算法"的一段：

1. **按点数做多重集 DFS**（`visit`）：从 1 到 13 选 5 个值，使和为 `target`，且不超过该点数剩余张数。这一步只枚举"点数组合"，不枚举花色。
2. **为每个组合找实体代表**（`represent`）：用 `offset 0..3` 轮转，避开已被弃牌占用的花色；若 5 个值互不相同，再尝试 4 种同花花色方案（用于找同花/同花顺）。
3. **保留最强的若干个**（`offer`）：按 `compareRanks` 插入排序，超过 `limit` 就丢掉最弱的。
4. **两种口径**：
   - `distinctTypes=false`（AI 用）：允许同牌型多个花色方案，取最强的前 N 个，用于评估"实体重叠风险"；
   - `distinctTypes=true`（玩家推荐用）：**每种牌型只留最强的一手**，不足三种就少显示，绝不用换花色凑数。

限制：`limit` 必须是 1–24，`target` 必须是 6–64，否则抛 `RangeError`。AI 正式查询用 `12`，UI 推荐固定 `3`。

> **它不是穷举**。注释写得很清楚："首选牌型最强，花色方案不是全部策略枚举"。所以推荐是"保证最强牌型"，但不保证列出所有避让重叠的实体方案。

### 6.4 `game/deal.js`：十个数字是怎么来的

```js
const deck = createDeck();            // 52 张
shuffle(deck);                        // Fisher-Yates，用注入的 random
const groups = Array.from({length:10}, (_, i) => {
  const proof = deck.slice(i*5, i*5+5);          // 十组"证明成手"
  return { target: proof.reduce((s,c)=>s+c.value,0), proof };
});
const flipped = randomIndex(random, 2) === 1;    // 先决定翻面
// 遍历 1024 个 mask，选 5 组给玩家
```

四个要点：

1. **十组证明成手**保证"开局每个数字都至少有一种成手方式"；但它们**不会从共享牌库中预留**——双方的 52 张实体牌始终是完整的，所以同轮可以重叠。
2. **玩家的 5 个数字互不相同**（`new Set(offered.map(g=>g.target)).size === 5`），对手侧不受此约束，所以双方可能拿到相同数字（这时靠首动规则处理）。
3. **平衡两侧总和**：`delta = |total - 2*选中和|`，在满足"玩家侧互异"的划分里取差值最小者；若不存在（极端随机源），退回无约束的最平衡划分（`fallback`）。注释明确说：这不是"等胜率"的保证。
4. **翻面在分配前决定**，因为"互异"只约束玩家实际拿到的那一半。

最后返回 `{ player, ai, leftovers }`，`leftovers` 是洗牌后剩下的 2 张，当前不参与玩法。

### 6.5 `game/betting.js`：下注的全部数学

#### `getBetOptions(state, actor)`

```js
const toCall      = Math.max(0, opponentBet - ownBet);
const matchedLimit= Math.min(ownBet + ownAir, opponentBet + opponentAir);
const maxRaise    = Math.max(0, Math.min(Math.floor((state.pot + toCall) / 2),
                                         matchedLimit - Math.max(ownBet, opponentBet)));
const allInCost   = Math.max(0, matchedLimit - ownBet);
```

翻译成人话：

- **应跟** = 对手投入 − 我投入；
- **可匹配上限** = 双方"已投 + 未开储备"的较小值（没有边池）；
- **最大加注增量** = `min(跟齐后底池的一半, 上限 − 当前较高投入)`——先跟齐，再加；
- **全押成本** = 补齐到上限所需的钱；且必须满足 `allInCost - toCall <= maxRaise`（全押不能绕过半池上限）。

注意 `reserve: ownAir` 是**未开储备**，已开罐的空气不在其中，所以"已开罐不能下注"是数据层面的天然结果，不靠 UI 拦。

#### `applyBetAction(state, actor, action, amount)`

**纯转换**：不改入参，返回 `{ state: next, outcome, foldedBy, event }` 或 `null`。

| 动作       | 合法条件                                      | 付款                | 结果                           |
| -------- | ----------------------------------------- | ----------------- | ---------------------------- |
| `check`  | `toCall === 0`                            | 0                 | 累计 `checks`，两次即 `showdown`   |
| `call`   | `toCall > 0 && toCall <= ownAir`          | `toCall`          | **立即 `showdown`**            |
| `raise`  | `maxRaise >= 1`，`1 <= amount <= maxRaise` | `toCall + amount` | `continue`，换对手               |
| `fold`   | 总是合法                                      | 0                 | `fold`                       |
| `all-in` | `canAllIn`                                | `allInCost`       | 匹配即 `showdown`，否则 `continue` |

```js
const outcome =
  action === 'fold' ? 'fold'
  : action === 'call' || checks >= 2 || matchedAllIn ? 'showdown'
  : 'continue';
```

这就是 `doc/rules/current.md` 里那条 **2026-11-07 规则变更**的实现：跟注不再是"换人继续"，而是"补齐即摊牌"。只有加注才把行动权交回去。

#### `otherPlayer(actor)`

一行工具函数，被 engine、records、share 多处复用。

### 6.6 `game/breathing.js`：时间如何变成空气

三个常量决定了整局的节奏：

```js
export const CANISTER_MS = 300000;   // 每罐 5 分钟
export const HYPOXIA_MS  = 10000;    // 缺氧宽限 10 秒
```

#### `consume(air, supply, elapsed)`

```js
while (true) {
  if (next.remainingMs === 0 && air > 0) { air--; spent++; next.opened++; next.remainingMs = CANISTER_MS; }
  if (elapsed === 0) break;
  if (next.remainingMs === 0) { next.shortageMs = Math.min(HYPOXIA_MS, next.shortageMs + elapsed); break; }
  const used = Math.min(elapsed, next.remainingMs);
  next.remainingMs -= used; elapsed -= used;
}
```

- `spent` 是**本段时间内新打开的罐数**，每开一罐就减少 1 点"未开储备"；
- 循环最多 50 次（总共 50 罐），绝不会按毫秒迭代；
- 供气耗尽后进入 `shortageMs`，累计到 `HYPOXIA_MS` 才算"溺亡"。

#### `timeToDrowning(air, supply)`

```js
return supply.remainingMs + air * CANISTER_MS + HYPOXIA_MS - (air > 0 ? 0 : supply.shortageMs);
```

这是"从现在到真正死亡还有多久"的闭式解，`advanceBreathing` 用它把一次超长的 `duration` **截断到第一个人死亡为止**，所以"快进 1 小时"不会算出负数或跳过死亡。

#### `advanceBreathing(state, duration)`

返回新状态，不修改入参；`drowned` 是已经耗尽的角色数组。engine 拿到 `drowned` 后决定是终局还是继续。

### 6.7 `game/records.js`：让 50 罐空气可以逐笔对账

这是全项目最"审计"的模块。核心是**五个账户 + 双写**：

```js
const accounts = ['player', 'ai', 'pot', 'breathing', 'burned'];
```

不变式：`player + ai + pot + breathing + burned === 50`（初始 25+25）。

#### `transfer(state, reason, from, to, amount, elapsedMs, details)`

```js
if (!integer(amount) || !accounts.includes(from) || !accounts.includes(to) ||
    from === to || record.accounts[from] < amount)
  throw new Error('Invalid AIR transfer');
const before = { ...record.accounts };
record.accounts[from] -= amount;
record.accounts[to]   += amount;
const id = event(state, 'air-transfer', { reason, from, to, amount, ...details }, elapsedMs);
record.ledger.push({ id, elapsedMs, round, reason, from, to, amount, before, after: {...} });
```

每笔转移同时写进 `events`（时间线）和 `ledger`（账本），并用同一个 `id` 关联；`before`/`after` 是**完整五账户快照**，所以账本可以**连续重放**到任意时刻。

账本里出现过的 `reason`：`ante`（底注）、`bet`（下注）、`payout`（收底池）、`tie-refund`（平局退回）、`calamity`（烧毁）、`breathing`（开罐）、`unmatched-refund`（呼吸导致超额退回）、`termination-refund`（终局退回）、`deadlock-refund`（双无解退回）。

#### `event()` 的 id 与时间

```js
const entry = { id: record.events.length + 1, elapsedMs, round: current(state)?.number ?? null,
                type, details: clone(details) };
```

`id` 单调递增；`elapsedMs` 默认取 `state.respiration.elapsedMs`；轮外事件（开罐、耐息）`round` 为 `null`。**时间只增不减**，这是 `isCompletedRecord` 的校验前提。

#### `breathing(before, state)`：把开罐拆成精确时刻

```js
// 每个新开的罐单独记一笔，时刻 = 快进起点 + 上一罐剩余供气 + 第几罐 × 罐长
elapsedMs:
  before.respiration.elapsedMs +          // 快进起点的绝对对局时间
  before.respiration[actor].remainingMs + // 旧罐还剩多少供气
  index * rules.canisterMs                // 中间整罐的整数倍
```

注意 `breathe()` 传进来的 `before` 是一个薄包装 `{ respiration: state.respiration }`，**没有** `before.elapsedMs` / `before.remainingMs` 这两个字段——所有供气数据都在 `before.respiration` 下。写成 `before.elapsedMs` 会直接得到 `undefined`，账本时间戳随即变成 `NaN`。两个角色各自展开、按时间排序后逐笔写入，所以 `player` 与 `ai` 在同一次快进里开的罐也能互相对齐。

#### `snapshot(state)` 与隐私

```js
for (const round of snapshot.rounds)
  for (const attempt of round.attempts)
    if (!attempt.revealed && snapshot.status !== 'completed') attempt.ai = null;
```

进行中的记录**不暴露未揭示的对手成手**；对局完成后才公开。注意：对手**未出的数字**从来不写进记录，所以不存在"翻记录看牌"的漏洞。

#### `isCompletedRecord(record)`：一个"反作弊"校验器

它做的是**全量重放**，任何一步对不上就返回 `false`：

- 版本号、状态、`matchId`、`initialAir === 25`、`rounds.length <= 5`；
- 事件 id 连续、时间非递减、`round` 在范围内；
- `ledger` 与 `air-transfer` 事件一一对应，字段一致；
- 从初始余额开始逐笔重放，每步 `before`/`after` 都必须精确匹配，且余额不能为负；
- 最终 `pot === 0`、双方余额等于 `result.finalAir`、`settled` 轮数等于 `completedRounds`；
- 每轮的结构、每次尝试的牌面形状、每个下注动作的字段与时间范围；
- 最后再算一次 `accountingSummary().balanced`。

这个函数被 `record-store.js`（读存档）和 `ui/share.js`（生成战报）共用，是"外来数据不可信"的唯一闸门。


### 6.8 `game/engine.js`：唯一的状态机

636 行，是整个项目的重心。建议按这个顺序读：`initialState` → `reset` → `dispatch` → `chooseTarget` → `confirmHand` → `resolveRound` → `advanceRound` → `elapse`。

#### 私有变量一览

```js
let state, recorder, sequence, betSerial = 0, upperSerial = 0, sessionSerial = 0;
let aiTargets, aiUsed, cpuPlay, candidatesByTarget, betObservations;
```

- `aiTargets` / `aiUsed` / `cpuPlay`：对手的私有信息，**永远不出现在 `getState()` 里**；
- `betSerial` / `upperSerial` / `sessionSerial`：三个自增编号，跨重开不归零；
- `candidatesByTarget`：每轮为目标预计算的推荐，避免重复求解。

#### `initialState(targets)` 的字段分组

| 分组 | 字段                                                                                                                             |
| -- | ------------------------------------------------------------------------------------------------------------------------------ |
| 阶段 | `phase`、`round`、`maxRounds`、`completedRounds`、`endReason`、`winner`、`enduranceReason`                                           |
| 构造 | `upper`（`attemptId/attempt/retry/deadlineMs`）、`playerTarget`、`aiTarget`、`candidates`、`selectedCandidate`、`playerHand`、`aiHand` |
| 数字 | `targets`、`targetPlayable`、`targetSolvable`、`usedTargets`、`aiRemaining`、`aiPlayedTargets`                                      |
| 下注 | `firstBettor`、`betting`、`playerBet`、`aiBet`、`pot`                                                                              |
| 资源 | `playerAir`、`aiAir`、`breathSpent`、`respiration`                                                                                |
| 表现 | `lastResult`、`feed`（最近 7 条）、`traces`、`discard`、`deck`                                                                          |

#### `createGame()` 的四个返回

```js
return {
  getState: () => structuredClone({ ...state, legalBets: getBetOptions(state,'player'),
                                    accounting: recorder.summary() }),
  getRecord: () => recorder.snapshot(state),
  dispatch,
  reset,
};
```

- `getState()`：**深拷贝**，附加当前合法下注选项和账户摘要。它不含 `aiTargets`、不含未揭示的 `aiHand`、不含账本历史。
- `getRecord()`：按需生成完整记录（含事件、账本、轮次），进行中仍隐藏未揭示的对手成手。
- `dispatch(action)`：唯一写入口，成功 `true`，失败 `false` 且状态不变。
- `reset()`：开新局，`sessionId` 递增。

#### `dispatch` 的完整动作表

| 动作                 | 参数                           | 生效阶段          | 说明                                     |
| ------------------ | ---------------------------- | ------------- | -------------------------------------- |
| `choose-target`    | `index`                      | lower         | 选数字；同时把对手预先锁定的 `cpuPlay` 落到 `aiTarget` |
| `select-candidate` | `index`                      | upper         | 记录"选了第几个推荐"（引擎侧，UI 实际用自己的草稿）           |
| `recommend-hand`   | —                            | upper         | 等价于 `select-candidate(0)`，兼容旧入口        |
| `confirm-hand`     | `attemptId`                  | upper         | 用当前候选锁定                                |
| `submit-hand`      | `attemptId`, `hand[]`        | upper         | 提交自由组牌（必须 5 张）                         |
| `fail-hand`        | `attemptId`                  | upper         | 主动失败                                   |
| `upper-timeout`    | `attemptId`                  | upper         | 构造超时                                   |
| `elapse`           | `sessionId`, `elapsedMs`     | 任意（非 summary） | 推进绝对时间                                 |
| `fast-forward`     | `sessionId`                  | endurance     | 快进到首次死亡                                |
| `bet`              | `action`, `amount`, `turnId` | bet           | 玩家下注                                   |
| `cpu-bet`          | `turnId`                     | bet           | 让 AI 行动                                |
| `bet-timeout`      | `turnId`                     | bet           | 玩家超时（有压力弃牌，无压力过牌）                      |
| `advance-round`    | —                            | showdown      | 进入下一轮或耐息                               |

> **注意**：UI 里的 `data-action="select-candidate"` **不是**直接 dispatch 到引擎的。`app.js` 把它交给 `editHandDraft()` 改视图草稿，只有 `submit-hand` 才真正进引擎。引擎保留 `select-candidate`/`recommend-hand` 是为了测试与旧接口兼容。

#### `chooseTarget(index)`：一手里藏着三层信息

```js
state.playerTarget = state.targets[index];
state.aiTarget     = cpuPlay.target;      // 对手早已在 prepareRound 锁定
state.usedTargets.push(index);
aiUsed.push(cpuPlay.index);
state.candidates = candidatesByTarget[index];
state.upper = { attemptId: ++upperSerial, attempt: 1, retry: false,
                deadlineMs: state.respiration.elapsedMs + UPPER_SECONDS*1000 };
if (state.round === 1) state.firstBettor = playerTarget < aiTarget ? 'player'
                                     : playerTarget > aiTarget ? 'ai'
                                     : (randomIndex(random,2) ? 'ai' : 'player');
```

- 对手的选择在 `prepareRound()`（每轮开始）就已经算好，**在玩家选之前**，所以它不可能读玩家的选择；
- 首轮"小数字先动"，同数随机；后续每轮 `advanceRound` 里 `otherPlayer(firstBettor)` 交替；
- `attemptId` 在这里生成，之后所有 `confirm-hand`/`submit-hand`/`fail-hand`/`upper-timeout` 都必须带它。

#### `confirmHand(attemptId, failed, submittedHand)`

```js
const hand = failed ? null : (submittedHand ?? state.candidates[state.selectedCandidate]?.hand);
const judged = judgeHand(hand, state.playerTarget, state.discard);
state.playerHand = judged.valid ? judged.hand : null;
state.upper.playerReason = judged.valid ? null : failed || judged.reason;
```

然后：

- 若是 `retry`（双方上轮都失败），直接 `resolveRound()`，**不再收底注**；
- 否则收底注 `entry = min(round, playerAir, aiAir)`，双方各付，`pot = entry*2`；
- 建立 `betting`（`turnId` 自增、`deadlineMs` 玩家 30s / 对手 600ms）；
- 若一方已无未开储备（`min(playerAir, aiAir) === 0`），直接 `resolveRound()`。

**关键**：失败也算"锁定了成手"，照样进入下注。这是为了不让对手从"你有没有下注"推断你的成手是否失败。

#### `resolveRound(foldedBy)`

这是全项目信息量最大的函数，顺序不能乱：

1. `state.betting.turn = null`（冻结行动）；
2. 判定对手成手 `judgeHand(cpuPlay.hand, aiTarget, discard)`；
3. `recorder.revealAttempt(state)` 公开尝试；
4. **双方都无效**：记 `both-hands-failed`；若两边目标都数学无解 → 退底池、`closeRound('void','upper-deadlock')`、进耐息；否则重建 `upper`（`attempt+1`、`retry:true`），回到 upper；
5. 计算 `comparison`、`winner`、`overlap`（实体 id 交集）；
6. `calamity = !folded && winner !== 'tie' && overlap.length > 0`；
7. `settleBets()` 算新余额与 `burned`；
8. 逐笔记账：`payout`/`tie-refund` → 可选 `calamity`；
9. 写 `lastResult`、合并 `discard`、`deck = 52 - discard.length`、`pot = 0`、`traces[round-1]`、`completedRounds += 1`；
10. `recorder.settle(...)` 落轮次结算；
11. `phase = 'showdown'`，`breathe(0)`（可能立刻触发呼吸事件）。

#### `advanceRound()`

```js
if (state.playerAir <= 0 || state.aiAir <= 0) return enterEndurance('no-betting-air');
if (state.completedRounds >= state.maxRounds) return enterEndurance('round-limit');
if (!prepareRound()) return true;              // 目标耗尽 → round-limit
state.round = state.completedRounds + 1;       // 注意：不是 round+1
state.firstBettor = otherPlayer(state.firstBettor);
// 清空本轮字段，phase = 'lower'
```

`round = completedRounds + 1` 是为了让"重做/作废的轮"不推进回合数。

#### `elapse(action)`：时间推进的唯一入口

```js
if (state.phase === 'summary' || action.sessionId !== state.sessionId ||
    !Number.isSafeInteger(action.elapsedMs) ||
    action.elapsedMs <= state.respiration.elapsedMs) return false;

while (state.phase !== 'summary' && state.respiration.elapsedMs < action.elapsedMs) {
  const phase = state.phase;
  const id = phase === 'upper' ? state.upper.attemptId : state.betting?.turnId;
  const deadline = phase === 'upper' ? state.upper.deadlineMs
                 : phase === 'bet'   ? state.betting.deadlineMs : Infinity;
  const supplyBoundary = Math.min(...['player','ai'].map(actor => {
    const s = state.respiration[actor];
    return s.remainingMs > 0 ? s.remainingMs : HYPOXIA_MS - s.shortageMs;
  }));
  const delta = Math.min(action.elapsedMs - state.respiration.elapsedMs,
                         Math.max(0, deadline - state.respiration.elapsedMs),
                         supplyBoundary);
  breathe(delta);
  if (state.phase === 'summary') break;
  if (phase === state.phase && state.respiration.elapsedMs >= deadline) {
    if (phase === 'upper' && state.upper.attemptId === id) confirmHand(id, 'timeout');
    else if (phase === 'bet' && state.betting.turnId === id) { /* AI 或玩家超时 */ }
  }
}
```

这段代码解决三个问题：

- **一次长恢复 = 多次短推进**：循环按"下一个边界"切片，逐步消化；
- **边界优先**：先到的是"截止时间"还是"供气变化"，由 `Math.min` 决定；
- **超时只生效一次**：处理前再次比对 `attemptId`/`turnId`，过期的 deadline 不会误伤新局。

#### `breathe(duration)` 与三种终局

```js
const { drowned, ...next } = advanceBreathing(state, duration);
Object.assign(state, next);
recorder.breathing(before, state);
if (drowned.length) {
  if (state.pot) refundPot();
  if (state.betting) state.betting.turn = null;
  finish('breath-exhausted', drowned.length === 2 ? 'tie' : otherPlayer(drowned[0]));
  return;
}
```

另外两条分支：

- `lower`/`upper` 阶段且 `pot === 0` 且**任一方**未开储备为 0（`Math.min(playerAir, aiAir) === 0`）→ `enterEndurance('no-betting-air')`；
- `bet` 阶段：先按 `matchedLimit` 退回过高的未匹配投入（`unmatched-refund`），退回后若已匹配且一方储备为 0，直接 `resolveRound()`。

`finish()` 会调用 `recorder.finish(state)`，把 `phase` 设为 `summary`，并把 `winner` 写成 `'player'` / `'ai'` / `'tie'`。

### 6.9 AI 与难度：`ai*.js`、`difficulty.js`、`opponents.js`

#### 三个入口的关系

```
game/ai.js
  ├─ export { choosePlannedPlay as chooseCpuPlay } from './ai-planning.js'
  └─ export { chooseValueBet  as chooseCpuBet  } from './ai-betting.js'
```

`ai.js` 只有 3 行，是一个**稳定的对外接口**。这样 engine 只依赖 `ai.js`，而策略内部怎么拆都不影响引擎。

#### 构牌：`choosePlannedPlay` / `planDifficultyPlay`

- 无 `policy` 时（旧接口）：对每个未用目标取 `makeCandidates(target, discard, 12)`，从中挑最多 3 个"代表"（最强 / 同强度最后一个 / 不同点数模式），计算"当前牌力 + 后续目标的可行性"作为 `utility`，取最优，平分随机。
- 有 `policy` 时：`planDifficultyPlay` 按 `planningDepth` 做有限前瞻：
  - `depth 0`：只看当前牌力；
  - `depth 1`：加一层"用掉这手后，其他目标还能不能成手"；
  - `depth 2`：对前 `beamWidth` 个根分支再深一层，最多 `maxCandidateCalls`（256）次求解，超出就标记 `budgetExhausted` 并退回浅层结果。
- `handStrength(rank)` 把 `category` 和 `tie` 压成一个连续分数（`category + 1 + tie[0]/15 + tie[1]/225 + ...`），避免直接用 `score` 丢掉踢脚顺序。

#### 下注：`chooseValueBet` / `chooseDifficultyBet`

```js
export function betValue(model, options, raise = 0) {
  const cost = options.toCall + raise;
  const pot  = options.potAfterCall + 2 * raise;
  const committed = pot / 2;
  const burned = Math.min(Math.max(0, options.reserve - cost), committed);
  return model.win * pot + model.tie * committed - cost - model.overlapLoss * burned;
}
```

这是一个**期望收益模型**，不是胜率：

- `model` 来自 `estimateShowdown()`：对对手目标的 12 个候选做加权（`exp((strength-best)*k)`），统计赢/平/输/重叠输；
- `pressure` 会放大权重差（玩家加注越多，模型越"相信"对手有强牌）；
- 加注分支假设"对手会跟注"（因为跟注即摊牌，没有弃牌收益），所以不含 fold equity；
- 难度档在 `value` 上再减一个风险项 `riskWeight * cost² / reserve`，并允许一定的 `betTolerance` 随机。

#### 观测：`ai-observation.js`

```js
export const MAX_BET_OBSERVATIONS = 64;
```

只记录**已接受、公开**的下注事实（`sessionId/round/attemptId/turnId/actor/action/paid/raised/toCallBefore/maxRaiseBefore/canContinueBefore/timedOut`）。`summarizePublicActions()` 按"机会"统计四项比率（激进度、继续率、弃牌率、过牌率），用 `(count + 6*prior)/(opportunities + 6)` 做平滑，`confidence = min(opportunities/12, 1)`。

困难档的 `difficultyBetContext()` 会用它调整 `pressureScale` 和 `riskWeight`——**只在本局内适应，不跨局保存画像**。

#### 难度参数表（`game/difficulty.js`）

| 档位       | candidateLimit | planningDepth | beamWidth | riskWeight | betTolerance | adaptive |
| -------- | -------------- | ------------- | --------- | ---------- | ------------ | -------- |
| beginner | 3              | 0             | 0         | 0.35       | 0.2          | false    |
| medium   | 12             | 1             | 0         | 0.12       | 0.1          | false    |
| hard     | 12             | 2             | 4         | 0.16       | 0.05         | true     |

`maxCandidateCalls` 三档都是 256，`playTolerance` 新手 0.2、其余 0。

#### `opponents.js`：难度 + 旧人格

```js
export const LEGACY_OPPONENT_IDS = ['analyst', 'abyss', 'mirror'];
export const OPPONENT_IDS = [...DIFFICULTY_IDS, ...LEGACY_OPPONENT_IDS];
```

- 三档难度：把 `policy` 绑进 `choosePlay` / `chooseBet`；
- 三个人格：`analyst` 用原版价值模型，`abyss` 更少弃牌更爱加注，`mirror` 会回应你的公开下注。它们只改变**合法下注压力**，不获得额外信息。
- 旧记录里仍可能是 `analyst/abyss/mirror`，`ui/modes.js` 会区分"难度"和"历史人格"，不改写旧数据。

### 6.10 `contracts.js`：目标不是规则

```js
export const CONTRACT_IDS = ['none', 'no-fold', 'comeback', 'perfect'];
```

- `no-fold`：全程未弃牌且夺冠；
- `comeback`：曾在某轮结束时落后，最终夺冠；
- `perfect`：赢下每个已结算回合且夺冠。

`evaluateContract(record)` 只读记录，**不改变发牌、时限、规则或信息权限**。难度到目标的映射在 `ui/modes.js`：新手 `none`、中等 `comeback`、困难 `perfect`。

---

## 7. 浏览器适配层

### 7.1 `app.js`：唯一允许"产生副作用"的地方

754 行，承担 7 件事：

1. **全局视图状态 `view`**：`lang`、`screen`、`timer`、`selectedTarget`、`handDraft`、`tutorial`、`motionEnabled`、`hasLastRecord`、`matchMode`、`setup.difficulty`。
2. **唯一对局实例 `game`**：初始为 `null`，首页/介绍/教学都不创建引擎；首次 `enter-match` 才 `createGame()`，之后 `reset-game` 复用同一实例（保持编号递增）。
3. **事件委托**：一个 `document.addEventListener('click')` 处理所有 `[data-action]`，一个 `input` 处理加注输入，一个 `change` 处理滑块和动效开关。
4. **渲染编排**：`render()` 里先 `syncHandDraft` → 终局保存记录 → 组装 `view.matchRecord/roundRecord` → `motion.capture` → `renderer.render` → `updateBetPreview` → `paintTimer` → `motion.update`。
5. **时钟编排**：`matchClock` 每 250ms `flush` 一次；`turnClock` 负责 30s/600ms/60s 的到期回调。
6. **存储**：`air-poker-lang`、`air-poker-difficulty`（兼容旧键 `air-poker-opponent`）、`air-poker-motion`、最近完成局（由 `record-store` 管）。
7. **对话框与导航**：离开未完成对局要确认；语言切换、记录刷新、分享预览都在这里协调。

`dispatch(action)` 这个**局部函数**（不是引擎的）是所有玩家动作的统一入口：

```js
function dispatch(action) {
  if (!game) return false;
  matchClock.flush();                 // 先把时间推到"现在"
  if (!game.dispatch(action)) { ...toast('当前阶段已变化...'); return false; }
  matchClock.sync(currentState());
  turnClock.sync(currentState());
  render();
  return true;
}
```

`matchClock.flush()` 在**每次交互前**执行，是"你点按钮的那一刻，时间先结算"的保证。

### 7.2 `browser/turn-clock.js`：只调度，不判断

- 输入：`snapshot`；输出：`onTick(remaining)`、`onPlayerTimeout(turnId)`、`onCpuTurn(turnId)`、`onUpperTimeout(attemptId)`。
- `sync(snapshot)` 从 `snapshot.upper.deadlineMs` 或 `snapshot.betting.deadlineMs` 反推 `deadline = now() + (deadlineMs - respiration.elapsedMs)`，所以**浏览器时钟和引擎时间是同一把尺子**。
- `ticket` 自增用于作废旧定时器；`suspended` 用于页面隐藏；同一个 `turnId + actor` 不会重复调度。
- AI 的 600ms 到点后调用 `onCpuTurn`，由 engine 的 `actCpu()` 决定动作。

### 7.3 `browser/match-clock.js`：绝对时长心跳

```js
onPulse({ type: 'elapse', sessionId: session, elapsedMs: Math.max(0, Math.floor(now() - origin)) });
```

- `origin = now() - snapshot.respiration.elapsedMs`，之后每次都用"当前 − origin"，**不做累加**；
- 每 250ms 一次；`flush()` 可随时手动触发；
- `suspend()`/`sync()` 支持 `pagehide`/`pageshow` 和 bfcache；
- 它**不知道**供气、死亡、阶段，一切交给引擎。

### 7.4 `browser/record-store.js`

```js
export const RECORD_STORAGE_KEY = 'air-poker-last-record-v1';
```

- `load()`：读 → `JSON.parse` → `isCompletedRecord()` 校验 → 重算 `accounting`/`totals`；任何异常返回 `{record:null, status:'invalid'|'unavailable'|'empty'}`。
- `save()`：先校验再写；`localStorage` 抛异常返回 `false`，游戏继续（内存里仍有记录可导出）。
- **只存最近一个完成局**，新局完成才替换。不提供"进行中恢复"。

### 7.5 `browser/scene-motion.js`

1210 行，是全项目最大的单文件。它做两件事：

1. `classifyMotion(before, after)`：从**前后两个公开快照**推断发生了什么（`deal`、`target`、`select`、`lock`、`payment`、`reveal`、`burn`）。判断依据是 `betting.history` 的新增 `turnId`，而不是余额差——因为余额变化可能来自呼吸。
2. `createSceneMotion({root, canvas})`：把事件翻译成 DOM/Canvas 动画；尊重 `prefers-reduced-motion`、页面隐藏暂停、`skipEnding()` 跳过终局。

它**不 dispatch、不结算**，动画结束也不改状态。这是"表现与对局解耦"的落地。

### 7.6 `browser/share.js`

只做四件事：SVG → PNG（Canvas）、对象 URL 生命周期、下载、系统分享（`navigator.canShare`）。取消/权限失败/不支持时回退到下载或复制链接。它不读对局状态，也不请求远程生成。

### 7.7 `browser/visit-counter.js`

- 只在 **HTTPS 且非本地**时加载 `https://hits.sh/air-poker.views.svg`；
- 计数器 key 固定为 `air-poker.views`，不从当前域名推导（所有部署共用同一个计数）；
- 8 秒超时或图片失败只降级文案，不影响游戏；
- 用 `WeakMap` 保证同一个 footer 只挂载一次。

---

## 8. 渲染层：模板字符串 + 全量替换

### 8.1 `ui/render.js`：组合与焦点恢复

```js
content.innerHTML =
  view.screen === 'home' ? homeMarkup(snapshot, view)
  : view.screen === 'playbook' ? introductionMarkup(view)
  : view.screen === 'tutorial' ? tutorialMarkup(view.tutorial, view)
  : view.screen === 'intro' ? introMarkup(view)
  : snapshot.phase === 'summary' ? resultMarkup(snapshot, view)
  : battleMarkup(snapshot, view);
```

因为每次都是 `innerHTML` 全量替换，所以它必须手工处理三件事：

1. **焦点恢复**：记录当前 `data-action`/`id`，重渲染后找回同一个元素；找不到就聚焦标题；组牌区还有专门的 `cardFallback`。
2. **加注输入保留**：只有"同一 session + 同一 turnId + 同一 phase"时才保留 `#raiseAmount` 的值，否则清空。
3. **文档级副作用**：`document.documentElement.lang`、`document.title`、`body.dataset.scene`、访问计数 footer 的显隐与文案。

### 8.2 `ui/pages.js`

`homeMarkup`（首页 + 难度选择）、`introductionMarkup`（玩法介绍）、`rulesMarkup`（规则弹窗）、`introMarkup`（入场过场）、`resultMarkup`（胜利/失败/平局 + 契约结果 + 三格回顾）。所有数字都来自 `snapshot`，没有硬编码的演示数据。

### 8.3 `ui/battle.js`：五个阶段的模板

`battleMarkup(state, view)` 按 `state.phase` 分派：

| phase       | 函数            | 关键内容                     |
| ----------- | ------------- | ------------------------ |
| `lower`     | `lower()`     | 5 个数字按钮、可用性提示、确认出牌       |
| `upper`     | `upper()`     | 目标槽、组牌草稿、推荐、52 张牌池、锁定/放弃 |
| `bet`       | `bet()`       | 应跟/加注输入、五种动作、对手暗牌、投入与底池  |
| `showdown`  | `showdown()`  | 双方成手、牌型、重叠、烧毁、下一轮        |
| `endurance` | `endurance()` | 双方气罐、剩余供气、快进按钮           |

外层还有 `resources()`（双方未开储备 + 底池 + 回合）、`hypoxiaAlertMarkup()`（宽限 ≤5 秒的警示）、`modeStrip()`（难度 + 目标）、`directorMarkup()`（分镜角标）。

`updateBattleBreathing(document, state, lang)` 是**局部更新**：只改 `[data-breath]`、`[data-supply-level]`、`[data-supply-progress]` 的文本/高度/进度条，不重建整页——这样每 250ms 的呼吸脉冲不会打断你正在输入的加注数字。

### 8.4 `ui/hand-builder.js`：草稿不是状态

```js
const current = (state, draft) =>
  state.phase === 'upper' &&
  draft?.sessionId === state.sessionId &&
  draft?.attemptId === state.upper.attemptId;
```

四个函数：`syncHandDraft`（阶段变化时重建草稿）、`getDraftCards`、`getDraftStatus`（用 `judgeHand` 做预校验）、`editHandDraft`（选牌/取消/筛选花色/清空/填推荐）。

草稿带 `sessionId + attemptId`，所以旧回合的按钮点了也只会原地返回。

### 8.5 `ui/tutorial.js`：一个完全独立的练习状态机

```js
export function createTutorial() {
  return { step: 0, target: null, complete: false, increment: 2, paid: 0,
           betMove: null, scenario: null, seen: [], breath: 0,
           draft: { sessionId: 0, attemptId: 1, cardIds: [], suit: 'all', candidateIndex: null } };
}
```

四步：构牌（目标 24/30，预设 7♥ 已用）→ 下注（跟注 2 / 加注 2+增量，附账目变化）→ 三种结局（失败/弃牌/灾厄）→ 呼吸（1 罐储备 → 开罐 → 宽限 → 耗尽）。

它复用 `practiceEditorMarkup()` 和 `lessonCards()`，但**不创建 `createGame()`、不 dispatch、不写记录**。`tutorialAction()` 是纯函数，返回新状态。

### 8.6 `ui/review.js` 与 `ui/record.js`

- `reviewEvents(record, round)`：按轮筛选事件；
- `reviewMarkup(record, view, selection)`：轮次导航 + 双方成手 + 结算依据 + 本轮收支 + 事件详情 + 播放控制 + SVG 余额趋势 + 可展开的完整记录；
- `recordMarkup(record, lang)`：完整事实表格（账户、收支、逐轮、逐笔账本、时间线）；
- 所有外来字符串都过 `escape()`；复盘**只读快照**，不重新跑 AI。

### 8.7 `ui/share.js` 与 `ui/share-qr.js`

- `comicFacts(record)`：只保留玩家自己的公开行动与最终成手，**丢弃对手牌面、目标、完整历史和 recordId**；
- `shareSummary(record)`：先 `isCompletedRecord()`，再从 `ledger` 重建每轮结束时的余额曲线；
- `shareCopy()` / `shareImageSvg()`：生成中英双语战报 SVG（1080×1440）；
- `shareCoverSvg()`：生成 1200×630 的静态封面（由 `npm run assets:share` 离线渲染成 PNG）；
- `share-qr.js`：固定 `https://wychmod.github.io/air-poker/` 与 `en.html`，版本 4、纠错等级 Q、含 4 模块静区的 41×41 矩阵（33 + 4×2），纯本地绘制，不请求远程服务。

### 8.8 `ui/modes.js`

难度文案（`DIFFICULTY_COPY`）、旧人格文案（`OPPONENT_COPY`）、契约文案（`CONTRACT_COPY`）、`contractForDifficulty()`、`contractResultCopy()`、`modeSummary()`、`matchModeSummary()`。

它是**唯一**把"难度 ID"翻译成"界面可读文字"的地方；`battle.js`、`pages.js`、`review.js`、`record.js` 都从这里取。

### 8.9 `i18n.js` 与样式

- `I18N`（通用文案）+ `PAGE_COPY`（长页面文案），`translate(lang, key, values)` 支持 `{name}` 占位替换，缺失 key 回退中文再回退 key 本身。
- 语言只有 `zh` / `en`；`isLanguage()` 用于白名单校验。
- 样式入口 `styles.css` 只 `@import` 了 7 个文件：`shell`、`narrative`、`battle`、`hand-builder`、`review`、`motion`、`share`。`styles/` 目录下实有 **11 个**文件，另外 4 个的去向是：`motion-demo.css` 被 `motion-demo.html` 单独引用（也发布）；**`base.css`、`game.css`、`pages.css` 没有被任何入口引用，也不在发布清单里**——它们是历史遗留，改这三个文件不会影响页面（见 16.13）。

---

## 9. 主要业务流程与数据流

### 9.1 启动流程

```mermaid
sequenceDiagram
  participant B as 浏览器
  participant A as app.js
  participant R as record-store
  participant U as ui/render
  B->>A: 加载 ES modules
  A->>A: 读取语言 / 难度 / 动效偏好
  A->>R: load() 最近完成局
  R-->>A: {record, status}
  A->>U: render(空快照 {phase:'idle', sessionId:0})
  U-->>B: 首页 HTML（不创建引擎）
  B->>A: 点击「开始对局」
  A->>A: restart() → createGame({recordId, opponent, mode})
  A->>A: setScreen('intro') → 1350ms 后 'game'
```

关键点：**首页、介绍、教学都不创建引擎**。`currentState()` 在 `game === null` 时返回 `{ phase:'idle', sessionId:0 }`，所以 `render()` 永远有东西可渲染。

### 9.2 一局的状态机

```mermaid
stateDiagram-v2
  [*] --> lower: reset()
  lower --> upper: choose-target
  upper --> upper: 双方失败重做（retry）
  upper --> bet: confirm/submit/fail/timeout（收底注）
  bet --> bet: 加注 / 全押未匹配
  bet --> showdown: 跟注 / 两次过牌 / 弃牌 / 全押匹配 / 超时
  showdown --> lower: advance-round（未满 5 轮）
  showdown --> endurance: 5 轮完成 / 未开储备不足
  bet --> endurance: 双方数字无解（先退底池、轮次 void）
  lower --> endurance: 无底注可下
  upper --> endurance: 无底注可下
  endurance --> summary: 供气 + 10s 宽限耗尽
  bet --> summary: 供气耗尽（先退未结算投入）
  lower --> summary: 供气耗尽
  upper --> summary: 供气耗尽
  summary --> [*]
```

三个容易记错的点：

1. **`showdown` 不是终点**，它只是"本轮已结算，等你看完点下一轮"。
2. **`endurance` 是"只走时间、不再下注"的阶段**，胜负由 `breathe()` 决定。
3. **任何活动阶段都可能直接进 `summary`**——只要有人真的缺氧死亡。

### 9.3 一轮的完整数据流（以"玩家加注"为例）

```mermaid
sequenceDiagram
  participant P as 玩家
  participant A as app.js
  participant E as engine
  participant B as betting.js
  participant C as cards.js / rules.js
  participant Rec as records.js
  participant UI as ui/render

  P->>A: click [data-action=bet][data-move=raise][data-turn=N]
  A->>A: matchClock.flush()  // elapse 到此刻
  A->>E: dispatch({type:'bet', action:'raise', amount, turnId:N})
  E->>E: isBetTurn('player', N)?
  E->>B: getBetOptions(state,'player')
  E->>B: applyBetAction(...) → {state, outcome, event}
  E->>Rec: bet(event) / transfer('bet', player→pot, paid)
  alt outcome === 'continue'
    E->>E: betting.turn = 'ai', deadline = now + 600ms
  else outcome === 'showdown'
    E->>C: judgeHand(cpuPlay.hand, aiTarget, discard)
    E->>C: compareHands / settleBets
    E->>Rec: settle(...) / transfer('payout'|'tie-refund'|'calamity')
    E->>E: phase = 'showdown'
  end
  A->>E: getState()
  A->>UI: render(snapshot, view)
  UI-->>P: 新牌桌 + 底池 + 余额 + 计时
```

### 9.4 时间推进数据流

```
matchClock.run() 每 250ms
  → onPulse({type:'elapse', sessionId, elapsedMs})
  → app.dispatch → game.dispatch('elapse')
  → engine.elapse(action)
      → 校验 sessionId / 安全整数 / 严格递增
      → while 未到目标时间：
          delta = min(剩余, 到最近 deadline, 到最近供气边界)
          breathe(delta) → advanceBreathing → consume
          → 若跨过 deadline：confirmHand(timeout) 或 actCpu 或玩家超时
  → app 比较 before/after：
      阶段/余额/turnId/attemptId 变了 → 全量 render()
      只是呼吸数字变了 → renderer.updateBreathing()（局部更新）
```

这就是"普通呼吸脉冲不重绘整页"的实现位置（`app.js` 的 `onPulse`）。

### 9.5 结算与记账流

以"玩家赢、双方有重叠"为例，`resolveRound` 会写出这些转移：

| 顺序 | reason     | from → to    | 金额                  |
| -- | ---------- | ------------ | ------------------- |
| 1  | `ante`     | player → pot | `entry`             |
| 2  | `ante`     | ai → pot     | `entry`             |
| 3  | `bet`      | 各自 → pot     | 每次下注实付              |
| 4  | `payout`   | pot → player | `pot`               |
| 5  | `calamity` | ai → burned  | `min(aiAir, aiBet)` |

每一步都带 `before/after` 五账户快照。任何时刻把 `ledger` 从头加一遍，都能得到 `record.accounts`；把五个账户相加，永远等于 50。

### 9.6 记录 → 归档 → 复盘 → 分享

```mermaid
flowchart LR
  E[engine] -- getRecord() --> A[app.render]
  A -- "首次 summary" --> S[record-store.save]
  S -- "isCompletedRecord" --> L[(localStorage)]
  A -- 当前/最近 --> R[ui/review]
  R --> D[ui/record 完整明细]
  A -- share-result --> SH[ui/share 有限模型]
  SH --> SVG[shareImageSvg]
  SVG --> BS[browser/share → PNG]
```

- `app.render()` 里只在"本 session 第一次进入 summary"时保存一次（`savedSession !== snapshot.sessionId`），避免重复写。
- 查看记录**不暂停**呼吸和行动；刷新按钮主动 `game.getRecord()` 取最新快照。
- 分享走 `shareSummary()`，它先做 `isCompletedRecord()`，再从账本重建趋势；对手牌面/目标/recordId 在模型层就被丢掉。

### 9.7 教学流程

```
open-tutorial → view.tutorial = createTutorial() → screen = 'tutorial'
click [data-action=tutorial-*] → tutorialAction(view.tutorial, action, data)
  → 返回新 tutorial 状态 → render()
```

它与正式对局**完全隔离**：没有 `game`、没有时钟、没有存储。唯一复用的是 `hand-builder` 的纯函数和 `battle` 的模板片段。

---

## 10. 关键配置与运行方式

### 10.1 `package.json` 脚本

| 命令                                | 实际执行                                                | 用途                           |
| --------------------------------- | --------------------------------------------------- | ---------------------------- |
| `npm start`                       | `node scripts/serve.js`                             | 开发服务器 `127.0.0.1:4180`       |
| `npm test`                        | `node --test`                                       | 跑 `tests/**/*.test.js`       |
| `npm run check`                   | `node scripts/harness/check.js`                     | 7 步串行校验                      |
| `npm run check:syntax`            | `node scripts/harness/syntax.js`                    | 只查语法                         |
| `npm run check:architecture`      | `node scripts/harness/architecture.js`              | 只查依赖/平台 API/环                |
| `npm run build`                   | `node scripts/stage-site.js`                        | 生成 `dist/site/`              |
| `npm run check:smoke`             | `node scripts/harness/smoke.js`                     | 对已构建产物做 HTTP + MIME + 404 检查 |
| `npm run format` / `format:check` | `node scripts/format.js --write/--check`            | Prettier                     |
| `npm run evaluate:strategy`       | `node scripts/evaluate-strategy.js`                 | 固定种子策略模拟（`--seeds`、`--mode`） |
| `npm run check:browser`           | `playwright test --config=e2e/playwright.config.js` | 真机回归（会先 build）               |
| `npm run assets:share`            | `node scripts/generate-share-assets.js`             | 重新生成分享封面 PNG                 |

### 10.2 `scripts/harness/config.js` 的四张清单

这是"改项目必须同步的地方"：

1. `SITE_FILES`：**逐文件**白名单。CSS 部分共 9 条路径：`styles.css` 本身，加上 `styles/` 下的 8 个文件（`styles.css` 引用的 7 个分层样式 + 独立的 `motion-demo.css`）。另有 6 张运行图、2 张封面、1 个 favicon（共 9 个图片条目）。
2. `SITE_DIRECTORIES`：`game`、`browser`、`ui` 整目录复制。
3. `CODE_ROOTS` / `BROWSER_ROOTS` / `FORMAT_TARGETS`：检查与格式化的范围。
4. `LAYERS`：依赖矩阵（见 4.2）。

`stage-site.js` 只替换 `dist/site/`，并且先做了安全检查：

```js
const target = relative(resolve(ROOT,'dist'), SITE_ROOT);
if (target !== 'site' || isAbsolute(target)) throw new Error(`Unsafe build target: ${SITE_ROOT}`);
```

### 10.3 CI 与发布

- `.github/workflows/ci.yml`：PR / push main → `npm ci` → `npm run check` → 安装 Chromium → `npm run check:browser` → 上传 `output/e2e/` 与 `output/harness/latest.json`。
- Pages 工作流上传的是同一份 `dist/site/`，不整仓上传。
- Node 24（CI）/ ≥22（本地）。

### 10.4 部署到你自己的 Pages

想把这个站点放到自己的域名或账号下，有一条**少踩坑**的顺序。

**先看一件事**：`index.html` 里所有资源都是相对路径（`href="styles.css"`、`src="app.js"`），所以站点放到任意子路径（`/air-poker/`、`/games/poker/`）都能正常加载，不需要配 `base`。这一点比大多数用 Vite 构建的静态站友好——那类项目必须改 `base` 否则构建产物全 404。

**但有四处写死了原作者的地址**，fork 后必须自己改，否则分享、SEO、二维码会指向别人的站：

| 位置 | 写死的内容 | 影响 |
| --- | --- | --- |
| `ui/share-qr.js:1` | `PLAY_URL = 'https://wychmod.github.io/air-poker/'` | 战报二维码扫出来是原站 |
| `scripts/share-metadata.js:10-11` | 两张封面图的绝对 URL | 社交平台抓不到预览图 |
| `scripts/share-metadata.js:23-24` | `<link rel="canonical">` | SEO 认为你的站是原站的副本 |
| `scripts/share-metadata.js:27-28` | `og:url` | 分享链接指向原站 |

改法是把这四处的 `https://wychmod.github.io/air-poker/` 换成你自己的 `https://<用户名>.github.io/<仓库名>/`。注意 `ui/share-qr.js` 的 `PLAY_URL` 一变，二维码矩阵必须重算——那个 41×41 矩阵是按固定字符串生成的，不是运行时编码的（见 8.7）。

**然后是四步部署**：

1. **Fork 或新建仓库**：Fork 最省事；新建的话把文件全推上去即可。
2. **开 Pages**：仓库 Settings → Pages → Source 选 **GitHub Actions**（不要选 "Deploy from a branch"，`.github/workflows/pages.yml` 会自己和这个开关配合）。
3. **推 main 触发**：`pages.yml` 会依次跑 `npm ci` → `npm run check` → `check:browser`，全过了才上传 `dist/site/`。**任何一步失败都不会发布**——这是有意的，避免把坏产物推上线。
4. **核对地址**：部署完成后 `https://<用户名>.github.io/<仓库名>/` 应该和原站一致；`/en.html` 是英文入口。

**仓库名会影响路径**：如果仓库名不是 `air-poker`，`scripts/harness/smoke.js` 和 `scripts/serve-e2e.js` 里硬编码的 `/air-poker/` 前缀就对不上了，冒烟检查会报 404。改这两处的 `'/air-poker'.length` 与 `'/air-poker/'` 即可，或者把仓库命名为 `air-poker` 直接绕过。

**不想用 GitHub Pages** 的话，`dist/site/` 是一个纯静态目录，丢到任何静态托管（Cloudflare Pages、Netlify、对象存储 + CDN）都能跑。但注意两件事：`en.html` 是 `npm run build` 生成的，别漏传；`browser/visit-counter.js` 只在 HTTPS 且非本地时加载，`http://` 环境下计数徽章会静默不显示（不是坏了，见 7.7）。

### 10.5 运行时开关

| 开关                         | 位置                 | 说明                                                           |
| -------------------------- | ------------------ | ------------------------------------------------------------ |
| `AIR_POKER_PORT`           | `scripts/serve.js` | 开发端口，默认 4180                                                 |
| `air-poker-lang`           | localStorage       | `zh` / `en`                                                  |
| `air-poker-difficulty`     | localStorage       | `beginner` / `medium` / `hard`；旧键 `air-poker-opponent` 会被归一化 |
| `air-poker-motion`         | localStorage       | `on` / `off`                                                 |
| `air-poker-last-record-v1` | localStorage       | 最近一个完成局                                                      |
| `prefers-reduced-motion`   | 系统                 | 优先级高于应用内开关                                                   |

---

## 11. 重要函数 / 接口速查

### 11.1 引擎四个 API

| API          | 签名                                                            | 返回                                       | 谁调用                                   |
| ------------ | ------------------------------------------------------------- | ---------------------------------------- | ------------------------------------- |
| `createGame` | `({random, dealRandom, opponent, swapSides, recordId, mode})` | `{getState, getRecord, dispatch, reset}` | `app.restart()`、测试、策略模拟               |
| `getState`   | —                                                             | 深拷贝快照 + `legalBets` + `accounting`       | `app.currentState()`、`ui/battle`      |
| `getRecord`  | —                                                             | 完整记录快照                                   | `app.render()`、`ui/review`、`ui/share` |
| `dispatch`   | `(action)`                                                    | `boolean`                                | `app.dispatch()`、测试、模拟器               |
| `reset`      | —                                                             | `void`                                   | `app.restart()`                       |

### 11.2 纯函数清单（可直接单测）

| 函数                                                       | 文件                                 | 作用             |
| -------------------------------------------------------- | ---------------------------------- | -------------- |
| `card(rank, suitIndex)`                                  | `game/cards.js`                    | 造一张实体牌，越界抛错    |
| `createDeck()`                                           | `game/cards.js`                    | 52 张标准牌        |
| `judgeHand(hand, target, discard)`                       | `game/cards.js`                    | 五道校验，返回规范牌     |
| `makeCandidates(target, discard, limit)`                 | `game/cards.js`                    | AI 用候选（可含同型花色） |
| `makeRecommendations(target, discard)`                   | `game/cards.js`                    | 玩家推荐（每种牌型一手）   |
| `dealTargets(random)`                                    | `game/deal.js`                     | 十个目标 + 5/5 分配  |
| `rankHand(hand)`                                         | `game/rules.js`                    | 牌型 + 踢脚向量      |
| `compareHands(a,b)` / `compareRanks`                     | `game/rules.js`                    | 比较             |
| `settleBets({...})`                                      | `game/rules.js`                    | 结算新余额与 burned  |
| `getBetOptions(state, actor)`                            | `game/betting.js`                  | 合法动作与金额        |
| `applyBetAction(state, actor, action, amount)`           | `game/betting.js`                  | 纯状态转换          |
| `otherPlayer(actor)`                                     | `game/betting.js`                  | 对手 id          |
| `startBreathing` / `advanceBreathing` / `timeToDrowning` | `game/breathing.js`                | 供气计算           |
| `createRecorder({...})`                                  | `game/records.js`                  | 记录器（事件/账本/轮次）  |
| `accountingSummary` / `airTotals`                        | `game/records.js`                  | 账户摘要 / 收支统计    |
| `isCompletedRecord(record)`                              | `game/records.js`                  | 完成记录全量校验       |
| `difficultyPolicy(id)`                                   | `game/difficulty.js`               | 三档参数           |
| `createOpponent(id)`                                     | `game/opponents.js`                | 装配难度/人格        |
| `evaluateContract(record)`                               | `game/contracts.js`                | 目标达成判定         |
| `choosePlannedPlay` / `chooseValueBet`                   | `ai-planning.js` / `ai-betting.js` | 策略入口           |
| `summarizePublicActions(observations)`                   | `game/ai-observation.js`           | 公开行为统计         |

### 11.3 UI / 浏览器工厂

| 工厂                                                   | 文件                         | 产出                                                           |
| ---------------------------------------------------- | -------------------------- | ------------------------------------------------------------ |
| `createRenderer(document)`                           | `ui/render.js`             | `{render, updateBreathing}`                                  |
| `createTurnClock({...})`                             | `browser/turn-clock.js`    | `{sync, clear, suspend}`                                     |
| `createMatchClock({...})`                            | `browser/match-clock.js`   | `{sync, flush, clear, suspend}`                              |
| `createRecordStore()`                                | `browser/record-store.js`  | `{load, save}`                                               |
| `createSceneMotion({root, canvas})`                  | `browser/scene-motion.js`  | `{capture, update, setEnabled, skipEnding, suspend, resume}` |
| `createShareExporter({...})`                         | `browser/share.js`         | `{prepare, download, share, copy, clear}`                    |
| `createVisitCounter({root})`                         | `browser/visit-counter.js` | `{destroy}`                                                  |
| `createTutorial()` / `tutorialAction()`              | `ui/tutorial.js`           | 教学状态                                                         |
| `syncHandDraft` / `editHandDraft` / `getDraftStatus` | `ui/hand-builder.js`       | 构牌草稿                                                         |

### 11.4 一条完整的调用链（从点击到像素）

```
click [data-action=confirm-target]
 → app.js 委托处理器
 → matchClock.flush()                 // elapse 到此刻
 → dispatch({type:'choose-target', index})
     → game.dispatch → chooseTarget(index)
         → judge? no；写 playerTarget/aiTarget/upper
         → recorder.chooseTargets / startAttempt
 → matchClock.sync / turnClock.sync
 → render()
     → syncHandDraft
     → motion.capture(snapshot, view)
     → renderer.render(snapshot, view)
         → battleMarkup → upper()
         → innerHTML 替换 #pageContent
         → 焦点恢复
     → updateBetPreview / paintTimer
     → motion.update(snapshot, view)
```

---

## 12. 设计决策：为什么长这样

### 12.1 规则做成纯函数，状态只有一个来源

**决策**：牌型、下注、供气、结算都不碰 DOM；`createGame` 是唯一持有状态的地方。

**原因**：这类游戏最容易出的 bug 是"界面算的和引擎算的不一样"。把计算收进纯函数后，UI 只能"读结果、显示结果"，没有第二套算法。

**代价**：UI 想做个"预览加注后的余额"也得走 `getBetOptions` + 简单算术，不能自己拍脑袋。

### 12.2 隐私裁剪放在数据出口

**决策**：`getState()` 深拷贝并只暴露公共字段；`getRecord()` 对未揭示的对手成手置 `null`；对手未出的数字根本不进 state。

**原因**：如果靠"UI 不显示"来保密，任何一次 `console.log(state)` 或调试插件都能看穿。放在出口，UI 层**没有能力**知道。

**代价**：调试对手行为时需要临时加日志或直接调用 `chooseCpuPlay`，不能从快照里看。

### 12.3 三件套编号：`sessionId` / `attemptId` / `turnId`

**决策**：所有会过期的动作都必须带当前编号。

**原因**：浏览器里"旧按钮"和"延迟回调"永远存在。编号让引擎可以用一行 `if` 拒绝过期动作，而不是靠 UI 禁用。

**代价**：新增动作时容易忘记带编号；测试里必须显式构造。

### 12.4 时间用绝对量

**决策**：`elapse` 只接受 `elapsedMs`，并且必须严格大于当前 `respiration.elapsedMs`。

**原因**：`setInterval` 会漂移、会被后台节流；只有绝对时间能保证"一次恢复 = 多次推进"。

**代价**：需要 `matchClock` 维护 `origin`，并在 `pageshow`/`visibilitychange` 时 `flush`。

### 12.5 记账而不是"算余额"

**决策**：每笔空气移动都写 `ledger`，带 `before/after` 五账户。

**原因**：算余额只能得到结果，记账能得到**过程**；有了过程才能复盘、导出、校验守恒、生成分享趋势。

**代价**：记录体积变大（但只存最近一局）；`transfer` 会抛错，一旦记账不平衡会中断动作——这是有意的"快速失败"。

### 12.6 记录器只记事实

**决策**：`records.js` 不决定胜负、不参与 AI、不修改余额（余额由 engine 改，recorder 同步镜像）。

**原因**：如果记录器也参与决策，就会变成"第二套规则"；只记事实才能保证"记录 = 发生过的事"。

**代价**：engine 必须在每个资金写入点手动调用 `transfer`，漏一处账就不平。

### 12.7 静态站点 + AST 架构检查

**决策**：不引入打包器，用 Acorn 解析 import 来强制分层。

**原因**：静态站点最大的风险是"依赖悄悄长歪"，而没有 TypeScript/打包器时没人帮你发现。检查器把"架构"变成可执行的门禁。

**代价**：新增模块必须改 `LAYERS`；检查器只理解静态 import，动态拼接路径会被拒绝（这是特性）。

### 12.8 表现与对局解耦

**决策**：`scene-motion.js` 只消费前后快照，动画结束不 dispatch；`ui` 只读快照。

**原因**：动画是"看起来发生了什么"，不是"发生了什么"。一旦动画能改状态，快进、跳过、后台恢复就会产生不一致。

**代价**：某些"动画中途插入结算"的效果做不了，只能事后补。

### 12.9 全量 `innerHTML` 渲染

**决策**：不做虚拟 DOM，每次 `render()` 重建 `#pageContent`。

**原因**：状态是单一快照，模板是纯函数，全量替换最不容易出现"局部更新漏了某个字段"的 bug；代码量也小。

**代价**：必须手工恢复焦点、输入值、滚动位置；每 250ms 的呼吸脉冲只能走局部更新（`updateBattleBreathing`）。

### 12.10 不存进行中对局

**决策**：localStorage 只存"最近一个完成局"。

**原因**：恢复进行中对局需要序列化整个闭包状态（含 AI 私有信息、计时基准），复杂度和作弊面都高；当前定位是"一局打完"的轻量体验。

**代价**：刷新即失去当前局；这也是新手上手时最容易"以为坏了"的地方。

---

## 13. 优点与局限（诚实评估）

### 13.1 做得好的地方

- **可测试性极高**：核心 2,176 行 `game/` 完全不依赖浏览器，202 个用例 20 秒跑完。
- **规则边界清晰**：`doc/rules/current.md` 把"原作 / 数字版改编 / 规则变更"分得很开，连"跟注即摊牌"这种改动都写了变更理由和影响。
- **账目可审计**：五账户 + 逐笔 `before/after` + `isCompletedRecord` 全量重放，导入任何记录都能验证。
- **隐私边界在数据层**：不是靠 UI 藏，而是 `getState()` 根本不产出。
- **工程门禁成体系**：语法 → 架构 → 测试 → 格式 → 构建 → 体积 → HTTP，一条命令跑完。
- **降级路径完整**：localStorage 失败、分享不支持、计数图片超时、动效偏好，都有回退。

### 13.2 明确的局限

| 局限      | 表现                                                       | 影响                   |
| ------- | -------------------------------------------------------- | -------------------- |
| 无类型系统   | 字段名拼错只能靠测试发现                                             | 重构时容易漏改              |
| 全量渲染    | 每次状态变化重建 `#pageContent`                                  | 焦点、输入值、滚动位置都要手工恢复    |
| 单文件偏大   | `ui/battle.js` 1,247 行、`browser/scene-motion.js` 1,210 行 | 改动集中在长文件，review 成本高  |
| 无进行中存档  | 刷新即丢                                                     | 不适合长局/移动端切换          |
| AI 是启发式 | `estimateShowdown` 是加权模型，不是真实胜率                          | 高难度也不等于"最优解"         |
| 记录只存一局  | 不能回看历史战绩                                                 | 需要自己导出 JSON          |
| 无服务端    | 无法联机、无排行榜、无防作弊                                           | 本地修改 JS 即可"作弊"，只影响自己 |
| 文案双份维护  | `i18n.js` 的 zh/en 手写                                     | 新增文案容易漏一种语言          |

### 13.3 适合 / 不适合继续加什么

- **适合**：新难度、新契约、新分享版式、新教学章节、AI 参数调优、可访问性改进、更多测试。
- **需要先改造**：联机对战（要服务端权威状态）、进行中存档（要序列化协议）、回放录制（要事件级快照）、多语言扩展（要重构 i18n 结构）。

---

## 14. 常见修改场景（照着做）

### 14.1 改一句界面文案

1. 在 `i18n.js` 里找 key（通用文案在 `I18N.zh` / `I18N.en`，长页面在 `PAGE_COPY`）。
2. 同时改 zh 和 en，否则英文界面会回退中文。
3. 若文案在 `ui/*.js` 里是内联的 `copy(lang, '中文', 'English')`，直接改那两处。
4. 跑 `npm test`（有 `tutorial-ui.test.js`、`battle-ui.test.js` 之类会断言文案/结构）。

### 14.2 调数值（罐时长、时限、轮数、底注）

| 想改   | 改哪里                                                                           | 连带                                                                         |
| ---- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 每罐时长 | `game/breathing.js` 的 `CANISTER_MS`                                           | `records.js` 的 `rules.canisterMs` 会自动带上；`isCompletedRecord` 不校验具体值，但旧记录仍可读 |
| 缺氧宽限 | `HYPOXIA_MS`                                                                  | `ui/battle.js` 的 `HYPOXIA_ALERT_MS`（5 秒警示）可能需要同步                           |
| 构造时限 | `game/engine.js` 的 `UPPER_SECONDS`                                            | `ui/battle.js` 的计时显示、`app.js` 的 `paintTimer` 总时长                           |
| 下注时限 | `BET_SECONDS`                                                                 | 同上                                                                         |
| 最大轮数 | `engine.js` 的 `maxRounds: 5`（`initialState` + `recorder` 的 `rules.maxRounds`） | `isCompletedRecord` 硬编码校验 `maxRounds === 5`，必须同步改                          |
| 初始罐数 | `STARTING_AIR = 25`                                                           | `isCompletedRecord` 校验 `initialAir === 25`；文档/README 也要改                   |

### 14.3 改下注规则

1. 先改 `game/betting.js` 的 `getBetOptions` / `applyBetAction`（纯函数，最好先写测试）。
2. 检查 `engine.js` 的 `resolveBet` 是否正确处理新的 `outcome`。
3. 更新 `doc/rules/current.md`，写清"这是规则变更还是实现修复"。
4. 跑 `tests/betting.test.js`、`tests/engine.test.js`、`tests/ai-strategy.test.js`。
5. 若影响 UI 文案（"跟注即摊牌"），同步 `ui/battle.js` 的提示。

### 14.4 加一档难度

1. `game/difficulty.js`：在 `DIFFICULTY_IDS` 加 id，在 `policies` 加参数对象。
2. `ui/modes.js`：`DIFFICULTY_COPY` 加文案，`DIFFICULTY_CONTRACT` 加目标映射。
3. `ui/pages.js` 的 `matchSetupMarkup` 会自动按 `DIFFICULTY_KEYS` 渲染，无需改。
4. `tests/difficulty.test.js`、`tests/opponents.test.js`、`tests/modes-ui.test.js` 补断言。
5. 若新档需要新的适应逻辑，改 `ai-betting.js` 的 `chooseDifficultyBet` / `difficultyBetContext`。

### 14.5 调 AI 强度

- 构牌：`game/ai-planning.js` 的 `utility` 权重（`futureWeight = 0.04`、失败惩罚 `-2.5`）、`representatives()` 的代表选择。
- 下注：`game/ai-betting.js` 的 `betValue` 公式、`estimateShowdown` 的 `pressureScale`、加注尺寸 `[1, ceil(max/2), max]`。
- 难度参数：`game/difficulty.js` 的 `riskWeight` / `betTolerance` / `planningDepth`。
- 验证：`npm run evaluate:strategy -- --seeds 200 --mode full`（固定种子、交换持牌，输出胜负与置信区间）。注意它衡量的是"对固定 bot 的表现"，不是人类胜率。

### 14.6 改界面/加页面

1. 新页面：在 `ui/render.js` 的 `render()` 里加分支，在 `app.js` 的 `setScreen`/`navigate` 里加导航。
2. 新组件：优先写成"接收 `(state, view)` 的纯模板函数"，放在 `ui/` 下；不要在模板里读全局。
3. 新交互：用 `data-action` + 在 `app.js` 的 `switch` 里加 `case`；不要写 `onclick`（架构检查会拒绝）。
4. 新样式：加到 `styles/` 下**已被 `styles.css` import 的文件**里；新文件要同时改 `styles.css` 和 `SITE_FILES`。
5. 新图：放 `assets/runtime/`，同时改 `SITE_FILES`；否则构建后 404。

### 14.7 给记录加字段

1. 在 `records.js` 对应位置写入（`event` / `round` / `settlement`）。
2. 在 `isCompletedRecord()` 里加校验（否则旧记录会被判无效）。
3. 在 `ui/record.js` / `ui/review.js` 里渲染。
4. 若涉及分享，同步 `ui/share.js` 的 `comicFacts` / `shareSummary`。
5. 跑 `tests/records.test.js`、`tests/record-store.test.js`、`tests/review-ui.test.js`。

### 14.8 改战报/分享

1. 模型：`ui/share.js` 的 `shareSummary` / `comicFacts`（注意"不泄露对手信息"）。
2. 文案：`shareCopy()`。
3. 画面：`shareImageSvg()` / `shareCoverSvg()`。
4. 封面 PNG：`npm run assets:share`（会启动 Chromium 截图）。
5. 二维码：`ui/share-qr.js`（改链接要同步 `PLAY_URL` 和 QR 矩阵）。

---

## 15. 扩展入口：想做更大的改动

### 15.1 新增一个阶段

需要动的点（按顺序）：

1. `engine.js` 的 `initialState` 加字段；`dispatch` 加动作；`resolveRound`/`advanceRound` 加迁移。
2. `ui/battle.js` 的 `battleMarkup` 分派表加分支。
3. `ui/render.js` 的 `scene` 映射（如果新阶段有独立视觉）。
4. `browser/turn-clock.js` 的 `sync()`（如果新阶段有时限）。
5. `records.js` 的 `openRound`/`closeRound`/`settle`（如果需要记录）。
6. `scripts/harness/config.js` 不用改（层级没变）。
7. 补 `tests/engine.test.js` 的状态迁移用例。

### 15.2 新增一种资源

不建议直接在 `state` 上加字段——先想清楚它是否属于"空气账本"。如果要进账本，必须：

- 在 `records.js` 的 `accounts` 加账户；
- 修改 `accountingSummary` 的总和公式；
- 修改 `isCompletedRecord` 的重放逻辑和 `initialAir` 校验；
- 更新所有 `transfer` 调用点。

这是一次"账本协议升级"，旧记录会失效（或需要版本迁移）。

### 15.3 加"进行中存档"

当前 `createGame` 的状态在闭包里，无法直接序列化。可行路径：

1. 给 `createGame` 加 `exportState()` / `importState()`，显式列出可序列化字段；
2. 排除 `aiTargets`（对手私有），或接受"读档后对手重新决策"；
3. 版本号 + 迁移函数；
4. 处理时钟基准（`respiration.elapsedMs` 与 `origin` 的重建）。

这也是为什么现在没做：它会把"单一状态源"变成"状态 + 序列化协议"，复杂度显著上升。

### 15.4 做联机

`game/` 没有平台依赖，理论上可以跑在 Node 服务端做权威状态。但需要：

- 服务端持有 `createGame()`，客户端只发动作；
- `getState()` 按玩家裁剪（现在只有一份"玩家视角"的快照，需要加 `viewer` 参数）；
- 网络层做动作序号/重放保护（现有 `sessionId`/`turnId` 可复用）；
- 计时改由服务端推进。

这不是"加个 WebSocket"的量级，属于架构升级。

---

## 16. 新手最容易误解的 20 个点（外加一份风险清单）

> 这一节建议在改代码前通读一遍，能省掉大量"看起来是 bug，其实是规则"的排查。

### 16.1 "25 罐 AIR 就是 25 点血"

不是。开局双方各 25 罐，但**自动打开 1 罐供气**，所以"未开储备"是 24。已打开的罐**不能再下注**，它的空气已经变成时间了。界面上显示的两个数字要分清：

- `state.playerAir` = 未开储备（可下注）；
- `state.respiration.player.remainingMs` = 当前罐剩余供气（不可下注）。

### 16.2 "未开储备为 0 就死了"

不是。未开储备 0 只表示"没有新罐可开"，当前罐还能供气；供气耗尽后还有 **10 秒缺氧宽限**；宽限结束才判死亡。教学第四步专门练这个。

### 16.3 "跟注后对手还能再加注"

本版不是。`applyBetAction` 里 `call` 直接产生 `outcome: 'showdown'`。这是 2026-11-07 的**规则变更**，不是 bug；理由和影响写在 `doc/rules/current.md`。

### 16.4 "双方不能使用同一张牌"

可以。双方从同一副 52 张牌里**独立**构牌，同轮实体可以重叠；重叠且分出胜负才触发灾厄。只有**有效成手**里的牌会进入公共弃牌。

### 16.5 "成手失败会消耗牌"

不会。主动失败、超时、无效成手都**不消耗实体牌**；只有 `judgeHand` 判定有效的成手才进 `discard`。

### 16.6 "双方都失败就换一轮"

不是。双方失败会**留在同一轮**、同一数字、同一底池，重新给 60 秒构牌；不重复收底注、不增加 `completedRounds`。只有双方目标都数学无解时才退底池、轮次记 `void`、进耐息。

### 16.7 "`round` 就是第几轮"

`round` 是"当前进行到第几轮"，`completedRounds` 是"真正结算了几轮"。重做和作废轮不增加 `completedRounds`，所以 `advanceRound` 里是 `state.round = state.completedRounds + 1`，不是 `round + 1`。

### 16.8 "`getState()` 能看到全部状态"

看不到。它不含对手未出的数字、未揭示的对手成手、对手的候选、完整账本。想调试请用 `getRecord()`（进行中仍隐藏未揭示成手），或在源码里临时打日志。

### 16.9 "`state.accounting` 就是账本"

不是。`getState().accounting` 只是 `recorder.summary()` 的五账户摘要；完整逐笔账本在 `getRecord().ledger`。

### 16.10 "`state.feed` 是界面日志"

不是。`feed` 是引擎内部保留的最近 7 条短日志（`log()` 写入），当前 V2 界面**没有渲染它**。真正的事件时间线是 `records.events`，在复盘里展示。

### 16.11 "动画播完就结算了"

不是。`scene-motion.js` 只根据前后快照播效果，**从不 dispatch**。结算发生在引擎里，动画只是"事后解释"。

### 16.12 "计时是 `setInterval` 累加出来的"

不是。`match-clock.js` 每次都用 `now() - origin` 算绝对时长；`turn-clock.js` 只是把 `deadlineMs` 换算成浏览器时间并调度。后台切走再回来，靠 `flush()` 一次性补齐。

### 16.13 "改 `styles/base.css` 页面就会变"

不会。`styles.css` 只 import 了 `shell / narrative / battle / hand-builder / review / motion / share` 七个文件；`base.css`、`game.css`、`pages.css` 既没被引用，也不在 `SITE_FILES` 里，属于历史遗留。改样式先确认目标选择器在哪个**被引用**的文件里。

### 16.14 "新增 JS 文件放进去就能用"

本地 `npm start` 只放行白名单路径；`npm run build` 只复制 `SITE_FILES` + `SITE_DIRECTORIES`。新增运行文件必须同时改 `scripts/harness/config.js` 和 `scripts/serve.js` 的公开规则，否则线上 404。

### 16.15 "`game/` 里用一下 `document` 没关系"

有关系。`architecture.js` 会扫描 `game/` 里的 `window/document/localStorage/fetch/setTimeout` 等标识符并直接报错。哪怕代码在浏览器里能跑，`npm run check` 也过不了。

### 16.16 "刷新页面能接着打"

不能。只有**已完成**的对局会存进 `localStorage`，进行中的状态不落盘。刷新 = 放弃当前局（会提示确认）。

### 16.17 "AI 在偷看我的牌"

不会。对手的 `cpuPlay` 在 `prepareRound()` 就算好了，那时你还没选数字；它只能拿到 `aiTargets`、`aiUsed`、`discard`、公开下注历史。`chooseBet` 拿到的也是白名单副本。

### 16.18 "AI 的胜率就是模型里的 win"

不是。`estimateShowdown` 是对"对手目标的 12 个候选"的加权统计，不是真实胜率，也不枚举所有实体方案。代码注释反复强调这一点。

### 16.19 "战报里应该有对手的牌"

故意没有。`comicFacts()` 只保留玩家自己的公开行动和最终成手；`shareSummary()` 也不含对手目标/牌面/recordId。这是隐私设计，不是遗漏。

### 16.20 "测试过了就没问题"

`npm test` 只覆盖逻辑与模板字符串；真实浏览器行为（焦点、滚动、下载、分享、bfcache）要靠 `npm run check:browser`。项目文档明确说：HTTP 检查通过 ≠ 端到端通过。

### 16.21 额外风险清单（改代码时留意）

| 风险                           | 说明                                         | 缓解                                         |
| ---------------------------- | ------------------------------------------ | ------------------------------------------ |
| `recorder.transfer` 抛错       | 记账不平会直接抛 `Invalid AIR transfer`，动作中断       | 新增资金流时先想清 `from/to/amount`，并补账目测试          |
| 全量渲染丢焦点                      | 新增输入框/可聚焦元素要接进 `render.js` 的焦点恢复           | 用 `data-action`/`id` 标识，避免匿名节点             |
| 事件名是字符串协议                    | `data-action` 改名要全局搜索                      | `grep -rn "data-action"` + `app.js` switch |
| `maxRounds`/`initialAir` 硬编码 | `isCompletedRecord` 校验 5 轮、25 罐            | 改数值时同步改校验与文档                               |
| 长文件改动                        | `battle.js`、`scene-motion.js` 都超过 1,200 行  | 先加测试再动，尽量抽纯函数                              |
| 双语文案遗漏                       | `i18n.js` 手写两份                             | 改完切换 EN 自查                                 |
| 记录版本                         | `RECORD_VERSION`/`RULES_VERSION` 变化会让旧记录失效 | 升级时写迁移或接受失效                                |

### 16.22 环境故障对照表

16.1–16.20 讲的都是**概念误解**。这一节讲**环境故障**——你按 2.2 到 2.5 走，可能撞上的真实报错。左边是你看到的原文（可以直接复制去搜），右边是原因和修法。

| 你看到的 | 原因 | 修法 |
| --- | --- | --- |
| `Error: listen EADDRINUSE: address already in use 127.0.0.1:4180` | 4180 被占用，通常是上一次 `npm start` 没关，或别的工具占了这个端口 | `AIR_POKER_PORT=5000 npm start`（Windows cmd 用 `set AIR_POKER_PORT=5000&& npm start`）。别去 kill 陌生进程 |
| `npm error engine Unsupported engine` / `SyntaxError: Unexpected token '??='` | Node < 22。`scripts/` 用了顶层 `await`（`check.js`、`evaluate-strategy.js`）、`Array.prototype.at(-1)`（`records.js`、`ai-planning.js`）与 `??=`（`scripts/promo/render.js`） | `node --version` 确认 ≥22；用 nvm/fnm 切版本，别改 `package.json` 的 `engines` |
| `npm ci` 报 `can only install with an existing package-lock.json` | 删了 `package-lock.json`，或不在仓库根目录 | 确认 `pwd` 在仓库根；缺 lockfile 时改用 `npm install` 并提交新 lockfile |
| `Cannot find module '.../scripts/serve.js'` | 不在仓库根目录执行，或没 `git clone` 完 | `cd air-poker` 后再跑；见 2.2 |
| 浏览器打开一片空白，控制台报 `Failed to load module script` 或 CORS | 双击 `file://` 打开了 `index.html` | 必须走 HTTP：`npm start` 后访问 `http://127.0.0.1:4180` |
| 打开页面 404，但文件明明存在 | 撞上了 `serve.js` 的白名单。它只放行入口文件与 `assets/ game/ browser/ ui/ styles/` 前缀 | 新文件要同时改 `scripts/harness/config.js` 的 `SITE_FILES` 和 `serve.js` 的公开规则（见 16.14） |
| `game/xxx.js:1: breathing cannot depend on data` | 依赖矩阵违规。`breathing` 层级 `allows: []` | 要么去掉这个 import，要么在 `LAYERS` 里显式允许——**不要**为了跑通放宽整个检查器 |
| `game/xxx.js:3: forbidden platform API document` | `game/` 里用了 `document`/`window`/`localStorage`/`setTimeout` 等 | 把这些调用推到 `browser/` 或 `app.js`；`game/` 必须能在纯 Node 里跑 |
| `Dependency cycle: game/a.js -> game/b.js -> game/a.js` | 两个模块互相 import | 抽出第三个模块，或把共用部分下沉到更低层 |
| `Error: Invalid AIR transfer` | 账本不平：`from` 余额不足、金额非整数、`from === to`，或账户名不在五账户里 | 检查这笔记账的 `from/to/amount`。**不要** try/catch 吞掉，它是设计上的快速失败（见 12.5） |
| `Error: Unsafe build target: ...` | `stage-site.js` 的守卫被触发，说明 `SITE_ROOT` 解析结果不是 `dist/site/` | 检查是否改过 `config.js` 的路径常量；这条守卫是防止 `rm -rf` 打到仓库根 |
| `browserType.launch: Executable doesn't exist` | 没装 Playwright 的 Chromium | `npx playwright install chromium`（Linux CI 加 `--with-deps`） |
| `npm run check:browser` 全绿但页面明显不对 | 端到端跑的是 `dist/site/`，不是源码目录 | 先 `npm run build`（`precheck:browser` 会自动做），再看 `output/e2e/` |
| `Harness failed. Report: output/harness/latest.json` 但上面没红字 | 失败发生在被 `break` 之后的步骤，日志被截断 | 打开 `latest.json` 看 `steps[].status`，第一个 `failed` 就是断点（见 2.5） |
| 切到 `65b0da2` 后找不到 `doc/tutorial.md` | 本文档是在该提交之后补的 | 见 2.2 说明，不必为读文档而切换提交 |

三条通用排查顺序，能覆盖上表之外的情况：

1. **先确认在哪跑**：`pwd` 必须在仓库根。`scripts/serve.js` 用相对路径找文件，跑错目录会 404 而不是报错。
2. **再确认哪一步坏**：`npm run check` 失败先看 `latest.json` 的 `steps`，别读终端被截断的尾巴。
3. **最后才怀疑代码**：`git stash` 后重跑一次。如果原始代码也失败，是环境问题；如果只有你的改动失败，看 16.21 的风险清单。

---

## 17. 从零实现：按依赖顺序写一遍

前面 16 节都在讲「怎么读」。这一节讲「怎么写」——如果你想把项目**重做一遍**（换语言、换玩法、或者只是想真正学会这套结构），按下面的顺序走，每一步都有能跑的最小产物和一句能自证的断言。

原则只有一条：**永远先让最底层可测，再往上叠。** 不要去写 `app.js` 或 `index.html`，那会逼着你把状态散进 DOM——这正是 1.4 说的第一个雷区。

### 17.1 第 1 步：`data.js` + `rules.js`（30 分钟）

只有常量和纯函数，没有任何 `import`。写完立刻能做两件事：

```js
import { card } from './game/cards.js';   // cards 还没写时先直接造对象
import { rankHand } from './game/rules.js';

rankHand([card(1, 0), card(8, 0), card(8, 1), card(8, 2), card(8, 3)]).key;  // 'fourKind'
rankHand([card(1, 0), card(2, 1), card(3, 2), card(4, 3), card(5, 0)]).key;  // 'straight'
```

**这一步的断言**：`A♠ 8♠ 8♥ 8♦ 8♣` 判 `fourKind`；`A♠ 2♥ 3♦ 4♣ 5♠` 判 `straight` 且 `tie[0] === 5`（A2345 是五高顺）。

容易踩的坑：`rankHand` 必须先校验「5 张、id 互不重复」再比较，否则「4 张也能比大小」的漏洞会一路带到引擎里。`score` 字段只能用来排序展示，**不能判胜负**——`tie` 才是逐项比较向量。

### 17.2 第 2 步：`cards.js`（1 小时）

写 `card()`、`createDeck()`、`judgeHand()`。`judgeHand` 有五道闸门，顺序不能换：

```js
judgeHand(fiveCards, 33, []).valid;                        // true
judgeHand(fiveCards.slice(0, 4), 33, []).reason;           // 'incomplete'
judgeHand([c, c, d, e, f], 33, []).reason;                 // 'duplicate'
judgeHand(fiveCards, 33, [fiveCards[0]]).reason;           // 'used-card'
judgeHand(fiveCards, 34, []).reason;                       // 'wrong-sum'
```

**这一步的断言**：五种拒绝理由都能各自触发一次，且成功时返回的是**规范化后的牌对象**（从 `createDeck()` 里查回来的），不是你传进去的那个。最后一道「逐字段比对」最容易被省略：前端传 `{id:'1-0', rank:'K', value:13}` 能骗过 id 校验，但过不了字段比对。

### 17.3 第 3 步：`deal.js`（1 小时）

洗牌 → 切十组 → 求十个目标 → 1024 个 mask 里选最平衡的 5/5 分配。**注入 `random`，不要直接 `Math.random`**：

```js
dealTargets(lcg(427)).player.map((g) => g.target);  // [33, 37, 29, 31, 48]
```

**这一步的断言**：同一个种子跑两次结果完全一致；玩家侧 5 个数字互不相同；`leftovers` 恰好 2 张。

这里有个反直觉点值得单独想清楚：十组「证明成手」只是为了保证**开局每个数字都能构出牌**，它们**不会**从共享牌库里预留。双方同轮可以重叠，正是灾厄机制的来源。如果你把它们预留了，灾厄就永远不会触发。

### 17.4 第 4 步：`betting.js`（1 小时）

`getBetOptions` 是个纯粹的四则运算，`applyBetAction` 是个纯转换（不改入参，返回新 state）。这两个函数能完全脱离引擎单测：

```js
getBetOptions({ phase:'bet', playerAir:23, aiAir:23, playerBet:1, aiBet:1, pot:2,
                betting:{ turn:'player', turnId:1, checks:0, history:[] } }, 'player');
// → { canCheck: true, canCall: false, maxRaise: 1, ... }
```

**这一步的断言**：`toCall === 0` 时只有 `check`/`fold`/`raise` 可选；`call` 的 `outcome` 直接是 `'showdown'`（跟注即摊牌）；两次 `check` 也是 `'showdown'`；`raise` 是 `'continue'` 并把 `turn` 换给对手。

注意 `maxRaise` 的真实公式是 `min(floor((pot + toCall) / 2), matchedLimit - 较高投入)`。上例 `pot = 2, toCall = 0` 时是 `floor(2/2) = 1`，只有 1 点可加——半池上限卡得很紧，写错一个 `+ toCall` 就会让 AI 疯狂加注。

### 17.5 第 5 步：`breathing.js`（30 分钟）

三个函数：`timeToDrowning`（闭式解）、`advanceBreathing`（推进并返回 `drowned`）、`consume`（循环换罐）。核心是**不要按毫秒迭代**：

```js
timeToDrowning(0, { remainingMs: 300000, shortageMs: 0 });   // 310000 = 300s + 10s 宽限
advanceBreathing(startBreathing(25, 25), 300000).playerAir;  // 23（走满一罐又开一罐）
```

**这一步的断言**：`startBreathing(25, 25)` 之后 `playerAir === 24`（各自动开 1 罐）、`breathSpent === 2`；一次灌入 1 亿毫秒会被截断在第一个人死亡处，`drowned` 里只有他。

`timeToDrowning` 那个 `- (air > 0 ? 0 : shortageMs)` 看着多余，实则必须：没有未开储备时，已经消耗掉的缺氧时间要扣掉，否则宽限会被重复计算。

### 17.6 第 6 步：`records.js`（2 小时，最需要耐心）

五个账户 + 双写（`events` 时间线 + `ledger` 账本）。先把不变式写成断言，再写实现：

```js
rec.transfer(state, 'ante', 'player', 'pot', 1);
const s = rec.summary();
s.player + s.ai + s.pot + s.breathing + s.burned === 50;  // 恒等
s.balanced;                                                // true
rec.transfer(state, 'ante', 'player', 'pot', 999);         // 抛 Invalid AIR transfer
```

**这一步的断言**：任何一笔转移后五账户合计仍是 50；超额转移抛错（这是**有意的快速失败**，不要 try/catch 吞掉）；`ledger` 每条的 `before`/`after` 都是完整五账户快照。

`isCompletedRecord()` 是这层最贵的函数——它做全量重放。建议**先写它、再写 `snapshot()`**：有了「什么算合法记录」的定义，你才知道记录里该存哪些字段。

### 17.7 第 7 步：`engine.js`（半天）

到这里才第一次出现「状态机」。先把 `initialState` 的字段按阶段/构造/数字/下注/资源/表现分好组，再写 `dispatch` 的动作表，最后写 `resolveRound`。

顺序建议照抄源码注释里的读法：`initialState → reset → dispatch → chooseTarget → confirmHand → resolveRound → advanceRound → elapse`。

**这一步的断言**：拿 2.8 的黄金对局直接对答案——`targets`、`aiTarget === 30`、`attemptId === 1`、`pot === 2`、重复确认返回 `false`。这五条过了，说明状态机骨架是对的。

三个最容易写错的地方：

1. `advanceRound` 里是 `round = completedRounds + 1`，不是 `round + 1`——重做和作废轮不推进回合数。
2. 双方成手都失败时**留在同一轮**、重发 60 秒，且**不再收底注**。
3. `elapse` 必须按「下一个边界」切片循环，边界取 `deadline` 与「供气变化点」的较小值，否则「一次长恢复」和「多次短推进」会算出不同结果。

### 17.8 第 8 步：`ui/` + `app.js`（一天）

最后才写表现层。这几条顺序建议能省掉大量返工：

1. 先写 `render.js` 的 `innerHTML` 全量替换 + 焦点恢复，再写各阶段模板——反过来会写出一堆局部更新的补丁。
2. `hand-builder.js` 的草稿必须带 `sessionId + attemptId`，否则旧回合的按钮点了还能改新回合。
3. `app.js` 里**只做编排**：`matchClock.flush()` → `game.dispatch()` → `sync` → `render()`。任何算术都不该出现在这里。
4. 事件一律走 `data-action` 委托，别写 `onclick`（架构检查会直接拒绝）。

**这一步的断言**：跑 2.6 的八张图那套操作顺序，界面与截图一致；手机 390px 下横向溢出为 0。

### 17.9 如果只做最小可玩版

砍掉这些不影响核心闭环：AI 的三档难度与有限前瞻（用一个「总选最强候选」的傻瓜 AI 即可）、教学模块、复盘与战报、动效、i18n、AST 架构检查。**必须保留**的是：`judgeHand` 的五道闸门、账本的守恒、`elapse` 的绝对时间、`getState()` 的隐私裁剪——这四件删了就不是这个项目了，而是又一个「AI 生成的面汤」。

按这个顺序，一个人一到两天能做出核心闭环；剩下的都是工程打磨。

---

## 18. 建议阅读路径（详细版）

### 18.1 30 分钟：建立"它在干什么"的直觉

1. `README.md`（重点看"核心玩法"表和"七条设计约束"）
2. `doc/rules/current.md`（一轮的规则、跟注即摊牌、耐息）
3. `index.html`（看清 5 个 `<dialog>` 和挂载点）
4. `app.js` 的 `render()`、`dispatch()`、`restart()`、click 委托（约 100–700 行）
5. 跑一局，故意输一次、赢一次，观察底池和 AIR 变化

### 18.2 半天：读懂核心

按依赖顺序读，每读一个文件就看对应测试：

```
game/data.js → game/rules.js → tests/rules.test.js
game/cards.js → tests/cards.test.js
game/deal.js → tests/deal-ai.test.js
game/betting.js → tests/betting.test.js
game/breathing.js → tests/breathing.test.js / survival.test.js
game/records.js → tests/records.test.js
game/engine.js → tests/engine.test.js（重点看"拒绝非法动作"的用例）
```

读 `engine.js` 时，建议在纸上画出 `lower → upper → bet → showdown → lower/endurance` 的迁移，并标出每个动作在哪个阶段合法。

### 18.3 一天：读懂表现层与工程

1. `ui/render.js` → `ui/pages.js` → `ui/battle.js`（先看 `battleMarkup` 的分派，再看五个阶段函数）
2. `ui/hand-builder.js` + `ui/tutorial.js`（理解"草稿不是状态"）
3. `ui/review.js` + `ui/record.js`（理解记录如何被消费）
4. `ui/share.js` + `ui/share-qr.js` + `browser/share.js`
5. `browser/turn-clock.js` + `browser/match-clock.js`（理解时间）
6. `browser/scene-motion.js` 的 `classifyMotion()`（只看前 120 行即可）
7. `scripts/harness/config.js` + `architecture.js`（理解门禁）
8. `scripts/stage-site.js` + `serve.js`（理解发布边界）

### 18.4 深改前：读这四份文档

- `doc/harness/architecture.md`：依赖矩阵、状态与动作、记录边界、发布与资源
- `doc/harness/workflow.md`：从任务到验证的流程
- `doc/rules/records/spec.md`：记录与账目的设计
- `doc/rules/survival/spec.md`：失败、呼吸与耐息的设计

---

## 19. 术语表

| 术语                  | 含义                            | 代码位置                             |
| ------------------- | ----------------------------- | -------------------------------- |
| AIR                 | 既是筹码又是呼吸时间的资源，初始 25 罐         | `STARTING_AIR`                   |
| 罐 / canister        | 一罐约 300 秒供气                   | `CANISTER_MS`                    |
| 未开储备                | 还没打开的罐，可下注                    | `state.playerAir`                |
| 供气                  | 当前罐剩余毫秒                       | `respiration[actor].remainingMs` |
| 缺氧宽限                | 供气耗尽后的 10 秒                   | `HYPOXIA_MS`                     |
| 目标 / target         | 本轮五张牌的点数和                     | `state.playerTarget`             |
| 成手 / hand           | 5 张不同、未用、点数和正确的实体牌            | `judgeHand`                      |
| 实体牌                 | 带 `id` 的具体一张牌（4♠ ≠ 4♥）        | `card.id`                        |
| 候选 / candidate      | 求解器给出的可行成手                    | `makeCandidates`                 |
| 推荐 / recommendation | 面向玩家的每种牌型最强一手                 | `makeRecommendations`            |
| 底注 / ante           | 每轮锁定成手后双方各付 `min(round, air)` | `confirmHand`                    |
| 跟注即摊牌               | 补齐差额立即结算                      | `applyBetAction`                 |
| 加注上限                | `min(跟齐后底池/2, 可匹配上限 − 较高投入)`  | `getBetOptions`                  |
| 灾厄 / calamity       | 双方实体重叠且分胜负时败者额外烧毁             | `resolveRound`                   |
| 烧毁 / burned         | 真正被扣除的空气，只记实际值                | `settleBets`                     |
| 耐息 / endurance      | 不再下注、只走时间到死亡的阶段               | `enterEndurance`                 |
| 重做 / retry          | 双方成手都失败，同轮重建                  | `resolveRound`                   |
| 作废 / void           | 双无解，退底池、轮次不计完成                | `closeRound('void')`             |
| 契约 / contract       | 难度附带的目标（不弃牌/翻盘/全胜）            | `contracts.js`                   |
| 快照 / snapshot       | 引擎导出的只读状态副本                   | `getState` / `getRecord`         |
| 账本 / ledger         | 逐笔空气转移，带前后五账户                 | `records.js`                     |

---

## 附录 A：`getState()` 快照字段表

| 字段                                         | 类型                                                                      | 说明                      |
| ------------------------------------------ | ----------------------------------------------------------------------- | ----------------------- |
| `phase`                                    | `'lower' \| 'upper' \| 'bet' \| 'showdown' \| 'endurance' \| 'summary'` | 当前阶段                    |
| `sessionId`                                | number                                                                  | 局编号，跨重开递增               |
| `round` / `maxRounds` / `completedRounds`  | number                                                                  | 当前轮 / 最大轮 / 已结算轮        |
| `endReason` / `winner` / `enduranceReason` | string | null                                                           | 终局原因 / 胜者 / 耐息原因        |
| `targets`                                  | number[5]                                                               | 玩家侧 5 个数字               |
| `targetPlayable` / `targetSolvable`        | boolean[5]                                                              | 是否未用 / 是否能成手            |
| `usedTargets`                              | number[]                                                                | 已用数字下标                  |
| `playerTarget` / `aiTarget`                | number | null                                                           | 本轮目标（对手的在选牌后才出现）        |
| `candidates` / `selectedCandidate`         | 数组 / number                                                             | 玩家推荐与当前选择               |
| `playerHand` / `aiHand`                    | 牌[] | null                                                              | 已锁定成手（对手的摊牌前为 null）     |
| `upper`                                    | `{attemptId, attempt, retry, playerReason, deadlineMs}`                 | 构造尝试                    |
| `discard` / `deck`                         | 牌[] / number                                                            | 公共弃牌 / 剩余张数             |
| `pot` / `playerBet` / `aiBet`              | number                                                                  | 底池与双方投入                 |
| `betting`                                  | `{first, turn, turnId, checks, history, deadlineMs}`                    | 下注状态                    |
| `firstBettor`                              | `'player' \| 'ai'`                                                      | 本轮先动方                   |
| `playerAir` / `aiAir` / `breathSpent`      | number                                                                  | 未开储备 / 累计开罐             |
| `respiration`                              | `{elapsedMs, player, ai}`                                               | 绝对时间与双方供气               |
| `lastResult`                               | object | null                                                           | 本轮结算详情                  |
| `legalBets`                                | object                                                                  | 仅在 `getState()` 附加      |
| `accounting`                               | object                                                                  | 仅在 `getState()` 附加的账户摘要 |
| `feed` / `traces`                          | 数组                                                                      | 内部短日志 / 每轮胜负            |

## 附录 B：账本原因与事件类型

**账本 `reason`**：`ante`、`bet`、`payout`、`tie-refund`、`calamity`、`breathing`、`unmatched-refund`、`termination-refund`、`deadlock-refund`。

**事件 `type`**：`match-started`、`round-started`、`targets-revealed`、`attempt-started`、`candidate-selected`、`hand-submitted`、`attempt-revealed`、`both-hands-failed`、`bet-action`、`air-transfer`、`round-ended`、`endurance-started`、`match-ended`。

**轮次状态**：`choosing`（已开轮、未选数字）、`active`（选完数字）、`settled`（真正结算）、`void`（双无解作废）、`interrupted`（终局时未完成）。

---

## 附录 C：一页纸速查

```
createGame() ── getState()  → 只读快照（含 legalBets / accounting）
             ├─ getRecord() → 完整记录（含 events / ledger / rounds）
             ├─ dispatch()  → 唯一写入口，失败返回 false
             └─ reset()     → 新局，编号递增

一局： lower → upper → bet → showdown → lower … → endurance → summary
一轮： 选数字 → 构牌(60s) → 锁定+底注 → 下注(30s/600ms) → 摊牌
资源： 25 罐 = 1 罐供气 + 24 未开；已开罐不能下注；0 储备 ≠ 死亡
钱：   未开 + 未开 + 底池 + 已开 + 烧毁 = 50
时间： 只认 elapsedMs；一次长恢复 = 多次短推进
隐私： 对手未出数字不进 state；未揭示成手在 getRecord 中为 null
发布： SITE_FILES + SITE_DIRECTORIES → dist/site/；新增文件三处同步
```

---

*本文基于仓库 `65b0da2` 编写，`npm test` 实测 202/202 通过。若后续修改了规则、数值或发布清单，请同步更新对应章节，并在 `doc/README.md` 登记。*
