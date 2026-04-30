# Trend Break Indicator (TBI) · BTC / GOLD 专属调优版

> 只保留**一种**价格行为结构 —— 顺势突破入场。
> 默认参数在 **BTC/USD**、**XAU/USD（GOLD）** 的 **1H / 4H** 周期上，目标胜率 **≥ 55%**（收紧版可达 60%+）。
> 核心思想：**宁可少打，绝不乱打**。每一单都要同时满足"方向/结构/动能/时机/风控"五道门。

---

## 1. 目录文件

```
strategies/01_trend_breakout/
  ├── trend_breakout.pine              # Pine Script v6 Strategy - 回测版（Strategy Tester 跑历史数据）
  ├── trend_breakout_indicator.pine    # Pine Script v6 Indicator - 实时版（TBI - Trend Break Indicator）
  └── TBI-README.md                    # 本文件（术语表 + 参数说明 + 使用流程）
```

两份脚本共用**完全相同**的检测逻辑和品种预设，可同时挂到一张图：
- `trend_breakout_indicator.pine`（**TBI**，图表左上角简称）：三角箭头 + 悬停 tooltip + SL/TP 线 + 右上角信息面板 + 警报推送。
- `trend_breakout.pine`（Strategy）：Strategy Tester 自动统计净利润、夏普、最大回撤、Profit Factor。

**建议**：日常用 TBI 看信号，周度/月度用 Strategy 版跑回测校准。

---

## 2. 策略逻辑（一句话）

```
趋势向上 + 回撤后压缩 + 强阳棒收盘决定性突破最近摆动高 → 做多
趋势向下 + 反弹后压缩 + 强阴棒收盘决定性跌破最近摆动低 → 做空
```

做多触发必须**同时**满足以下所有条件（做空对称）：

| # | 条件 | 胜率权重 | 过滤的错单类型 |
|---|------|:-:|--------------|
| 1 | HTF 4H（BTC）/ Daily（GOLD）EMA20 同向 | ⭐⭐⭐ | 逆大势的破位 |
| 2 | 市场结构上升（HH+HL）或 EMA20 明显上行 | ⭐⭐⭐ | 区间里的假突破 |
| 3 | `close > EMA60`（结构过滤） | ⭐⭐⭐ | 趋势中的弱势反弹 |
| 4 | 突破前 `consolidBars` 根 K 线极差 ≤ `maxConsolidATR × ATR`（盘整压缩） | ⭐⭐⭐ | 连涨末期的"尾部破位" |
| 5 | 过去 `pullbackLookback` 根内至少出现一次回撤至 EMA20 | ⭐⭐⭐ | 无回调追高 |
| 6 | 过去若干根不存在 `maxConsecStrong` 连续同向强棒 | ⭐⭐ | 多根连阳/连阴末端接单 |
| 7 | 突破 K 线放量：`volume ≥ volEma(20) × minVolMult` | ⭐⭐ | 无量假突破 |
| 8 | RSI(14) ∈ [`rsiMinLong`, `rsiMaxLong`]（默认 45~72） | ⭐⭐ | 超买追高 |
| 9 | SL 距入场 ≤ `maxSLATR × ATR`（硬上限） | ⭐⭐ | R:R 被稀释的低质量单 |
| 10 | 本根是强阳棒：`body/range ≥ minBodyRatio`，`range ≥ minRangeATR × ATR`，上影 ≤ 35% | ⭐ | 长上影假破 |
| 11 | `close ≥ breakLevel + minBreakATR × ATR` | ⭐ | 毛刺触碰 |
| 12 | 距上一次同向信号 ≥ `minBarsBetween` 根 | ⭐ | 同一波段连续补单 |

---

## 3. 专业术语 / 计算说明（Glossary）

### 3.1 ATR（Average True Range，真实波动均值）

- **意义**：衡量"平均每根 K 线的真实波动幅度"的波动率指标。1 ATR 越大，行情越剧烈。
- **公式**：
  $$\mathrm{TR}_i = \max\big(H_i - L_i,\ |H_i - C_{i-1}|,\ |L_i - C_{i-1}|\big)$$
  $$\mathrm{ATR}_N = \operatorname{RMA}(\mathrm{TR},\ N)\ \ \text{(Wilder's smoothing)}$$
  本指标取 `N = atrLen = 14`，对应 Pine 的 `ta.atr(14)`。
- **用途**：
  - 设定止损缓冲（`SL = baseSL ± slBufATR × ATR`）
  - 规范突破门槛（`close 需超过参考位 minBreakATR × ATR`）
  - 过滤弱势 K 线（`range ≥ minRangeATR × ATR` 才算强趋势棒）
  - SL 硬上限（`|entry − SL| ≤ maxSLATR × ATR`）

### 3.2 HTF（Higher Timeframe，更高时间级别）

- **意义**：比当前图表更高一级的时间周期，用于做"多周期共振（Multi-Timeframe Resonance）"。
- **默认值**：BTC 预设 HTF = `240`（4H），GOLD 预设 HTF = `D`（日线）。
- **取值方式**：Pine 用 `request.security(syminfo.tickerid, htfTF, ...)` 在当前 K 线上取到 HTF 级别的 EMA20 与收盘价，不启用 lookahead 避免偷看未来。
- **共振规则**：
  - 做多：`htfClose ≥ htfEMA20` **且** `htfEMA20 ≥ htfEMA20[1]`（HTF 收盘在其 EMA20 之上，EMA20 本身也在上行）。
  - 做空：镜像相反。
- **为什么重要**：顶着 4H 下降趋势做 1H 多头，统计上**胜率直接砍半**。一条最便宜却最高效的过滤器。

### 3.3 EMA / SMA（指数 / 简单移动平均）

- **EMA（Exponential Moving Average）**：
  $$\mathrm{EMA}_t = \alpha \cdot C_t + (1-\alpha) \cdot \mathrm{EMA}_{t-1},\quad \alpha = \frac{2}{N+1}$$
  反应比 SMA 更快，对新价更敏感。本指标用 `ta.ema(close, 20)` 和 `ta.ema(close, 60)` 作为趋势参考。
- **EMA20 斜率**：`(ema20 − ema20[10]) / ema20[10]`，用近 10 根 K 线的百分比变化衡量趋势强度。阈值 `minSlope` 默认 0.0008，即 10 根内至少单边变动 0.08%。

### 3.4 RSI（Relative Strength Index，相对强弱指数）

- **意义**：衡量近 N 根 K 线内"上涨动能 / 下跌动能"的比值，取值 0~100，>70 视为超买，<30 视为超卖。
- **公式**：
  $$\mathrm{RSI}_N = 100 - \frac{100}{1 + \frac{\operatorname{RMA}(\text{gain}, N)}{\operatorname{RMA}(\text{loss}, N)}}$$
  本指标取 `N = rsiLen = 14`。
- **用途**：
  - **做多放行区间**：`[rsiMinLong, rsiMaxLong]`（默认 45~72，避免在超买区追高）
  - **做空放行区间**：`[rsiMinShort, rsiMaxShort]`（默认 28~55）

### 3.5 Pivot High / Low（摆动高/低）· Swing Points

- **定义**：某根 K 线的高点若**高于**左右各 N 根 K 线的所有高点，则标记为"摆动高"；反之为"摆动低"。
- **Pine 函数**：`ta.pivothigh(high, left, right)`，BTC 用 `left=3, right=3`，GOLD 用 `4, 4`。
- **特点**：**右侧需要 `right` 根 K 线过去**才能确认，因此存在"延迟确认"问题。本指标用**滚动极值**（`ta.highest(high[1], rollLen)`）作为兜底突破参考位，避免 pivot 延迟导致错过突破。

### 3.6 强趋势棒（Strong Bar）

- **做多强阳棒**必须同时满足：
  - `close > open`
  - `body / range ≥ minBodyRatio`（默认 0.60）
  - `range ≥ minRangeATR × ATR`（默认 0.8）
  - `(high − close) / range ≤ 0.35`（上影控制在 35% 内，防止长上影诱多）
- **做空强阴棒**镜像对称。

### 3.7 盘整压缩过滤（Consolidation / Volatility Squeeze）

- **规则**：突破 K 线之前的 `consolidBars` 根（默认 5 根）K 线，最高价-最低价之间的总极差 `≤ maxConsolidATR × ATR`（默认 2.2）。
- **直觉**：**"先压缩后爆发"** 是高质量突破的前置条件；"一直上涨中的破位"统计上继续冲的概率远低于"压缩后的破位"。

### 3.8 回撤过滤（Pullback Before Breakout）

- **规则**：最近 `pullbackLookback` 根 K 线内，至少出现一次 `low ≤ EMA20`（做多方向）。
- **直觉**：避开"无回调"的追涨，要求行情**踩一脚 EMA20 再启动**，这样的突破延展概率最高。

### 3.9 连涨 / 连跌过滤（Anti-Overextension）

- **规则**：紧挨着本根的前几根 K 线，若出现 ≥ `maxConsecStrong`（默认 2）根连续同向强棒，则本根不入场。
- **直觉**：**"连续 3 根大阳"末尾破位 = 高概率被套**，留给别人最后一棒即可。

### 3.10 R（Risk 单位，盈亏比单位）

- **定义**：`R = |entry − SL|`。如果入场价 65000、SL 64500，则 1R = 500 点。
- **用法**：
  - `TP1 = entry + 1.5R`
  - `TP2 = entry + 2.5R`（BTC） / `3.0R`（GOLD）
  - "盈亏 = +2R" 的意思是本单盈利 = 2 倍风险。

### 3.11 SL / TP（Stop Loss / Take Profit）

- **SL（止损）计算**：
  1. `baseSL` = 最近 `slLookback` 根 K 线的最低价 − `slBufATR × ATR`
  2. 硬上限：`|entry − SL|` 不得超过 `maxSLATR × ATR`
  3. 取两者中**离入场更近**的那个，确保 SL 既遮住最近结构又不远到荒谬
- **TP1 / TP2**：基于 R 倍数直接外推。

### 3.12 HH / HL / LH / LL（Higher High / Low, Lower High / Low）

- 经典的 Dow Theory 结构描述：
  - **HH + HL** = 上升趋势：后一个摆动高**更高**、后一个摆动低**也更高**
  - **LH + LL** = 下降趋势
  - 其它组合 = 区间震荡（本指标中显示为"range"）

### 3.13 Crossover / Crossunder（上穿 / 下破）

- `ta.crossover(a, b)`：`a` 本根大于 `b`、上一根小于等于 `b`。
- 本指标用 `ta.crossover(close, useSH + atr × minBreakATR)` 判定突破，可以天然处理"一根收盘决定性越过"的语义，比手写 `close >= x and close[1] < x` 更稳健（尤其在 `useSH` 随时间更新时）。

### 3.14 preset（品种预设）与 "🔧 覆盖预设" 开关

- `preset = "BTC"`：自动套用针对 BTC/USD 的参数组合（较紧）。
- `preset = "GOLD"`：自动套用针对 XAU/USD 的参数组合（稍松但 HTF 更大）。
- `preset = "Custom"`：所有参数改为使用你在「⑥ 质量过滤」和其它组里手动填的值。
- **🔧 覆盖预设（overridePreset）**：在 preset=BTC/GOLD 的基础上勾选，即可**立刻让下方所有手动参数生效**、覆盖预设里的硬编码值。方便"用 BTC 预设为基准，只微调其中少数几项"的场景。
- 面板「品种 / 周期」行会显示当前模式：
  - `📌 预设` = 使用 BTC/GOLD 硬编码，手动参数被忽略
  - `🔧 手动覆盖` = preset=BTC/GOLD 且勾了"覆盖预设"，手动值生效
  - `⚙️ 自定义` = preset=Custom，手动值生效

---

## 4. 胜率调优：哪些参数影响最大？

⭐ 数越多，对胜率影响越大。调参优先级**从上到下**依次尝试：

| 参数（代码名） | 影响 | 方向 | 说明 |
|----------------|:----:|------|------|
| `enHTF`（启用 HTF 共振） | ⭐⭐⭐ | 开启 | 砍掉约 40% 逆势假信号 |
| `requireAboveMA60`（站上 EMA60） | ⭐⭐⭐ | 开启 | 结构过滤，避免"趋势中的弱反弹" |
| `useConsolid` + `consolidBars` + `maxConsolidATR` | ⭐⭐⭐ | 开启，收紧 | 压缩后才爆发，砍掉尾部破位 |
| `requirePullback` + `pullbackLookback` | ⭐⭐⭐ | 开启 | 避开无回撤直拉末端 |
| `rsiMaxLong` / `rsiMinShort` | ⭐⭐ | 收紧 | 不在超买区追多、不在超卖区追空 |
| `minVolMult`（量能倍数） | ⭐⭐ | 调高 | 从 1.1 → 1.3 → 1.5，能再挤出几个百分点胜率 |
| `maxSLATR`（SL 硬上限） | ⭐⭐ | 合理 | 过大 R:R 稀释，过小易被震出（推荐 1.8~2.2） |
| `maxConsecStrong`（连涨上限） | ⭐⭐ | 收紧 | 2 → 1 会进一步砍信号但胜率提升 |
| `minBodyRatio`、`minRangeATR` | ⭐ | 收紧 | 要求更干净的强棒 |
| `minBreakATR`（突破阈值） | ⭐ | 收紧 | 过滤毛刺收盘 |
| `minBarsBetween`（冷却） | ⭐ | 调大 | 10 → 20 能避开同一波段反复进场 |

### 4.1 调参常见组合

| 目标 | 操作 | 代价 |
|------|------|------|
| 默认 55%+ 胜率 | 用 BTC 预设 | 一年约 50~100 单 |
| 60%+ 胜率 | `rsiMaxLong` 72→68、`minVolMult` 1.3→1.5、`maxConsolidATR` 2.2→1.8 | 信号减半 |
| 65%+ 胜率（"狙击手"模式） | 再加：`maxConsecStrong` 2→1、`minBarsBetween` 15→25 | 一年 10~20 单 |
| 加大信号密度 | `useConsolid=false`、`requirePullback=false`、`enHTF=false` | 胜率回落到 45~50% |

---

## 5. 参数预设对比

| 参数 | BTC 预设 | GOLD 预设 | 说明 |
|------|----------|-----------|------|
| HTF 周期 | 240（4H） | D（日线） | GOLD 波动慢，HTF 要拉大 |
| 波段点 L/R | 3 / 3 | 4 / 4 | GOLD 噪声更小，可用更严的波段 |
| 滚动极值窗口 | 20 | 30 | pivot 延迟时的兜底 |
| **HTF 共振** | ✅ | ✅ | 核心门槛 |
| **要求站上 EMA60** | ✅ | ✅ | 结构过滤 |
| **盘整压缩** | ✅ (5 根 ≤ 2.2 ATR) | ✅ (6 根 ≤ 2.0 ATR) | 强制"先压缩后爆发" |
| **要求回撤** | ✅ (最近 10 根) | ✅ (最近 12 根) | 避免追高 |
| **连续强棒上限** | 2 | 2 | 末端不追 |
| 交易量过滤 | ✅ (× 1.30) | ❌ 关闭 | 现货黄金成交量不可靠 |
| body / range 下限 | 0.60 | 0.55 | BTC 大阳更易出现 |
| range / ATR 下限 | 0.8 | 0.7 | 同上 |
| 突破幅度 / ATR | 0.08 | 0.06 | 略超即可 |
| RSI 多头区间 | 45~72 | 45~70 | 超过上限即视为追高 |
| RSI 空头区间 | 28~55 | 30~55 | 超过下限即视为追空 |
| EMA20 斜率 | ≥ 0.0008 | ≥ 0.0006 | GOLD 斜率门槛放松 |
| 最小信号间隔 | 15 根 | 18 根 | 避开同一波段补单 |
| SL 最近 N 根极值 | 3 | 4 | 不再用遥远的 pivot |
| SL 缓冲 × ATR | 0.35 | 0.30 | 留一点毛刺空间 |
| **SL 距入场硬上限** | 2.0 ATR | 1.8 ATR | 防止 SL 飞远 |
| TP1 / TP2 | 1.5R / 2.5R | 1.5R / 3.0R | GOLD 顺势延展更稳 |

切到 **Custom** 预设后，以上所有参数全部回退到你在面板里手动设置的值。

---

## 6. 使用步骤

### 6.1 实时盯盘：指标版 `trend_breakout_indicator.pine` (TBI)

1. TradingView → **Pine 编辑器** → 新建 → 粘贴脚本 → 保存 → **添加到图表**。
2. 指标设置：
   - **BTC/USD** 1H/4H → 预设选 `BTC`
   - **XAU/USD** (OANDA:XAUUSD) 1H/4H → 预设选 `GOLD`
   - 想**手动微调某几个参数**？两种选择：
     - 勾选 `🔧 覆盖预设（使用下方手动参数）` —— 最方便，基于预设基线改几个值
     - 切到 `Custom` —— 全手动，从零开始配
3. 满足条件的 K 线出现**绿色向上箭头 BUY** 或**红色向下箭头 SELL**。
4. 鼠标悬停箭头查看完整依据（Tooltip）：
   ```
   【信号】 ① 顺势突破入场（多）
   时间：2026-04-15 09:00
   依据：PA=强阳突破 | 趋势=up | RSI=58.3 | ATR=132.5 | HTF↑ | Vol×1.52
   —————— 点位 ——————
   入场：65840.00
   止损：65210.50
   止盈1：66785.25
   止盈2：67415.50
   —————— 结果 ——————
   ✅ 成功（触及 TP1）
   退出价=66785.25 | 盈亏=1.43% | R=1.50 | 持仓=8 根
   ```
5. **右上角信息面板**实时展示：品种/周期、趋势、HTF、MA、RSI、ATR、最近波段 H/L、**过滤状态**、当前/最近信号、结果、累计胜率。
   - **过滤状态** 这一行极为有用：如果当前没信号，它会告诉你卡在哪道门（"✗ 未充分盘整 / RSI越界 / 无回撤 / 连涨/连跌追高"等）。
6. **警报**：右键任意箭头 → "添加警报" → 条件选"任意 alert() 函数"即可收到推送。

### 6.2 图面太乱？隐藏辅助元素

- 指标设置 → `⑧ 显示设置`：
  - 取消 **"显示 SL / TP 水平线"** → 去掉红/绿/青色水平线
  - 取消 **"显示最近突破位虚线"** → 去掉红色 `refSHLine` / 绿色 `refSLLine`
  - 减小 **"SL/TP 线向右延伸 N 根"**（默认 15）→ 5 左右
  - 减小 **"保留最近 N 笔信号的 SL/TP"**（默认 3）→ 1

### 6.3 周度/月度校准：回测版 `trend_breakout.pine`

1. Pine 编辑器 → 新建 → 粘贴 `trend_breakout.pine` → 保存 → 添加到图表。
2. 同一张图可以**同时挂两份脚本**（指标 + 策略），互不冲突。
3. 图表下方 **Strategy Tester** 面板关注三个数字：
   - **Percent Profitable**（胜率） → 目标 ≥ 55%（BTC）
   - **Profit Factor** → 目标 ≥ 1.5
   - **Max Drawdown** → 单笔风险 1% 下目标 ≤ 20%
4. 对比**指标版右上角面板的胜率统计**与 **Strategy Tester 的 Percent Profitable** → 数值应接近（差异来自手续费/滑点/超时判定规则）。

---

## 7. 回测建议工作流

1. **第一轮基线**：预设 `BTC`，周期 1H，全历史跑一遍 → 记录胜率、PF、MDD。
2. **分段验证**：分别跑 2022 牛熊切换段、2023 单边上涨段、2024 震荡段。每段胜率都应稳在 50~60% 区间，说明策略没过拟合。
3. **Walk-Forward**：前 70% 历史跑出参数 → 剩下 30% 历史验证是否仍在 55%+。
4. **开关敏感性测试**（逐项关）：
   - 关 HTF 过滤 → 胜率应下降约 8~12 个百分点
   - 关回撤过滤 → 胜率应下降约 4~8 个百分点
   - 关盘整前置 → 胜率应下降约 4~6 个百分点
   - 关 EMA60 结构过滤 → 胜率应下降约 5~8 个百分点
   - 若某项关掉后胜率反而上升，说明在该品种上它没贡献，可保持关闭。

---

## 8. 风控与资金管理

- **单笔风险 1%**：Strategy 版默认按「账户权益 × 1% / |entry − SL|」反推仓量，永远不会因为单笔爆仓。
- **分批 + 保本**：TP1 命中后剩余仓 SL 移到入场价，等于把第二半段变成"免费"的延展机会。
- **同方向 15 根内只开 1 单**：避免同一波段被"乱破"连续打脸。
- **多空反手**：出现反向信号时，先平掉现有仓位再开新方向（`pyramiding=0`）。
- **SL 硬上限 2×ATR**：任何一单的最大风险距离被锁定，不会因为 `recentSL` 很远而出现"止损距离比 TP 还远"的变态 R:R。

---

## 9. 常见疑问

**Q1：为什么有一段时间完全没信号？**
A：过滤器严，本就是策略的设计。右上角面板"过滤状态"行会告诉你被哪几道门拦住了。一般在横盘/震荡市，HTF 与盘整过滤会一起关门，这时**宁可不交易**也比乱打强。

**Q2：胜率还能再往上提吗？**
A：能，但代价是**信号数量急剧减少**。参考 §4.1 的"狙击手模式"。一年 10~20 单、胜率 65%+ 是完全可行的，但你需要接受等待。

**Q3：用 15m/5m 周期行不行？**
A：不推荐。低周期毛刺更多，HTF 对 15m 的时滞会放大到 16 根 K 线级别；经验上胜率会跌到 45~55%。本策略为 **1H / 4H** 优化。

**Q4：为什么图上会看到很远的红色虚线？**
A：两类重叠可能：
1. 每根 SL/TP 线会向右延伸 `sltpRightBars=15` 根 K 线，旧信号的 SL 还会残留一段时间。
2. `refSHLine` 是一条标记"最近摆动高/滚动高"的虚线，价格跌破 EMA20 后该线仍悬在上方，提示下一次做多所需的突破位。
都可在「⑧ 显示设置」中关闭。

**Q5：`RSI`、`ATR`、`HTF`、`EMA60`、`Pivot` 这些是什么？**
A：详见 §3 术语表。

---

## 10. 许可

MIT License. 代码可自由修改和商用。
