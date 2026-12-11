[← All projects](../../README.md)

# IMC Prosperity 4

**Team trading competition** · Python · backtesting · market-data analysis

IMC Prosperity 4 is a team competition where students write trading algorithms for simulated markets. I worked on Python strategy iterations and used backtests and round logs to understand how the strategies behaved after orders turned into fills and positions.

![Four stages of the trading workflow from round data through strategy rules, a simulated replay and review of fills, inventory and profit and loss.](overview.svg)

*Workflow schematic. Competition orders and logs are private.*

## Research workflow

A strategy started as a hypothesis about how a product traded. I used round data to inspect price behavior and order-book features, then compared variants on the same historical rounds. The project also explored mean reversion and implied-volatility patterns in simulated products.

## What I looked for

A profit figure alone could hide concentrated risk. I looked at when the strategy traded, how inventory accumulated, and where a new version differed from the baseline. Looking at the fills alongside the aggregate result helped narrow down whether a change in behavior came from the signal, execution, or position management.

## Competition result

Our team placed in the **top 112 in Phase 1**. That is a phase-specific team result. The simulation workflow above describes my contribution at a high level.

[Official competition information](https://prosperity.imc.com/)

[← All projects](../../README.md)
