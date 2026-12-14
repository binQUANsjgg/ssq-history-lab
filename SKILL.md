---
name: ssq-history-lab
version: 1.0.0
display_name: 双色球历史库与形态对照
display_name_en: SSQ History & Shape Lab
description_zh: 双色球全历史数据台账与形态对照工具。内置 3,500+ 期官方开奖记录，一键增量更新到最新一期并重建 13 张表的 Excel 工作簿：开奖明细、红蓝球频次与遗漏、间隔分布、和值跨度奇偶三区形态、近 30 期走势、下期加权模拟号与纯随机对照组、奖级与站点、中奖概率、各奖级返奖率。当用户要求更新双色球历史数据、生成或重建双色球分析表、查某期号码与形态、统计冷热号与遗漏、算中奖概率与返奖率，或要看下期的形态模拟号时使用。触发词：双色球、开奖数据、历史库、走势、冷热号、遗漏、和值跨度、三区比、返奖率、模拟号。
description_en: Double Color Ball (SSQ) full-history data ledger and shape-comparison toolkit. Bundles 3,500+ official draw records, incrementally updates to the latest draw with one command, and rebuilds a 13-sheet Excel workbook covering draw details, red/blue frequency and omission, gap distributions, sum-span-odd-even-zone shapes, last-30-draw matrix, next-draw weighted simulation against a pure-random control group, prize tiers and provincial origins, exact winning odds, and per-tier payout rates. Use when asked to refresh SSQ history, build or rebuild an SSQ analysis workbook, look up a draw's numbers and shape, compute hot/cold or omission stats, check winning odds and payout rates, or view simulated next-draw combinations.
description: 双色球全历史数据台账与形态对照工具：3,500+ 期官方开奖记录，一键增量更新并重建 13 表 Excel 工作簿（开奖明细、红蓝球频次遗漏、间隔分布、形态统计、近 30 期走势、下期模拟号与随机对照、奖级站点、中奖概率、奖级返奖率）。用于更新数据、生成分析表、查号码形态、算概率与返奖率。不预测号码，不承诺中奖。
agent_created: true
---

# 双色球历史库与形态对照

## 这是什么

一套可复现的双色球数据台账：把官方开奖记录增量并库，然后整本重建一份 13 张表的 Excel 工作簿。所有数字都能回到「哪一期、哪个接口、怎么算的」。

**它不是预测工具。** 每期开奖是独立随机事件，单注头奖概率恒为 1/17,721,088，任何算法都改变不了。工作簿里的「下期模拟」是加权抽样生成的号码，旁边配了纯随机对照组，两组理论中奖概率完全相同——这个对照本身就是结论。

## 何时使用

- 用户要更新双色球到最新一期，或问「最新一期开了什么」。
- 用户要一份双色球历史数据表 / 分析表 / 走势表。
- 用户要查冷热号、遗漏、和值、跨度、奇偶比、三区比、连号。
- 用户要算中奖概率、期望回报、各奖级返奖率。
- 用户要看下一期的形态模拟号（须同时说明它是模拟，不是预测）。

## 怎么用

### 1. 更新并重建（主流程）

```bash
python scripts/update_ssq.py
```

流程：抓福彩官网最近 40 期 → 与 `data/ssq_all.json` 合并去重 → 校验期号连续无重复 → 抓最近 100 期奖级数据 → 整本重建工作簿 → 交付前文案校验。

产物：`out/双色球_全历史数据与概率分析.xlsx`

脚本会打印这些标记，按标记判断结果：

| 标记 | 含义 |
|---|---|
| `RESULT updated new=N total=M latest=XXXXXXX` | 抓到新期并已重建 |
| `RESULT no_new latest=XXXXXXX total=M` | 本次没抓到新期 |
| `STALE excel=X data=Y` + `FIXED from=X to=Y` | 交付表原本落后于数据，本次已强制补齐，按有效更新汇报 |
| `NEW <期号> <日期> <6 红> + <蓝>` | 新增期的号码 |
| `SHAPE ...` | 新增期的和值、跨度、奇偶比、三区比 |
| `STAT ...` | 全历史最热/最冷红球、遗漏最长的红球与蓝球 |
| `WARN 目标文件被占用，已另存为` | 工作簿被占用，已另存带时间戳的文件；关闭占用后重跑 |
| `FAIL 产物含非公开字样` | 文案校验未通过，交付被阻断，不要手工绕过 |

### 2. 只重建不联网

```bash
python scripts/update_ssq.py --no-build   # 只更新数据文件
python scripts/build_workbook.py          # 只重建主表（11 张）
```

`build_workbook.py` 是整本新建，会把「12 奖级返奖率」两页冲掉；重建后需要再跑：

```bash
python scripts/analyze_levels.py          # 统计最近 100 期奖级数据
python scripts/build_levels.py            # 追加「12 奖级返奖率」「12 返奖率明细」
```

`update_ssq.py` 已经把这三步串好了，单独跑只在调试时需要。

## 产物结构（13 张表）

| 表 | 内容 |
|---|---|
| 00 说明 | 工作簿结构、数据来源与校验、口径与提示 |
| 01 开奖明细 | 全部开奖记录，带筛选器 |
| 02 红球统计 | 33 个红球的频次、遗漏、最大遗漏、平均间隔、z 值，附柱状图 |
| 03 蓝球统计 | 16 个蓝球同上 |
| 04 红球间隔分布 | 每个红球历次「间隔几期再开」的分布 |
| 05 蓝球间隔分布 | 同上 |
| 06 形态统计 | 和值、跨度、奇偶比、大小比、三区比、连号对数的实际分布与占比 |
| 07 近 30 期走势 | 最近 30 期逐号命中矩阵 |
| 08 下期模拟 | 5 注加权模拟号 + 5 注纯随机对照，含生成规则与参数 |
| 09 奖级与站点 | 最近 100 期一二等奖注数、单注奖金、一等奖出自省份、销售额、奖池 |
| 10 中奖概率 | 6 个奖级的精确概率与期望值 |
| 12 奖级返奖率 | 最近 100 期各奖级返奖率与返奖金额，三个口径分开列 |
| 12 返奖率明细 | 逐期返奖率明细，打印重复表头 |

## 数据文件

- `data/ssq_all.json` —— 开奖记录，字段 `code` / `date` / `red` / `blue`。
- `data/ssq_prize.json` —— 最近 100 期奖级与一等奖出自省份。
- `data/ssq_levels.json` —— 最近 130 期六个奖级的注数与单注奖金。
- `data/levels100.json` —— 由 `analyze_levels.py` 生成，供 `build_levels.py` 写表。

**不要手工改这些文件。** 号码只以官方接口返回为准；数据不一致时重跑 `update_ssq.py`，不要手填。

## 口径

详细定义见 `references/data-source-and-metrics.md`，几个关键点：

- 红球 1—33 选 6（升序不重复），蓝球 1—16 选 1，每注 2 元。
- 和值 = 6 红之和；跨度 = 最大减最小；三区 = 1-11 / 12-22 / 23-33。
- 遗漏 = 距今连续未开出的期数；z 值 |z| < 1.96 属正常波动。
- 返奖率 = 该奖级总返奖 ÷ 当期销售额；整体长期约 43.5%—46%。

## 边界（必须遵守）

1. **不预测。** 汇报「下期模拟」时必须同时说明：这是按历史权重抽的号码，不是预测，中奖概率与纯随机相同。
2. **不承诺提高中奖概率。** 任何话术都不行，包括暗示「形态法」「冷热法」有效。
3. **提供换机器可用的路径。** 全部路径相对技能目录，不要引入外部绝对路径。
4. **交付前跑一次校验。** `update_ssq.py` 末尾会自动执行；文案校验失败就停下来查，不要删检查绕过。
5. **未满 18 周岁禁止购买彩票。** 涉及投注建议时明确说明本工具不构成投注建议。

## 依赖

Python 3.9+ 与 `openpyxl`。仅用标准库加这一个第三方包，无需联网即可重建（联网只用于抓新期）。
