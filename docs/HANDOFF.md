# HANDOFF — 交接文档

> **接手的人只需要读这一份。** 最后更新：2026-09-13，V0.5.2（Phase 3 确定性子集）叠加于分支
> `release/v0.5.1-polish`（**尚未合并进 main，尚未宣布可发布**）。
>
> ⚠️ **Phase 3 大方向（chatgpt 代 Ivan 提出）**：Public Projection —— Notion 为唯一真相源，
> `data/public/*.json` 为对外公开投影，站点只读投影、绝不直连 Notion。隐私治理是 Phase 3 的核心约束。
> 本轮 V0.5.2 只落地「不依赖外部数据、技术上完全确定」的子集；其余见 §9。
>
> ⚠️ **git 事故留档**：本轮收尾时本地 `.git` 目录在一次重建操作中被清空（命令中断所致），
> 原 commit `c9914d1` 历史不可恢复；已用冻结的 RC `experiments/integrated/index.html`
> 重建为 `main` 分支上的 V0.5 基线提交（内容等价）。同时丢失三份文档：
> `docs/REGRESSION.md`（已按当前代码重写）、`docs/FEEDBACK-2026-09-12.md`（已按 HANDOFF 与实验记录重建，
> 标注为重建版）、`docs/AUDIT-2026-09-12-BUGS.md`（未重建，结论已并入 REGRESSION）。

## 0. 当前状态速览（先看这里）

- `main` = V0.5（已整合五实验 + 统一运行时，功能层稳定）。
- 分支 `release/v0.5.1-polish` = V0.5 + 视觉状态导演修复（THINK 三态 / 避碰 / 移动端 PLAY / B 类收尾）。
- 本轮**只改视觉与布局，没有动 runtime**：`go()`、`teardownScene()`、`escHandlers`、`snapify` 均保持
  V0.5 的实现（仅新增了 MAKE 的一个 ESC 注册项）。
- 回滚：`git checkout main -- src/index.html`（同时回退本分支三份文档）。
- 验收材料：`docs/V0.5.1-RELEASE-REVIEW.md`（修了什么 / 验证了什么 / 仍留 backlog）。

## 1. 当前正式基线

- `main` 上的 `src/index.html` = **Ivan Lab V0.5**（2026-09-13 由 `experiments/integrated/` RC 晋升：
  五实验增强 + runtime consolidation，验证记录见 `docs/INTERACTION-QA.md` V0.5 节）。
- 当前分支 `release/v0.5.1-polish` 上的 `src/index.html` = **V0.5.1**（V0.5 + 视觉 polish，
  尚未合并回 main）。验收入口是本分支这份文件，`<title>` 已标 V0.5.1。
- 晋升前基线（V0.4.1 + 第三轮 P0/P1 修复）备份于 `archive/v0.4.1-fixes/ivan-lab-v0.4.1-fixes.html`。
- archive/（v0.2 / v0.3 / v0.4 / v0.4.1 / v0.4.1-fixes）是只读历史，**不要修改**。
- `experiments/integrated/` 已冻结为 RC 记录（与 V0.5 内容一致，仅 title 不同），不要在其上继续开发；
  新实验照旧在 `experiments/<scene>/` 开。

## 2. 如何运行 / 调试

- 直接用浏览器打开 `src/index.html`（无构建、无依赖）。
- Debug HUD：`src/index.html?debug=1`（右下角显示 body/think/make/trace 滚动进度）。
- 场景直达：`#portrait / #body / #think / #make / #play / #trace`。
- 实验版：`experiments/<scene>/index.html`，同样支持 `?debug=1` 与 hash。

## 3. 今晚发生了什么（2026-09-12 夜）

### Phase 2（2026-09-13）：Integrated RC → **V0.5 晋升**
- `experiments/integrated/`：以 `src/index.html` 为唯一基线，从 5 个实验**只提取各自场景的
  增强区块**（CSS EXP 区块 / scene HTML / 场景 JS 区块），构建脚本 `.workbuddy/tmp/build-integrated.js`
  带内置校验（语法 / snapify×1 / Escape×1 / TarotAI 拼写 / 65 个 JS 引用 id 唯一存在）。
- **Runtime consolidation**：Escape 单一注册表（5 处理器）、snapify 收敛为 1 份共享实现、
  teardownScene 覆盖 5 场景、closeInterest/openInterest 动画等待加 650/750ms 兜底。
- 整合中发现并修掉的真实缺口：CANON.artifacts 缺 EXP-MAKE-02 的 `outline` 数据（make 实验
  把数据加在共享区，首版组装漏提 → renderOutline 抛 TypeError，冒烟 H1 捕获后并入）。
- QA：整合冒烟 20/20；视觉/响应式 18/20（2 条断言对象错误，对照源实验逐值一致）；
  Grill 10 项回归风险全验证；**Release Gate 7/7 → 晋升 V0.5**。备份 `archive/v0.4.1-fixes/`。
- RC 已冻结（文件头注释标记）。部署 / Sites 配置明确未做（下一阶段）。

### 第三轮（2026-09-12 深夜）：前端缺陷修复 P0/P1 —— 首次改动 `src/`
- 依据全站审计 `docs/AUDIT-2026-09-12-BUGS.md`（5×P0 / 8×P1），**全部修完**，`src/index.html`
  与 5 个实验分支**同步**修改（含 BUG-T1，正式版不再带此缺陷）。
- 关键机制改动：`go()` 新增 `teardownScene()`（离开场景清理该场景私有状态）+ `current`
  提前更新 + 过渡期导航**排队**；`closeInterest(immediate)` 修竞态并支持同步清理；
  4 份 `snapify` 统一升级（`deltaMode` 归一化、scroll 静止解锁、`shouldSkip` 钩子）。
- 验证：`vm.Script` 语法 11/11 + 本机 Edge/CDP 交互冒烟 **37/37**。**`archive/` 未动。**
- ⚠️ 本轮改了基线文件但**未推进版本号**（对外名义仍是 V0.4.1）；`src/index.html` 与
  `archive/v0.4.1/` 已不再逐字节一致，回滚请用 git 历史。

### 第一、二轮（实验，未合并）
### 已合并（进正式版）
- **无（第一、二轮）。** 前两轮只做实验，正式版保持原样。

### 已完成、真机验证并提交的实验（在 experiments/，未合并）

> ⚠️ 表中 commit 号（如 `9157ab9`）来自**已丢失的旧仓库**，仅作历史追溯，
> 不可用于 `git checkout`。所有实验产物本身完好，在各自的 `experiments/<scene>/` 目录中。

| 实验 | commit | 内容 | GRILL 结论 |
| --- | --- | --- | --- |
| `experiments/think/` EXP-THINK-01 | `9157ab9` | 修复 BUG-T1 + 概念关系图（7 边）+ 锁定停靠与居中解释 + 修 preserve-3d hit-test 缺陷 | 核心路径全过；第二轮 3 项留 EXP-THINK-02 |
| `experiments/make/` EXP-MAKE-01 | `658e7c4` | 五作品持久物体组真实变形（object continuity），连线端点吸附物体边缘 | 关闭 ISSUE-M1；建议合并 |
| `experiments/trace/` EXP-TRACE-01 | `34edc4d` | 点击事件→相机聚焦+公开事件对象占位；修 PE 继承 + 负 Z hit-test | 建议合并 |
| `experiments/body/` EXP-BODY-01 | `035e360` | 身体为主体（头/发/脊柱/肩腰轴/衣着/照片），指标压缩为细数据带 | 关闭 dashboard 问题；建议合并 |
| `experiments/think/` EXP-THINK-02 | `git log` | **F6** 星空/星网：主题节点（大小=权重）+ 星点闪烁 + **F1** wheel snap 五档 | 星网+snap 全过；主题间关系线留 03 |
| `experiments/trace/` EXP-TRACE-02 | `49781c0` | **F2** 事件常读（越过播放头不再模糊卡住）+ **F1** snap 到事件档 | 建议合并 |
| `experiments/body/` EXP-BODY-02 | `159b076` | **F4** 身体档案钻取：年→月→日 + 可切指标曲线 + 当日报表（全 DEMO）+ 胶片 snap | 全链路真机通过 |
| `experiments/make/` EXP-MAKE-02 | `439e36d` | **F3** 每作品大纲面板 + 摄影子站入口（预览占位 + SOON 外链）+ snap | 建议合并 |
| `experiments/play/` EXP-PLAY-02 | `d1ec5d3` | **F5** 七张塔罗牌扇形布局（I–VII），点击展开保留 | 建议合并；牌面差异化留 03 |

**Ivan 反馈结构化记录：`docs/FEEDBACK-2026-09-12.md`**（F1 snap / F2 常读 / F3 大纲+子站 / F4 钻取 / F5 扇形 / F6 星网）。
> ⚠️ 该文件为**事故后重建版**（原文不可恢复），措辞非 Ivan 原话，仅还原 F1–F6 的诉求、落地与状态。
每个实验目录有 `NOTES.md`（改动地图+验证记录）与 `GRILL.md` / `GRILL-02.md`（自我拷问+遗留项）。

### snap 机制说明（合并时提取为共享代码）
`snapify(scroller, fracs)`：wheel 拦截 + 累积阈值(36px/160ms) + smooth 滚到最近下一档；
`prefers-reduced-motion` 不启用。当前在 think/trace/body/make 四个实验文件里各有一份拷贝，
**合并回 src 时应提取为一个共享函数**，fracs：THINK [0,.25,.5,.75,1]、TRACE [0,.12,.31,.53,.72,.91]、
BODY/MAKE [0,.25,.5,.75,1]。触控板惯性参数（阈值/anim 时长）**待 Ivan 真机确认**。

### 未完成 / 未合并
- 四个实验都**没有**移植回 `src/`。合并决策留给明天（建议顺序见 §6）。
- PLAY 完整回归、小屏深度验收、popup 状态清理（见 INTERACTION-QA.md 开放项）。

## 4. 已知 bugs 与共通坑

| ID | 描述 | 状态 |
| --- | --- | --- |
| BUG-T1 | V0.4.1 THINK：ESC 解锁后说明面板不恢复默认模型内容 | **已修复**：`src/` 与全部实验（第三轮） |
| ISSUE-M1 | V0.4.1 MAKE：五作品像同一抽象场景换标题 | 实验版已解决，正式版仍在 |
| HITTEST | **共通坑（重要）**：① CSS `pointer-events` 是继承属性，容器 none 会让子孙继承 none；② preserve-3d/perspective 上下文里负 Z 元素被 z=0 祖先平面挡住 hit-test。THINK/TRACE 实验均已修复（容器让出 PE + 显式夺回 + 负 Z 归零），**合并移植时必须带回正式版**，否则交互时灵时不灵 | 实验版已修 |
| AUDIT-P0/P1 | 全站 5×P0 + 8×P1（场景私有状态跨场景泄漏 / 状态机与 URL 脱钩 / BODY 滚轮被 snap 劫持 / PLAY 响应式破版 / snap 三缺陷 / MAKE 大纲串台 / closeInterest 竞态…） | **已修复并验证 37/37**，详见 `docs/AUDIT-2026-09-12-BUGS.md` |
| QA-OPEN | PLAY 全量回归未做；popup/状态清理未验收 | 覆盖层 / popup 状态清理**已通过第三轮 CDP 冒烟**；完整人工回归仍 open |
| QA-OPEN | 小屏 / mobile 深度验收未做（各实验只加了 ≤560px 的关键规则） | **部分收敛**：560 / 820px 牌面布局已自动验证无溢出、无错位；561–900px 尺寸细调仍 open |

## 5. 最值得继续阅读的文件

1. `docs/INTERACTION-QA.md` — 真实浏览器验收结果与开放项。
2. `docs/REGRESSION.md` — 架构地图（改代码前先看"关键机制"）+ 回归清单。
3. `docs/DECISIONS.md` — D-001…D-010，尤其 D-003（滚动架构不许回退）与 D-005（合并标准）。
4. `src/index.html` 的 `<script>` 段 — 场景状态机 `go()`、`CANON` 数据表、各场景 `xxxUpdate()`。
5. `experiments/*/GRILL.md` — 每个实验的自我拷问与遗留风险。

## 6. 下一步优先级（建议）

1. **合并决策**：逐个实验与正式版对比（浏览器并排 + 回归清单），通过才移植：
   建议 THINK（纯增益，含 bug 修复）→ MAKE（最大体验差）→ TRACE → BODY。
2. 移植方式：按 `experiments/*/NOTES.md` 的"改动地图"把对应 CSS/HTML/JS 区块搬回
   `src/index.html`，然后跑 `docs/REGRESSION.md` 全清单 + 更新 CHANGELOG。
3. 补 PLAY 全量回归与小屏验收。
4. 之后再考虑 V0.5：真实公开数据接入（data/public/）、THINK 第二问题、PLAY collection 二级层。

## 7. 改动地图（实验 → 移植时用）

- `experiments/think/`：CSS 新增 `EXP-THINK-01` 区块（`.rel-svg/.rel-label/.concept-node` 状态类/
  `.think-focus-center`）；HTML 在 idea-svg 后加 rel-svg/relLabels、think-focus 后加居中面板；
  JS 整体替换 `/* THINK ... */` 区块（引入 escHandlers 机制）。
- `experiments/make/`：CSS 新增 `EXP-MAKE-01` 区块（`.mk-*` 五阶段）；HTML 替换
  `#makeStage` 内部（持久物体组 + mkLines svg + stage tag）；JS 替换 MAKE 区块
  （setMakePhase 扩展 + mk 连线循环；删除旧 .mf-* 依赖）。
- `experiments/trace/`：CSS 新增 `EXP-TRACE-01` 区块（.trace-camera/.ev-object/.trace-return）；
  HTML 用 `.trace-camera` 包裹 trace-space 内容、事件加 ev-object 与 tabindex、加返回按钮；
  JS TRACE 区块加 focus/unfocus 并让 traceUpdate 在聚焦时让位。
- `experiments/body/`：CSS 新增 `EXP-BODY-01` 区块（身体图层/章节/datastrip）；
  HTML 替换 body-figure 内部与 .body-metrics→.body-datastrip；JS 替换 bodyFilm 与
  bodyUpdate（5 帧 + data-body-chapter）。

## 8. 工作纪律（Ivan 指定，继续有效）

- 不为版本号前进；不破坏稳定基线；实验与正式版隔离。
- 每个实验阶段先 GRILL 自我拷问，修完前三项再谈合并；比正式版差就不合并。
- HANDOFF.md 实时更新——明天的人只读这一份就能接手。

## 9. Phase 3 状态（V0.5.2 已落地 + 待办）

### 9.1 V0.5.2 已落地（确定性子集，不依赖外部数据）
- **全局字号 +3–4px**（可读性，回应「字太小」）。
- **首页视差平滑化**：RELATE hover 不再重置/抖动其他跟随信号（rAF + lerp）。
- **BODY 档案返回栈**：年→月→日逐级回退，最后一层才关档案；切场景正常离开 BODY。
- **FEEDBACK 全局化**：从 THINK 概念图剥离为右下角常驻工具（THINK 剩 5 节点）。
- **MAKE GitHub 链接字段化**：`MAKE_LINKS`，空 url 不渲染死链（地址待 Ivan 提供）。

### 9.2 明确推迟（依赖 Notion / 外部数据 / 重设计）
- **THINK 五域动态模型星图**：主星「关系为什么会失衡」可点进五域动态模型
  （物质承载/内在联结/外在感知/时空陪伴/成长协同，五角星布局，非等权雷达）。
- **BODY 四分支**：体态 PHYSIQUE / 力量 STRENGTH / 外观 APPEARANCE / 此刻 NOW；
  PHYSIQUE 逐月曲线（体重/BMI/体脂/皮下脂肪/内脏脂肪等级/肥胖度/肌肉量/骨骼肌/蛋白质/
  体水分/骨量/去脂体重/基础代谢/燃脂心率区间/体年龄），年→月→日钻取修正返回栈；
  数据源 Apple Health + 薄荷健康。
- **PLAY 七类数据化**：GAMES（横向牌阵，按游玩时长排序）/ MUSIC（CD/半盘播放器）/
  SCENT（气味轮）/ CHARACTERS / VISUAL / BOOKS（替换 Nostalgia）/ FILM；数据来自 Notion。
- **Notion → `data/public/*.json` 投影管线 + 隐私治理**：站点只读公开投影，不直连 Notion。

### 9.3 关键约束
- 隐私第一：RELATE（私密）与任何未授权数据绝不上公开投影；Phase 3 = Public Projection，不是全量公开。
- 数据接入前，BODY/PLAY/MAKE 相关内容仍为 DEMO 占位，结构已预留（MAKE_LINKS、BODY 钻取、PLAY curio）。
