---
name: qtsurfer-qtscript-strategy
description: Write, review, and debug QTSurfer strategies in QTScript (.qtscript) — a compact strategy language, currently in beta, whose braced bodies are plain Java. Use when writing a strategy as sections (strategy, param, init, instruments, uses, setup:, windows, onCommand) instead of a Java class, or when reading QTScript compile and run-time errors, on the platform or in the QTSurfer Laboratory, which runs QTScript in the browser. For the full Java strategy API — the indicator catalogue, listeners, state and signals used inside every body — see the qtsurfer-java-strategy skill.
license: Apache-2.0
metadata:
  version: 1.9.3
---

# QTSurfer QTScript Strategy

> **Beta.** QTScript is one of two ways to write a QTSurfer strategy, and the newer one. The other —
> a Java class extending a strategy base class — is the established route, has the full power of the
> engine API, and is documented in the **`qtsurfer-java-strategy`** skill. Nothing here replaces it:
> anything QTScript cannot express is a reason to write Java directly. Expect this language to gain
> syntax; what is documented here is what the platform accepts today.

QTScript removes the ceremony around a strategy — package, imports, class declaration, base class,
`@StrategyProperty` blocks, listener boilerplate — and keeps the part that is actually yours.
**Every `{ }` body is plain Java**, copied through as written, so the whole strategy API from the
`qtsurfer-java-strategy` skill applies inside a body unchanged: the same indicators, the same
`StateStore`, the same signal emission.

A `.qtscript` source becomes exactly one Java class and is compiled by the same server-side chain a
Java strategy goes through.

The QTSurfer **Laboratory** runs a `.qtscript` file in the browser instead, with its own translation of
the bodies, and there a body is a subset of Java: [references/laboratory.md](references/laboratory.md)
says what runs there and what does not apply.

## A whole strategy

```qtscript
strategy "RSI reversion"

param rsiLow  = 30  "Oversold"
param rsiHigh = 70  "Overbought"

instruments */usdt

setup:
  rsi(14) window m1 {
    if (actual < rsiLow)  emitBuy(price);
    if (actual > rsiHigh) emitSell(price);
  }
```

That is the complete file: no imports, no class, no listener class. It registers a 14-period RSI,
watches it on a one-minute window and emits on the crossings.

## Submitting one

Nothing new to configure. The platform decides the language from the **source text** — a strategy
whose first token is `strategy` is QTScript, and whitespace or comments (`//`, `/* */`) before it are
ignored, so a description can sit on top of the file — so a `.qtscript` source goes wherever a Java source
goes: the API, the SDK, or `submit_backtest` through the
[MCP server](https://github.com/QTSurfer/mcp-java). The file extension is a convention for you and
your editor; only the text is sent.

## `strategy` — the header

```qtscript
strategy "RSI reversion"          // ticker (default)
strategy Reversion                // a bare identifier works too
strategy Bars kline               // candles
strategy Rates funding            // funding rates
```

The first line of every file. The name is a quoted text, or one identifier without quotes (`Reversion`); a name with spaces
needs the quotes. A quoted name is kept verbatim as the strategy's title; the Java class
name is derived from it (`"RSI reversion"` → `RSIreversion`). The optional keyword picks the data
source, and maps to the base class you would otherwise have extended (ticker, kline or funding-rate
— see *Strategy base classes* in the `qtsurfer-java-strategy` skill). There is no `ticker` keyword:
the default is written with nothing after the name.

**A ticker window has `price` and nothing else.** `open`, `high`, `low`, `close` and `volume` are the
fields of a bar, so a file that reads any of them is a `kline` strategy and its header says so:
`strategy "Breakout" kline`. Without the keyword they are unknown names
(`cannot find symbol: variable close`). The ticker the engine receives has open, high and low too, but
those are the exchange's 24-hour rolling statistics, not the window's, and QTScript does not expose them.

`kline` never takes an interval: the bar width is not part of the strategy. You choose it when you
prepare the data for a run — the `cadence` of the prepare request: `1s` (the default) up to `1q`, the same labels as for
tickers (`5s`, `3m`, `8h` and `1w` among them) — and the same file can be run at several cadences. The
multi-source base is not offered, matching what the public backtest path runs.

**What can be run today.** `ticker` and `kline` strategies can be executed, swept and
walk-forward validated. A `funding` strategy registers and its data can be prepared, but a run or a
sweep over funding data is rejected with a `400` for now (`funding data can be prepared but not
executed yet`), so a funding file is accepted and cannot yet be backtested.

## `param` — configurable values

```qtscript
param fastEma = 9     "Fast EMA period"
param rsiLow  = 30
param useVol  = true
```

One line per parameter. Each becomes a configurable property you read as a plain variable in any
body. The type comes from the literal: `9` → `int`, `0.5` → `double`, `true` → `boolean`,
`"text"` → `String`. The description is optional.

**The parameter name is the key** — the same key a run's `params`, a sweep axis and the strategy's
declared properties use. Names the engine already uses for its own properties are rejected when you
compile, naming the line, rather than being silently ignored at run time.

## `init { }` — constructor, optional

```qtscript
init {
  setPercentGain(0.5);
  setExecutionMode(ExecutionMode.LONG_MULTI);
}
```

Plain Java, run once when the strategy is built: engine setters and your own initialisation.

**Do not assign a `param` here.** Declared defaults are applied after construction, and run-time
values later still, so an assignment in `init` is overwritten without a word. Anything that depends
on a parameter belongs in `setup:` or in a window body; a compile-time warning points at it.

## `onCommand { }` — handling a command, optional

```qtscript
onCommand {
  if ("flatten".equals($command)) {
    // close the position, cancel pending orders, whatever "flatten" means for this strategy
  }
}
```

A live run's owner can tell it a command from outside — `POST /live/{runId}/commands` with
`{"command": "<text>"}` — while it keeps running, without restarting it (see "Receiving commands" in
the `qtsurfer-java-strategy` skill for the full contract). `onCommand { }` is how a QTScript strategy
acts on one: at most one per file, plain Java, run once per command rather than once per market event.
It has no period and no indicator — it is not a window, the same way `init { }` is not one.

Inside its body, `$command` is the command's text, as a `String`. Nothing a window body has —
`actual`, `$indicator`, `value(...)`, the ambient `store` — is in scope, because a command is not tied
to a market tick or, unlike a window, to one instrument already chosen for you. Every `param` is
readable and settable.

A command may carry a `properties` object of your own choosing, alongside `command` in the request
body. Read a value from it with `$command.<key>` — a `String`, `null` when the command carried no such
key. `$command.<key>` fires only when `<key>` is not itself a call, so `$command.equals(...)`,
`$command.startsWith(...)` and the rest still read as ordinary `String` methods on `$command` itself.

A window body gets its instrument's `store` handed to it; `onCommand` does not, since a command names
no instrument on its own — but `getStateStore("<symbol>")` takes one directly, so a command whose own
properties name an instrument can still reach that instrument's store:

```qtscript
strategy "Manual flatten"

onCommand {
  if ("flatten".equals($command)) {
    getStateStore($command.instrument).set("flattened");
  }
}
```

A strategy with no `onCommand { }` does not implement `CommandRequestHandler`, so
`POST /live/{runId}/commands` answers every command sent to one of its runs with a `409`. A command is
always a plain string and is transient, exactly as in Java — see "Receiving commands" in the
`qtsurfer-java-strategy` skill for what that means across a restart. Setting a `param` or writing to a
`StateStore` from inside `onCommand` both take effect immediately, but neither survives a restart: a
`StateStore` is memory, gone on a restart the same as a field. Only `PUT /live/{runId}/params` writes
something a restarted replica actually starts from. `getStateStore(...)` here is not about durability —
it is how `onCommand` reaches the per-instrument state a window body already reads, since a command
carries no instrument of its own.

## `onAttach { }` and `onDetach { }` — a source attached or detached, optional

```qtscript
strategy "Pump watcher" kline

onAttach {
  if ($context.getInstrumentCount() > 0) {
    getStateStore($context.getInstrument(0)).set("watching");
  }
}

onDetach {
  if ("OWNER".equals($context.getReason()) && $context.getInstrumentCount() > 0) {
    getStateStore($context.getInstrument(0)).set("released");
  }
}
```

A live run can start with no market-data source and wait, and have sources attached and detached by its owner while it
runs (`POST` and `DELETE /live/{runId}/attachments`). `onAttach { }` and `onDetach { }` are how a QTScript strategy is told:
at most one of each per file, plain Java, run once per attach or detach rather than once per market event. Like
`onCommand { }` they are not windows: no period, no indicator. A run started with a source gets its first `onAttach`
before its first market event; a run that waits has none until a source is attached.

Inside either body `$context` is the attachment, with these accessors and nothing else:

| Accessor | Returns |
|---|---|
| `$context.getId()` | the attachment's id, a `String` |
| `$context.getVenueTypeName()` | `"cex"` or `"dex"` |
| `$context.getExchange()`, `$context.getSegment()` | `String`s (`getSegment()` is `""` for a venue without segments) |
| `$context.getTypeName()` | `"ticker"`, `"kline"` or `"funding"` |
| `$context.getInstrumentCount()`, `$context.getInstrument(i)` | how many instruments the attachment reads, and the `i`th as a symbol |
| `$context.hasInstrument("BTC/USDT")` | whether it reads that instrument |
| `$context.isWarmingUp()` | whether the attachment has a warm-up to replay (`warmFrom` above `0`) |
| `$context.getReason()` | never `null`: `""` in `onAttach`; in `onDetach` one of `"OWNER"`, `"REFUSED"`, `"POOL_GONE"`, `"CAPACITY"`, `"FUNDS"` or `"STRATEGY"`. A source dropped for lack of data, and a `dex` pool of a pair the run already reads, arrive as `"REFUSED"` |
| `$context.getData("signal.score")` | the value the notice that made this attachment carried under that exact key (case included), a `String`; `""` when it carried none, and for an attachment that does not come from a notice. In a backtest or a sweep, the value of that key in the request's `attachContext`, and `""` without one |
| `$context.hasData("signal.score")` | whether the notice (in a backtest or a sweep, the `attachContext`) carried that key |
| `$context.getDataCount()`, `$context.getDataKey(i)` | how many entries the notice (or the `attachContext`) carried, and the `i`th key, in ascending order of its characters (upper case before lower case) |

The `data` is what the provider of a signal channel put in the notice that attached the source: values that are
always read as text. The provider may send a text, a number or a boolean: `37` and `37.0` are read as `"37"`, `1.50` as `"1.5"`,
`true` as `"true"`, and a text as it was sent. Parse a number defensively, since a provider may send any text under the key.

A key is found by its exact text, case included: `$context.hasData("delaySec")` does not find `delaysec`. The `data` of a notice
takes keys in letters of either case and keeps each one as it was sent; two keys of one notice that differ only in case are
refused with a `400`. Agree on one spelling per field with the provider (for example `delaySec`) and keep to it.

A strategy that reads a score the provider sends, enters only the sources that pass its threshold, sizes the entry
by the score, and leaves on a target or a stop:

```qtscript
strategy "Score gate" kline

param minScore      = 60  "Lowest signal.score worth entering"
param minSizePct    = 2   "Entry size at the lowest score that enters, percent of the funds"
param maxSizePct    = 10  "Entry size at a score of 100, percent of the funds"
param takeProfitPct = 5   "Gain over the entry that sells and detaches (percent)"
param stopLossPct   = 3   "Loss under the entry that sells and detaches (percent)"

// The notice's data reaches the strategy here. The score is kept per instrument in the global store
// as an integer; a notice without a readable score keeps -1, which never enters.
onAttach {
  if ($context.getInstrumentCount() == 0) return;
  int score = -1;
  try {
    score = (int) Double.parseDouble($context.getData("signal.score"));
  } catch (NumberFormatException notANumber) {
    // the provider sent text (or nothing) there: not a score
  }
  $globalStore.setState("score:" + $context.getInstrument(0), score);
}

onDetach {
  if ($context.getInstrumentCount() > 0) {
    $globalStore.clear("score:" + $context.getInstrument(0));
  }
}

// One-second window on the price: enters once, with a size that follows the score, and leaves on a target or a stop.
Main s1 {
  if (store.is("done")) return;
  int score = (Integer) $globalStore.getState("score:" + instrument.symbol(), -1);

  if (!store.is("long")) {
    if (score < minScore) return;
    double share = (Math.min(score, 100) - minScore) / Math.max(1.0, 100.0 - minScore);
    emitBuy(price, minSizePct + (maxSizePct - minSizePct) * share);
    store.set("long");
    store.setState("entry", price);
    return;
  }

  double gainPct = (price / (Double) store.getState("entry", 0.0) - 1.0) * 100.0;
  if (gainPct >= takeProfitPct || gainPct <= -stopLossPct) {
    emitSell(price);
    store.unset("long");
    store.set("done");
    detach();
  }
}
```

For a `dex` source the attachment reads one instrument, the pair the pool's candles carry (`Rocco/WETH`), and `onAttach` runs
when the pool delivers its first candle, just before it (the live execution guide, "The instrument of a pool"). Attached with
`resolveInstrument: false`, `onAttach` runs at once and `$context.getInstrument(0)` is a stand-in,
`<address>/<exchange>:<segment>`; `onDetach` then carries the pair if the pool delivered one. Pair the two hooks by
`$context.getId()`, the same in both. A symbol does not identify a token: every signal of a `dex` run carries the contract as
`instrument.id`.

`detach();` asks the platform to detach a source, because the strategy has finished with it (the live execution guide, "A strategy
that leaves a source"): in a window body it ends the source that reads the instrument the window is about; in `onAttach { }` it
ends the attachment the hook is told of (`detach();` is the same as `detach($context);`); in `onDetach { }` it may be called and does
nothing, the source is already going. The request is applied before the next event and the strategy's `onDetach` is told
`"STRATEGY"`. A backtest, or a sweep run, stops reading there too and ends `Completed` with the results of what it read.

`detach` closes nothing and cancels nothing: the position the strategy holds, and the orders it has placed, are its own to deal with before it
leaves. A strategy that takes its profit and does not want to hear of the token again sells first and detaches after, in that order:

```qtscript
strategy "Take profit and leave"

param takeProfit = 1.25 "Price at which it sells and leaves"

setup:
  window price m1 {
    if (price >= takeProfit) {
      emitSell(price);
      detach();
    }
  }
```

Compare with `"OWNER".equals($context.getReason())`, which reads the same whatever the value. As in `onCommand`, nothing a
window body has (`actual`, `$indicator`, `value(...)`, the ambient `store`) is in scope, because the attachment is not one
instrument already chosen for you; every `param` is readable and settable, `getStateStore("<symbol>")` reaches an
instrument's store, and the signal calls that take a symbol work. A signal emitted from either body while
`$context.isWarmingUp()` is true is dropped, like any signal about replayed time.

The strategy's memory (a `param` you changed, a `StateStore`) lasts while the run has at least one source attached; when
the last one is detached it is released, and the next attach starts clean. A backtest calls `onAttach` once before its
first event, with its own source (and the request's `attachContext`, if it sent one), and `onDetach` once after its last, also when it ends before its data does (cancelled,
out of time, failed, or because the strategy detached, which tells it `"STRATEGY"`).

`onDetach` runs when a source is detached while the run goes on: by the owner, or by the platform, with the reason that
says why. It does **not** run when the run stops or fails: a stop is not a point in the run's data, so nothing a hook
emitted then could be tied to the events the run had read. To act before a run ends, closing its open positions for
instance, send it a command (see `onCommand { }` above) and stop the run once the command has been applied.

A Java strategy overrides the same two methods of `Strategy` — see "Attached and detached sources" in the
`qtsurfer-java-strategy` skill.

### Notice data in a backtest or a sweep

A backtest has no notice, so the data comes from its request: `attachContext`, a map with the rules of a notice's
`data` (up to 32 entries, keys such as `risk.score` or `delaySec`; each value a text, a number or a boolean, read as text of 1 to
256 characters). The strategy reads it in `onAttach`
through the same four accessors as live, `$context.getData`, `$context.hasData`, `$context.getDataCount` and
`$context.getDataKey`, and a sweep gives the same map to every run of its grid, at every offset and in every fold (the
backtest guide, "Notice data in a backtest"; the sweep guide, "Notice data in a sweep"). Without `attachContext` they answer
`""`, `false` and `0`. The other fields of `$context` (`getId()`, `getExchange()`, the instruments) are what a backtest gives
them, with or without it.

The keys of an `attachContext` follow the same rules as a notice's: letters of either case, kept as sent, and two keys that
differ only in case are a `400`. The strategy finds a key by its exact text, so the spelling in the request is the one it reads.

A strategy that does not trade a source its provider scored as too risky reads `risk.score` and keeps it per instrument,
enters once, and leaves on a target or a stop. A score above `maxRisk` keeps it out. A request without `attachContext`, or with
a score that is missing or not a number, keeps `-1`, which does not gate, so the same strategy runs unchanged without the data:

```qtscript
strategy "Risk gate" kline

param maxRisk       = 70  "Highest risk.score the strategy trades"
param sizePct       = 5   "Entry size, percent of the funds"
param takeProfitPct = 5   "Gain over the entry that sells and detaches (percent)"
param stopLossPct   = 3   "Loss under the entry that sells and detaches (percent)"

// The request's attachContext reaches the strategy here, as a notice's data does live. The score is kept per
// instrument in the global store as an integer; a missing or unreadable score keeps -1, which does not gate.
onAttach {
  if ($context.getInstrumentCount() == 0) return;
  int risk = -1;
  try {
    risk = (int) Double.parseDouble($context.getData("risk.score"));
  } catch (NumberFormatException notANumber) {
    // no score, or text that is not one: the strategy is not gated
  }
  $globalStore.setState("risk:" + $context.getInstrument(0), risk);
}

onDetach {
  if ($context.getInstrumentCount() > 0) {
    $globalStore.clear("risk:" + $context.getInstrument(0));
  }
}

// One-second window on the price: enters once, unless the score is above maxRisk, and leaves on a target or a stop.
Main s1 {
  if (store.is("done")) return;
  int risk = (Integer) $globalStore.getState("risk:" + instrument.symbol(), -1);

  if (!store.is("long")) {
    if (risk > maxRisk) return;                // too risky: this run never enters
    emitBuy(price, sizePct);
    store.set("long");
    store.setState("entry", price);
    return;
  }

  double gainPct = (price / (Double) store.getState("entry", 0.0) - 1.0) * 100.0;
  if (gainPct >= takeProfitPct || gainPct <= -stopLossPct) {
    emitSell(price);
    store.unset("long");
    store.set("done");
    detach();
  }
}
```

Run it with `"attachContext": {"risk.score": 72}` and it never enters; with `"risk.score": 40`, or with no
`attachContext`, it trades. The same strategy in Java is under "Notice data in a backtest or a sweep" in the
`qtsurfer-java-strategy` skill.

## `instruments` — which markets, optional

Two forms; a file uses one or the other.

```qtscript
instruments */usdt                                  // any base quoted in USDT
instruments btc/usdt, eth/*, ~"^SOL/(USDT|USDC)$"   // a list: any entry accepts
```

- A **pair** is `BASE/QUOTE`, each side a currency code or `*`, compared ignoring case. It matches on
  base and quote whatever the kind of instrument, so `*/usdt` accepts the spot `BTC/USDT` and the
  perpetual `BTC/USDT:USDT`.
- A **regular expression**, `~"..."`, must match the whole symbol (`BTC/USDT`, `BTC/USDT:USDT`,
  `BTC/USDT:USDT-260327`). It is how you tell spot from a perpetual.
- Entries are OR-ed. `instruments *` is the same as writing no section at all.

The declarative form **narrows** the engine's own instrument filter rather than replacing it, so the
output-currency match and the whitelist/blacklist still apply. Mistakes — a malformed pair, a
currency that is not a code, a stray comma, a duplicate, a regular expression that does not compile —
are reported when you compile, with the line and column, because nothing downstream would catch them.

The native form replaces the default, exactly like overriding the method in Java:

```qtscript
instruments {
  return instrument.quote().equalsIgnoreCase("usdt");
}
```

It is the body of `acceptInstrument(Instrument instrument)`: every path must return, and
`super.acceptInstrument(instrument)` is available if you want to keep the default and add to it.

Not in this version: exclusions, partial wildcards (`BT*`), and a settlement currency inside a pair —
use a regular expression for the last one.

## `setup:` — indicators, one call per line

```qtscript
setup:
  ema(12)
  ema(26)
  distance("distEma12_26", "ema12", "ema26")
  bollinger(20, 2)
```

Each line is one call on the indicator builder, without the semicolon — the same builder a Java
strategy uses (`references/indicators.md` here groups the names QTScript can call and says what each computes; the one in
the `qtsurfer-java-strategy` skill describes the whole Java catalogue). One call per line; a call may not span
lines.

**The names that work** are the builder's methods that take plain values. `references/indicators.md` is the up-to-date list of which indicators exist, the pro ones included, and what each one computes: check it before writing a call, and before telling anyone that an indicator does not exist.


`add` `bollinger` `bollingerBandwidth` `cci` `clamp` `diff` `distance` `distanceMa` `ema` `equal`
`gain` `greatOrEqual` `greatThan` `lessOrEqual` `lessThan` `loss` `macd` `max` `min` `mul` `notEqual`
`percentChange` `rateChange` `round` `rsi` `sma` `stochRsi` `sum` `wma` `tema` `hma` `mma` `kama` `stdDev` `variance`
`volatility` `percentVolatility` `bollingerPercentB` `atr` `isEqual` `isNotEqual` `isGreatThan` `isGreatOrEqual` `isLessThan` `isLessOrEqual`

These are the forms of each name that a QTScript line can write: a `String` is the name of an indicator, either one it
reads or the one it registers, and a `Number` is a whole number or a decimal. What each argument means is in the Javadoc of
the builder, `InstrumentGroupRTIndicator`.

| Indicator | The forms QTScript can write |
|---|---|
| `add` | `add(String, String)` · `add(String, String, String)` |
| `bollinger` | `bollinger()` · `bollinger(int)` · `bollinger(int, Number)` · `bollinger(String, int, Number)` |
| `bollingerBandwidth` | `bollingerBandwidth(String)` |
| `cci` | `cci(int)` · `cci(String, int)` |
| `clamp` | `clamp(String, Number, Number)` · `clamp(String, String, Number, Number)` |
| `diff` | `diff(String, String)` · `diff(String, String, String)` |
| `distance` | `distance(String, String)` · `distance(String, String, String)` |
| `distanceMa` | `distanceMa(String)` · `distanceMa(String, String)` |
| `ema` | `ema(int)` · `ema(String, int)` · `ema(String, String, int)` |
| `equal` | `equal(String, String, Number)` · `equal(String, String, Number, String)` · `equal(String, String, Number, String, String)` |
| `gain` | `gain(String)` · `gain(String, String)` · `gain(String, String, boolean)` |
| `greatOrEqual` | `greatOrEqual(String, String, Number)` · `greatOrEqual(String, String, Number, String)` · `greatOrEqual(String, String, Number, String, String)` |
| `greatThan` | `greatThan(String, String, Number)` · `greatThan(String, String, Number, String)` · `greatThan(String, String, Number, String, String)` |
| `lessOrEqual` | `lessOrEqual(String, String, Number)` · `lessOrEqual(String, String, Number, String)` · `lessOrEqual(String, String, Number, String, String)` |
| `lessThan` | `lessThan(String, String, Number)` · `lessThan(String, String, Number, String)` · `lessThan(String, String, Number, String, String)` |
| `loss` | `loss(String)` · `loss(String, String)` · `loss(String, String, boolean)` |
| `macd` | `macd()` · `macd(String)` · `macd(String, int, int)` · `macd(String, String, int, int)` |
| `max` | `max(String)` · `max(String, String)` |
| `min` | `min(String)` · `min(String, String)` |
| `mul` | `mul(String, Number)` · `mul(String, String)` · `mul(String, String, Number)` · `mul(String, String, String)` |
| `notEqual` | `notEqual(String, String, Number)` · `notEqual(String, String, Number, String)` · `notEqual(String, String, Number, String, String)` |
| `percentChange` | `percentChange(String)` · `percentChange(String, String)` |
| `rateChange` | `rateChange(String)` · `rateChange(String, String, boolean)` |
| `round` | `round(String, int)` · `round(String, String, int)` |
| `rsi` | `rsi(int)` · `rsi(int, boolean)` · `rsi(String, int, boolean)` |
| `sma` | `sma(int)` · `sma(String, int)` · `sma(String, String, int)` · `sma(String, int, boolean)` |
| `stochRsi` | `stochRsi(int)` · `stochRsi(String, int)` |
| `sum` | `sum(String)` · `sum(String, String)` |
| `wma` | `wma(int)` · `wma(String, int)` |
| `tema` | `tema(int)` · `tema(String, int)` |
| `hma` | `hma(int)` · `hma(String, int)` |
| `mma` | `mma(int)` · `mma(String, int)` · `mma(String, String, int)` |
| `kama` | `kama()` · `kama(int, int, int)` · `kama(String, int, int, int)` |
| `stdDev` | `stdDev(int)` · `stdDev(String, int)` · `stdDev(String, String, int)` |
| `variance` | `variance(int)` · `variance(String, int)` · `variance(String, String, int)` |
| `volatility` | `volatility(int)` · `volatility(String, int)` |
| `percentVolatility` | `percentVolatility(int)` · `percentVolatility(String, int)` |
| `bollingerPercentB` | `bollingerPercentB()` · `bollingerPercentB(int)` · `bollingerPercentB(int, Number)` · `bollingerPercentB(String, int, Number)` |
| `atr` | `atr()` · `atr(int)` · `atr(String, int)` |
| `isEqual` | `isEqual(String, String, Number)` |
| `isNotEqual` | `isNotEqual(String, String, Number)` |
| `isGreatThan` | `isGreatThan(String, String, Number)` |
| `isGreatOrEqual` | `isGreatOrEqual(String, String, Number)` |
| `isLessThan` | `isLessThan(String, String, Number)` |
| `isLessOrEqual` | `isLessOrEqual(String, String, Number)` |

A call whose arguments match none of them is rejected with the forms that do exist: `ema(1, 2, 3)` answers that its forms are `ema(int)`,
`ema(String, int)` and `ema(String, String, int)`. The methods that take a function (`predicate`, `fun`, `decorate`,
`periodCount`, `isTrue`) and `conditional`, which takes a function and indicators as objects, can only be written in Java.
`clamp` has no form with a predicate in QTScript: its forms are `clamp(String, Number, Number)` and
`clamp(String, String, Number, Number)`; the forms with a predicate are Java only. To
compare an indicator with a number, use `equal`, `notEqual`, `greatThan`, `greatOrEqual`, `lessThan` or `lessOrEqual`. To read the
comparison as true or false inside a `{ }` body, use `isEqual`, `isNotEqual`, `isGreatThan`, `isGreatOrEqual`, `isLessThan` or
`isLessOrEqual`: see "A condition: `isValue`".

Called with no name of its own, the newer ones register `atr14`, `wma5`, `tema4`, `hma6`, `mma7`, `kama10_2_30`,
`stdDev5`, `variance5`, `vol5` (`volatility`), `pvol5` (`percentVolatility`) and `pctB20_2` (`bollingerPercentB`); a whole
multiplier drops its decimal part, as in `bollinger`.

`atr` reads whole bars, like the pro indicators do: use it in a `kline` strategy. On a `ticker` strategy its values are not
the bar's and mean nothing.

**A name that is not on the list, and that no `uses` line brings in (next section), is rejected as `unknown indicator
'<name>'`.** `zscore` is among the names that answer this way, and so are `adx` and `kurtosis` unless the file
brings them in with `uses`. So is `value("name")`, which reads an indicator inside a `{ }` body and has no meaning on a
`setup:` line.

**`setup:` is the one place indentation matters.** Its body is the indented lines that follow it,
and the first line back at column 0 ends the section.

The value indicators are registered for you, before your lines: `price` on ticker; `price` (the
close) plus `open`, `high`, `low`, `close` and `volume` on kline; `rate` on funding — where there is
no price at all, only the rate.

## The global store: `$globalStore`

`store` is one instrument's. State that belongs to the strategy as a whole (a count across every instrument, a flag that a command sets)
goes in `$globalStore`: one store for the strategy, the same object in every window of every instrument and in the hooks. It is in
scope in a window body, in `onCommand { }`, in `onAttach { }` and in `onDetach { }`, and it is a namespace of its own: a key set through
it is never seen through `store` or `getStateStore("<symbol>")`. It is not in scope in `init { }` or `instruments { }` (a compile error
says so), and it is memory: a restart empties it.

```
setup:
  rsi(14) window m5 {
    if (actual < 30 && !$globalStore.is("long")) {
      $globalStore.set("long");
      emitBuy(price);
    }
  }
```

## The pro indicators: `uses`

The pro indicators are not in the list above. A file brings them in with a `uses` line, and then calls them in `setup:` by
their bare name, like any other indicator.

- `uses pro.*` brings in all seventy-six. `uses pro.adx, pro.ichimoku` brings in only those. Several `uses` lines add up.
  Write them with `param` and `instruments`, before `setup:`.
- Only the names that a `uses` line brings in are pro. With `uses pro.obv`, a call to `adx(14)` is still `unknown
  indicator 'adx'`, reported on the line of the call. The builder's own names (`ema`, `rsi` and the rest of the list
  above) are never pro.
- `pro` is the only set there is. `uses` is a reserved word: a file cannot have a `param` or a section called `uses`.
- Thirty-six of the seventy-six pro indicators read whole bars (the last column of the table says which), so use them in a
  `kline` strategy. On a `ticker` strategy their values are not the bar's and mean nothing, and validating or running the
  strategy returns an engine notice that says so. The other forty read the close, so they mean something on a `ticker`
  strategy and raise no notice.
- A pro line is an ordinary `setup:` line: one call per line, with a window after it as usual.
- Backtests, sweeps (walk-forward included), validation (`POST /strategy/{id}/validate`) and live runs run the pro
  indicators.

| Indicator | Forms | Registers, with the default arguments | Also registers | Reads |
|---|---|---|---|---|
| `acceleratorOscillator` | `acceleratorOscillator()` · `acceleratorOscillator(String)` · `acceleratorOscillator(String, boolean)` | `acc` |  | bars |
| `adaptiveFisherTransform` | `adaptiveFisherTransform()` · `adaptiveFisherTransform(String)` · `adaptiveFisherTransform(int, int, int)` · `adaptiveFisherTransform(String, int, int, int)` | `afisher10_5_20` |  | close |
| `adl` | `adl()` · `adl(String)` | `adl` |  | bars |
| `adx` | `adx()` · `adx(int)` · `adx(String, int)` | `adx14` | `adx14PlusDI` · `adx14MinusDI` | bars |
| `alma` | `alma(int)` · `alma(String, int)` · `alma(String, int, double, double)` | `alma14`, from `alma(14)` (no form without arguments) |  | close |
| `aroon` | `aroon()` · `aroon(String)` · `aroon(int)` · `aroon(String, int)` | `aroon25` | `aroon25Up` · `aroon25Down` | bars |
| `autocorrelation` | `autocorrelation(int)` · `autocorrelation(String, int)` | `acf14`, from `autocorrelation(14)` (no form without arguments) |  | close |
| `awesomeOscillator` | `awesomeOscillator()` · `awesomeOscillator(String)` · `awesomeOscillator(int, int)` · `awesomeOscillator(String, int, int)` · `awesomeOscillator(String, int, int, boolean)` | `ao5_34` |  | bars |
| `balanceOfPower` | `balanceOfPower()` · `balanceOfPower(String)` | `bop` |  | bars |
| `bullBearPower` | `bullBearPower()` · `bullBearPower(String)` · `bullBearPower(int)` · `bullBearPower(String, int)` | `bbp13` | `bbp13Bull` · `bbp13Bear` | bars |
| `calmarRatio` | `calmarRatio(int)` · `calmarRatio(String, int)` · `calmarRatio(String, int, double)` | `calmar14`, from `calmarRatio(14)` (no form without arguments) |  | close |
| `chaikinOscillator` | `chaikinOscillator()` · `chaikinOscillator(String)` · `chaikinOscillator(int, int)` · `chaikinOscillator(String, int, int)` | `chaikin3_10` |  | bars |
| `chandeForecastOscillator` | `chandeForecastOscillator()` · `chandeForecastOscillator(String)` · `chandeForecastOscillator(int)` · `chandeForecastOscillator(String, int)` | `cfo14` |  | close |
| `chandeKrollStop` | `chandeKrollStop()` · `chandeKrollStop(String)` · `chandeKrollStop(int, double, int, int)` · `chandeKrollStop(String, int, double, int, int)` | `cks10_1_9_9` | `cks10_1_9_9StopShort` | bars |
| `chandelierExit` | `chandelierExit()` · `chandelierExit(String)` · `chandelierExit(int, double)` · `chandelierExit(String, int, double)` | `chand22_3` | `chand22_3ShortExit` | bars |
| `choppinessIndex` | `choppinessIndex()` · `choppinessIndex(String)` · `choppinessIndex(int)` · `choppinessIndex(String, int)` | `chop14` |  | bars |
| `cmf` | `cmf()` · `cmf(int)` · `cmf(String, int)` | `cmf20` |  | bars |
| `cmo` | `cmo()` · `cmo(String)` · `cmo(int)` · `cmo(String, int)` | `cmo14` |  | close |
| `connorsRsi` | `connorsRsi()` · `connorsRsi(String)` · `connorsRsi(int, int, int)` · `connorsRsi(String, int, int, int)` · `connorsRsi(String, int, int, int, boolean)` | `crsi3_2_100` |  | close |
| `coppockCurve` | `coppockCurve()` · `coppockCurve(String)` · `coppockCurve(int, int, int)` · `coppockCurve(String, int, int, int)` | `coppock14_11_10` |  | close |
| `dema` | `dema(int)` · `dema(String, int)` | `dema14`, from `dema(14)` (no form without arguments) |  | close |
| `detrendedPriceOscillator` | `detrendedPriceOscillator()` · `detrendedPriceOscillator(String)` · `detrendedPriceOscillator(int)` · `detrendedPriceOscillator(String, int)` | `dpo20` |  | close |
| `donchianChannel` | `donchianChannel()` · `donchianChannel(String)` · `donchianChannel(int)` · `donchianChannel(String, int)` | `donch20` | `donch20Upper` · `donch20Lower` | bars |
| `easeOfMovement` | `easeOfMovement()` · `easeOfMovement(String)` · `easeOfMovement(int)` · `easeOfMovement(String, int)` | `eom14` |  | bars |
| `efficiencyRatio` | `efficiencyRatio()` · `efficiencyRatio(String)` · `efficiencyRatio(int)` · `efficiencyRatio(String, int)` | `er10` |  | close |
| `elderForceIndex` | `elderForceIndex()` · `elderForceIndex(String)` · `elderForceIndex(int)` · `elderForceIndex(String, int)` | `efi13` |  | bars |
| `envelopes` | `envelopes()` · `envelopes(String)` · `envelopes(int, double)` · `envelopes(String, int, double)` | `env20_2.5` | `env20_2.5Upper` · `env20_2.5Lower` | close |
| `ewmaVolatility` | `ewmaVolatility()` · `ewmaVolatility(String)` · `ewmaVolatility(double)` · `ewmaVolatility(String, double)` · `ewmaVolatility(String, double, double)` | `ewma0.94` |  | close |
| `exactStdDev` | `exactStdDev(int)` · `exactStdDev(String, int)` · `exactStdDev(String, int, boolean)` | `xstd14`, from `exactStdDev(14)` (no form without arguments) |  | close |
| `exactVariance` | `exactVariance(int)` · `exactVariance(String, int)` · `exactVariance(String, int, boolean)` | `xvar14`, from `exactVariance(14)` (no form without arguments) |  | close |
| `fisherTransform` | `fisherTransform()` · `fisherTransform(String)` · `fisherTransform(int)` · `fisherTransform(String, int)` | `fisher10` |  | close |
| `frama` | `frama()` · `frama(String)` · `frama(int)` · `frama(String, int)` | `frama20` |  | close |
| `garmanKlass` | `garmanKlass(int)` · `garmanKlass(String, int)` · `garmanKlass(String, int, double)` | `gk14`, from `garmanKlass(14)` (no form without arguments) |  | bars |
| `hurstExponent` | `hurstExponent(int)` · `hurstExponent(String, int)` | `hurst14`, from `hurstExponent(14)` (no form without arguments) |  | close |
| `ichimoku` | `ichimoku()` · `ichimoku(String)` · `ichimoku(int, int, int)` · `ichimoku(String, int, int, int)` | `ichi9_26_52` | `ichi9_26_52Kijun` · `ichi9_26_52SenkouA` · `ichi9_26_52SenkouB` · `ichi9_26_52Chikou` | bars |
| `keltnerChannel` | `keltnerChannel()` · `keltnerChannel(String)` · `keltnerChannel(int, int, double)` · `keltnerChannel(String, int, int, double)` | `kc20_10_1.5` | `kc20_10_1.5Upper` · `kc20_10_1.5Lower` | bars |
| `klingerOscillator` | `klingerOscillator()` · `klingerOscillator(String)` | `klinger` | `klingerSignal` | bars |
| `knowSureThing` | `knowSureThing()` · `knowSureThing(String)` · `knowSureThing(String, int[], int[], double[], int)` · `knowSureThing(String, int[], int[], double[], int, boolean)` | `kst` | `kstSignal` | close |
| `kurtosis` | `kurtosis(int)` · `kurtosis(String, int)` | `kurt14`, from `kurtosis(14)` (no form without arguments) |  | close |
| `leastSquaresMovingAverage` | `leastSquaresMovingAverage()` · `leastSquaresMovingAverage(String)` · `leastSquaresMovingAverage(int)` · `leastSquaresMovingAverage(String, int)` | `lsma25` |  | close |
| `linearRegressionSlope` | `linearRegressionSlope(int)` · `linearRegressionSlope(String, int)` | `lrs14`, from `linearRegressionSlope(14)` (no form without arguments) | `lrs14Intercept` | close |
| `massIndex` | `massIndex()` · `massIndex(String)` · `massIndex(int, int)` · `massIndex(String, int, int)` | `mass25_9` |  | bars |
| `maxDrawdown` | `maxDrawdown()` · `maxDrawdown(String)` | `maxDd` | `maxDdCurrent` | close |
| `mcGinleyDynamic` | `mcGinleyDynamic()` · `mcGinleyDynamic(String)` · `mcGinleyDynamic(int)` · `mcGinleyDynamic(String, int)` | `mcg14` |  | close |
| `mfi` | `mfi()` · `mfi(int)` · `mfi(String, int)` | `mfi14` |  | bars |
| `momentum` | `momentum()` · `momentum(String)` · `momentum(int)` · `momentum(String, int)` | `mom10` |  | close |
| `natr` | `natr(int)` · `natr(String, int)` | `natr14`, from `natr(14)` (no form without arguments) |  | bars |
| `negativeVolumeIndex` | `negativeVolumeIndex()` · `negativeVolumeIndex(String)` | `nvi` |  | bars |
| `obv` | `obv()` · `obv(String)` | `obv` |  | bars |
| `omegaRatio` | `omegaRatio(int)` · `omegaRatio(String, int)` · `omegaRatio(String, int, double)` | `omega14`, from `omegaRatio(14)` (no form without arguments) |  | close |
| `parabolicSar` | `parabolicSar()` · `parabolicSar(String)` · `parabolicSar(double, double)` · `parabolicSar(String, double, double)` | `psar0.02_0.2` |  | bars |
| `parkinson` | `parkinson(int)` · `parkinson(String, int)` · `parkinson(String, int, double)` | `park14`, from `parkinson(14)` (no form without arguments) |  | bars |
| `pvt` | `pvt()` · `pvt(String)` | `pvt` |  | bars |
| `realizedVolatility` | `realizedVolatility(int)` · `realizedVolatility(String, int)` · `realizedVolatility(String, int, double)` | `rvol14`, from `realizedVolatility(14)` (no form without arguments) |  | close |
| `relativeVigorIndex` | `relativeVigorIndex()` · `relativeVigorIndex(String)` · `relativeVigorIndex(int)` · `relativeVigorIndex(String, int)` · `relativeVigorIndex(String, int, boolean)` | `rvgi10` |  | bars |
| `relativeVolatilityIndex` | `relativeVolatilityIndex()` · `relativeVolatilityIndex(String)` · `relativeVolatilityIndex(int, int)` · `relativeVolatilityIndex(String, int, int)` | `rvi10_14` |  | close |
| `roc` | `roc()` · `roc(String)` · `roc(int)` · `roc(String, int)` | `roc12` |  | close |
| `rogersSatchell` | `rogersSatchell(int)` · `rogersSatchell(String, int)` · `rogersSatchell(String, int, double)` | `rs14`, from `rogersSatchell(14)` (no form without arguments) |  | bars |
| `rollingPercentile` | `rollingPercentile(int, double)` · `rollingPercentile(String, int, double)` | `pctl14_0.5`, from `rollingPercentile(14, 0.5)` (no form without arguments) | `pctl14_0.5Median` · `pctl14_0.5Min` · `pctl14_0.5Max` | close |
| `sharpeRatio` | `sharpeRatio(int)` · `sharpeRatio(String, int)` · `sharpeRatio(String, int, double)` · `sharpeRatio(String, int, double, double)` | `sharpe14`, from `sharpeRatio(14)` (no form without arguments) |  | close |
| `simpleLinearRegression` | `simpleLinearRegression(int)` · `simpleLinearRegression(String, int)` | `slr14`, from `simpleLinearRegression(14)` (no form without arguments) | `slr14Intercept` · `slr14RSquared` · `slr14StandardError` | close |
| `skewness` | `skewness(int)` · `skewness(String, int)` | `skew14`, from `skewness(14)` (no form without arguments) |  | close |
| `sortinoRatio` | `sortinoRatio(int)` · `sortinoRatio(String, int)` · `sortinoRatio(String, int, double)` · `sortinoRatio(String, int, double, double)` | `sortino14`, from `sortinoRatio(14)` (no form without arguments) |  | close |
| `stochasticOscillator` | `stochasticOscillator()` · `stochasticOscillator(String)` · `stochasticOscillator(int, int, int)` · `stochasticOscillator(String, int, int, int)` · `stochasticOscillator(String, int, int, int, boolean)` | `stoch14_3_3` | `stoch14_3_3D` | bars |
| `superTrend` | `superTrend()` · `superTrend(String)` · `superTrend(int, double)` · `superTrend(String, int, double)` | `st10_3` | `st10_3Upper` · `st10_3Lower` | bars |
| `tailRatio` | `tailRatio(int)` · `tailRatio(String, int)` · `tailRatio(String, int, double, double)` | `tail14`, from `tailRatio(14)` (no form without arguments) |  | close |
| `trix` | `trix()` · `trix(String)` · `trix(int)` · `trix(String, int)` | `trix15` |  | close |
| `trueStrengthIndex` | `trueStrengthIndex()` · `trueStrengthIndex(String)` · `trueStrengthIndex(int, int)` · `trueStrengthIndex(String, int, int)` | `tsi25_13` |  | close |
| `ulcerIndex` | `ulcerIndex(int)` · `ulcerIndex(String, int)` | `ulcer14`, from `ulcerIndex(14)` (no form without arguments) |  | close |
| `ultimateOscillator` | `ultimateOscillator()` · `ultimateOscillator(String)` | `uo` |  | bars |
| `valueAtRisk` | `valueAtRisk(int)` · `valueAtRisk(String, int)` · `valueAtRisk(String, int, double)` · `valueAtRisk(String, int, double, double)` | `valRisk14`, from `valueAtRisk(14)` (no form without arguments) |  | close |
| `vortex` | `vortex()` · `vortex(String)` · `vortex(int)` · `vortex(String, int)` | `vortex14` | `vortex14ViPlus` · `vortex14ViMinus` | bars |
| `vwap` | `vwap()` · `vwap(String)` | `vwap` |  | bars |
| `williamsR` | `williamsR()` · `williamsR(String)` · `williamsR(int)` · `williamsR(String, int)` | `willr14` |  | bars |
| `yangZhang` | `yangZhang(int)` · `yangZhang(String, int)` · `yangZhang(String, int, double)` | `yz14`, from `yangZhang(14)` (no form without arguments) |  | bars |
| `zScore` | `zScore(int)` · `zScore(String, int)` | `zscore14`, from `zScore(14)` (no form without arguments) |  | close |

`Reads` says what the indicator is given: `bars` are whole bars (open, high, low, close, volume), `close` is the close of the bar, or the
last price on a `ticker` strategy. A row that says "no form without arguments" has no call with nothing in the parentheses: the id shown
is the one the call written there registers.

Five of them, `knowSureThing`, `acceleratorOscillator`, `awesomeOscillator`, `relativeVigorIndex` and `stochasticOscillator`, smooth with
moving averages by default. Their form with a `boolean` at the end keeps the discrete averages instead when the value is `true`, and `false`
is the default. `connorsRsi` smooths its two RSIs with Wilder's averages by default; its form with a `boolean` at the end takes Cutler's simple averages instead when
the value is `true`, and `false` is the default. In its percent rank it counts only the values strictly less than the current one.

The `double` of the four volatility estimators is the annualization factor. With other arguments the name follows the same
pattern: `mfi(20)` registers `mfi20`, `kurtosis(30)` registers `kurt30`, `ichimoku(7, 22, 44)` registers `ichi7_22_44`, and
`superTrend(10, 2.5)` registers `st10_2.5` (a whole multiplier loses its decimal: `superTrend(7, 3)` registers `st7_3`).
With a name as the first argument the indicator registers under that name, and the other indicators it registers take it
as their prefix: `adx("trend", 14)` registers `trend`, `trendPlusDI` and `trendMinusDI`.

Some of them register more than one indicator under one name, as `bollinger` does (see "A window on a call that publishes
several names" under Windows). A window written on such a line attaches to the main
one, so `actual` is its value, and the body reads the others with `value($indicator + "<suffix>")`, using the suffixes of
the last column. `$indicator` is the name the window is attached to, so it also works when you gave the indicator a name
of your own. The main one of `adx` is the ADX, that of `superTrend` is the SuperTrend line, and that of `ichimoku` is the Tenkan line.

This reads the ADX with the two directional lines beside it:

```qtscript
strategy "ADX trend" kline
uses pro.adx

param adxLevel = 25 "ADX level"

setup:
  ema(20)
  atr(14)
  adx(14) window m1 {
    if (actual > adxLevel && value("adx14PlusDI") > value("adx14MinusDI")) emitBuy(close);
    if (actual > adxLevel && value("adx14PlusDI") < value("adx14MinusDI")) emitSell(close);
  }
```

`references/examples.md` has one that brings in all of them and uses bands and a cloud.

A file that brings in only `obv` and then calls `adx(14)` does not compile. The line of the call is rejected with
`unknown indicator 'adx'`:

```qtscript
uses pro.obv

setup:
  adx(14)
```

A `uses` line that is not well formed is rejected, against your file like the other errors of QTScript, with one of
these messages:

- `uses needs the indicators to bring in: uses pro.* or uses pro.adx, pro.ichimoku`, when nothing follows `uses`.
- `expected pro.* or pro.<indicator>, found 'pro'`, for `uses pro`.
- `unknown set 'ta': the only set is pro`, for a set that does not exist.
- `unknown pro indicator 'zscore': the pro indicators are acceleratorOscillator, adaptiveFisherTransform, adl, adx, …, yangZhang, zScore`,
  for a member that does not exist. The message lists every pro indicator (it is cut here), and the names are case-sensitive:
  the valid one is `zScore`, with a capital `S`, not `zscore`.
- `expected pro.* or pro.<indicator> here`, for a comma with nothing after it, as in `uses pro.adx,`.
- `expected pro.* or pro.<indicator>, found 'pro.adx pro.obv'`, for two members with no comma between them.

### The pro indicators and your plan

The pro indicators come with the Pro and Elite plans (your plan is the `tier` that `GET /account` returns).
Registering a strategy that uses them is accepted on every plan; what a plan without them cannot do is run it.

- **`POST /strategy` says what the strategy needs.** The answer carries `requires`, a list: `["indicators.pro"]` when the
  strategy uses the pro indicators and `[]` when it does not. `GET /strategy/{strategyId}` does not show it.
- **A plan that does not include them is refused with `402 Payment Required`**, without a `Retry-After` header, since waiting
  does not change the plan. That is the answer to validating the strategy, to starting a backtest with it, to starting a
  sweep with it (walk-forward included) and to starting a live run with it. The message names the first pro indicator the
  strategy asks for, the line of your file and your plan (on the Basic plan it ends `your plan: basic`). The body is the usual
  error, with `retryable` set to `false`, so a client that retries on `retryable` does not retry this one. When the platform
  has a page where you change plan, the body also carries its address as `upgradeUrl`; no other error does:

```json
{"code": 402, "message": "strategy uses pro indicators (pro.adx, QTScript line 7); your plan: free", "retryable": false, "upgradeUrl": "https://example.com/upgrade"}
```

## Windows — where the logic goes

A window fires when its period closes, not on every tick, and wraps one source indicator. Five ways
to write one:

```qtscript
setup:
  rsi(14) window m1 { … }        // inline, attached to the indicator this line registers
  rsi(33) window Oversold        // same, but the body is a named section below
  window price m5 { … }          // inline, attached to an indicator by name
  window ema12 Trend             // by name, body in a named section

window Oversold m1 { … }         // a named section, at column 0
Trend s5 { … }                   // the `window` keyword is optional here
```

**Period** is a `WindowTime` member — `s1 s5 s10 s30 m1 m3 m5` — or a bare integer meaning seconds
(`window 900 { … }`). No quotes and no units: write `s1`, not `1s`. Omitted, it is `s1`. A reference
to a named section takes that section's period.

A section named `Main` that nothing references is attached to the primary value (`price`, or `rate`
on funding), which makes the shortest useful file:

```qtscript
strategy Simple

Main m1 {
  if (actual > prev) emitBuy(price);
}
```

**The window gives you the previous value.** A window fires when its period closes, so `prev` is the
value the indicator had when the **previous** window closed and `actual` is its value now — the `close[1]`
of other tools. A crossing, or anything else that compares one close with the one before, needs nothing
kept in the `store`: the previous value is already in scope. Entering when the RSI climbs back through a
level, once, on the window where it happens:

```qtscript
strategy "RSI re-entry"

param level = 30 "Level to climb back through"

setup:
  rsi(14) window m1 {
    if (prev < level && actual >= level) emitBuy(price);
  }
```

On a `kline` strategy a window on `close` hands you the previous bar's close as `prev`, which is what the
true range needs next to the bar's own `high` and `low`:

```qtscript
strategy "True range" kline

setup:
  window close m1 {
    double trueRange = Math.max(high - low, Math.max(Math.abs(high - prev), Math.abs(low - prev)));
    emitInfo("trueRange", trueRange);
  }
```

The first time a window fires there is no earlier window to compare with: `prev` is the value the
indicator had when that first window opened. A rule that needs two real closes should let the first firing
pass, and an indicator with a warm-up period, such as an RSI or an EMA, has not settled in its first
windows either. Keep the `store` for what a window cannot hand you: a flag, a counter, a value from
several windows ago.

**A window on a call that publishes several names.** `bollinger(20, 2)` registers three indicators
under one name: the middle band, `blgr20_2`, and the outer bands, that name followed by `Upper` and
`Lower`. The inline postfix form attaches to the middle band, so `bollinger(20, 2) window m1 { … }`
works and `actual` is the middle band's value. The by-name form, `window blgr20_2 m1 { … }`, is the
same window.

**`$indicator` is the name of the indicator the window is attached to**, as a `String` (`"ema12"` on
`ema(12) window m1 { … }`, `"price"` on a `Main`, `"rate"` on funding). It is how a body reaches the
outer bands that its own line registered, and what tells a named section apart when it is attached to
several indicators (each time it fires it sees the one that fired):

```qtscript
setup:
  bollinger(20, 2) window m1 {
    if (price > value($indicator + "Upper")) emitSell(price);
    if (price < value($indicator + "Lower")) emitBuy(price);
  }
```

The `$` marks a name QTScript provides, so the names you declare cannot start with one.

**A window on a name that is not registered** (`window nosuch m1 { … }`) is not rejected when you
register the source: whether the name exists can depend on your `param`s and on indicators registered
from Java. It is found when the strategy is validated (see "When something is wrong").

### Inside a body

Your Java, plus what is already in scope:

| In scope | What it is |
|---|---|
| `actual`, `prev` | the window's new value and the one it had when the previous window closed |
| `$indicator` | the name of the indicator this window is attached to, as a `String` |
| `store` | the per-instrument `StateStore`, shared by every window of that instrument |
| `$globalStore` | the strategy's own `StateStore`, for what belongs to no single instrument (see "The global store") |
| `price` (ticker), `price open high low close volume` (kline), `rate` (funding) | the current values, as plain variables |
| `value("name")` | any other indicator's current value |
| `isValue("name")` | whether an indicator has a value that is not 0, `false` until it has one (see "A condition: `isValue`") |
| `emitBuy(price)`, `emitSell(price)`, `emitInfo(key, values…)`, `emitSignal(signal)` | signal emission |
| `createBuySignal(price)`, `createSellSignal(price)` | a signal to configure before you emit it (see "Configuring an order before emitting it") |
| `BuySignal`, `SellSignal`, `MarketHintSignal`, `OrderKind` | the types of those signals and of their order kind (`OrderKind.limit`, `OrderKind.market`), with no import |
| `emitBuy(price, sizePercent)`, `emitSell(price, sizePercent)` | the same, with a size (see "Sizing") |
| `indicators`, `instrument`, `strategy` | the listener's own fields |
| `getPrevInstant()`, `getCurrInstant()`, `getEngineVersion()` | the closing window's boundaries, the running engine |

Every `param` is readable by name, and nothing needs importing: the packages a strategy is allowed
to use are already in scope.

### Configuring an order before emitting it

`emitBuy(price)` and `emitSell(price)` send a market order. To send a limit order, or to arm a protective stop
with the entry, create the signal, set its options and pass it to `emitSignal` exactly once:

```
BuySignal buy = createBuySignal(close * 0.995);
buy.setOrderKind(OrderKind.limit);
buy.setStopPrice(close * 0.97);
emitSignal(buy);
```

The options are the ones of the Java strategy API (`setOrderKind`, `setMaxTries`, `setFlags`, `setSellPercent`,
`setStopPrice`, `setStopLimitPrice`, `setTrailPercent`, `setStopCondition`; see "Configuring an order before emitting
it" in the `qtsurfer-java-strategy` skill), and the signal types and `OrderKind` need no import. In Java the same
code needs `import com.wualabs.qtsurfer.engine.strategy.event.signal.MarketHintSignal.OrderKind;`.

### A condition: `isValue`

A comparison that a body reads as true or false is written on a `setup:` line with `isEqual`, `isNotEqual`, `isGreatThan`,
`isGreatOrEqual`, `isLessThan` or `isLessOrEqual`. Each takes three arguments: the name it registers, the indicator it reads, and
the number it compares with. `isLessThan("oversold", "rsi14", 30)` registers `oversold`, which holds while `rsi14` is below 30.

In a body, `isValue("oversold")` is `true` when the condition holds and `false` when it does not. It is `false` too until `rsi14` has
a value, and in that stretch `value("oversold")` can already read 1: read a condition with `isValue`. `isValue` takes the name of
any indicator, not only a condition, and is `true` when the indicator has a value and that value is not 0.

```qtscript
strategy "Oversold touch"

setup:
  rsi(14)
  isLessThan("oversold", "rsi14", 30)
  window oversold m1 {
    if (isValue("oversold") && !store.is("long")) {
      store.set("long");
      emitBuy(price);
    }
    if (!isValue("oversold") && store.is("long")) {
      store.unset("long");
      emitSell(price);
    }
  }
```

`isTrue`, which takes a function, can only be written in Java: see "Conditions and `isValue`" in the Java skill.

### Signals with fields, and `var`

`emitInfo(key, values…)` covers a key and a few values. A signal with named fields is built, filled and emitted. In `onAttach { }` and
`onDetach { }` the instrument is the attachment's, so you hand it over (`$context.getInstrument(0)` is its symbol,
`$context.instrumentList().get(0)` the `Instrument` that `createInfoStrategySignal` takes):

```qtscript
onAttach {
  var signal = createInfoStrategySignal($context.instrumentList().get(0));
  signal.set("event", "attached");
  signal.set("attachment", $context.getId());
  emitSignal(signal);
}
```

Write `var`, here and for anything else a body only holds on to (an indicator, a value read from a store): the type is whatever the
call returns, and nothing has to name it. A body has no import line, so spelling a type by hand would mean its whole package path
(`com.wualabs.qtsurfer.engine…`), which is noise and breaks the day the class moves to another package. A window body does not need
any of this for a plain note: `emitInfo(key, values…)` already knows its instrument.

### Keeping state between windows: `store`

A body runs once per closed window and keeps nothing between runs: what one window has to tell the next
goes in `store`. Each instrument has its own, shared by all its windows, and it is memory: a restart
empties it. A key holds one of four kinds of state; use one kind per key.

| Kind | Write | Read | Notes |
|---|---|---|---|
| A value | `store.setState("entry", close)` | `(Double) store.getState("entry", 0.0)` | a number, a string or a boolean; `has(key)` says whether it was written, `clear(key)` forgets it |
| A flag | `store.set("long")`, `store.unset("long")` | `store.is("long")` | `false` until it is set |
| A counter | `store.inc("bars")`, `store.dec("bars")` | the `int` they return | starts at 0; `reset("bars")` puts it back |
| A sum | `store.add("vol", volume)` | the `double` it returns | starts at 0; `reset("vol")` puts it back |

- **Read a value with a cast and a default**: `(Double) store.getState("entry", 0.0)`,
  `(Integer) store.getState("since", 0)`, `(Boolean) store.getState("armed", false)`. `getState` is
  generic, and the platform compiles with a small, fast compiler first, which does not infer the type it
  returns: without the cast the file goes on to the full Java compiler, which is slower and has few slots
  (a busy one answers `The full Java compiler is busy, please retry`). The default covers the first
  window, when nothing was written yet: `getState(key)` alone gives `null`, and a `null` used as a number
  is a `NullPointerException` on the server.
- **Write a value with the type you read it as.** A value comes back as what was written:
  `store.setState("p", 0)` keeps an `Integer`, and reading it as `(Double)` is a `ClassCastException` on the
  server. Write `0.0` for a decimal, and use the same literal as the default.
- **One kind per key.** The four kinds share one map: a key written with `inc` holds a counter, and
  `(Integer) store.getState("bars", 0)` after `store.inc("bars")` is a `ClassCastException` on the server.
- **These are the methods a body needs, and the ones that run everywhere.** There is no `get`,
  `getDouble`, `getInt`, `getLong` or `getBoolean`, and `set` takes no number: a number is a value,
  written with `setState`. On the server the store also has `clear()` (every key), `getCounter`,
  `getAccumulator` and `getOrCreateState`; the Laboratory does not translate the last three.
- **Read a counter through what `inc` and `dec` return.** On the server `store.getCounter("bars").get()`
  also reads it without moving it, but not in the Laboratory. To look at a count without moving it in
  both, keep it as a value: `int since = (Integer) store.getState("since", 0) + 1;` then
  `store.setState("since", since);`.
- **Past values are several keys**, such as `"h" + (n % size)` for a ring of `size` slots with the position
  `n` kept as a value: example 11 in [references/examples.md](references/examples.md) keeps the highest
  high of the last N bars that way. An array or a `List` in the store works on the server but not in the
  Laboratory.

## Sizing

A strategy says when and which way, and may say how much of the account an entry takes. `emitBuy(price)` and
`emitSell(price)` carry a price and nothing else, and then the size of each entry is a setting of the run,
`entryPct` (formerly `percentAmountToLock`, still accepted): the share of the account's funds that an entry locks, in
percent, above 0 and up to 100, and never more than the balance that is free. Entries opened on one account lock the
same share each: with `10` on an account of 100, two open entries lock 10 each.

`emitBuy(price, sizePercent)` is the same call with a size of its own for that entry, in percent of the account's
funds, above 0 and up to 100 (a value outside that range is an error in the strategy). It wins over
`entryPct` for that entry, and it never locks more than the balance that is free:

```qtscript
emitBuy(price, 5);   // this entry takes 5% of the account's funds
```

`emitSell(price, sizePercent)` says how much of the open position that sell closes, in percent. It matters only in
multiple-long execution (`setExecutionMode(ExecutionMode.LONG_MULTI)`), where entries stack: each sell closes that
share of what is still open, so two sells of 50 close a half and then a half of the rest, three quarters in all. In
the default long execution a sell closes the position whatever size it carries.

Where it is given depends on the run: `baseConfig` for a backtest or a sweep, the `paper` block for a paper
live run. Left out, a backtest puts the whole free balance into each entry (all-in), and a live run's paper
account locks 10% when its pairs share one account (`accounts: currency`) and the whole free balance with an account
per instrument (`accounts: instrument`), as a backtest does. To see how a strategy behaves at another size, run it again with another
`entryPct`; the file does not change.

## What QTScript does not do

By design — and each one is a reason to write the strategy in Java instead, with the
`qtsurfer-java-strategy` skill:

- **No `update()`.** Windows are the model; a strategy that has to see every tick belongs in Java.
- **No cross-instrument logic.** Reading other instruments' indicators (the cross-instrument pattern
  in that skill) needs the full class.
- **No custom indicator classes**, no extra fields or methods beyond what the sections declare, and
  no multi-source strategies.
- **One class.** Anything that wants helper types is a Java strategy.

Switching is never a dead end: a `.qtscript` file is a Java class with the ceremony left out, so the
Java version of the same strategy is the template in the other skill with your bodies pasted in.

## When something is wrong

Compile errors are reported against **your** line and column, never the generated Java:

```text
Line 5, Column 13: incompatible types: java.lang.String cannot be converted to int
```

That covers both kinds of mistake: QTScript's own (an unknown section, a bad period, a duplicate
parameter, a malformed instrument pattern) and Java's, from inside a body. A failure while the
strategy is running is reported the same way, on the line the body came from:

```text
QTScript line 6: Index 2 out of bounds for length 1
```

**A `200` from registering means the source parsed and compiled, not that it will run.** Registering
does not set the strategy up, so what only shows when it does (a window on an indicator that is not
registered, for one) is found by **validating** it (`POST /strategy/{id}/validate`), which reports it
against your file the same way: `QTScript line 4: unknown indicator 'nosuch'`. Validate a strategy you
have just written before you run it.

Two more things to know:

- **Reserved names.** The keywords (`strategy`, `param`, `instruments`, `init`, `setup`, `window`,
  `kline`, `funding`, `onCommand`), the in-scope names above (`actual`, `prev`, `store`, `price`, `open`,
  `high`, `low`, `close`, `volume`, `rate`, `$indicator`, `$command`, …) and the engine's own property keys
  cannot be used as parameter names: a level is `rsiHigh`, not `high`. You are told which, and why, at
  compile time.
- **Size.** The source is capped at 32 KiB: a larger body is refused with `413` and the API's JSON
  error, which names the cap. A strategy is also compiled and stored as one class; a source large
  enough to exceed the platform's stored-class budget is refused when you register it, with the size
  in the message, rather than failing later.

## More

- [references/examples.md](references/examples.md) — worked strategies, one per data source.
- [references/patterns.md](references/patterns.md) — patterns that recur in strategies that have run for real, as complete
  files: a noise filtering chain, EMA distance analysis, trailing exits, a conditional stop-loss, re-entry protection, state
  shared between windows and a volatility gate.
- [references/indicators.md](references/indicators.md) — the indicators QTScript can call, the pro ones included, by group.
- [references/laboratory.md](references/laboratory.md) — QTScript in the Laboratory, in the browser: the subset
  of Java a body has there, and what of this file does not apply.
- The **`qtsurfer-java-strategy`** skill — the strategy API every body is written against: indicator
  catalogue, window listeners, `StateStore`, signal emission, and the Java route itself.
