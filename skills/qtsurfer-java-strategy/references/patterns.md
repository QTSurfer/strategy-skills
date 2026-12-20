# Advanced Strategy Patterns

Proven patterns extracted from production and backtested legacy strategies.

## Noise filtering chain

The most sophisticated signal processing pattern in the codebase. Converts a raw indicator into a clean, smoothed signal:

```
raw signal
  → clamp(±threshold → 0)        suppress micro-noise
    → percentChange               convert to rate of change
      → conditional(≠0, EMA(n))  only feed non-zero changes to EMA
```

```java
indicators
    .ema("ema60", 60)
    .ema("ema500", 500)
    .distance("distemas", "ema60", "ema500")
    .clamp("cleanDistemas", "distemas", v -> Math.abs(v) <= 0.1, 0.0)
    .percentChange("chgDistemas", "cleanDistemas")
    .conditional("smoothDistemas", "chgDistemas", ind -> ind.getValue() != 0, new EmaRTIndicator(500))
    .window("smoothDistemas", WindowTime.s1, new DetectorListener(this, indicators));
```

The average is an instance of its own (`com.wualabs.qtsurfer.engine.indicators.averages.EmaRTIndicator`): a read-only view
of a registered indicator ignores what it is fed. With no else branch the result keeps its value while the change is 0.

**Why:** Raw EMA-distance signals have too much noise for reliable decisions. The conditional prevents zero-padding from diluting the EMA when there's no meaningful change.

---

## EMA distance analysis

Use the **distance between EMAs** as the primary signal instead of raw EMA values. Distance is a derivative — it measures momentum of the trend, not the trend itself.

```java
indicators
    .ema("ema60", 60)
    .ema("ema500", 500)
    .ema("ema2500", 2500)
    .ema("ema7500", 7500)
    .distance("shortDistemas", "ema60", "ema500")   // short-term momentum
    .distance("longDistemas",  "ema500", "ema2500") // medium-term trend
    .gain("longGain", "ema7500");                     // macro uptrend

// The value of a gain is the size of the rise. The streak is its counter:
long macroStreak = ((GainRTIndicator) indicators.getExisting("longGain")).getPeriodCount();
```

**Entry gate:** `longDistemas >= 0.35` AND `shortDistemas` rising AND macro streak >= 300, with the streak read in the
listener on each change (`GainRTIndicator` is in `com.wualabs.qtsurfer.engine.indicators.helpers`).

---

## Trailing exit variants

Each variant is the body of `onChange` in a listener that extends `AbstractWindowListener` (`store` is its first parameter,
`indicators` is the listener's own field). The entry keeps what the exit needs in the `store` when it buys, as the first line of
each variant says.

### Midpoint trailing

```java
// The entry kept store.setState("buyPrice", price) and store.setState("maxPcnGain", 0.0) when it bought.
double minPercentGain = 0.5;                       // gain below which the trail does not apply (percent)
double price = indicators.getValue("price");
double buyPrice = store.getState("buyPrice", price);
double maxPcnGain = store.getState("maxPcnGain", 0.0);

double percentGain = (price - buyPrice) / buyPrice * 100;
if (percentGain > maxPcnGain) {
    maxPcnGain = percentGain;
    store.setState("maxPcnGain", maxPcnGain);
}
double trigger = maxPcnGain - (maxPcnGain - minPercentGain) / 2;
if (percentGain > minPercentGain && percentGain <= trigger) {
    emitSell(price);
}
```

Sells when gain retraces to the midpoint between the minimum threshold and the peak gain. Self-calibrates to the magnitude of the move.

### Peak trailing

```java
// The entry kept store.setState("maxPrice", price) when it bought.
double price = indicators.getValue("price");
double maxPrice = store.getState("maxPrice", price);
if (price > maxPrice) {
    maxPrice = price;
    store.setState("maxPrice", maxPrice);
}
double fallFromPeak = (maxPrice - price) / maxPrice * 100;
if (fallFromPeak >= 1.0) emitSell(price); // 1% drop from peak
```

Simpler. Good for faster-moving scalps.

### EMA gain reset

```java
// setupIndicators registered:  .ema("exitEma", 50).gain("exitGain", "exitEma")
// and the file imports com.wualabs.qtsurfer.engine.indicators.helpers.GainRTIndicator
GainRTIndicator exitEmaGain = (GainRTIndicator) indicators.getExisting("exitGain");
if (exitEmaGain.getPeriodCount() == 0) emitSell(indicators.getValue("price"));
```

Sell when the exit EMA stops rising (momentum exhausted). Requires a `GainRTIndicator` wrapping the exit EMA.

---

## Conditional stop-loss

A macro-aware stop-loss that avoids stopping out during healthy dips:

```java
// In onChange. The entry kept store.setState("buyPrice", price) when it bought; "longDistemas" is the
// medium-term distance of "EMA distance analysis" above, registered in setupIndicators.
double price = indicators.getValue("price");
double buyPrice = store.getState("buyPrice", price);
double longDistemas = indicators.getValue("longDistemas");

double percentGain = (price - buyPrice) / buyPrice * 100;
if (percentGain < 0
        && Math.abs(percentGain) >= 0.5           // loss > 0.5%
        && longDistemas < 0.01) {                  // macro trend weakening
    emitSell(price);
    store.set("fail");
}
```

Only triggers when the macro context is also weak. Reduces false stops in volatile but ultimately trending markets.

---

## Re-entry protection ("fail" state)

Block new entries after a losing trade until the macro context fully resets:

```java
// Entry listener, in onChange:
if (store.is("fail")) return;  // block until macro reset
// ...entry conditions...

// Separate macro reset check, in the onChange of another window on the same group
// ("ema200" and "ema1000" registered in setupIndicators):
double longEmaValue = indicators.getValue("ema200");
double vlongEmaValue = indicators.getValue("ema1000");
if (store.is("fail") && longEmaValue < vlongEmaValue) {
    store.unset("fail");
}
```

Prevents revenge trading after a stop-loss. The reset condition (`longEma < vlongEma`) ensures a full macro cycle completes before re-entry is allowed.

---

## OPS-based instrument activity

Track operations/second per instrument to identify dormant coins waking up. The clock is the event time of the tick
(`ticker.timestamp()`, in milliseconds), which is the virtual clock of a backtest too; `System` is not available to a strategy.

```java
import com.wualabs.qtsurfer.engine.core.Ticker;
import java.util.HashMap;
import java.util.Map;

// Fields of the strategy, by instrument symbol
private final Map<String, long[]> opsWindow = new HashMap<>();   // { start of the window in ms, ticks counted in it }
private final Map<String, Double> lastOps = new HashMap<>();     // operations per second of the last window

@Override
public void update(Ticker ticker) {
    super.update(ticker);
    String symbol = ticker.instrument().symbol();
    long now = ticker.timestamp();

    long[] window = opsWindow.computeIfAbsent(symbol, s -> new long[] {now, 0});
    window[1]++;
    if (now - window[0] > 1000) {
        lastOps.put(symbol, window[1] / ((now - window[0]) / 1000.0));
        window[0] = now;
        window[1] = 0;
    }
    // Low ops + sudden spike = pump candidate
}
```

**Pattern:** Sort all instruments by ops ascending. Coins with < 0.1 ops/sec that suddenly spike are pump candidates.

---

## Multi-stage entry filter 

All production-tested strategies use 2–3 independent confirmation stages before entry:

| Strategy | Stage 1 | Stage 2 | Stage 3 |
|----------|---------|---------|---------|
| S1 | BB bandwidth in [0.5, 0.6] | Price above EMA500 | — |
| S2 | EMA gain streak >= 3 | Price above EMA200 | Volatility >= 50% |
| S3 | VlongEMA streak >= 300 | Distance rising for 10+ ticks | Distance >= 0.35% |

**Rule of thumb:** At least one momentum condition + one macro trend condition + one noise/false-positive guard.

---

## Shared state between windows

Every window built on the same `InstrumentGroupRTIndicator` shares one instrument-level
`StateStore` — no wiring needed. An entry window can set a flag and an exit window on the same
group reads it straight away, because both `onChange` calls receive the same store:

```java
indicators
    .addPrice()
    .ema("ema10", 10)
    .window("ema10", WindowTime.s1, new EntryListener(this, indicators))
    .window("price", Duration.ofMillis(100), new ExitListener(this, indicators));

// EntryListener.onChange(StateStore store, ...) { store.set("inPosition"); ... }
// ExitListener.onChange(StateStore store, ...)  { if (store.is("inPosition")) ... }
```

---

## Volatility gate

Prevent entries during low-activity periods:

```java
import com.wualabs.qtsurfer.engine.indicators.averages.SmaRTIndicator;
import com.wualabs.qtsurfer.engine.indicators.helpers.VolatilityRTIndicator;

int smaPeriods = 30;       // updates the average inside the volatility runs over
int warmupPeriods = 120;   // updates reported as 0 while that average settles

indicators
    .addPrice()
    .add("vlts", new VolatilityRTIndicator(new SmaRTIndicator(smaPeriods)).clampUpdates(warmupPeriods))
    // ...other indicators...

// In entry listener:
double volatility = indicators.getValue("vlts");
if (volatility < 50.0) return; // market not active enough
```

`VolatilityRTIndicator` takes the averaging indicator it feeds. `clampUpdates(n)` suppresses the first N updates (returns 0) to allow that average to warm up before volatility values are meaningful.

---

## Cross-instrument (market-wide) strategies

A strategy instance sees **every** accepted instrument, each with its own indicator group. To
compute something *across* instruments (a market-wide percentile, a relative-strength rank, a
basket signal), override `update(Ticker)`, call `super.update(ticker)` first so the engine
advances the firing instrument's indicators, then read any instrument's indicators:

```java
@Override
public void update(Ticker ticker) {
    super.update(ticker);                       // engine updates THIS instrument's group
    Instrument ins = ticker.instrument();

    double z = getRTIndicator(ins, "closeZScore")     // this instrument's own indicator
        .map(RTIndicator::getValue).orElse(Double.NaN);

    List<Double> prices = new ArrayList<>();          // read across all tracked instruments
    for (Instrument other : getInstruments()) {
        getRTIndicator(other, "price")
            .filter(RTIndicator::isReady)
            .ifPresent(ind -> prices.add(ind.getValue()));
    }
    // ... compute a market-wide stat from `prices`, then emitSignal(...)
}
```

Helpers on `AbstractTickerStrategy`:
- `getInstruments()` — the set of instruments the strategy is tracking.
- `getRTIndicator(instrument, name)` → `Optional<RTIndicator>` — any instrument's named indicator, the live one: reading it does not update it again, and `.map(RTIndicator::ro)` gives a read-only view.
- Always call `super.update(ticker)` **first** — skip it and the indicators never advance.

**In a backtest the strategy sees only one instrument.** A backtest runs over the instrument it was
prepared for and feeds the strategy that instrument's ticks alone: `getInstruments()` lists only it,
so another instrument the strategy accepts never ticks and has no indicators. A strategy that trades
only some other instrument still ends `Completed`, with no trades and no metrics, and a
cross-instrument strategy (a market-wide statistic, a triangular arbitrage with a leg on each pair)
cannot be backtested the way it runs live. A live run takes several instruments.
