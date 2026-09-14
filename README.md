# Ivan Lab — 长期开发 Workspace

Ivan Lab 是一个由真实人生档案蒸馏而成的**交互式数字肖像（Interactive Monograph）**。
本目录是完全隔离的长期开发 workspace：所有开发、实验、文档、历史档案都只发生在这里。

- **当前稳定基线：`V0.5`**（`src/index.html`，单文件站点；2026-09-13 由 integrated RC 晋升，
  五实验增强 + 统一运行时，验证见 `docs/INTERACTION-QA.md` V0.5 节）
- archive/ 内的历史版本视为**只读档案，禁止修改**
- `experiments/integrated/` 已完成使命，冻结为 RC 记录，请勿在其上继续开发

## 目录结构

```
ivan-lab/
├─ src/index.html          # 正式版（当前 = V0.4.1 原样拷贝）
├─ archive/                # 只读历史档案（v0.2 / v0.3 / v0.4 / v0.4.1）
├─ experiments/            # 隔离实验区：think / make / trace / body
│   └─ <scene>/index.html  #   每个实验 = 完整站点拷贝 + 只改该场景
│   └─ <scene>/GRILL.md    #   每阶段自我拷问记录
├─ data/public/            # 未来公开数据（JSON 等）
├─ public/images|media/    # 未来公开静态资源
├─ docs/                   # 产品 / 视觉 / QA / 回归 / 决策 / 交接
├─ tests/manual/           # 人工回归清单
├─ README.md
└─ CHANGELOG.md
```

## 如何运行

**总入口：双击 `index.html`（本文件所在目录）**——正式版、五个实验、文档全在这里跳转。

无需构建，所有页面都是纯静态单文件：

- 正式版：`src/index.html`
- 实验版：`experiments/<scene>/index.html`

**Debug 模式**：URL 加 `?debug=1`（如 `src/index.html?debug=1`），右下角出现 HUD，
实时显示 BODY / THINK / MAKE / TRACE 四个场景的滚动进度（0–1）。

**场景直达**：URL hash 切换，如 `#think`、`#make`、`#play`、`#trace`、`#body`。

## 开发规则（重要）

1. **不要直接大改 `src/index.html`**。实验一律先在 `experiments/<scene>/` 做；
   实验被验证优于正式版后，才把成熟部分移植回正式版。
2. **不要修改 `archive/`**。它只用于对比与回滚参照。
3. 每个实验阶段完成后，先做一轮自我拷问（写入实验目录的 `GRILL.md`），修完前三项再谈合并。
4. 隐私红线：公开层只放明确允许公开的内容与占位数据；私有数据永不自动投影。
5. 文档即交接：`docs/HANDOFF.md` 必须保持最新，接手的人只读它就能继续。

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [docs/PRODUCT.md](docs/PRODUCT.md) | 产品定义、六大场景、隐私模型 |
| [docs/VISUAL-DIRECTION.md](docs/VISUAL-DIRECTION.md) | 视觉方向与设计语言 |
| [docs/INTERACTION-QA.md](docs/INTERACTION-QA.md) | 真实浏览器验收记录（人工测试） |
| [docs/REGRESSION.md](docs/REGRESSION.md) | 架构地图 + 回归清单 |
| [docs/DECISIONS.md](docs/DECISIONS.md) | 关键决策记录（ADR） |
| [docs/HANDOFF.md](docs/HANDOFF.md) | **交接文档（实时维护，接手先读）** |
| [tests/manual/checklist.md](tests/manual/checklist.md) | 人工回归 checklist |

## Git

本地 Git 已初始化（分支 `main`）。archive 与基线以独立 commit 固化，
实验阶段按里程碑提交，方便回滚与对比。
