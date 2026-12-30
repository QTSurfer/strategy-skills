---
name: qtsurfer-java-strategy
description: Write, review, and debug QTSurfer Java trading strategies — classes extending a strategy base class (AbstractTickerStrategy, AbstractKlineStrategy, or AbstractFundingRateStrategy). Use when configuring indicators, window listeners, or per-instrument state, or submitting a strategy to backtest via the MCP server.
license: Apache-2.0
metadata:
  version: 1.9.3
---

# QTSurfer Java Strategy

A QTSurfer strategy is a plain Java class (no framework annotations required) that extends a strategy base class — most commonly `AbstractTickerStrategy` (see [Strategy base classes](#strategy-base-classes) for the kline, funding-rate, and multi-source siblings). It receives real-time market data, configures technical indicators, and emits buy/sell signals. The engine compiles strategies server-side — no local toolchain needed.

> **Also available: QTScript (`.qtscript`), in beta** — a compact strategy language whose braced
> bodies are plain Java, covered by the **`qtsurfer-qtscript-strategy`** skill. It suits a strategy
> that is a handful of indicators and window bodies. Everything below stays the way to write a
> strategy with the full engine API — `update()`, cross-instrument logic, custom indicators, helper
> types — and is what QTScript expands into.

## Minimal template

```java
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;

public class MyStrategy extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        // configure indicators here — called once per instrument on first tick
    }
}
```

## Allowed imports

Strategy code can import from a fixed set of packages — importing anything outside it fails at execution time (not at compile time), with a bare `<class> could not be found`-style error and no indication of *why*. Allowed, by top-level package (every subpackage is included):

- `com.wualabs.qtsurfer.engine.*` — the strategy/indicator API itself
- `java.lang`, `java.util` (including `java.util.stream`, `java.util.function`, `java.util.regex`, `java.util.concurrent.atomic`), `java.math`
- `java.time` (including `java.time.format`, `java.time.temporal`) — `Duration`, `Instant`, `LocalDate` etc. are fine to use, e.g. in `.window(name, Duration.ofSeconds(n), listener)`
- `java.text` — `DecimalFormat`/`NumberFormat` for formatting values in signal messages or logs

Explicitly blocked regardless of package: `System`, `Runtime`, `Thread`, `Executor`/`ExecutorService`. `java.io` is blocked outright — a strategy has no business doing file or network I/O of its own; all market data and order execution goes through the engine API above.

`acceptInstrument` and `getExecutionMode` have sensible defaults (accept all instruments, LONG mode). Override only when needed:

```java
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.strategy.execution.ExecutionMode;

@Override
public boolean acceptInstrument(Instrument instrument) {
    return instrument.base().equals("BTC"); // filter instruments here if needed
}

@Override
public ExecutionMode getExecutionMode(Instrument instrument) {
    return ExecutionMode.LONG; // LONG, SHORT, or LONG_MULTI
}
```

> Note: the **default** `acceptInstrument` is *not* unconditional — it gates on the strategy's
> output currency / `acceptCurrency`. To accept **every** instrument unconditionally, override it
> explicitly with `return true`.

## Language level

Strategy code is ordinary modern Java. Lambdas, method references, `var`, records, switch expressions,
pattern matching for `instanceof` and text blocks compile and run, and so does `+` between strings. A window
listener that only needs the `StateStore` and the two values can be a lambda (see
[Window listener pattern](#window-listener-pattern-recommended)); the examples below use whichever reads best.

## Indicator setup

All indicators are defined in `setupIndicators` using the fluent builder on `InstrumentGroupRTIndicator`. Methods return `this` for chaining.

```java
@Override
protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
    indicators
        .addPrice()                     // source: close price
        .ema("emaFast", 9)             // 9-period EMA named "emaFast"
        .ema("emaSlow", 21)            // 21-period EMA named "emaSlow"
        .rsi(14)                        // 14-period RSI named "rsi14"
        .bollinger("bb", 20, 2.0)      // Bollinger Bands → "bb", "bbUpper", "bbLower"
        .window("emaFast", WindowTime.s1, new MyListener(this, indicators));
}
```

See [references/indicators.md](references/indicators.md) for the full indicator catalogue. It is the up-to-date list of which indicators exist, the pro ones included, and what each one computes: check it before writing a call, and before telling anyone that an indicator does not exist.

The pro indicators (ADX, SuperTrend, Ichimoku, VWAP and the rest) are on the same builder through
`Pro.on(indicators)`, and come with the Pro and Elite plans; "The pro indicators" in the catalogue has the call, an
example that compiles and what a plan without them is refused with (`402`).

### WindowTime values

`WindowTime.s1`, `s5`, `s10`, `s30`, `m1`, `m3`, `m5`  
Custom: `Duration.ofSeconds(n)` or `Duration.ofMinutes(n)`

### Reading indicator values outside a listener

```java
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.core.Ticker;

@Override
public void update(Ticker ticker) {
    Instrument instrument = ticker.instrument();
    updateInstrument(instrument, ticker.timestamp());
    var ind = updateIndicators(instrument, ticker);

    if (!ind.getReadOnlyExisting("emaSlow").isReady()) return; // wait for warmup

    double fast = ind.getValue("emaFast");
    double slow = ind.getValue("emaSlow");

    if (fast > slow) emitBuy(instrument, ticker.last());
    else             emitSell(instrument, ticker.last());
}
```

`Ticker` is an engine record — read fields with accessor methods: `ticker.last()`, `ticker.bid()`, `ticker.ask()`, `ticker.instrument()`, `ticker.timestamp()`.

**`updateIndicators(...)` returns the instrument's indicator map, not an indicator.** Its type is
`InstrumentMapRTIndicator` (`com.wualabs.qtsurfer.engine.indicators.helpers.group`): `var` holds it, or spell it
out with that import. Read each indicator from it by name. `getReadOnlyExisting(name)` returns a read-only view: it
reads the live indicator's value and ignores `update(...)`, without an error, so nothing in `update()` can change a
shared indicator's value by accident, which is what code that only reads values wants. `getExisting(name)` returns the
live indicator: an `update` or `reset` called on it changes the series for everyone who reads it, and nothing reports
it. Both throw if the name is not registered. Do not type the map as `RichRTIndicator`, the interface for writing an indicator
of your own: the map does not implement it, `POST /strategy` answers `400` with `incompatible types`, and the
`cannot find symbol` for `getExisting(String)` that follows is a consequence of it, not a missing method, and the
answer says so under it. Each diagnostic of a Java source begins with `Line N, Column M:` of the file you sent.
`RTIndicator` compiles, since the map is one, but it hides `getExisting` and `getReadOnlyExisting`,
which only the map has.

**`updateIndicators(...)` on its own publishes nothing.** It advances this instrument's indicators, but the
indicator series and the buy/sell markers that a backtest keeps with `storeSignals` come from the signals
`super.update(ticker)` emits. A strategy that overrides `update()` and calls `updateIndicators` itself trades
normally and leaves the stored signals empty (`signalCount: 0`). To keep them, call `super.update(ticker)` first
— it already does `updateInstrument` and `updateIndicators` — and read the indicators with
`getRTIndicator(instrument, name)`, which does not update them a second time. It returns the live indicator in an
`Optional`, not a read-only view; `.map(RTIndicator::ro)` gives the view:

```java
@Override
public void update(Ticker ticker) {
    super.update(ticker);                      // advances the indicators and publishes their signals
    Instrument instrument = ticker.instrument();

    var emaSlow = getRTIndicator(instrument, "emaSlow");
    var emaFast = getRTIndicator(instrument, "emaFast");
    if (emaSlow.isEmpty() || emaFast.isEmpty() || !emaSlow.get().isReady()) return; // wait for warmup

    if (emaFast.get().getValue() > emaSlow.get().getValue()) emitBuy(instrument, ticker.last());
    else                                                       emitSell(instrument, ticker.last());
}
```

## Window listener pattern (recommended)

Listeners fire once per time window rather than on every tick. Prefer this over `update()` for strategies that react to bar closes.

```java
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;

public class MyStrategy extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .rsi(14)
            .window("rsi14", WindowTime.m1, new SignalListener(this, indicators));
    }

    private class SignalListener extends AbstractWindowListener {

        public SignalListener(AbstractTickerStrategy strategy,
                              InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            long count = store.inc("bars");

            if (actual < 30) emitBuy(indicators.getValue("price"));
            if (actual > 70) emitSell(indicators.getValue("price"));
        }
    }
}
```

`AbstractWindowListener` gives you:
- `emitBuy(price)` / `emitSell(price)` / `emitSignal(signal)`
- `getPrevInstant()` / `getCurrInstant()` — when the window that just fired opened / closed
- `getEngineVersion()` / `getEngineVersionMajor()` / `getEngineVersionMinor()` — the running engine version (see [Engine version](#engine-version))
- `isValue(name)` — whether an indicator has a value that is not 0, `false` until it has one: how a listener reads a condition (see [Conditions and `isValue`](#conditions-and-isvalue))
- `this.instrument` — current instrument
- `this.indicators` — indicator group

Crossover detection is a standalone helper, not a method on the listener — see
[Crossover detection helper](#crossover-detection-helper) below.

**A listener that only needs the store can be a lambda.** `window(...)` takes the engine's `OnChangeListener`, a
functional interface with the same `onChange(store, prev, actual)`; `prev` is the indicator's value when the previous
window closed and `actual` its value now. Extend `AbstractWindowListener` only when the listener needs the helpers
listed above (`emitBuy(price)`, `getPrevInstant()`, …).

```java
indicators
    .addPrice()
    .ema("emaLong", 1800)
    .window("emaLong", WindowTime.m1, (store, prev, actual) -> {
        int rising = store.getState("risingMinutes", 0);
        store.setState("risingMinutes", actual > prev ? rising + 1 : 0);   // consecutive minutes the EMA rose
    });
```

**`prev` makes a crossing, or any comparison with the close before, free of state.** A window fires when its period
closes, so `prev` is the value the indicator had when the *previous* window closed and `actual` its value now — the
`close[1]` of other tools; nothing needs keeping in the `StateStore`. Entering when the RSI climbs back through
30, once, on the window where it happens:

```java
private class Reentry extends AbstractWindowListener {

    public Reentry(AbstractTickerStrategy strategy, InstrumentGroupRTIndicator indicators) {
        super(strategy, indicators);
    }

    @Override
    public void onChange(StateStore store, double prev, double actual) {
        if (prev < 30 && actual >= 30) emitBuy(indicators.getValue("price"));
    }
}
// registered with:  indicators.addPrice().rsi(14).window("rsi14", WindowTime.m1, new Reentry(this, indicators));
```

On a kline strategy a window on `close` hands you the previous bar's close as `prev`, which is what the true range
needs next to the bar's own `high` and `low`. The bar's fields are indicators too, registered from a
`KlineValueSource` (`com.wualabs.qtsurfer.engine.indicators.core`):

```java
public class TrueRange extends AbstractKlineStrategy {

    @Override
    public KlineInterval getInterval() {            // com.wualabs.qtsurfer.engine.core.KlineInterval
        return KlineInterval.s1;
    }

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .add("high", KlineValueSource.High)
            .add("low", KlineValueSource.Low)
            .add("close", KlineValueSource.Close)
            .window("close", WindowTime.m1, new Range(this, indicators));
    }

    private class Range extends AbstractWindowListener {

        public Range(AbstractKlineStrategy strategy, InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            double high = indicators.getValue("high");
            double low = indicators.getValue("low");
            double trueRange = Math.max(high - low, Math.max(Math.abs(high - prev), Math.abs(low - prev)));
            emitInfo("trueRange", trueRange);
        }
    }
}
```

A Java kline strategy has to override `getInterval()`: the base class leaves it abstract, and a source without it is
rejected. In a backtest the bar width is not what it returns but the `cadence` the data was prepared at, so
`KlineInterval.s1` serves any run; a QTScript `kline` strategy gets this method written for it.

The first time a window fires there is no earlier window to compare with: `prev` is the value the indicator had
when that first window opened. A rule that needs two real closes should let the first firing pass, and an
indicator with a warm-up period, such as an RSI or an EMA, has not settled in its first windows either.

`store` arrives as `onChange`'s first parameter — already resolved, nothing to initialise. It's
the same store every listener on this instrument shares (see [State management](#state-management)
below); `getPrevInstant()`/`getCurrInstant()` only resolve when the listener is registered on a
window (via `.window(...)`, as above) — calling them on a listener attached to a plain indicator
throws.

## Conditions and `isValue`

A comparison that a listener reads as true or false is written in `setupIndicators` with `isEqual`, `isNotEqual`, `isGreatThan`,
`isGreatOrEqual`, `isLessThan` or `isLessOrEqual`. Each takes three arguments: the name it registers, the indicator it reads, and
the number it compares with. `isLessThan("oversold", "rsi14", 30)` registers `oversold`, which holds while `rsi14` is below 30.
`isTrue(name, indicator, predicate)` registers a condition from a function instead of a number.

In an `AbstractWindowListener`, `isValue("oversold")` is `true` when the condition holds and `false` when it does not. It is `false`
too until `rsi14` has a value, and in that stretch `indicators.getValue("oversold")` can already read 1: read a condition with
`isValue`. `isValue` takes the name of any indicator, not only a condition, and is `true` when the indicator has a value and that
value is not 0.

```java
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class OversoldTouch extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .rsi(14)
            .isLessThan("oversold", "rsi14", 30)
            .isTrue("calm", "rsi14", v -> v > 40 && v < 60)
            .window("oversold", WindowTime.m1, new Touch(this, indicators));
    }

    private class Touch extends AbstractWindowListener {

        public Touch(AbstractTickerStrategy strategy, InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            if (isValue("oversold") && !store.is("long")) {
                store.set("long");
                emitBuy(indicators.getValue("price"));
            }
            if (!isValue("oversold") && store.is("long")) {
                store.unset("long");
                emitSell(indicators.getValue("price"));
            }
        }
    }
}
```

The same strategy in QTScript, without `isTrue`, is in "A condition: `isValue`" of the QTScript skill.

## State management

The strategy also has a **global store** for state that belongs to no single instrument: `getStateStore()` with no argument returns it
(never `null`, never an `Optional`), and a listener that extends `AbstractWindowListener` reaches the same store with `getGlobalState()`.
It is a namespace of its own, a key set in one is never seen through the other, and it is memory like any `StateStore`. The platform binds
it when it starts the strategy: read it from a listener, `update()`, `handle(CommandRequest)`, `onAttach` or `onDetach`, not from the
constructor. QTScript writes it as `$globalStore`.

`StateStore` is per-instrument and shared by every listener on that instrument's indicator group
(one store, not one per window). It's created lazily — a window nobody listens to never touches
it. Inside a window listener it arrives as `onChange`'s first parameter; outside a listener (e.g.
in `update()`) reach it via `getStateStore(instrument)`, which returns `Optional<StateStore>`:

```java
@Override
public void update(Ticker ticker) {
    Instrument instrument = ticker.instrument();
    updateInstrument(instrument, ticker.timestamp());
    var ind = updateIndicators(instrument, ticker);

    StateStore store = getStateStore(instrument).orElseThrow();
    long ticks = store.inc("ticks");
    // ...
}
```

`getStateStore(instrument)` is inherited from the strategy base class — always present (never
`Optional.empty()`) for the documented base classes, so `.orElseThrow()` is safe; it's `Optional`
because the underlying `Strategy` contract allows an implementation to not support per-instrument
state at all. Calling it, unlike a window's own store access, resolves the store immediately —
it doesn't wait for a listener.

```java
store.inc("count")          // int counter, returns new value
store.dec("count")
store.set("inPosition")     // boolean flag → true
store.unset("inPosition")   // → false
store.is("inPosition")      // read boolean
store.add("pnl", delta)     // double accumulator, returns new value
store.setState("key", obj)  // arbitrary object
store.getState("key", def)  // with default
```

## Configurable properties

```java
@StrategyProperty(name = "rsi.period", description = "RSI period", defaultValue = "14")
private int rsiPeriod;

@StrategyProperty(name = "ema.fast", description = "Fast EMA period", defaultValue = "9")
private int fastPeriod;
```

The annotation and the field are the whole declaration — no getter, no setter. Properties are
injected before `setupIndicators` is called, and the same is true of a `submit_sweep` parameter
vector: it is written to the field directly.

**The `submit_sweep` param-key is the annotation `name` (with dots), NOT the Java field name.**
In the example above the grid key is `rsi.period` / `ema.fast`, not `rsiPeriod` / `fastPeriod`:

**Let `defaultValue` be the only place the default is written.** A field initializer (`private int
fastPeriod = 9;`) runs *after* the annotation's default has been applied and overwrites it, so if
the two ever disagree the strategy runs on the initializer while the platform records the
annotation's value against the results. Declaring the default once, on the annotation, removes the
question.

Declare a JavaBean setter only when the property needs one — validation, clamping, or recomputing
something derived from it. When a setter exists, every injection channel goes through it, so the
guard is never bypassed. The field must not be `static` (its value would be shared across sweep
trials running in parallel) or `final` (nothing can assign it after construction); either needs a
setter, and a property with neither is reported as a notice rather than silently skipped.

`min`, `max` and `step` on the annotation are advisory range hints a sweep's parameter grid can
read — not validated against, just a suggested range for pre-filling one.

**Write `min`, `max` and `step` as decimals — `1.0`, not `1` — even on an integer property.** They are
`double` elements, and an integer literal there is registered without an error: the range is dropped from the
declared properties, `validate` fails, and a backtest of the strategy fails without saying why.

## Receiving commands

A live run's owner can tell it a command from outside — `POST /live/{runId}/commands` with `{"command": "<text>"}` — while it
keeps running, without restarting it. To act on one, implement `CommandRequestHandler`:

```java
import com.wualabs.qtsurfer.engine.strategy.event.request.CommandRequest;
import com.wualabs.qtsurfer.engine.strategy.event.request.CommandRequestHandler;

public class MyStrategy extends AbstractTickerStrategy implements CommandRequestHandler {

    @Override
    public void handle(CommandRequest request) {
        if ("flatten".equals(request.getCommand())) {
            // close the position, cancel pending orders, whatever "flatten" means for this strategy
        }
    }
}
```

`handle` runs on the same thread as `update()`, right before the market event the command targets, so it sees the strategy's
state exactly as it was at that point and can call anything `update()` can — read indicators, emit a signal, change internal
fields. A `RuntimeException` it throws is caught and counted, the same as one from `update()`; an `Error` unwinds the run.

**A command is always a plain string, and it is transient.** It may also carry a `properties` object
of your own choosing, alongside `command` in the request body — not `params`, which stays what a run
starts with and `PUT /live/{runId}/params` changes. Each property lands as a top-level entry on
`CommandRequest`'s own map, so read one straight off `request` by name — `request.get("<key>")` — no
key is off limits, since the command's own text is kept separately (`getCommand()` reads it,
unaffected by any of it). A value keeps whatever JSON type it arrived as, so assigning it to a
`String` field when the caller sent a number or an object throws a `ClassCastException` inside
`handle`; QTScript's `$command.<key>` sugar reads the same value but always widens it to a `String`
instead. A command, and its properties, are not stored as part of the run: a replica that restarts
replays only the last stretch of market data, and a command from before that window simply never
reaches it.

A command has no instrument attached the way `update()` does; when its own properties name one, reach
that instrument's store with `getStateStore(String)`:

```java
@Override
public void handle(CommandRequest request) {
    String instrument = request.get("instrument");
    if (instrument != null) {
        getStateStore(instrument).set("flattened");
    }
}
```

**Assigning a `@StrategyProperty` field from inside `handle` is not durable.** It changes this
replica's in-memory value immediately, the same as any other field assignment, but nothing writes it to
the run's stored parameter set — a replica that restarts (or one that starts later, and never ran
`handle` for that command) starts from whatever `PUT /live/{runId}/params` last set, not from what a
command assigned. `StateStore` is no more durable: it is memory too, gone on a restart the same as a
field. Nothing a command does from inside `handle` survives a restart on its own — the only durable
write is a real `PUT /live/{runId}/params` call, from outside the run (a strategy cannot call its own
REST API from inside `handle`).

A run whose strategy does not implement `CommandRequestHandler` answers every command with a `409` —
implementing the interface is what makes `POST /live/{runId}/commands` do anything at all.

A QTScript strategy implements it too, through its own `onCommand { }` section (see the
`qtsurfer-qtscript-strategy` skill) — the platform recognizes the generated class as
`CommandRequestHandler` the same way it recognizes this one.

## Attached and detached sources

A live run can start with no market-data source and wait, and have one attached, detached and attached again by its owner
(`POST` and `DELETE /live/{runId}/attachments`). A strategy is told of each through two methods of `Strategy`, empty unless
you override them:

```java
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import java.util.HashSet;
import java.util.Set;

public class Watcher extends AbstractKlineStrategy {

    private final Set<String> watching = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;
    }

    @Override
    public void onAttach(StrategyContext context) {
        for (int i = 0; i < context.getInstrumentCount(); i++) {
            watching.add(context.getInstrument(i));
        }
    }

    @Override
    public void onDetach(StrategyContext context) {
        for (int i = 0; i < context.getInstrumentCount(); i++) {
            watching.remove(context.getInstrument(i));
        }
    }
}
```

`StrategyContext` is immutable. It carries the attachment's `getId()`, `getExchange()` and `getSegment()` (`""` for a venue
without segments); `getVenueType()` (the enum `VenueType`: `CEX`, `DEX`) and `getType()` (the enum `MarketDataSource`:
`Ticker`, `KLine`, `FundingRate`), with `getVenueTypeName()` (`"cex"` or `"dex"`) and `getTypeName()` (`"ticker"`,
`"kline"` or `"funding"`) as the same values in text; `getInstrumentCount()`, `getInstrument(int)` (the symbol),
`hasInstrument(String)` and `instrumentList()`; `isWarmingUp()`; `getData(String)` (the text the notice that made the
attachment carried under that exact key, case included, `""` when it carried none), `hasData(String)`, `getDataCount()` and `getDataKey(int)` (the
keys, in ascending order of their characters, upper case before lower case), all empty for an attachment that does not come from a notice; in a backtest or a sweep they answer from the
request's `attachContext`, and are empty without it (see "Notice data in a backtest or a sweep" below); and `getReason()`, never `null`: `""` on an attach and, on
a detach, one of `REASON_OWNER`, `REASON_REFUSED`, `REASON_POOL_GONE`, `REASON_CAPACITY`, `REASON_FUNDS` or `REASON_STRATEGY` (as text:
`"OWNER"`, ...). A source dropped for lack of data, and a `dex` pool of a pair the run already reads, arrive as
`REASON_REFUSED`.

The `data` is what the provider of a signal channel put in the notice that attached the source: values that are
always read as text. The provider may send a text, a number or a boolean: `37` and `37.0` are read as `"37"`, `1.50` as `"1.5"`,
`true` as `"true"`, and a text as it was sent. Parse a number defensively, since a provider may send any text under the key.

A key is found by its exact text, case included: `hasData("delaySec")` does not find `delaysec`. The `data` of a notice takes
keys in letters of either case and keeps each one as it was sent; two keys of one notice that differ only in case are refused
with a `400`. Agree on one spelling per field with the provider (for example `delaySec`) and keep to it.

A strategy that reads a score the provider sends, enters only the sources that pass its threshold, sizes the entry
by the score, and leaves on a target or a stop:

```java
import com.wualabs.qtsurfer.engine.core.Kline;
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.SellSignal;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class ScoreGate extends AbstractKlineStrategy {

    private final double minScore = 60;            // lowest signal.score worth entering
    private final double minSizePct = 2;           // entry size at the lowest score that enters, percent of the funds
    private final double maxSizePct = 10;          // entry size at a score of 100, percent of the funds
    private final double takeProfitPct = 5;        // gain over the entry that sells and detaches
    private final double stopLossPct = 3;          // loss under the entry that sells and detaches

    private final Map<String, Integer> scores = new HashMap<>();   // by instrument symbol
    private final Map<String, Double> entries = new HashMap<>();   // the price of each open entry
    private final Set<String> done = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;                   // the candles the strategy reads
    }

    // The notice's data reaches the strategy here. A notice without a readable score keeps -1, which never enters.
    @Override
    public void onAttach(StrategyContext context) {
        if (context.getInstrumentCount() == 0) {
            return;
        }
        int score = -1;
        try {
            score = (int) Double.parseDouble(context.getData("signal.score"));
        } catch (NumberFormatException notANumber) {
            // the provider sent text (or nothing) there: not a score
        }
        scores.put(context.getInstrument(0), score);
    }

    @Override
    public void onDetach(StrategyContext context) {
        if (context.getInstrumentCount() > 0) {
            scores.remove(context.getInstrument(0));
        }
    }

    // Enters once, with a size that follows the score, and leaves on a target or a stop.
    @Override
    public void update(Kline kline) {
        super.update(kline);
        Instrument instrument = kline.getInstrument();
        String symbol = instrument.symbol();
        if (done.contains(symbol)) {
            return;
        }
        double price = kline.getClose().doubleValue();
        Double entry = entries.get(symbol);

        if (entry == null) {
            int score = scores.getOrDefault(symbol, -1);
            if (score < minScore) {
                return;
            }
            double share = (Math.min(score, 100) - minScore) / Math.max(1.0, 100.0 - minScore);
            emitSignal(new BuySignal(this, instrument, price)
                    .setSizePercent(minSizePct + (maxSizePct - minSizePct) * share));
            entries.put(symbol, price);
            return;
        }

        double gainPct = (price / entry - 1.0) * 100.0;
        if (gainPct >= takeProfitPct || gainPct <= -stopLossPct) {
            emitSignal(new SellSignal(this, instrument, price));   // close what the strategy holds first
            entries.remove(symbol);
            done.add(symbol);
            detach(instrument);                                    // then leave the source
        }
    }
}
```

For a `dex` source the attachment reads one instrument, the pair the pool's candles carry (`Rocco/WETH`): `getInstrument(0)` is
its symbol and `instrumentList().get(0)` the `Instrument`, which `createInfoStrategySignal` takes. `onAttach` runs when the pool
delivers its first candle, just before it (the live execution guide, "The instrument of a pool"). Attached with
`resolveInstrument: false`, it runs at once and the instrument is a stand-in, `<address>/<exchange>:<segment>`; `onDetach` then
carries the pair if the pool delivered one. Pair the two methods by `getId()`, the same in both. A symbol does not identify a
token: every signal of a `dex` run carries the contract as `instrument.id`.

A strategy that has finished with a source asks the platform to detach it (the live execution guide, "A strategy that leaves a
source"): `detach(Instrument)` ends the source that reads the instrument; `detach(StrategyContext)`, called from `onAttach` or
`onDetach`, ends the attachment the context describes, by its id; in a window listener, `detach()` ends the source of the window's
instrument. The request is applied before the next event and `onDetach` is told `REASON_STRATEGY`. A backtest, or a sweep run, stops reading there too and ends `Completed` with the results of what it read. Called from
`onDetach`, `detach` is allowed and does nothing: the source is already going.

`detach` closes nothing and cancels nothing: the strategy closes its position, and deals with its orders, before it leaves. Sell first, detach after:

```java
Instrument instrument = kline.getInstrument();
emitSignal(new SellSignal(this, instrument, price)); // close what the strategy holds first
detach(instrument);                                  // then leave the source
```

Both methods run on the same thread as `update()`, right before the first market event of the new source (or, for a
detach, before the first event the run no longer reads), so they see the strategy's state exactly as it was at that point
and can call anything `update()` can, an `emitBuy`/`emitSell` included. A signal emitted while `isWarmingUp()` is true is
dropped, like any signal about replayed time. A `RuntimeException` they throw is caught and counted, as in `update()`.

Indicators of a new instrument start empty: a source attached with `warmFrom` replays that many seconds of the feed to the
strategy before its first live event, as at start, and `isWarmingUp()` tells you it is coming. The strategy's memory
(fields, a `StateStore`) lasts while the run has at least one source attached; when the last one is detached it is
released, and the next attach starts clean. A backtest calls `onAttach` once before its first event, with its own source
(and the request's `attachContext`, if it sent one), and `onDetach` once after its last, also when it ends before its data does (cancelled, out of time, failed, or because the strategy detached, which tells it `REASON_STRATEGY`).

`onDetach` runs when a source is detached while the run goes on: by the owner, or by the platform, with the reason that
says why. It does **not** run when the run stops or fails: a stop is not a point in the run's data, so nothing a hook
emitted then could be tied to the events the run had read. To act before a run ends, closing its open positions for
instance, send it a command (see "Receiving commands" above) and stop the run once the command has been applied.

A QTScript strategy does the same with `onAttach { }` and `onDetach { }` — see the `qtsurfer-qtscript-strategy` skill.

### Notice data in a backtest or a sweep

A backtest has no notice, so the data comes from its request: `attachContext`, a map with the rules of a notice's
`data` (up to 32 entries, keys such as `risk.score` or `delaySec`; each value a text, a number or a boolean, read as text of 1 to
256 characters). The strategy reads it in `onAttach`
through the same four methods as live, `getData`, `hasData`, `getDataCount` and `getDataKey`, and a sweep gives the same map
to every run of its grid, at every offset and in every fold (the backtest guide, "Notice data in a backtest"; the sweep
guide, "Notice data in a sweep"). Without `attachContext` they answer `""`, `false` and `0`. The other fields of the
context (`getId()`, `getExchange()`, the instruments) are what a backtest gives them, with or without it.

The keys of an `attachContext` follow the same rules as a notice's: letters of either case, kept as sent, and two keys that
differ only in case are a `400`. The strategy finds a key by its exact text, so the spelling in the request is the one it reads.

A strategy that does not trade a source its provider scored as too risky reads `risk.score` and keeps it per instrument,
enters once, and leaves on a target or a stop. A score above `maxRisk` keeps it out. A request without `attachContext`, or with
a score that is missing or not a number, keeps `-1`, which does not gate, so the same strategy runs unchanged without the data:

```java
import com.wualabs.qtsurfer.engine.core.Kline;
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.SellSignal;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class RiskGate extends AbstractKlineStrategy {

    private final double maxRisk = 70;             // highest risk.score the strategy trades
    private final double sizePct = 5;              // entry size, percent of the funds
    private final double takeProfitPct = 5;        // gain over the entry that sells and detaches
    private final double stopLossPct = 3;          // loss under the entry that sells and detaches

    private final Map<String, Integer> risks = new HashMap<>();    // by instrument symbol
    private final Map<String, Double> entries = new HashMap<>();   // the price of each open entry
    private final Set<String> done = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;                   // the candles the strategy reads
    }

    // The request's attachContext reaches the strategy here, as a notice's data does live. A missing or
    // unreadable score keeps -1, which does not gate.
    @Override
    public void onAttach(StrategyContext context) {
        if (context.getInstrumentCount() == 0) {
            return;
        }
        int risk = -1;
        try {
            risk = (int) Double.parseDouble(context.getData("risk.score"));
        } catch (NumberFormatException notANumber) {
            // no score, or text that is not one: the strategy is not gated
        }
        risks.put(context.getInstrument(0), risk);
    }

    @Override
    public void onDetach(StrategyContext context) {
        if (context.getInstrumentCount() > 0) {
            risks.remove(context.getInstrument(0));
        }
    }

    // Enters once, unless the score is above maxRisk, and leaves on a target or a stop.
    @Override
    public void update(Kline kline) {
        super.update(kline);
        Instrument instrument = kline.getInstrument();
        String symbol = instrument.symbol();
        if (done.contains(symbol)) {
            return;
        }
        double price = kline.getClose().doubleValue();
        Double entry = entries.get(symbol);

        if (entry == null) {
            if (risks.getOrDefault(symbol, -1) > maxRisk) {
                return;                            // too risky: this run never enters
            }
            emitSignal(new BuySignal(this, instrument, price).setSizePercent(sizePct));
            entries.put(symbol, price);
            return;
        }

        double gainPct = (price / entry - 1.0) * 100.0;
        if (gainPct >= takeProfitPct || gainPct <= -stopLossPct) {
            emitSignal(new SellSignal(this, instrument, price));   // close what the strategy holds first
            entries.remove(symbol);
            done.add(symbol);
            detach(instrument);                                    // then leave the source
        }
    }
}
```

Run it with `"attachContext": {"risk.score": 72}` and it never enters; with `"risk.score": 40`, or with no
`attachContext`, it trades. The same strategy in QTScript is under "Notice data in a backtest or a sweep" in the
`qtsurfer-qtscript-strategy` skill.

## Signal emission

Two overloads, and which one is in scope depends on where you're calling from — mixing them up
fails to compile with a missing-method error, not a runtime one:

| Method | Where it's available |
|--------|-------------|
| `emitBuy(instrument, price)` / `emitSell(instrument, price)` | Anywhere in the strategy class itself — `update()`, `onChange()` before it delegates, helper methods |
| `emitBuy(price)` / `emitSell(price)` | Only inside a window listener (`AbstractWindowListener.onChange`, see below) — the instrument is implicit there |
| `emitBuy(price, sizePercent)` / `emitSell(price, sizePercent)` | The same, with the size of the entry, or of the part of the position the sell closes (see [Sizing](#sizing)) |
| `emitSignal(signal)` | Custom signal (`BuySignal`, `SellSignal`, `InfoStrategySignal`), either context |

### Configuring an order before emitting it

The `emitBuy(price)` and `emitSell(price)` helpers send a market order and accept only a price. To configure an
order, create its signal, set the options and emit it exactly once. Inside a window listener the signal is created
with `createBuySignal(price)` / `createSellSignal(price)`; at strategy-class level with `createBuySignal(instrument,
price)`:

```java
import com.wualabs.qtsurfer.engine.exchange.trade.OrderFlag;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.MarketHintSignal.OrderKind;

BuySignal buy = createBuySignal(price);
buy.setOrderKind(OrderKind.limit);
buy.setMaxTries(3);
buy.setFlags(OrderFlag.GTC);
buy.setStopPrice(price * 0.97);
emitSignal(buy);
```

| Method | Meaning |
|--------|---------|
| `setOrderKind(OrderKind.market)` / `setOrderKind(OrderKind.limit)` | market (the default) or limit at the signal's `price` |
| `setMaxTries(n)` | attempts of a limit buy; `n` must be positive |
| `setFlags(flags...)` | order flags such as `FOK`, `IOC`, `GTC`; support depends on the venue |
| `setSellPercent(percent)` | percentage of the position to close; for multiple-long execution, default `100` |
| `setStopPrice(price)`, `setStopLimitPrice(price)` | fixed protective stop armed after the entry fills, and its optional limit price |
| `setTrailPercent(percent)` | trailing protective stop, as a percentage from the running favourable extreme |
| `setStopCondition(condition)` | live predicate gating an engine-managed stop |

Express protective risk on the entry signal with `setStopPrice` or `setTrailPercent`; do not emit a standalone stop
order. A QTScript body writes the same code with `BuySignal`, `SellSignal`, `MarketHintSignal` and `OrderKind` already in
scope, so no import is needed there (see the `qtsurfer-qtscript-strategy` skill).

### Data / analytics signals — `InfoStrategySignal`

For non-trading strategies that emit **computed fields** (analytics, metrics) rather than
buy/sell, build an `InfoStrategySignal` and attach arbitrary key/values, then `emitSignal`.
The type is in `com.wualabs.qtsurfer.engine.strategy.event.signal`, next to `BuySignal` and `SellSignal`, and a
strategy that names it imports it from there — `import com.wualabs.qtsurfer.engine.strategy.event.signal.InfoStrategySignal;`.
`emitInfo(key, values…)` never names the type and needs no import, and neither does `var signal = createInfoStrategySignal(...)`:
the type is whatever the call returns, so write `var` and leave the import out, as the two examples below do. Two constructors,
matching the `emitBuy` convention:

- **Top-level strategy (`update()`) — `createInfoStrategySignal(instrument)`**, instrument explicit:

```java
// in update(Ticker ticker), with instrument = ticker.instrument() and z and vwap read from the indicators
var signal = createInfoStrategySignal(instrument);  // from AbstractTickerStrategy
signal.set("interval", "1m");
signal.set("zscore", z);
signal.set("vwap", vwap);
emitSignal(signal);
```

- **Inside a window listener (`AbstractWindowListener.onChange`) — `createInfoSignal()`**, instrument implicit:

```java
// in the onChange of a listener that extends AbstractWindowListener,
// with z and vwap read from the indicators
var signal = createInfoSignal();  // listener knows its instrument
signal.set("interval", "1m");
signal.set("zscore", z);
signal.set("vwap", vwap);
emitSignal(signal);
```

The listener form takes no instrument because the listener already knows it — the same
convention as the `emitBuy(price)` / `emitSell(price)` sugar above. `createInfoSignal()`
only exists inside the listener scope; on the top-level strategy use
`createInfoStrategySignal(instrument)`.

`signal.set(...)` also accepts a varargs market-data style for the `_m` chart marker, e.g.
`signal.set("_m", "position", "belowBar", "shape", "arrowUp", "color", "#26a69a", "text", "BUY")`.

Everything you `set` on a signal is its `data`, and in a live run it is published with the signal:
whoever may read the run may read it, so on a `public` run it is public. Put nothing there you would not
show a stranger. A signal whose `data` is over 8 KiB (8,192 bytes of its JSON) is not pushed on the
WebSocket channel (`GET /live/{runId}/signals` still returns it whole), so keep it to the few fields a
reader needs.

Subscribers read the fields with `signal.get("key")` / `signal.has("key")` and
`signal.getInstrument()`. Prefix a field's name with `_` to keep it out of reporting metadata.

## Sizing

A strategy says when and which way, and may say how much of the account an entry takes. `emitBuy(price)` and
`emitSell(price)` carry a price and nothing else, and then the size of each entry is a setting of the run,
`entryPct` (formerly `percentAmountToLock`, still accepted): the share of the account's funds that an entry locks, in
percent, above 0 and up to 100, and never more than the balance that is free. Entries opened on one account lock the
same share each: with `10` on an account of 100, two open entries lock 10 each.

Inside a window listener, `emitBuy(price, sizePercent)` is the same call with a size of its own for that entry, in
percent of the account's funds, above 0 and up to 100 (a value outside that range throws an `IllegalArgumentException`).
It wins over `entryPct` for that entry, and it never locks more than the balance that is free:

```java
emitBuy(price, 5);   // this entry takes 5% of the account's funds
```

At strategy-class level there is no size form: create the signal with `createBuySignal(instrument, price)`, call
`setSizePercent(percent)` on it and emit it with `emitSignal`.

`emitSell(price, sizePercent)` says how much of the open position that sell closes, in percent (it is `setSellPercent`).
It matters only in multiple-long execution (`ExecutionMode.LONG_MULTI`), where entries stack: each sell closes that
share of what is still open, so two sells of 50 close a half and then a half of the rest, three quarters in all. In
the default long execution a sell closes the position whatever size it carries.

Where it is given depends on the run: `baseConfig` for a backtest or a sweep, the `paper` block for a paper live
run. Left out, a backtest puts the whole free balance into each entry (all-in), and a live run's paper account locks
10% when its pairs share one account (`accounts: currency`) and the whole free balance with an account per instrument
(`accounts: instrument`), as a backtest does. To see how a strategy behaves at another size, run it again with another `entryPct`; the class does
not change.

## Crossover detection helper

```java
import com.wualabs.qtsurfer.engine.strategy.CrossDetector;

private final CrossDetector fastSlowCross = new CrossDetector(); // one instance per pair watched

// In onChange or update:
CrossDetector.Cross cross = fastSlowCross.check(fast, slow);
if (cross.above()) emitBuy(price);
if (cross.below()) emitSell(price);
```

One `check(left, right)` call reports both directions together, so they always describe the same tick.

## Compile & submit via MCP

Download the MCP server from [QTSurfer/mcp-java releases](https://github.com/QTSurfer/mcp-java/releases/latest) (native binary or fat JAR) and configure it in your agent. Once connected:

1. Use `list_exchanges` → `list_instruments` to pick a valid exchange and instrument.
2. Call `submit_backtest` with `strategyCode` = the full Java source of your strategy class.
3. Poll `get_job_status` until `COMPLETED`, then read the results.

The engine compiles the strategy server-side — only the `.java` source is sent.

## Strategy base classes

Every strategy extends one engine base class, chosen by the data source it consumes. The three
single-source bases all extend `AbstractSubscriptionStrategy<T>` and share the **same model** this
skill documents (indicator builder, window listeners, `StateStore`, signal emission) — only the
`update(...)` payload differs. The examples here use `Ticker`, the most common source. Types live
in `com.wualabs.qtsurfer.engine.core`.

| Base class | Source | Handler | Via `submit_backtest` |
|---|---|---|---|
| `AbstractTickerStrategy` | `Ticker` (record) | `update(Ticker)` | ✅ primary, fully documented |
| `AbstractKlineStrategy` | `Kline` (class) | `update(Kline)` | ✅ |
| `AbstractFundingRateStrategy` | `FundingRate` (record) | `update(FundingRate)` | ⚠️ prepare only for now — a run or sweep is rejected (`400`) |
| `AbstractMultiSourceStrategy` | Ticker + Kline + FundingRate | `onTicker` / `onKline` / `onFundingRate` | ⚠️ engine-only — not yet public |

- **`AbstractKlineStrategy`** receives candles. In a backtest the bar width is the `cadence` the data was prepared at — `1s` up to `1q`, the same labels as for tickers (`5s`, `3m`, `8h` and `1w` among them) — whatever `getInterval()` (a `KlineInterval`) returns, so one class runs at any of them. **OHLCV only** — order-book sizes, vwap, and percentage-change fields are absent on this path. `Kline` is a plain class, so use getters (`kline.getInstrument()`, `kline.getCloseTime()`), unlike the `Ticker` record.
- **`AbstractFundingRateStrategy`** receives `update(FundingRate)` on each funding-rate update. Funding data can be prepared, but a backtest or a sweep over it is rejected with a `400` for now (`funding data can be prepared but not executed yet`) — it registers and compiles, and cannot yet be run through `submit_backtest`.
- **`AbstractMultiSourceStrategy`** declares `getRequiredSources()` → `Set<MarketDataSource>` (`Ticker`, `KLine`, `FundingRate`) and dispatches each to `onTicker` / `onKline` / `onFundingRate`; when `KLine` is required, `getKlineInterval()` must be non-null. It compiles and registers in the engine but **is not yet runnable via the public `submit_backtest`** — don't ship multi-source strategies for backtesting until it is exposed.

## Cross-instrument (market-wide) strategies

A strategy instance sees **every** accepted instrument, each with its own indicator group. To
compute something *across* instruments (a market-wide percentile, a relative-strength rank, a
basket signal), override `update(Ticker)` and read other instruments' indicators via
`getInstruments()` / `getRTIndicator(...)`. See
[references/patterns.md](references/patterns.md) → "Cross-instrument (market-wide) strategies".

**In a backtest the strategy sees only one instrument.** A backtest runs over the instrument it was
prepared for and feeds the strategy that instrument's ticks alone: `getInstruments()` lists only it,
so another instrument the strategy accepts never ticks and has no indicators. A strategy that trades
only some other instrument still ends `Completed`, with no trades and no metrics, and a
cross-instrument strategy (a market-wide statistic, a triangular arbitrage with a leg on each pair)
cannot be backtested the way it runs live. A live run takes several instruments.

## Engine version

Three accessors are available with no import, both on the strategy and inside a window listener:

```java
private boolean versionRecorded;

@Override
public void update(Ticker ticker) {
    super.update(ticker);

    if (!versionRecorded) {                                // once, on the first tick
        versionRecorded = true;
        var signal = createInfoStrategySignal(ticker.instrument());
        signal.set("engineVersion", getEngineVersion());   // the version, as text
        emitSignal(signal);
    }

    if (getEngineVersionMajor() >= 1) { /* ... */ }        // also getEngineVersionMinor()
}
```

The value is read from the loaded engine jar's own metadata, so it reports the engine actually
running rather than one baked in when the strategy was compiled. Nothing here throws — when the
version cannot be determined `getEngineVersion()` returns `EngineVersion.UNKNOWN` (`"unknown"`) and
the numeric accessors return `EngineVersion.UNKNOWN_COMPONENT` (`-1`), so they are safe to call
unguarded and a version gate fails closed instead of matching by accident. Major and minor resolve
together: check one and you can trust the other.

For the patch component, import the engine class — it is deliberately not mirrored onto the sugar:

```java
import com.wualabs.qtsurfer.engine.EngineVersion;

int patch = EngineVersion.getPatch();  // 81
```

Worth emitting (in an `InfoStrategySignal`, as above, on the first tick) for strategies that are stored
and re-run later: engine APIs do change between versions, and a stored strategy that suddenly
misbehaves is far easier to diagnose when the engine it ran on is recorded alongside the result.

## Common mistakes

- **Forgetting `isReady()` check** — indicators need warmup periods. Always check before reading values.
- **Mutating indicators in `update()`** — read through `getReadOnlyExisting()` rather than `getExisting()`, so nothing in `update()` can change a shared indicator's value by accident; `getRTIndicator(...)` also returns the live indicator (see [Reading indicator values outside a listener](#reading-indicator-values-outside-a-listener)).
- **Typing what `updateIndicators(...)` returns as an indicator** — it is the indicator map, an `InstrumentMapRTIndicator`; `RichRTIndicator` is rejected with `incompatible types`.
- **One `setupIndicators` per strategy class** — it is called once per instrument, not per tick.
- **Class or lambda for a listener** — a lambda is fine when the listener only uses the `StateStore`, `prev` and
  `actual`; extend `AbstractWindowListener` when it needs `emitBuy(price)`, `getPrevInstant()` or the other helpers.
- **Calling `updateIndicators(...)` instead of `super.update(ticker)`** — the strategy trades, but a backtest's
  `storeSignals` comes back empty. Call `super.update(ticker)` and read the indicators with `getRTIndicator(...)`
  (see [Reading indicator values outside a listener](#reading-indicator-values-outside-a-listener)).
- **`min = 1` on `@StrategyProperty`** — write `1.0` (see [Configurable properties](#configurable-properties)).
- **`emitBuy(price)` outside a window listener** — that single-argument overload only exists on
  `AbstractWindowListener`; everywhere else (`update()`, helper methods) it's
  `emitBuy(instrument, price)` (see [Signal emission](#signal-emission)).
- **Using JavaBean getters on Ticker** — `Ticker` is a record; use `ticker.last()` not `ticker.getLast()`, `ticker.instrument()` not `ticker.getInstrument()`, `ticker.timestamp()` not `ticker.getTimestamp().getTime()`.
- **Treating a command as stored state** — a command is transient (see [Receiving commands](#receiving-commands)):
  it is not replayed to a replica across a restart. Anything that must survive one belongs in a parameter, set from
  inside `handle`, not in the command itself.

