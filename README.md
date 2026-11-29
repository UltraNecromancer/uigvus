> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# 🚀 Aurora Trading — Fully Automated A-Share Quantitative Trading System

> **Thirteen-step closed loop · Complete mapping of classic frameworks · Backtest-driven · Self-evolving · 95-point code quality**

[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://python.org)
[![Tests](https://img.shields.io/badge/tests-12%20passed-brightgreen)](tests/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Lines](https://img.shields.io/badge/code-2%2C242%20lines-9cf)]()

---

## 📖 Overview

Aurora Trading is a **fully automated, unattended A-share quantitative trading system**. It draws on six major knowledge systems — 9 investment classics, 108 Chan Theory lessons, the four naked-K schools, the 13-volume Stock Market Practice Encyclopedia, and Financial Econometrics (Tsay) — and delivers a complete thirteen-step closed loop, from market health check through to next-day preparation.

**Core philosophy: don't predict — classify exhaustively. Buy at buy points, sell at sell points, hold in between.**

---

## 🏗️ Architecture

```
stock-workflow/
├── core/                     # Core engine
│   ├── engine.py             # Main thirteen-step closed-loop engine
│   └── calendar.py           # A-share trading calendar
├── data/
│   └── sources.py            # Dual data sources: Tencent + Eastmoney (three-level fallback)
├── strategies/               # Strategy layer (7 tactics + 10-dimension scoring)
│   ├── runner.py             # Parallel detection of the 7 tactics
│   ├── scoring.py            # 10-dimension composite scoring
│   ├── chan_theory.py        # Chan Theory v3.0 (with interval nesting)
│   ├── naked_k.py            # Naked K (PinBar/InsideBar/Engulf/Fakey/supply-demand zones)
│   ├── indicator_system.py   # MACD divergence + KDJ + BOLL
│   ├── kline_patterns.py     # Eight K-line patterns + limit-up analysis
│   ├── mtf_resonance.py      # Multi-timeframe resonance (Elder's triple screen) [P1-2b: zero trades → explicitly taken offline]
│   # (elliott_wave.py was removed on 2026-09-28: module had zero references + self-declared NotYetConnected)
│   ├── reflexivity.py        # Soros reflexivity
│   ├── confirmation.py       # Multi-signal confirmation (three lines of defense)
│   ├── regime.py             # Market regime adaptation
│   ├── evolution.py          # Strategy self-evolution (IC tracking + half-life)
│   └── behavior.py           # Behavioral bias diagnosis (Shadow Account)
├── screening/                # Stock screening
│   ├── cascade.py            # Three-level linkage (market → sector → stock)
│   └── canslim.py            # CAN SLIM seven-factor screening
├── risk/                     # Risk control
│   ├── controls.py           # VaR + stress testing + circuit breaker + sector decorrelation
│   ├── position.py           # Kelly formula + GARCH volatility position sizing
│   ├── trailing.py           # Tiered trailing take-profit (+5% break-even / +10% lock profit / +20% let it run)
│   ├── garch_var.py          # GARCH(1,1) + dynamic VaR
│   └── profit_withdraw.py    # Sperandeo profit withdrawal
├── backtest/
│   └── engine.py             # Walk-forward backtest + strategy elimination
├── monitor/
│   ├── simulator.py          # Simulated trading account (with fees and average price)
│   └── watcher.py            # Position monitoring
├── tests/                    # Unit tests (all 12 green)
├── deploy/
│   └── setup_tasks.bat       # One-click Windows scheduled-task deployment
├── .github/workflows/        # CI/CD
├── daily_run.py              # Daily run entry point
├── config.example.yaml       # Config template
└── pyproject.toml
```

---

## 🔄 The Thirteen-Step Closed Loop

```
Step 0    Market health check → 6 dimensions (index + breadth + sector + volatility + NHNL + limit-up) × reflexivity
Step 0.1  Walk-Forward        → Backtest engine learns real win rates
Step 0.5  Three-level linkage → Market → sector → stock (Murphy framework)
Step 1    CAN SLIM            → O'Neil seven-factor screening
Step 2    7-tactic analysis   → First board / pullback / volatility point / test-drive line / naked K / 123 rule / MA breakout
Step 3    Composite scoring   → 10 dimensions (MACD divergence + KDJ + BOLL + K-line patterns + GARCH)
Step 4    Position plan       → Kelly formula + confidence + GARCH volatility
Step 5    Risk review         → VaR + stress testing + circuit breaker + sector decorrelation
Step 6    Simulated trading   → With fees and average price + profit withdrawal + behavior logging
Step 7    Real-time monitoring → Stop-loss + trailing take-profit + divergence detection
Step 8    Strategy evaluation → Independent win rate / weight / elimination across 7 strategies
Step 9    Behavioral review    → Disposition effect / chasing rallies and dumping sell-offs diagnosis
Step 9.5  Next-day preparation → A/B/C watchlists
```

---

## 🎯 Full Coverage of Six Knowledge Systems

| System | Source | Coverage |
|------|------|:---:|
| 9 investment classics | Graham / Soros / Sperandeo / O'Neil / Peters / Elliott | 92% |
| Chan Theory, 108 lessons | Chan Zhongshuo | 92% (with interval nesting) |
| Four naked-K schools | Al Brooks / Nial Fuller / Wyckoff / ICT | 85% |
| Stock Market Practice Encyclopedia, 13 volumes | Li Hang | 80% |
| Financial Econometrics | Tsay (ARMA/GARCH/VaR) | 65% |
| A-share live trading, T+1 | Elder triple screen / Murphy multi-framework | 75% |

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/yiduchenzh/stock-workflow.git
cd stock-workflow

# 2. Install dependencies
uv venv && uv pip install pandas numpy pyyaml requests pytest

# 3. Configure
cp config.example.yaml config.yaml
# Edit config.yaml: fill in your ServerChan token (optional)

# 4. Run
python daily_run.py              # Full pipeline
python -m pytest tests/ -q       # Unit tests
```

### Unattended deployment (Windows)

```bash
# Run as administrator
```
deploy\setup_tasks.bat    # 注册工作日定时任务
```

---

## 📊 运行示例

```
2026-06-22 19:50 [INFO] [Step0] range (46/100) | 反身性阶段①/⑦
2026-06-22 19:50 [INFO]   市场体检(6维度) OK
2026-06-22 19:50 [INFO]   Walk-Forward: 5 stocks
2026-06-22 19:50 [INFO]   CAN SLIM选股 OK
2026-06-22 19:50 [INFO]   7战法(多信号确认+量价验证) OK
2026-06-22 19:50 [INFO]   综合评分(动态Kelly+regime) OK
2026-06-22 19:50 [INFO]   仓位计划(真实Kelly+自适应) OK
2026-06-22 19:50 [INFO]   风控(VaR+压力测试) OK
2026-06-22 19:50 [INFO]   模拟交易(含移动止盈) OK
2026-06-22 19:50 [INFO] [Step8]
=== 策略统计 ===
  ✅ first_board     trades=  0 win=0% pf=0.0 w=1.0
  ✅ pullback        trades=  0 win=0% pf=0.0 w=1.0
  ...
2026-06-22 19:50 [INFO]   复盘(行为偏误) OK
2026-06-22 19:50 [INFO] Done — 45.8s
```

---

## 🛠️ 技术栈

- **语言**: Python 3.12
- **数据处理**: NumPy, Pandas
- **数据源**: 腾讯财经(主力) + 东财(辅助) — 三级降级
- **配置**: YAML
- **测试**: pytest (12项全绿)
- **CI/CD**: GitHub Actions
- **推送**: Server酱 Turbo (可选)

---

## 📈 十轮审计评分演进

```
50 → 62 → 72 → 84 → 90 → 68 → 72 → 88 → 92 → 95
 ↑     ↑     ↑     ↑     ↑     ↑     ↑     ↑     ↑     ↑
MVP  v2.0  v3.0  修复  P0修复 重写  重塑  缠论  指标  终版
```

---

## 👤 作者

| 平台 | 账号/地址 |
|------|---------|
| GitHub | [yiduchenzh](https://github.com/yiduchenzh) |
| 雪球 | https://xueqiu.com/u/1079180510 |
| 知乎 | https://www.zhihu.com/people/zhi-hu-yong-hu-28453 |
| 知识星球 | https://wx.zsxq.com/footprint/118512581214112?group_id=48885112884848 |

---

## 📜 免责声明

本系统仅供学习研究使用。A股交易有风险，量化策略不保证盈利。使用本系统进行的任何交易操作，风险自负。

---

**"走势终完美。任何级别的任何走势类型，最终都要完成。"** — 缠中说禅


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
