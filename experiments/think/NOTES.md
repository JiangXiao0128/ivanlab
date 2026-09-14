# EXP-THINK-01 实验笔记

基线：`src/index.html`（V0.4.1）完整拷贝 + 仅改 THINK 场景。
目标：修复 BUG-T1；把 THINK 从"能点"升级为 interactive thought space。

## 已实现

1. **BUG-T1 结构性修复**：默认"工作模型"面板永不被覆写；锁定解释走独立的
   `.think-focus-center`（视觉中心）；解锁时仍显式恢复默认文案（双保险）。
2. **概念关系图**：`THINK_EDGES` 定义 7 条真实约束关系（六边形环 + 1 弦），
   SVG 二次曲线连接节点实际渲染位置，rAF 循环跟随节点动画。
3. **hover**：节点升起（translateZ 90px + scale 1.1）；相邻节点上浮提亮；
   相邻边点亮并显示英文关系标签；非相邻节点压暗。
4. **click 锁定**：节点停靠至顶部中心（dock, top 21vh + translateZ 110px）；
   其余节点退远到 opacity .06 + blur；解释进入视觉中心；问题/默认面板压暗。
5. **return / ESC / 点击空白 / 再次点击**：完整状态恢复（含默认文案、边、
   aria-pressed、centerOpacity）。
6. **ESC 注册表**：`escHandlers` 机制（THINK/PLAY/TRACE 各自注册，从内向外消费）。
7. **可访问性**：节点可 Tab 聚焦（focus=hover 语义），`:focus-visible` 才显示
   outline，Enter 原生触发 click。

## 顺带修复的基线缺陷（重要，移植时应带回正式版）

- **preserve-3d hit-test 缺陷**：`.concept-space`（pointer-events:auto, z=0 平面）
  会挡住负 Z 位移的子节点——p<0.6 时大部分节点（i≥1）实际不可 hover/点击。
  修复：容器 `pointer-events:none`，事件由节点按钮自身接收。
- `.think-cursor` 加 `pointer-events:none`（8px 圆环会拦截中心区域点击）。
- 点击节点后残留浏览器默认 focus ring → 改为仅 `:focus-visible` 显示。

## 浏览器验证记录（1440×900, 2026-09-12）

- p=0 初始：问题居中，HUD THINK 0.00 ✓
- p=0.52/0.62：节点汇聚 ✓；hover「需求」「投入」：边+标签+邻居响应 ✓
- click 锁定：dock + 居中解释 + 退远 ✓（截图确认）
- ESC：focusTitle/text/en 恢复默认 ✓，locked=0，centerOpacity=0，aria-pressed=false ✓
- 鼠标移开：edgesOn=0，labelsOn=0，is-hover/is-neighbor=0 ✓

## 已知遗留（见 GRILL.md）
