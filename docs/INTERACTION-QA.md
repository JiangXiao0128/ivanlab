# INTERACTION-QA — 真实浏览器验收记录

## V0.5.1 Release Polish（2026-09-13，分支 release/v0.5.1-polish）

对象：`src/index.html`（V0.5 + polish），线线 `main`（V0.5 线线分支）。范围见 `docs/V0.5.1-RELEASE-REVIEW.md`。

### 前置说明（影响本轮验证方式）
本轮执行时**图像通道不可用**（无法直接看图），因此用**几何断言**替代目测：
测量元素 bounding box 与 opacity，重叠面积 = 0 才算不遮挡、opacity 达阈值才算退场。
截图 31 张已存档（`.workbuddy/tmp/qa051/`），**需由多模态或人工完成最终目检**。

### 几何断言 — 97/97
- THINK（1440 / 820 / 390）× QUESTION / CONSTELLATION / FOCUS(需求) / FOCUS(安全) / RETURN：
  三态阈值全部达标；解释面板与所有节点重叠面积 0；解锁后 locked=0 且面板 opacity=0。
- PLAY（1440 / 820 / 430 / 390）：七牌不越界；music/games 聚焦时克隆与标题/正文/类别标签重叠面积 0；关闭后克隆清空。
- 首页：左下微文字与可见叶子文字重叠 0；RELATE 的 LOCKED 标记存在。
- Regression：THINK lock/unlock/ESC、MAKE 切换+大纲 ESC、PLAY 10/10、TRACE 3/3、
  BODY drill-down+切场景清理、快速连点收敛 portrait、history.back、零 console 错误。

### 状态
**未宣布可发布**——待独立验收复核：THINK 1440/820/390 的 QUESTION→CONSTELLATION→FOCUS、
PLAY 430/390 focus、MAKE ESC、首页 RELATE 与左下角文字；通过后跑短版全站 regression。

---

## V0.5 验收（2026-09-13，Integrated Release Candidate → 晋升）

> 本文档只记录**真实浏览器人工测试**的结果，不收录静态推测。
> 测试人：Ivan。测试对象：`V0.4.1`（当前 `src/index.html`）。
> 记录日期：2026-09-12。

## V0.5 验收（2026-09-13，Integrated Release Candidate → 晋升）

测试对象：`experiments/integrated/index.html`（RC）→ 晋升为 `src/index.html`（V0.5）。
方式：Edge headless + CDP 自动化交互冒烟（脚本式人工路径回放，非静态推测）。

### 整合冒烟 — 20/20 通过
- 五场景各自 进→特征→回 portrait→重进干净（B，5/5）。
- 快速连续 THINK→MAKE→PLAY→BODY→TRACE→PORTRAIT 及反方向：请求排队、最终收敛末次目标（C）。
- PLAY 连续 10 次开→ESC 关（7 个不同对象）：无孤儿克隆、原物体可见性恢复（D，10/10）。
- TRACE 聚焦→返回 连续 9 轮、跨事件切换：无状态污染（E）。
- THINK 锁定→ESC 恢复默认模型文案（BUG-T1 已随整合进入正式版）→重进干净（F）。
- BODY 钻取中切场景：档案自动复位（G）；MAKE 大纲随档刷新、离开收起（H）。
- Escape 单一注册表路由：PLAY 聚焦时 ESC 只关覆盖层不切场景（J1-J3）。
- history.back 场景回退正常（K）；全程 console/runtime 零报错。

### 视觉 / 响应式 — 18/20（2 条为断言对象错误，非缺陷）
- 每场景 entry/50/end + PLAY focus before/open/return 截图存档（.workbuddy/tmp/shots-i/）。
- 构图变化充分：THINK 问题档→模型档、PLAY 焦点态（带塔罗 I 牌面）等。
- 820px / 390px：无横向溢出、扇形七牌在视口内、开→关、trace 聚焦/返回、返回本体全部可完成。
- 2 条 FAIL 为**断言对象错误**：按线线版 THINK 的连续插值行为写断言，而 EXP-THINK-02 是
  分档制星网版——对 `experiments/think` 源页跑同款断言结果逐值一致（qOp=1, nMid=[0,0,0]，
  focusOp=0.94）→ **整合无退化**。
- 已知视觉问题（继承自源实验，非整合引入）：THINK 模型档"安全"节点与左下大标题存在文字
  重叠；星网主题预览标签半透明悬浮。留待 V0.5.x 视觉轮处理。

### Grill 回归清单（V0.2/V0.3 视角）— 全部验证无退化
| 风险 | 结论 |
| --- | --- |
| PLAY 线线交互（视差/开关）退化 | 无：10/10 开关 + 视差仍在 |
| THINK 叙事链丢失 | 无：与源实验逐值一致（星网分档制） |
| BODY 指标不可见 | 无：数值随滚动变化 |
| TRACE 事件模糊卡死回归 | 无：滚到底全部事件 opacity≥0.2（F2 常读） |
| 小屏破版 | 无：390/820 全过 |
| MAKE 大纲串台 | 无：随档刷新、离开收起 |
| 跨场景状态泄漏 | 无：teardownScene 覆盖全部 5 场景 |
| Escape 串场景 | 无：单一注册表 + 场景守卫 |
| 重复全局监听 | 无：Escape 字面量×1、snapify 定义×1（构建期校验） |
| 品牌拼写 | 无：TarotAI 正确、无 Taror、无裸 Tarot |

### Release Gate — 7/7 通过，2026-09-13 晋升
旧线线备份：`archive/v0.4.1-fixes/ivan-lab-v0.4.1-fixes.html`。
`experiments/integrated/` 冻结为 RC 记录。RC 验证方式与晋升条件见本文件与 HANDOFF §3。
附注：构建/测试中发现 headless 环境对长跑页面节流 timer 与动画（动画 700ms 实测 1167ms），
为此 closeInterest/openInterest 的动画等待加了 650/750ms 兜底（对真实浏览器无行为影响，防孤儿克隆）。

---

## V0.4.1 验收总表

### 背景修复确认
V0.4 最严重的 scroll architecture 问题已在 V0.4.1 修复：
滚动容器从 `window` 改为各场景内部的 `.scene-scroll`（absolute inset 0 +
`overflow-y:auto`），sticky pin 依赖该容器，进度 = `scrollTop / (scrollHeight - clientHeight)`。

### BODY — 通过（含修复验证）
- 已实际滚动成功。
- progress 能从 0 正常推进。
- 年份、体重/体脂/力量数值随滚动变化，轮廓与播放头联动。

### THINK — 通过（含已知缺陷 1 项）
- scroll 动画已经运行（问题淡出 → 节点汇聚 → 关系线绘制 → 模型面板浮现）。
- concept nodes 可以点击。
- 点击后解释内容会改变（THINK_NOTES 注入）。
- **已知缺陷（BUG-T1）**：按 ESC 解锁后，最后选中节点的说明**没有完全恢复**
  到默认"研究模型"内容（`unlockConcept()` 只恢复样式，没有恢复 title/text/en 文案）。
  → 状态：已在 `experiments/think/`（EXP-THINK-01）中修复，未合并回正式版。

### MAKE — 通过（视觉不满 1 项）
- 五个项目按钮均已实测工作。
- progress 可到达约 `0 / 0.25 / 0.50 / 0.75 / 1.00`。
- title、description、world-object kind 会切换。
- **问题（ISSUE-M1）**：五个项目看起来仍像**同一个抽象场景在换标题**，
  缺乏真实 object continuity。→ 已在 `experiments/make/`（EXP-MAKE-01）研究解决。

### TRACE — 通过
- playback 已实际运行。
- path / beacon / event focus 随滚动变化。

### PLAY — 通过（回归未完成）
- 之前是当前体验**最成功的模块**，本轮作为 interaction quality benchmark 暂不改动。
- **尚未完成**：
  - 所有兴趣对象（7 个 curio）完整逐项回归；
  - popup / return 等所有状态清理验证（如：打开 focus 后切场景、ESC、重复开关）。

### 尚未完成的验收（全局）
- [ ] PLAY 全部兴趣对象完整回归。
- [ ] 小屏 / mobile 深度验收（≤560px 断点逐场景）。
- [ ] popup / overlay 全部状态清理路径（PLAY focus、THINK lock、场景切换打断动画）。
- [ ] `prefers-reduced-motion` 全场景走查。
- [ ] `?debug=1` HUD 在四个滚动场景的数值核对。

## 实验验证记录（2026-09-12 夜，开发侧浏览器验证：1440×900，Chromium/IAB）

> 以下均为对 `experiments/*` 的真实浏览器操作验证；正式版 `src/` 未受影响。

### EXP-THINK-01（experiments/think/）
- p=0 / 0.52 / 0.62 滚动：问题淡出、节点汇聚、HUD 数值正常。
- hover「需求」「投入」：节点升起 + 相邻边点亮 + 英文关系标签 + 邻居响应 + 非邻居退远 ✓
- 点击锁定：节点停靠顶部中心、解释进入视觉中心、其余退远至 .06、默认面板压暗 ✓
- **ESC 恢复验证通过（BUG-T1 关闭）**：focusTitle/text/en 恢复默认模型内容，
  locked=0，centerOpacity=0，aria-pressed=false ✓；鼠标移开后 edges/labels/hover 全清 ✓
- 顺带修复线线缺陷：concept-space 容器挡住负 Z 子节点的 hit-test（p<0.6 时多数节点实际不可点）。

### EXP-MAKE-01（experiments/make/）
- 五阶段滚动截图全部成立：
  P0 有序档案 ledger → P1 记忆节点环+轮辐连线 → P2 卡牌+虚线仪式环 →
  P3 文档+语义图+7 条边 → P4 影像平面+卡牌残影 ✓
- strip 第 4 按钮点击：p=0.75 / phase=3 / kind=graph / 标题与高亮同步 ✓
- 连线端点吸附物体包围盒边缘（不穿过物体内部）✓

### EXP-TRACE-01（experiments/trace/）
- p=0.53 playback：beacon 沿线、事件聚焦/退散与线线一致 ✓
- 点击 te3：相机拉近 + 缩放、ev-object（EVT-03 · WORK 占位）显示、
  其他事件退散、head/caption 压暗、返回按钮出现 ✓
- ESC：camera 清空、is-focused 移除、播放头状态恢复、场景保持 ✓
- 线线机制未受 camera 包裹影响 ✓

### EXP-BODY-01（experiments/body/）
- 起点（p≈0）：slouch 脊柱 + 细肩腰轴 + 底部细数据带 100/30/52 ✓
- 力量（p=.5）：脊柱对齐、肩 58%/腰 25%、轴端呼吸 ✓
- 外观（p=.75）：发弧加长、衣着轮廓+V 领、两张照片占位 ✓
- 三行大指标 dashboard 已替换为一条细数据带（含 DEMO · NOT PERSONAL DATA）✓

### 测试期间发现并修复的共通问题（合并时必须带走）
1. **CSS `pointer-events` 是继承属性**：容器设 none 后子孙继承 none
   （TRACE 事件曾因此完全不可点）。
2. **preserve-3d/perspective 上下文中的负 Z 元素会被 z=0 祖先平面挡住 hit-test**
   （THINK 概念节点、TRACE 生命事件均受影响；正式版"有时点不到"的根源）。
3. Playwright 对 3D 变换元素无法求点击点（工具限制，与用户无关）。
