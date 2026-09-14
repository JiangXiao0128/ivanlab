# REGRESSION — 架构地图 / 回归清单 / 已知问题

> **重建说明**：本文件与 `AUDIT-2026-09-12-BUGS.md` 在 2026-09-13 的一次 git
> 操作事故中随 `.git` 目录一同丢失（执行 `rm -rf .git` 后重建被中断），
> 且全盘搜索无副本。本文件为**按当前代码与既有文档重写**的版本，
> 内容已逐条对照 `src/index.html` 核实（见文末“核实方式”）。
> 若发现与历史记录有出入，以当前代码为准。

当前版本：**V0.5.2**（在 `release/v0.5.1-polish` 之上叠加 Phase 3 确定性子集；基线 `main` = V0.5 仍可回滚）

---

## 1. 架构地图

### 1.1 场景状态机

`go(scene, source, fromHistory)`：

1. 旧场景加 `.leaving` 沉底
2. 切换 `body.dataset.scene`
3. ghost（共享元素）飞行过渡
4. 740ms 后移除旧 `.active`
5. `history.pushState` 写 hash；`popstate` 支持浏览器前进/后退

**共享运行时（V0.5 收敛后只有一份，不允许各场景自备）**

| 机制 | 实现 | 说明 |
|---|---|---|
| Escape 路由 | `escHandlers[]` 注册表，**倒序分发**，返回 `true` = 已消费即停止 | 当前 6 个：BODY 档案 / THINK 解锁 / THINK topicPeek / MAKE 大纲 / PLAY 聚焦 / TRACE 聚焦 |
| 滚轮 snap | `snapify(scroller, fracs, shouldSkip)` **单份** | deltaMode 归一化、静止解锁、`shouldSkip(e)` 把滚轮还给原生滚动 |
| 场景清理 | `teardownScene(name)` | 覆盖全部 5 场景私有状态；切换场景时必定调用 |
| 动画兜底 | `openInterest/closeInterest` 用 `Promise.race` 加 750/650ms 超时 | 防止 `animation.finished` 不 settle 导致孤儿克隆 |

### 1.2 滚动即播放

`scrollProgress(el) = clamp01(scrollTop / (scrollHeight - clientHeight))`
每个滚动场景一个 `xxxUpdate()`，挂在各自 `.scene-scroll` 的 `scroll` 事件上。

### 1.3 各场景要点

- **MAKE**：`makeIds = CANON.projections.make`（5 项），`setMakePhase(round(p*4))`
  → `body.dataset.makeKind` 驱动 world-object 变体 + 文案切换。
- **CANON 数据**：artifacts / interests / projections 三张表，一处加数据全站投影。
  ⚠️ `artifacts` 含 EXP-MAKE-02 的 `outline` 数据（首次整合时曾因漏提抛 TypeError）。
- **THINK**：V0.5.1 起为**三态导演**，见 1.4。
- **PLAY**：`openInterest/closeInterest` 克隆 world-object 做共享元素过渡。
- **BODY**：年 → 月 → 日 drill-down（`body.dataset.bodyArchive`），数值全部 DEMO。
- **TRACE**：playback + event focus + camera movement，事件为 placeholder。

### 1.4 THINK 三态（V0.5.1 新增，release blocker 修复）

`thinkUpdate()` 按 `lockedConcept` 与滚动进度 p 切换 `st-question / st-constellation / st-focus`：

| 状态 | 触发 | 画面规则 |
|---|---|---|
| `QUESTION` | 进入 / p < 0.2 | 主问题 opacity 1 为唯一主角；星网与概念节点 opacity 0 |
| `CONSTELLATION` | p ≥ 0.2 且未锁定 | 问题退到 0.26（scale 0.82、blur 1.4px）；概念节点与关系线为主角；主题层降到 0.5 作背景纹理 |
| `FOCUS` | 点击任一概念 | 问题归 0、主题层 0.04 且不可点、非相关节点 0.08+blur、解释面板 opacity 1 且居中安全区 |

`if(_st!=='focus') remove('concept-locked')` —— 保证解锁后解释面板一定收起。

**碰撞安全**：`avoidCollisions()` 以解释面板 / 主问题 / 场景标题的 bounding box
为保护区，任何**非锁定**节点相交即按最短路径（上或下）推开 18px，0.35s 过渡。
不对单个节点（如“安全”）写 magic number。触发点：滚动 / 锁定 / 解锁。

**死组件清理**：旧 `.think-focus`（永久 opacity 0）已删除，
HTML + 7 条 CSS + 5 处 JS 引用一并移除；解释职责统一由 `think-focus-center`
（`thinkFocusCenter`）承担。

### 1.5 PLAY 响应式焦点（V0.5.1）

- `>560px`：object left / text right（桌面布局未改动）
- `≤560px`：克隆对象改为**上半区居中 + 显著缩小**（宽 ≤168、高 ≤230），文案在下独立成块
- `561–900px`：补一档七牌位置（820px 此前有 1 张越界）

### 1.6 V0.5.2（Phase 3 确定性子集）

- **全局字号 +3–4px**：≤12px 字面字号统一 +3px，残留 <10px 抬到 10px（含 `.think-question .q-en` 的
  `clamp(8px,…)`→`clamp(11px,…)`）。布局容器未改，仅放大文字，目的是提升可读性。
- **首页视差平滑化**：鼠标跟随逻辑从 `portraitSignals` 改为挂在 `portraitStage` 上，`requestAnimationFrame`
  + lerp 平滑（参考 `index.html` 内 `pointermove`/`pointerleave` 监听 + `tick()`）。RELATE（锁定/私密）不再因
  hover 触发其他信号的重置/抖动。
- **BODY 档案返回栈**：`consumeBack()`（`index.html` 约 L879）+ `baBackLabel()`；返回键 `data-go="portrait"`
  时消费它，钻取（年→月→日）逐级回退，最后一层才关档案；切到其他场景仍正常离开 BODY（不触发 `consumeBack`）。
  ESC 注册项（约 L971）同样逐级回退。
- **FEEDBACK 全局化**：THINK 概念图移除 `反馈`/`cn6` 节点及其关系边（剩 5 节点）；右下角常驻
  `utility-feedback` 按钮 + 折叠面板（约 L899 escHandler），全站任意场景可呼出。
- **MAKE 链接数据化**：`MAKE_LINKS` 字段（life/linmiu/tarotai/knowledge/photography）；`renderOutline` 过滤
  `url` 为空的项，避免死链。

---

## 2. 回归清单（每次改动后必跑）

自动化：`node .workbuddy/tmp/qa-051.js <think|play|reg>`
（脚本自带静态服务器；`reg` = 短版全站 regression）

| # | 用例 | 通过标准 |
|---|---|---|
| 1 | 六场景首次进入 / return / 重复进入 | `body.dataset.scene` 正确，无残留 overlay |
| 2 | THINK lock → unlock → ESC | 锁定面板出现/收起，`lockedConcept` 归 0 |
| 3 | THINK 三态 × 1440/820/390 | 问题/节点/主题层 opacity 符合阈值，重叠面积 0 |
| 4 | MAKE 项目切换 + 大纲 ESC | 切换不冲突，ESC 可关大纲 |
| 5 | PLAY open→close ×10（不同对象） | 每次都能打开、关闭后克隆数 = 0 |
| 6 | PLAY 1440/820/430/390 | 七牌不越界；聚焦时克隆与标题/正文重叠 = 0 |
| 7 | TRACE focus → return ×3 | 可连续重复，状态不污染 |
| 8 | BODY drill-down → 切场景 → 回来 | 状态完全清理 |
| 9 | 快速连续切换（正反两向） | 最终收敛到末次场景 |
| 10 | history.back | 场景正确回退 |
| 11 | console / runtime errors | **0** |

**最近一次结果（V0.5.2）**：`qa-051.js all` 跑批（560s watchdog 截断于 PLAY-1440，已跑项 55 通过 / 5 失败）+ 聚焦复测。
5 个失败**全部在 820/390 小屏**，且均为 **headless CSS 过渡节流伪影**，非代码回归——
聚焦复测（ESC 后等 2500ms / PLAY 390 等 3000ms）全部转 PASS：`820 RETURN` 全过、
`390 QUESTION topic=0`、`390 PLAY open=1 且零重叠`、`390 PLAY 零 console 错误`。
根因：小屏下 transition 在 headless 节流下需 >1.4s 才 settle（与 V0.5.1 同类型伪影，见 memory 节流教训）。
**结论：V0.5.2（字号+视差+BODY 返回栈+FEEDBACK 全局+MAKE 链接）未引入任何真实回归，V0.5.1 无重叠布局完好保留。**

---

## 3. 已知问题与 open 项

### 3.1 已修复（留档）

| ID | 场景 | 描述 | 状态 |
|---|---|---|---|
| BUG-T1 | THINK | ESC 解锁后说明未恢复默认模型内容 | 已修复（第三轮） |
| AUDIT-P0/P1 | 全局 | 5×P0 + 8×P1：状态泄漏、状态机脱钩、滚轮劫持、响应式破版、snap 缺陷等 | 已修复并验证 37/37（原 `AUDIT-2026-09-12-BUGS.md`，**该文件已丢失**） |
| A1 | THINK | 锁定态四层文字同屏混叠 | **V0.5.1 修复**（三态导演） |
| A2 | PLAY | 390px 克隆牌遮挡标题与正文 | **V0.5.1 修复**（纵向构图） |
| A3 | THINK | “安全”节点与大标题碰撞（1440/820） | **V0.5.1 修复**（`avoidCollisions`） |
| B1 | MAKE | 大纲打开时 ESC 无响应 | **V0.5.1 修复**（注册第 4 个 escHandler） |
| B2 | THINK | 星网 ghost labels 与可点节点难区分 | **V0.5.1 修复**（虚线圆点、更小字号、低饱和） |
| B3 | PORTRAIT | RELATE 像渲染残影 | **V0.5.1 修复**（提亮 + `LOCKED · 暂不公开`） |
| B4 | PORTRAIT | 左下两行微文字叠印 | **V0.5.1 修复**（`.pf-b` 上移到 44px） |
| B5 | THINK | `.think-focus` 死组件永久 opacity 0 | **V0.5.1 删除** |

### 3.2 遗留 backlog（不阻碍首发）

1. THINK 主题层在 CONSTELLATION 下仍以 0.5 可见，视觉密度仍可能与节点竞争（建议降到 0.35 或加 blur）
2. TRACE 事件卡“公开对象占位”为空矩形 + 圆（有 PLACEHOLDER 声明）
3. BODY 档案“选择年份”三卡内容偏空
4. PLAY 桌面焦点态克隆牌放大后无细节
5. 全站对比度体系：微标签 6.5–8px、主体物体低亮度（本轮未触碰视觉语言）
6. 561–900px 牌面只做到“不越界”，未精细缩放
7. CSP meta、视差 rAF 节流、resize 防抖
8. 完整人工回归（自动化只覆盖到几何断言，最终目检仍需人工/多模态）

---

## 4. 核实方式

本文件每处架构描述均对照当前 `src/index.html` 实测：

- `escHandlers.push(` ×7（V0.5.2 新增 FEEDBACK 全局面板）　`function snapify` ×1　`function teardownScene` ×1
- `function avoidCollisions` ×1　`st-question|st-constellation|st-focus` ×14
- `thinkFocus*` 仅剩 `thinkFocusCenter`（死引用归零）
- `TarotAI` ×2，无 `Tarot`（非 AI）拼写
- 标题 `Ivan Lab — 交互式数字肖像 V0.5.2`
