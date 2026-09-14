# CHANGELOG

本文件记录 workspace 内的变化。正式版版本号只在"实验被验证并移植回 src/ 后"才前进。

## 2026-09-13（V0.5.2 · Phase 3 确定性子集落地）

chatgpt 代 Ivan 给出 Phase 3 方向（**Public Projection**：Notion 为真相源，`data/public/*.json` 为公开投影，
站点只读公开投影）。本轮**只做技术上完全确定、不依赖外部数据**的子集；不动 runtime 主干、不引入新数据层、
不重新设计信息架构。基线 `main` 仍保留可回滚。

- **P1 全局字号 +3–4px**：≤12px 字面字号统一 +3px；补一刀把 <10px 的残留全部抬到 10px
  （含 `.think-question .q-en` 的 `clamp(8px,…)`→`clamp(11px,…)`）。回应 Ivan「字太小」。
- **P2 首页视差抖动修复（RELATE hover 卡顿）**：原监听挂在 `portraitSignals` 上，hover RELATE（锁定/私密）
  会重置/抖动其他跟随鼠标的信号；改为挂在 `portraitStage` 上，用 `requestAnimationFrame` + lerp 平滑，
  RELATE 的 `pointerleave` 不再触发重置（`probe-parallax.js` 已证明：RELATE hover → 平滑 transform，
  舞台离开平滑归零）。
- **P3 BODY 档案返回栈**：新增 `consumeBack()` + `baBackLabel()`，档案钻取（年→月→日）的返回键回到
  **上一层**而非直接回 PORTRAIT；`[data-go]` 仅对 `data-go="portrait"` 的返回键消费 `consumeBack`，
  切到其他场景仍正常离开 BODY；ESC 也逐级回退。修复 Ivan 反馈「从钻取返回直接跳回本体」的 bug。
- **P4 FEEDBACK 从 THINK 概念图剥离 → 全局工具**：移除 THINK 的 `反馈` 概念节点（cn6）及其关系边；
  右下角新增常驻 `utility-feedback` 按钮 + 折叠面板，全站任意场景可呼出（原 THINK 只剩 5 个概念节点）。
- **P5 MAKE GitHub 链接**：新增 `MAKE_LINKS` 数据字段（life / linmiu / tarotai / knowledge / photography），
  `url` 为空则不渲染（避免死链）；待 Ivan 提供真实仓库地址后填充。

**验证**：几何回归 `qa-051.js all` 跑批中（详见 `docs/REGRESSION.md` 末次结果）。
零 `feedback:` 概念键残留、`consumeBack`/`bodyBack`/`utilityFeedback`/`MAKE_LINKS` 均已落地。

**未做（本阶段明确推迟，依赖外部数据 / Notion）**：
THINK 五域动态模型星图重设计、BODY 四分支（体态/力量/外观/此刻）与逐日指标 schema、
PLAY 七类（GAMES/MUSIC/SCENT/CHARACTERS/VISUAL/BOOKS/FILM）数据接入、
Notion → `data/public/*.json` 投影与隐私治理、真实数据替换 DEMO。

## 2026-09-13（事故与恢复 · git 历史重建）

- **事故**：本轮 V0.5.1 收尾时，一次重建分支的操作（中断的 `rm -rf .git`）导致本地 git 历史全部丢失。
  原 commit `c9914d1` 不可恢复。
- **恢复**：用冻结的 RC `experiments/integrated/index.html` 重建历史——
  `main` 分支上的 V0.5 基线提交（内容等价原 `c9914d1`），`release/v0.5.1-polish` 分支的最新提交 = V0.5.1 polish。
  工作区文件全部完好，无内容损失。
- **丢失且已处理**：
  - `docs/REGRESSION.md` 按当前代码重写（架构地图 + 回归清单 + 已知问题，每处均对照代码核实）。
  - `docs/FEEDBACK-2026-09-12.md` 按 HANDOFF 实验表与各实验 NOTES 重建（F1–F6 诉求/落地/状态）；
    已标注为重建版，**措辞非 Ivan 原话**。
- **丢失且未重建**：`docs/AUDIT-2026-09-12-BUGS.md`（第三轮 P0/P1 审计原始记录）；其结论已并入
  `docs/REGRESSION.md` 的"已修复"表，验收结论不受影响。
- **影响面**：仅版本历史与两份文档；站点文件、archive、五个实验目录均未受影响。

## 2026-09-13（V0.5.1 Release Polish · 分支 release/v0.5.1-polish）

窄范围 release patch：只修独立 QA 发现的**首发 blocker 与低风险 polish**。不改 runtime、不加 scene、
不动产品信息架构、不改统一视觉语言、不重新设计 PLAY / BODY / MAKE / TRACE。基线 `main` 保留可回滚。

- **THINK 三态导演**（QUESTION / CONSTELLATION / FOCUS）：每一刻只有一个主角。
  问题在 FOCUS 归 0、主题层降到 0.04 且不可点、非相关节点 0.08+blur、解释面板居中且 opacity 1。
- **THINK 碰撞安全**：新增 `avoidCollisions()`，以解释面板/主问题/场景标题的 bounding box 为保护区，
  非锁定节点相交即推开（不对"安全"写 magic number）；1440/820/390 实测重叠面积 = 0。
- **THINK 死组件清理**：删除永久 opacity 0 的旧 `.think-focus`（HTML + 7 条 CSS + 5 处 JS 引用）。
- **PLAY 移动端焦点重排**：≤560px 改为克隆对象在上半区居中且显著缩小、文案在下方；桌面布局不变。
- **PLAY 561–900px 牌位**：补一档七牌位置（此前 820px 有 1 张越界）。
- **B 类**：MAKE 大纲 ESC 可关闭；星网主题与可点节点视觉区分（虚线圆点/更小/低饱和）；
  RELATE 加 `LOCKED · 暂不公开` 标记并提亮；首页左下微文字不再叠印（`.pf-b` 与 `.privacy-mark` 原同位）。
- **验证**：几何断言 97/97（THINK 三档×5 态、PLAY 四档、首页、短版全站 regression 全部通过，零 console 错误）。
  截图 31 张存 `.workbuddy/tmp/qa051/`。详见 `docs/V0.5.1-RELEASE-REVIEW.md`。
- **未处理**（按指令）：真实数据接入、CSP、性能重构、框架迁移、Sites。
- **未宣布可发布**：最终由独立验收决定。

## 2026-09-13（Phase 2：Integrated Release Candidate 晋升 —— **V0.5**）

五个实验的增强收敛进 `experiments/integrated/`（staging RC，唯一基线 `src/index.html`），
全部 QA 通过后晋升为 `src/index.html`。**正式版 V0.4.1 → V0.5**。

### Runtime consolidation（整合前置，只有一套共享运行时）
- **Escape 单一注册表**：`escHandlers[]` 倒序分发，5 个处理器注册（BODY 档案 / THINK 锁定 /
  THINK 星网 peek / PLAY 聚焦 / TRACE 聚焦），各带场景或状态守卫；全文件 `'Escape'` 字面量仅 1 处。
- **snapify 收敛为一份**：共享工具区单一定义（deltaMode 归一化 + scroll 静止 140ms 解锁 +
  `shouldSkip` 让出钩子），think/trace/body/make 四场景调用；`trace` 档位由 `data-at` 动态推导。
- **`teardownScene()` 全量化**：离开任一场景时清理 play 覆盖层 / think 锁定 / trace 聚焦 /
  body 档案层级 / make 大纲。
- 动画等待加 650/750ms 兜底（`Promise.race` 防孤儿克隆，对真实浏览器无行为影响）。
- CANON.artifacts 并入 EXP-MAKE-02 的 `outline` 数据（5 作品）。

### 移入的场景增强（各实验只提取自己负责的区块）
- THINK：星网主题图 + 概念关系边 + 锁定居中解释 + 五档 wheel snap。
- MAKE：五作品持久物体连续变形 + 每作品大纲面板 + 摄影子站入口占位（SOON 标记保留）。
- BODY：身体图层化 + 年→月→日档案钻取 + 指标曲线/日报（全 DEMO 标记保留）。
- TRACE：事件常读 + 点击聚焦 + 相机让位 + snap 到事件档（档位随 data-at）。
- PLAY：塔罗扇形（I–VII，含 ≤560px 紧凑布局）+ arcana 牌面数字。

### 验证（全部真实浏览器 CDP 冒烟）
- 整合冒烟 **20/20**：五场景进出、快速连续切换（双向）、PLAY 10 次开关、TRACE 连续聚焦 9 轮、
  Escape 单一消费、history.back、零 console 错误。
- 视觉/响应式 **18/20**（2 条为断言对象错误，已对照源实验逐值一致证实无退化）；
  820/390px 无溢出、核心交互可完成。
- Grill（V0.2/V0.3 视角）10 项回归风险逐条验证：无退化。
- **Release Gate 7/7 → 晋升**。旧基线备份于 `archive/v0.4.1-fixes/`；
  `experiments/integrated/` 冻结为 RC 记录。详见 `docs/INTERACTION-QA.md` V0.5 节。

### 未做（下一阶段）
- 站点部署 / Sites 配置（明确不在本阶段）。
- THINK 模型档"安全"节点与大标题的文字重叠（继承自源实验的视觉问题）。
- 上轮遗留 P2：CSP meta、视差 rAF 节流、resize 防抖、aria 同步等。

## 2026-09-12（第三轮：前端缺陷修复 P0/P1，src + 5 实验同步）

依据 `docs/AUDIT-2026-09-12-BUGS.md`（5×P0 / 8×P1），本轮修掉**全部 P0 与 P1**：

- **共通（6 个文件）**：`go()` 增加统一 `teardownScene()`，离开场景时清理该场景私有状态；
  `current` 提前到过渡开始时更新；过渡期内的导航请求**排队**而非静默丢弃
  （消除"URL 已变、页面没变，再按后退直接离开站点"的失同步）。
- `src/index.html`：修 **BUG-T1**（ESC 解锁后说明面板恢复默认模型文案）；
  PLAY 支持 **ESC / 点击遮罩**关闭；`closeInterest` 修掉重复激活竞态
  （`focusedCurio` 在 await 之后才置空 → TypeError）并新增同步 `immediate` 模式；
  `.play-intro` 让出 pointer-events（曾盖住卡片命中区）。
- `experiments/think/`：`topic-field` 不再由 JS 抢 pointer-events（全屏容器曾盖住概念节点）。
- `experiments/trace/`：聚焦态随场景切换解除（重进不再冻结）；聚焦时 wheel 让出；
  ESC 增加场景守卫；snap 档位改由 `data-at` 动态推导（增删事件不再错位）。
- `experiments/body/`：档案面板内的滚轮不再被 snap 劫持（新增 `shouldSkip` 钩子）。
- `experiments/make/`：大纲面板随作品切换刷新（原先打开后切档不更新，摄影子站入口会串台）。
- `experiments/play/`：塔罗扇形规则提升特异性，压过 V0.4.1 遗留的 `@media` 旧散点位置
  （≤900px 牌序不再错乱）；新增 ≤560px 紧凑扇形（此前有牌越界被 `overflow:hidden` 裁掉）。
- **4 份 `snapify` 拷贝统一升级**：`deltaY` 按 `deltaMode` 归一化（修 Firefox 行模式滚轮
  **完全失效**）；解锁改由"scroll 静止 140ms"驱动（原固定 620ms 短于平滑滚动耗时，
  导致连滚丢档/回跳）。合并回 src 时仍应提取为单一共享函数（D-005 / HANDOFF §3）。
- `archive/` 未做任何改动。

**验证**：Node `vm.Script` 语法检查 11/11 通过；本机 Edge + CDP 交互冒烟 **37/37 通过**
（场景切换、过渡期排队、覆盖层清理、BUG-T1、滚轮让出、560/820px 扇形、运行期零 JS 报错）。

**未做（留 P2）**：CSP meta、视差 rAF 节流、resize 防抖、`aria-hidden` 同步、克隆体
`tabIndex`、`file://` 下 pushState 降级；以及 561–900px 区间的牌面尺寸细调。

## 2026-09-12（第二轮：Ivan 反馈落地，均未合并）

依据 `docs/FEEDBACK-2026-09-12.md`（F1–F6）与 DECISIONS D-011…D-016：

- `experiments/think/` EXP-THINK-02：星空/星网图（星点闪烁背景 + 五个主题节点，
  大小=权重；五域模型最大居中），点击核心主题滚入概念展开，其他主题显式占位；
  **wheel snap 五档**（滚一下 = 跳一档：问题→星网→概念→关系→模型）。
- `experiments/trace/` EXP-TRACE-02：事件**常读**——被播放头越过的事件退为可读
  背景（opacity .32 起 / 轻 blur），不再"滚着滚着模糊卡住"；snap 六档直达下一事件。
- `experiments/body/` EXP-BODY-02：**身体档案钻取**——年份卡 → 年曲线（12 月，
  指标可切）→ 日曲线（30 天）→ 当日报表（体重/体脂/力量/状态/饮食，全 DEMO）；
  面包屑逐级回退，ESC 逐级返回；身体胶片本体也加了 snap。
- `experiments/make/` EXP-MAKE-02：每作品「查看大纲」面板（编号条目）；摄影作品
  大纲含预览图占位 +「进入摄影子站 → SOON」外链入口（子站未建，结构预留）；
  wheel snap 五档。
- `experiments/play/` EXP-PLAY-02：**塔罗牌扇形布局**——七张统一牌面（I–VII
  罗马数字）沿弧分布（中间高两侧低），点击仍展开 focus（benchmark 交互保留）。

## 2026-09-12（第一轮：workspace 建立 + EXP-01 实验）

### Workspace 建立
- 建立 `ivan-lab/` 隔离开发 workspace，初始化本地 Git（分支 `main`）。
- **基线固化**：`V0.4.1` 原始文件完整复制为 `src/index.html`，并归档为
  `archive/v0.4.1/ivan-lab-v0.4.1.html`（只读）。
- 历史档案归档：`archive/v0.2/`、`archive/v0.3/`、`archive/v0.4/`（均只读）。
  注：`ivan-lab-v0.1.html` 存在于 Downloads 但不在指定结构内，未归档，原件仍在
  `C:\Users\江晓\Downloads\ivan-lab-v0.1.html`。
- 建立 docs/（PRODUCT / VISUAL-DIRECTION / INTERACTION-QA / REGRESSION / DECISIONS / HANDOFF）。

### 实验记录（本日，均未合并回正式版）
- `experiments/think/` — EXP-THINK-01：
  - 修复已知缺陷：ESC 解锁后，说明面板未恢复默认研究模型内容（结构性修复 + 显式恢复）。
  - 新增概念关系图（7 条关系边，hover 增强相邻边与相邻节点）。
  - 点击锁定：节点停靠至上方焦点位、其余节点退远、解释进入视觉中心。
  - ESC / 点击空白 / 再次点击 = 完整状态恢复。
- `experiments/make/` — EXP-MAKE-01：
  - 五个作品共享同一组持久舞台对象，按阶段真实变形：
    fragments → 有序档案 / 记忆节点环 / 卡牌+仪式环 / 语义图 / 影像平面。
  - 不再是"同一抽象场景换标题"。
- `experiments/trace/` — EXP-TRACE-01：
  - 保留 scroll playback；新增点击事件 → 相机聚焦 + 公开事件对象（占位）→ 返回生命线。
  - ESC / 返回按钮 / 点击空白完整恢复。
- `experiments/body/` — EXP-BODY-01：
  - 身体成为主体：头 / 发 / 脊柱姿态 / 肩腰力量轴 / 衣着轮廓 / 照片占位分层出现。
  - 压缩原"fitness dashboard"式三行大指标为底部一条细数据带。

### 已知未完成
- PLAY 全量回归未完成（作为 interaction quality benchmark 暂不动）。
- 小屏 / mobile 深度验收未完成。
- 四个实验均未合并；合并决策见 `docs/HANDOFF.md`。
