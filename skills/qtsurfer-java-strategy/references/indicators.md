# Indicator Catalogue

All methods below are on `InstrumentGroupRTIndicator` and return `this` for chaining.
Default indicator name (when `name` is omitted) is the method name + parameters, e.g. `rsi14`.

## Price sources

```java
.addPrice()                            // close price → "price"
.add("bid",  TickerValueSource.Bid)
.add("ask",  TickerValueSource.Ask)
.add("vol",  TickerValueSource.Volume)
// TickerValueSource: Bid, BidSize, Ask, AskSize, Open, High, Low, Close,
//                   Vwap, Volume, VolumeQuote, PercentChange, AutoAskClose
```

## Moving averages

```java
.sma(20)                               // 20-period SMA → "sma20"
.sma("s20", 20)                        // custom name
.sma("s20", 20, true)                  // discrete (block) average; false = sliding
.sma("s20", "rsi14", 20)              // SMA of another indicator
.ema(9)                                // 9-period EMA → "ema9"
.ema("fast", 9)
.ema("fast", "vol", 9)                // EMA of volume
```

Since engine `1.0.0-alpha.44` an SMA is the sliding average unless asked otherwise, and so is the average inside
`volatility` and `percentVolatility`. Earlier engines default to the discrete one, which only moves at the end of each
block of `periods` updates. If a strategy depends on one of them, pass the flag.

## Averages, statistics and volatility

On the same builder. Called with no name of their own they register the name in the comment.

```java
.wma(5)                                // weighted moving average → "wma5"
.tema(4)                               // triple EMA → "tema4"
.hma(6)                                // Hull moving average → "hma6"
.mma(7)                                // → "mma7"
.kama()                                // Kaufman adaptive → "kama10_2_30"
.stdDev(5)                             // standard deviation → "stdDev5"
.variance(5)                           // → "variance5"
.volatility(5)                         // → "vol5"
.percentVolatility(5)                  // → "pvol5"
.bollingerPercentB()                   // %B of a Bollinger band → "pctB20_2"
.atr(14)                               // average true range → "atr14"
```

`atr` reads whole bars, like the pro indicators do: use it in a kline strategy. On a ticker strategy its values are not
the bar's and mean nothing. `wma` and `atr` are builder methods; there is no `Pro` call for either.

## Oscillators & momentum

```java
.rsi(14)                               // Wilder's RSI → "rsi14"
.rsi(14, true)                         // Cutler's RSI (simple averages)
.rsi("myRsi", 14, false)

.cci(20)                               // → "cci20"
.macd()                                // MACD 12/26 of the group's source → "macd"
.macd("m", 8, 21)                      // custom EMA periods
.stochRsi(14)                          // Stochastic RSI, output 0–100 → "stochRsi14"

.bollinger("bb", 20, 2.0)             // → "bb", "bbUpper", "bbLower"
.bollingerBandwidth("bb")             // % width of a Bollinger band
```

Since engine `1.0.0-alpha.44` `rsi(14)` is Wilder's RSI. On earlier engines it is Cutler's RSI over discrete (block)
averages: pass the flag to say which one the strategy means.

## Rate of change & distance

```java
.percentChange("pc", "price")          // change from the update before, in percent: 10 is 10%
.rateChange("rc", "price", false)      // the same as a fraction of |previous|: 0.1 is 10%
.rateChange("rp", "price", true)       // percent=true: the same as percentChange
.distanceMa("ema9")                    // 100 * (price - ma) / ma → "distema9"
.distance("gap", "ema9", "ema21")      // 100 * (a - b) / b
```

`rateChange` and `percentChange` look one update back, with no period, and give 0 on the first update and when the previous
value is 0. With no name of their own both register `chg` + the indicator (`chgprice`), and the second one registered
replaces the first, so give each a name. A ticker strategy already registers `chg`, the exchange's own percent change.
`distanceMa` takes an SMA, an EMA or an MMA, and refuses any other indicator.

## Gain / loss / extremes

```java
.gain("price")                         // the rise since the update before, or 0 → "_gainprice", hidden
.loss("price")                         // the fall since the update before, as a positive number, or 0 → "_lossprice", hidden
.gain("g", "price", false)             // resetPeriodsOnSustain=false: a flat update keeps the streak
.max("price")                          // the highest since the start → "maxprice"
.min("price")                          // the lowest since the start → "minprice"
.sum("vol")                            // the total since the start → "sumvol"
```

`gain` and `loss` give an amount, not a count. The count of consecutive rises or falls is `getPeriodCount()` of their
`GainRTIndicator` or `LossRTIndicator`. `max`, `min` and `sum` have no window, and over another indicator they include the
values it gives while it warms up: the `min` of an RSI is 0 from the start.

## Arithmetic

```java
.add("spread", "ask", "bid")          // spread = ask + bid
.diff("spread", "ask", "bid")         // diff = ask - bid
.mul("price", 0.01)                   // scale by coefficient
.mul("ratio", "vol", "price")         // vol * price
.fun("custom", "a", "b", (a, b) -> a / b)  // arbitrary BiFunction
```

## Predicates & conditionals

```java
.lessThan("oversold", "rsi14", 30)    // boolean: rsi14 < 30
.greatThan("overbought", "rsi14", 70)
.greatOrEqual("ge", "price", 50000)
.lessOrEqual("le", "price", 50000)
.equal("eq", "price", 100)
.notEqual("ne", "price", 100)
.isLessThan("oversold", "rsi14", 30)   // a condition a listener reads with isValue("oversold"); also isEqual,
                                         // isNotEqual, isGreatThan, isGreatOrEqual, isLessOrEqual (name, indicator, number)
.isTrue("calm", "rsi14", v -> v > 40 && v < 60)   // the same, from a function
.predicate("custom", "price", v -> v > 0 && v < 100)
.periodCount("cnt", "oversold", v -> v > 0)  // count consecutive true periods
```

## Conditional selection

```java
// If indicator == coef → thenIndicator else elseIndicator
.equal("selected", "signal", 1, "emaFast", "emaSlow")
.conditional("out", "flag", ind -> ind.getValue() > 0, thenInd, elseInd)
.conditional("out", "flag", ind -> ind.getValue() > 0, thenInd)   // no else: it keeps its value while the predicate is false
```

`thenInd` and `elseInd` are `RTIndicator` instances, not names, so a `conditional` is written in Java: QTScript has no form for it.

## Transformations

```java
.clamp("price", 0.0, 100.0)               // clamp to [min, max] → "clmpprice"
.clamp("limited", "price", 0.0, 100.0)    // the same, with a name of its own
.clamp("price", v -> v < 0, 0.0)          // clamp when predicate true: the value becomes 0.0 → "clmpprice"
.clamp("floored", "price", v -> v < 0, 0.0)   // the same, with a name of its own
.round("price", 2)                        // round to N decimals
.decorate("price", "price", ind -> new MyWrapper(ind))
```

`clamp` has no form with a predicate in QTScript: its forms are `clamp(String, Number, Number)` and
`clamp(String, String, Number, Number)`; the forms with a predicate are Java only.

## Window listeners

```java
.window("ema9", WindowTime.s1, listener)     // fire every 1 s
.window("ema9", Duration.ofSeconds(15), l)   // custom duration
.window()                                     // builder pattern
    .windowTime(WindowTime.m5)
    .indicator("rsi14")
    .listener(myListener)
    .build()
```

## Composing indicators (read-only access)

When building a custom indicator that references another, use a read-only view to avoid mutating shared state. Two equivalent approaches:

```java
// Option A — .ro() on any RTIndicator instance (default method on RTIndicator)
RTIndicator src = indicators.getExisting("ema9").ro();
indicators.add("custom", new MyIndicator(src));

// Option B — getReadOnlyExisting() on the indicator group
RTIndicator src = indicators.getReadOnlyExisting("ema9");
indicators.add("custom", new MyIndicator(src));

// Option C — getReadOnly() returns Optional (safe if indicator may not exist)
indicators.getReadOnly("ema9").ifPresent(src ->
    indicators.add("custom", new MyIndicator(src)));
```

`.ro()` is a default method on `RTIndicator` itself — available on every indicator instance without going through the group. Use it when you already hold a reference to the indicator object.

## The pro indicators

The pro indicators come with the Pro and Elite plans. In Java they are the methods of
`Pro`, in `com.wualabs.qtsurfer.engine.indicators.pro`: `Pro.on(indicators)` takes the indicator group that `setupIndicators`
receives, and each call registers one pro indicator with the same names, forms and ids as the
table under "The pro indicators: `uses`" in the `qtsurfer-qtscript-strategy` skill lists, one for each of the 76 factories of `Pro`. `Pro.on(indicators).adx(14)` registers `adx14` and, beside it,
`adx14PlusDI` and `adx14MinusDI`. A window goes on the main one (`adx14`), and the listener reads the others by name.

Thirty-six of the seventy-six read whole bars (the table in the `qtsurfer-qtscript-strategy` skill says which), so use them in a kline strategy. This one buys when the ADX
says there is a trend and the plus line is above the minus line, and sells when it is below:

```java
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.core.KlineValueSource;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.indicators.pro.Pro;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class AdxTrend extends AbstractKlineStrategy {

  @Override
  public KlineInterval getInterval() {
    return KlineInterval.s1;
  }

  @Override
  protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
    indicators.addPrice();
    indicators.add("open", KlineValueSource.Open);
    indicators.add("high", KlineValueSource.High);
    indicators.add("low", KlineValueSource.Low);
    indicators.add("close", KlineValueSource.Close);
    indicators.add("volume", KlineValueSource.Volume);
    Pro.on(indicators).adx(14);
    indicators.window("adx14", WindowTime.m1, new TrendListener(this, indicators));
  }

  private class TrendListener extends AbstractWindowListener {

    TrendListener(AbstractKlineStrategy strategy, InstrumentGroupRTIndicator indicators) {
      super(strategy, indicators);
    }

    @Override
    public void onChange(StateStore store, double prev, double actual) {
      double close = indicators.getValue("close");
      double plus = indicators.getValue("adx14PlusDI");
      double minus = indicators.getValue("adx14MinusDI");
      if (actual > 20 && plus > minus) emitBuy(close);
      if (actual > 20 && plus < minus) emitSell(close);
    }
  }
}
```

On a `ticker` strategy a pro indicator is not refused. For the thirty-six that read whole bars the values are not the bar's and
mean nothing, and validating or running the strategy returns an engine notice that says so; the other forty read the close,
so they mean something there and raise no notice.

Registering a strategy that uses them is accepted on every plan, and the answer of `POST /strategy` carries
`requires: ["indicators.pro"]`. Running it on a plan that does not include them is refused with `402`, when validating it,
starting a backtest or a sweep with it and starting a live run with it. The message names the first call the strategy makes and
the line of your source, here `strategy uses pro indicators (Pro.adx, line 25); your plan: free`. The check reads the compiled
strategy, so any other mention of a class of the pro package counts the same, and the message then names the class. The status,
the body and the `upgradeUrl` are the ones "The pro indicators and your plan" in the `qtsurfer-qtscript-strategy` skill
describes.

## Advanced indicator catalogue (statistics & pro)

Beyond the fluent builder methods above, the engine ships more indicator classes, across two tiers,
one sub-package per category: `com.wualabs.qtsurfer.engine.indicators.<category>` for the indicators of every
plan (`averages`, `momentum`, `distance`, `bollinger`, `statistics`, …) and
`com.wualabs.qtsurfer.engine.indicators.<category>.pro` for the **pro** tier
(`averages.pro`, `trend.pro`, `momentum.pro`, `volatility.pro`, `volume.pro`, `statistics.pro`, …) —
a `pro` package segment is always the pro-tier marker. Pro classes come with the Pro and Elite plans, and are
not shipped in the OSS/TypeScript port of the engine. They are plain `RTIndicator` instances — add any of them by
class with `.add("name", new XxxRTIndicator(...))`, then read with `indicators.getValue("name")`.

**A submitted strategy can use a `pro` class.** `import com.wualabs.qtsurfer.engine.indicators.statistics.pro.ZScoreRTIndicator;`
compiles, and the strategy is registered on every plan; what a plan without the pro indicators cannot do is run it (see
"The pro indicators" above). The check reads the compiled strategy, so any mention of a `pro` class counts: an import
that the code uses, a cast, a field, a signature. The example below shows the shape of the call; its last line is pro, the
others are not.

```java
import com.wualabs.qtsurfer.engine.indicators.statistics.StandardDeviationRTIndicator;
import com.wualabs.qtsurfer.engine.indicators.statistics.pro.ZScoreRTIndicator;   // pro: needs the Pro or Elite plan to run

indicators
    .addPrice()                                                      // "price"
    .sma("mean", 20)
    .add("std",    new StandardDeviationRTIndicator(20))             // ctor (int periods)
    .add("stdOf",  new StandardDeviationRTIndicator(                 // ctor (RTIndicator, int periods)
            indicators.getReadOnlyExisting("mean"), 20))
    .add("zscore", new ZScoreRTIndicator(/* see class for ctor */));   // pro: needs the Pro or Elite plan to run
```

Constructors vary per class — most take `(int periods)` and/or `(RTIndicator source, int periods)`;
some (lombok-built) differ, so check the class. The classes by category, with the package each lives in (under
`com.wualabs.qtsurfer.engine.indicators`) — Trend, Volume, and performance Ratios are **pro only**. The name of a class is the one in the table plus `RTIndicator`
(`Sma` is `SmaRTIndicator`); the same short name can exist both in a pro package and outside one (`StandardDeviation`,
`Variance`), so import the one in the package you mean:

| Category | Tier | Package | `*RTIndicator` classes |
|---|---|---|---|
| Moving averages |  | `averages` | `Sma`, `Ema`, `Wma`, `WmaIncremental`, `Hma`, `Kama`, `Tema`, `Mma` |
| Moving averages | Pro | `averages.pro` | `Alma`, `Dema`, `Envelopes`, `Frama`, `LeastSquaresMovingAverage`, `McGinleyDynamic`, `Smma` |
| Bands |  | `bollinger` | `BollingerBandWidth`, `BollingerBands`, `BollingerPercentB` |
| Oscillators |  | `momentum` | `Rsi`, `Macd`, `StochasticRsi`, `Cci` |
| Oscillators | Pro | `momentum.pro` | `AcceleratorOscillator`, `AdaptiveFisherTransform`, `AwesomeOscillator`, `BalanceOfPower`, `BullBearPower`, `ChandeForecastOscillator`, `Cmo`, `ConnorsRsi`, `CoppockCurve`, `DetrendedPriceOscillator`, `FisherTransform`, `KnowSureThing`, `Momentum`, `RelativeVigorIndex`, `Roc`, `StochasticOscillator`, `Trix`, `TrueStrengthIndex`, `UltimateOscillator`, `WilliamsR` |
| Statistics |  | `statistics` | `StandardDeviation`, `Variance` |
| Statistics | Pro | `statistics.pro` | `Autocorrelation`, `Beta`, `Correlation`, `Covariance`, `HurstExponent`, `Kurtosis`, `LinearRegressionSlope`, `RollingPercentile`, `SimpleLinearRegression`, `Skewness`, `StandardDeviation`, `ValueAtRisk`, `Variance`, `ZScore` |
| Volatility |  | `volatility` | `Atr` |
| Volatility |  | `helpers` | `Volatility`, `PercentVolatility` |
| Volatility | Pro | `volatility.pro` | `ChoppinessIndex`, `KeltnerChannel`, `MassIndex`, `Natr`, `RelativeVolatilityIndex` |
| Volatility (estimators) | Pro | `statistics.pro.volatility` | `EwmaVolatility`, `GarmanKlassVolatility`, `ParkinsonVolatility`, `RealizedVolatility`, `RogersSatchellVolatility`, `YangZhangVolatility` |
| Trend | Pro | `trend.pro` | `Adx`, `Aroon`, `ChandeKrollStop`, `ChandelierExit`, `DonchianChannel`, `EfficiencyRatio`, `Ichimoku`, `ParabolicSar`, `SuperTrend`, `Vortex` |
| Volume | Pro | `volume.pro` | `Adl`, `ChaikinOscillator`, `Cmf`, `EaseOfMovement`, `ElderForceIndex`, `KlingerOscillator`, `Mfi`, `NegativeVolumeIndex`, `Obv`, `Pvt`, `Vwap` |
| Ratios (performance) | Pro | `statistics.pro.ratios` | `CalmarRatio`, `InformationRatio`, `MaxDrawdown`, `OmegaRatio`, `SharpeRatio`, `SortinoRatio`, `TailRatio`, `TreynorRatio`, `UlcerIndex` |
| Distance and change |  | `distance` | `Distance`, `DistanceFromMa` |
| Distance and change |  | `helpers` | `RateChange`, `PercentChangePeriod` |
| Counting and extremes |  | `helpers` | `Gain`, `Loss`, `Max`, `Min`, `Count` |
| Counting and extremes |  | `numeric` | `Sum` |
| Derived (the builder registers them) |  | `numeric` | `BiFunction`, `Clamp`, `ClampPredicate`, `Conditional`, `Predicate`, `Round` |
| Derived (the builder registers them) |  | `helpers` | `PredicatePeriodCounter` |

Compose them by feeding one indicator's read-only view into another's `(RTIndicator, …)` constructor
(e.g. a `ZScore` of an `Sma`). This is how to do rolling stats / aggregation **without
reinventing the wheel** in `update()`.

Six pro classes, `Beta`, `Correlation`, `Covariance`, `InformationRatio`, `Smma` and `TreynorRatio`, have no call on `Pro` and
no QTScript form: in Java, add them by class, as above; a QTScript file cannot use them.

## Writing a custom RTIndicator

When no built-in fits, implement the `RTIndicator` interface
(`com.wualabs.qtsurfer.engine.indicators.core.RTIndicator`) — or extend `AbstractRTIndicator`
for the common scaffolding:

```java
import com.wualabs.qtsurfer.engine.indicators.core.RTIndicator;

public class MyIndicator implements RTIndicator {
    private double value;
    private boolean ready;

    @Override public double getValue() { return value; }

    @Override public double update(double newValue) {     // called once per tick with the source value
        this.value = /* compute incrementally from newValue */ newValue;
        this.ready = true;
        return value;
    }

    @Override public boolean isReady() { return ready; }  // gate warmup (default true)

    @Override public void reset() { value = 0; ready = false; }  // from Resettable
}
```

Register it like any built-in: `indicators.add("myInd", new MyIndicator())`. The interface is
small: `getValue()` (current output), `update(double)` (incremental, per tick), `isReady()`
(warmup gate, default `true`), `reset()`. `update(Number)` / `update(RTIndicator)` and `ro()`
(read-only view) come as default methods.

### Rich indicators (full snapshot access)

Scalar indicators receive a single `double` (one field, extracted via `TickerValueSource`).
When an indicator needs **more than one field** — OHLC for ATR, volume+price for VWAP/OBV,
bid/ask for microstructure — implement `RichRTIndicator<T extends MarketSnapshot>` instead and
read the whole snapshot:

```java
import com.wualabs.qtsurfer.engine.indicators.core.RichRTIndicator;
import com.wualabs.qtsurfer.engine.core.MarketSnapshot;

public class MyOhlcIndicator implements RichRTIndicator<MarketSnapshot> {
    private double value;
    @Override public double updateFrom(MarketSnapshot snap) {  // full snapshot: O/H/L/C/V, bid/ask
        this.value = /* combine several fields */ 0;
        return value;
    }
    @Override public double getValue() { return value; }
    @Override public double update(double v) { return value; }  // scalar path unused
    @Override public void reset() { value = 0; }
}
```

The engine builds the snapshot once per tick and dispatches it to every registered
`RichRTIndicator`, while scalar indicators keep receiving their extracted field. Register it the
same way: `indicators.add("myOhlc", new MyOhlcIndicator())`.

## Hidden indicators

Prefix with `_` to exclude from signal reporting metadata:

```java
.gain("_rawGain", "price")   // internal use, not reported
```

This is sugar over the `VISIBILITY` metadata entry — see below.

## Indicator metadata

Every indicator carries small descriptive key/value metadata about itself, kept separate from its
registered lookup name, readable from any `RTIndicator` instance (e.g. via
`indicators.getExisting("name")` / `getReadOnlyExisting("name")`):

```java
RTIndicator ind = indicators.getExisting("gap");
ind.getId();                     // canonical type id, e.g. "distance", "bollinger", "rsi"
ind.getDisplayHint();            // DisplayHint: ABSOLUTE (default), PERCENT, or VOLUME
ind.isHidden();                  // true if internal-only (the "_" prefix above sets this)
ind.getMeta().get("periods");    // any other descriptive key, or null if unset
```

Useful for introspection without parsing the name string — e.g. checking
`getDisplayHint() == DisplayHint.PERCENT` before formatting a value for display, or `getId()` to
branch generically over whatever indicator is registered under a name. `distance()` /
`percentChange()` / `distanceMa()` set `PERCENT` automatically; most other indicators carry no
metadata — `getMeta()` returns the shared `IndicatorMeta.EMPTY`, never `null`.

To attach metadata on a **custom** indicator (see
[Writing a custom RTIndicator](#writing-a-custom-rtindicator)), extend `AbstractRTIndicator` and
use its fluent setters at registration:

```java
import com.wualabs.qtsurfer.engine.indicators.core.AbstractRTIndicator;
import com.wualabs.qtsurfer.engine.indicators.core.IndicatorMeta;
import com.wualabs.qtsurfer.engine.indicators.core.DisplayHint;

indicators.add("gap",
    new MyDistanceIndicator(a, b)
        .withMeta(IndicatorMeta.ID, "distance")
        .withMeta("periods", 20)
        .withDisplayHint(DisplayHint.PERCENT));
```

Metadata is a **write-only descriptor** — an indicator must never read its own metadata back to
drive its computation, that would make it a second, undeclared configuration channel. Set it once
at registration; read it only from the outside.
