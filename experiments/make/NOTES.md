# EXP-MAKE-01 实验笔记

基线：`src/index.html`（V0.4.1）完整拷贝 + 仅改 MAKE 场景。
目标：解决 ISSUE-M1——五个作品不再"同一抽象场景换标题"，而是**同一组持久物体
在不同作品语境下的重新组织**（object continuity）。

## 已实现

舞台元素（`#makeStage` 内，永不销毁，只有 transform/opacity/形状变化）：
- `r1..r5` 五条 records（带 hairline 纹理 + 标签）
- `core` 中心核（圆）
- `card` 卡牌（em ✦ glyph + 内框 + 文档纹理线，P2 卡牌 / P3 文档复用）
- `photo` 影像平面（全程以 opacity .05 幽灵态存在，P4 成为主角）
- `mkLines` SVG 连线池（最多 8 条，端点吸附物体**包围盒边缘**）
- `mkStageTag` 阶段叙事标签

五阶段（`body[data-make-phase]` CSS 驱动，与 `data-make-kind` 同步）：
| 阶段 | 作品 | 物体重组 |
| --- | --- | --- |
| 0 | LifeArchive | 散落 fragments → 对齐的档案 ledger（SOURCE/EVENT/REVIEW/MEDIA/INDEX + 左轴） |
| 1 | Linmiu Core | ledger 折叠成绕核记忆节点环（MEMORY/CONTEXT/STATE/TRACE/INDEX + 轮辐连线） |
| 2 | TarotAI | 节点收拢至卡后，core 环变形为虚线仪式环，卡牌成为主角 |
| 3 | Knowledge | 卡牌展平为文档，节点变为 TAG/TOPIC/QUERY/SEMANTIC/RETRIEVE 语义图 + 连线 |
| 4 | Photography | 图淡出，photo 平面放大为影像空间，card 退为残影 |

标签按阶段切换（`MK_LABELS`），连线端点用 rAF 循环跟随 0.95s 过渡动画。

## 浏览器验证记录（1440×900, 2026-09-12）

- P0 ledger：五条对齐 records + 轴 + 标签 ✓（截图）
- P1 节点环 + 5 条连线 ✓（截图；修复后连线从物体边缘出发）
- P2 卡牌 + 仪式环 + 卡后节点残影 ✓（截图）
- P3 文档 + 语义图 + 7 条连线 ✓（截图）
- P4 影像平面 + card 残影 ✓（截图）
- strip 按钮 4 点击 → p=0.75 / phase=3 / kind=graph / 标题与高亮同步 ✓
- 旧 `.mf-a/.mf-b/.mf-c` 依赖已从 makeUpdate 移除（元素已不存在，避免 null 报错）

## 与正式版的机制差异

正式版只有 `data-make-kind` 驱动的 world-object 小变形 + 三个抽象 fragment 的
视差；实验版新增舞台层持久物体组。world-object 机制**保持不变**（两层并存）。
