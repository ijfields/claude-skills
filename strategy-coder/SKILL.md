---
name: strategy-coder
description: Extract trading strategies from a transcript and generate a Jeremiah 1.5-compatible JSON spec for Lumibot code generation. Use when user says "extract strategy from this", "create trading strategy from video", "make this into a Lumibot strategy", "code this strategy", or wants to turn transcript content into an automated trading strategy.
allowed-tools: Read,Write
---

# Strategy Coder

Analyzes a trading strategy transcript and generates a Jeremiah 1.5-compatible strategy spec JSON that feeds directly into the CodeJeramiah pipeline for Lumibot code generation.

## When to Use This Skill

Activate when the user:
- Says `/strategy-coder`
- Says "extract strategy from this"
- Says "create trading strategy from video" or "code this strategy"
- Says "make this into a Lumibot strategy"
- Wants to turn transcript content into an automated trading strategy spec

## Input

- A `.txt` or `.vtt` transcript file path
- If the user provides a YouTube URL instead of a file, suggest: "Run `/youtube-transcript` first to download the transcript, then come back with the file."

## Output

Two files per strategy found:
1. **`Strategy Spec - {Strategy Name}.json`** — Jeremiah 1.5-compatible JSON spec
2. **`Strategy Brief - {Strategy Name}.md`** — Human-readable implementation brief

If multiple strategies are found in one transcript, create separate file pairs for each.

## Workflow

1. **Read the transcript file** (TXT or VTT)
2. **Identify ALL trading strategies** mentioned — even briefly discussed ones
3. **Extract precise details** for each strategy (indicators, parameters, entry/exit rules)
4. **Generate JSON spec** matching the exact Jeremiah 1.5 schema
5. **Generate strategy brief** (human-readable companion)
6. **Save both files** for each strategy
7. **Report completion** with summary of strategies found and confidence levels

## JSON Output Format

This schema MUST match `C:\Users\ijfie\CodeJeramiah_1.5\CodeJeramiah_1.5\core\prompts\strategy_extraction_prompt.py` exactly.

Save as: `Strategy Spec - {Strategy Name}.json`

```json
{
  "strategies": [
    {
      "name": "Descriptive strategy name (e.g., '5-Minute Opening Range Breakout on SPY')",
      "description": "Detailed description of the strategy's core concept and approach",
      "strategy_type": "trend_following|mean_reversion|breakout|momentum|options|scalping|arbitrage|other",
      "trading_style": "scalp|day_trade|swing|position|long_term",
      "instruments": ["SPY"],
      "asset_type": "stock|option|future|forex|crypto|index",
      "timeframes": ["5min"],
      "entry_signals": [
        {
          "indicator": "RSI",
          "condition": "crosses above",
          "value": "30",
          "timeframe": "5min",
          "parameters": {"period": 14, "source": "close"}
        }
      ],
      "exit_rules": [
        {
          "exit_type": "take_profit|stop_loss|trailing_stop|time_based|indicator_signal",
          "condition": "price reaches",
          "value": "2%",
          "parameters": {}
        }
      ],
      "risk_management": {
        "position_size": "1% of account per trade",
        "max_risk_per_trade": "0.5%",
        "max_daily_loss": "2%",
        "risk_reward_ratio": "2:1",
        "additional_rules": ["No more than 3 positions simultaneously"]
      },
      "filters": {
        "market_conditions": ["Trending market", "ATR above 1.0"],
        "time_filters": ["First 30 minutes after open"],
        "volume_filters": ["Volume > 1M shares"],
        "other_filters": []
      },
      "metadata": {
        "confidence_level": 0.85,
        "missing_elements": ["Specific position sizing calculation"],
        "assumptions": ["Assumed standard market hours"],
        "source_quotes": ["The key is to wait for price to break above..."]
      }
    }
  ],
  "summary": {
    "total_strategies_found": 1,
    "transcript_quality": "high|medium|low",
    "extraction_notes": "Clear strategy with most components defined"
  }
}
```

## Strategy Brief Format

Save as: `Strategy Brief - {Strategy Name}.md`

```markdown
# Strategy Brief: {Name}

## Overview
- **Type:** {strategy_type} | **Style:** {trading_style}
- **Assets:** {instruments} ({asset_type})
- **Timeframes:** {timeframes}
- **Confidence:** {confidence_level}/1.0

## Entry Logic (Plain English)
1. When {indicator} {condition} {value}...
2. AND {indicator} {condition} {value}...

## Exit Logic
- **Take Profit:** {condition and value}
- **Stop Loss:** {condition and value}
- **Trailing Stop:** {if applicable}
- **Time-Based:** {if applicable}

## Risk Management
- **Position Size:** {position_size}
- **Max Risk Per Trade:** {max_risk_per_trade}
- **Max Daily Loss:** {max_daily_loss}
- **Risk/Reward:** {risk_reward_ratio}
- **Additional Rules:** {additional_rules}

## Filters
- **Market Conditions:** {market_conditions}
- **Time Filters:** {time_filters}
- **Volume Filters:** {volume_filters}

## Missing Elements / Assumptions
- {list from metadata.missing_elements}
- {list from metadata.assumptions}

## Source Quotes
> "{quote 1 from transcript}"
> "{quote 2 from transcript}"

## Lumibot Implementation Notes
- Use `self.get_historical_prices(asset, {length}, "{timeframe}")` for data
- Access OHLCV data via the `.df` property on the returned Bars object
- Key indicators needed: {list of indicators to implement}
- Suggested `sleeptime`: "{value based on timeframe}"
- **NEVER** use `self.get_data()` or `self.register_data()` — these are not valid Lumibot methods

## Next Steps
1. Feed `Strategy Spec - {Name}.json` into Jeremiah 1.5 pipeline:
   - Path: `C:\Users\ijfie\CodeJeramiah_1.5\CodeJeramiah_1.5`
   - The pipeline has Jinja2 templates, quality validation, and debug agents
2. Or paste the JSON spec into the CodeJeramiah web interface
3. Review `missing_elements` — fill in gaps before code generation for best results
```

## Extraction Rules

### Be Precise with Parameters
- Use **specific numbers**, not vague descriptions
- "RSI period 14, crosses above 30" not "RSI shows oversold"
- "ATR multiplier 2.5" not "use ATR for stops"
- If the speaker gives exact values, use them. If vague, flag in `missing_elements`

### Confidence Scoring (Follows Jeremiah Rules)
- **0.9 - 1.0:** All major components clearly defined (entry, exit, risk, instruments, timeframes)
- **0.7 - 0.89:** Most components present, some details missing
- **0.5 - 0.69:** Core concept clear, but many details missing
- **Below 0.5:** Incomplete or vague strategy description

### Source Quotes
- Include **direct transcript quotes** that support each signal/rule
- These help the Jeremiah pipeline validate extraction accuracy
- Aim for 2-5 key quotes per strategy

### Handling Multiple Strategies
- Extract ALL strategies mentioned, even if briefly discussed
- Each gets its own confidence score
- Brief mentions get low confidence + populated `missing_elements`
- Save separate file pairs for each strategy

### Lumibot-Specific Requirements
- Data access: `self.get_historical_prices(asset, length, timeframe)` — returns Bars object
- OHLCV access: `.df` property on Bars object gives a pandas DataFrame
- **NEVER** reference `self.get_data()`, `self.register_data()`, or `self.data` — these are not valid Lumibot methods
- Sleeptime suggestions based on timeframe:
  - 1min → `"1M"` (1 minute)
  - 5min → `"5M"` (5 minutes)
  - 15min → `"15M"` (15 minutes)
  - 1hour → `"1H"` (1 hour)
  - 1day → `"1D"` (1 day)

### No Hallucination
- Only extract information **explicitly stated or clearly implied** in the transcript
- If a component is not mentioned, put it in `missing_elements` — don't invent values
- Use `assumptions` to document any inferences you made

### JSON Validity
- Output must be **valid, parseable JSON** — no trailing commas, no comments
- All enum values must match exactly: `trend_following`, `mean_reversion`, `breakout`, `momentum`, `options`, `scalping`, `arbitrage`, `other`
- Trading style enums: `scalp`, `day_trade`, `swing`, `position`, `long_term`
- Exit type enums: `take_profit`, `stop_loss`, `trailing_stop`, `time_based`, `indicator_signal`
- Asset type enums: `stock`, `option`, `future`, `forex`, `crypto`, `index`
- Transcript quality enums: `high`, `medium`, `low`
