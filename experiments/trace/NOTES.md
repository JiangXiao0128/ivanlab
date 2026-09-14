# EXP-TRACE-01 实验笔记

基线：`src/index.html`（V0.4.1）完整拷贝 + 仅改 TRACE 场景。
目标：保留 scroll playback，新增"点击事件 → 相机聚焦公开事件对象 → 返回"。

## 已实现

1. **相机容器**：trace-space 内容包进 `.trace-camera`（preserve-3d），
   聚焦时按事件位置计算平移（clamp ±16vw/±18vh，保持生命线语境）+ scale 1.16。
2. **事件可交互**：5 个事件加 `tabindex=0 role=button aria-label`；
   内嵌 `.ev-object`（显式标注"公开事件对象 · PLACEHOLDER"，含编号 EVT-01..05）。
3. **聚焦态**：`body.trace-focus-on` —— 其他事件 .04+blur、head/caption 压暗、
   beacon 隐去、聚焦事件扩展到 min(42vw,520px) 并展示 ev-object；
   内部滚动锁定；返回按钮（左下）出现。
4. **返回路径 ×3**：ESC / 返回按钮 / 再点空白区域（document 级 keydown + 按钮）。
   退出清空 camera transform 并重放 traceUpdate。
5. **聚焦中滚动让位**：scroll handler 在聚焦时跳过 traceUpdate。

## 关键坑（移植正式版时必须带上的知识）

- **`pointer-events` 是继承属性**：为了修 3D hit-test 把 trace-space/camera/
  life-svg 设为 none 后，事件元素**继承了 none**，永远点不到。
  → 修复：`.trace-event{pointer-events:auto}` 显式夺回。
- **3D 上下文负 Z**：事件原本 translateZ(-180..0)，z<0 时被 z=0 平面挡住。
  → 修复：事件 transform 的 z 分量恒为 0（纵深感觉全由 scale/opacity/blur 承担）。
- 同类问题在 THINK 场景也存在，思考空间节点靠 JS inline `pointer-events:auto`
  逃生（见 experiments/think/NOTES.md）。

## 浏览器验证记录（1440×900, 2026-09-12）

- p=0.53 playback：beacon 沿线、te3 聚焦清晰、其余退散 ✓
- 点击 te3：相机拉近 + ev-object 显示 + 其他退散 + 返回按钮出现 ✓（截图）
- ESC：camera 清空、is-focused 移除、te3 opacity 回到聚焦值、场景保持 ✓
- elementFromPoint(te3 中心) = ARTICLE.trace-event ✓（修复后）
