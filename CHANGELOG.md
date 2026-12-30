# Changelog

All notable changes to the skills in this repository are documented here. Entries name the skill they
belong to; versions are per skill (see `.claude-plugin/marketplace.json`).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed 🔄

- **`qtsurfer-java-strategy` 1.9.3 and `qtsurfer-qtscript-strategy` 1.9.3: the size of each entry is `entryPct`.**
  It is the setting that was `percentAmountToLock`, in `baseConfig` and in the `paper` block. The old name is still accepted
  in a request; responses carry only the new one.

### Fixed 🐛

- **`qtsurfer-java-strategy` 1.9.2 and `qtsurfer-qtscript-strategy` 1.9.2: a value of notice data may be a number or a boolean.**
  The provider of a notice, or the `attachContext` of a backtest or a sweep, may send a text, a number or a boolean; the strategy always
  reads text (`37` as `"37"`, `1.50` as `"1.5"`, `true` as `"true"`). The skills said that values were read as they were sent.
- **`qtsurfer-java-strategy` 1.9.1 and `qtsurfer-qtscript-strategy` 1.9.1: the skills say what the published API guides say, and their examples compile.**
  Notice data and `attachContext` keys take letters of either case and keep it; `getData` and `hasData` find the exact key, two keys
  that differ only in case are a `400`, and `getDataKey` returns keys in ascending order of their characters (upper case first). A
  live run's paper account locks 10% by default only when its pairs share one account. In QTScript, the `strategy` header takes a
  quoted text or one identifier, the `unknown pro indicator` message lists every name and names are case-sensitive (`zScore`), and
  `clamp` has no form with a predicate. In Java, the Watcher has its imports, `createInfoSignal()` is shown inside a window
  listener, and the fragments that did not compile (engine version, activity, trailing exits, conditional stop-loss, re-entry,
  volatility gate, example 1) declare what they use. Six pro classes with no call on `Pro` are named as Java-only.

### Changed 🔄

- **`qtsurfer-java-strategy` 1.8.1 and `qtsurfer-qtscript-strategy` 1.8.1: from engine `1.0.0-alpha.44` an SMA is sliding and an RSI is Wilder's unless the strategy asks otherwise.**
  Earlier engines default to the discrete (block) SMA and to Cutler's RSI over those averages. The indicator references give both, say
  how to pass the flag so that a strategy means the same on either, and note that `volatility` and `percentVolatility` average the
  same way as the SMA. The Laboratory page says that it still has the earlier defaults.

### Added ✨

- **`qtsurfer-qtscript-strategy` 1.9.0 and `qtsurfer-java-strategy` 1.9.0: a backtest or a sweep can hand a strategy notice data.**
  A request's `attachContext` reaches the strategy's attach exactly as a notice's data does live: `$context.getData(key)` in QTScript,
  `context.getData(key)` in `onAttach` in Java; without it the data is empty, as before. Both skills gain the section "Notice data in a
  backtest or a sweep" with the same example (a strategy that does not enter above a risk score), and the sentences that said a
  backtest never has notice data now say what it has.

- **`qtsurfer-qtscript-strategy` 1.8.0 and `qtsurfer-java-strategy` 1.8.0: how a body configures an order before emitting it.**
  `createBuySignal(price)` and `createSellSignal(price)` give a signal to set `setOrderKind(OrderKind.limit)`, `setStopPrice` and the other
  options on before `emitSignal`. In QTScript `BuySignal`, `SellSignal`, `MarketHintSignal` and `OrderKind` are in scope with no import,
  and the skill gains the section and the two rows of the scope table; the Java skill gains the same section with its imports and the table
  of options, so both say the same thing.

- **`qtsurfer-qtscript-strategy` 1.8.0 and `qtsurfer-java-strategy` 1.8.0: a strategy can say how much of the account an entry takes, and the size of an entry is a share of the funds.**
  `emitBuy(price, sizePercent)` (QTScript, and Java inside a window listener) gives an entry a size of its own, in percent of the account's
  funds, above 0 and up to 100, which wins over the run's `percentAmountToLock` and never locks more than the free balance; a value
  outside the range is an error in the strategy. `emitSell(price, sizePercent)` says how much of the open position the sell closes and
  matters only in multiple-long execution (`LONG_MULTI`). At strategy-class level, in Java, the size is set with `setSizePercent(percent)` on
  the signal. The Sizing sections said an entry locks a percentage of the free balance; it locks that share of the funds, so with `10` on an
  account of 100 two open entries lock 10 each.

- **`qtsurfer-qtscript-strategy` 1.8.0 and `qtsurfer-java-strategy` 1.8.0: the strategy of a run reads the `data` of the notice that attached its source.**
  The `data` of a signal-channel notice reaches the strategy: `onAttach` (and `onDetach`) read it with `$context.getData(key)`, `hasData(key)`,
  `getDataCount()` and `getDataKey(i)` in QTScript, and the same four on the `StrategyContext` in Java. The values are the provider's text, as
  sent; an attachment that does not come from a notice, and a backtest, have none. Both skills carry the same example, a strategy that
  reads a score the provider sends, enters only the sources that pass its threshold, sizes the entry by the score and leaves on a target or
  a stop; it was compiled and run against the engine the platform runs, in QTScript with both compilers and in Java.

- **`qtsurfer-qtscript-strategy` 1.7.0: `references/patterns.md`, the pattern catalogue of the Java skill as complete QTScript files.**
  Nine files for seven patterns: the noise filtering chain, EMA distance analysis, the three trailing exits (midpoint, peak and EMA
  gain reset), a conditional stop-loss, re-entry protection with the `fail` state, state shared between windows, and a volatility
  gate. Each one is a whole `.qtscript` file that registers, validates and runs; where the Java version needs a function (`clamp`
  with a predicate, `conditional`), the QTScript one writes that stage in the body and keeps the average in the `store`. The file
  ends with the two Java patterns that have no QTScript version (cross-instrument and OPS-based activity) and why. Linked from
  "More" in the skill and from `AGENTS.md`.

- **`qtsurfer-qtscript-strategy` 1.6.1 and `qtsurfer-java-strategy` 1.7.1: a backtest stops where the strategy detaches, and a detach closes nothing.**
  A strategy that asks to leave its source (`detach();` in QTScript; `detach(instrument)`, `detach(context)` or a listener's `detach()` in Java) was
  ignored in a backtest; now a backtest, or a sweep run, stops reading there and ends `Completed` with the results of what it read, and `onDetach` is
  told `STRATEGY`. A detach closes and cancels nothing: a strategy that takes its profit sells first and detaches after, and both skills show it.

- **`qtsurfer-qtscript-strategy` 1.6.0 and `qtsurfer-java-strategy` 1.7.0: conditions, `isEqual` to `isLessOrEqual`, and `isValue`.**
  A comparison that a body reads as true or false is written on a `setup:` line with `isEqual`, `isNotEqual`, `isGreatThan`,
  `isGreatOrEqual`, `isLessThan` or `isLessOrEqual` (the name it registers, the indicator it reads, the number), and read with
  `isValue("name")`, `false` until the indicator has a value. The QTScript skill lists the six names and their forms and has a section
  "A condition: `isValue`" with a complete strategy; the Java skill has the same section for `setupIndicators` and
  `AbstractWindowListener`, and `isTrue`, which takes a function, stays Java-only.

- **`qtsurfer-qtscript-strategy` 1.5.1 and `qtsurfer-java-strategy` 1.6.1: build a signal with `var`, never with a qualified class name.**
  The QTScript skill listed `emitSignal(signal)` but never showed how to build a signal with fields inside a body, and a body has no
  import line, so the way out was the whole package path of the type. It now has a short section, "Signals with fields, and `var`", with
  the `onAttach` example, and the Java skill writes its two `InfoStrategySignal` examples with `var` and no import. Nothing about the
  platform changes: this is how the examples are written.

- **`qtsurfer-qtscript-strategy` 1.5.0 and `qtsurfer-java-strategy` 1.6.0: the instrument of a `dex` attach, a strategy that leaves a
  source, `$globalStore`, and the Connors RSI smoothing.** A `dex` source attaches with the pair its pool's candles carry (`Rocco/WETH`),
  and `onAttach` runs when the pool delivers its first candle, or at once with a stand-in instrument when the attach says
  `resolveInstrument: false`; every signal of a `dex` run carries the contract as `instrument.id`. A strategy can end a source by itself
  with `detach()` (QTScript: in a window, `onAttach` or `onDetach`; Java: `detach(instrument)`, `detach(context)`, or `detach()` in a
  window listener): the platform applies it before the next event, the attachment ends `DETACHED` with the reason `STRATEGY`, and a call
  from `onDetach` does nothing. The strategy's global store, `$globalStore` in QTScript and `getStateStore()` with no argument in Java, is
  a namespace apart from the `store` of an instrument. `connorsRsi` smooths its two RSIs with Wilder's averages by default and has a form
  with a `boolean` at the end that takes Cutler's simple averages (its values change from before). All in the words of the contract
  (0.128.63 to 0.128.66).

- **`qtsurfer-qtscript-strategy` 1.4.0 and `qtsurfer-java-strategy` 1.5.2: `uses pro.*` brings in all seventy-six pro indicators.**
  The QTScript skill had a table of twelve; it now has the table of the contract, with a row for each of the seventy-six: its forms,
  the indicator it registers and the others registered beside it, and whether it reads whole bars (thirty-six do) or the close
  (forty). It also says what the boolean at the end of five oscillators (`knowSureThing`, `acceleratorOscillator`,
  `awesomeOscillator`, `relativeVigorIndex`, `stochasticOscillator`) does: `true` keeps the discrete averages. The counts in the
  references of both skills say seventy-six, thirty-six and forty where they said twelve, eleven and one, and the skills no longer
  call the builder's indicators "free": the pro ones are the only ones marked. All in the words of the contract.

- **`qtsurfer-qtscript-strategy` 1.3.0 and `qtsurfer-java-strategy` 1.5.0: a strategy is told when a source is attached to its live
  run or detached from it.** A live run can start with no market-data source and wait, and have sources attached and
  detached by its owner while it runs. The QTScript skill has a new section on `onAttach { }` and `onDetach { }` (the
  `$context` accessors, what is and is not in scope, when each runs and when `onDetach` does not) and the Java skill a
  matching "Attached and detached sources" section on the `onAttach(StrategyContext)` and `onDetach(StrategyContext)`
  methods of `Strategy`, with the same contract and the same example in each language, in the words of the contract.

### Fixed 🩹

- **`qtsurfer-java-strategy` 1.5.1 and `qtsurfer-qtscript-strategy` 1.3.1: the catalogues say what the change, gain and extreme
  indicators compute.** `gain` and `loss` give an amount and keep the streak in `getPeriodCount()`, and their default names are
  hidden. `rateChange` is a fraction over one update and `percentChange` the same in percent, under one default name, so each
  needs a name of its own. `distance` and `distanceMa` are percentages, and `distanceMa` takes an SMA, an EMA or an MMA. `max`,
  `min` and `sum` run from the start and include the warm-up of their source. In `references/patterns.md` the noise-filtering
  chain named an indicator it never registered and fed a read-only view, and the streak pattern read the size of a gain as a
  count: both are corrected. The catalogues label the pro indicators only, and give the others no tier.

- **`qtsurfer-qtscript-strategy` 1.2.3 and `qtsurfer-java-strategy`: `kurtosis` is the one pro indicator that does not read
  whole bars.** The skills said that the pro indicators read whole bars and mean nothing on a `ticker` strategy, all twelve
  of them. Eleven do, and the engine answers with a notice when they run on a `ticker` strategy; `kurtosis` reads the close,
  so it means something there and raises no notice. The QTScript skill (`SKILL.md`, `references/examples.md` and
  `references/indicators.md`) and the Java skill (`references/indicators.md`) now say so, in the words of the contract.

- **`qtsurfer-qtscript-strategy` 1.2.2: a ticker window has `price` and nothing else.** The header section said the
  keyword picks the data source, and the bar's fields were listed for `kline` in a table further down. Agents still wrote
  `close`, `high` or `low` in a strategy with no keyword, which the compiler answers with `cannot find symbol: variable
  close`. The section now says it plainly: reading a bar field makes the file a `kline` strategy, and its header says so.
  It also says why the engine's ticker fields do not count: its open, high and low are the exchange's 24-hour rolling
  statistics, not the window's. And it says there is no `ticker` keyword.

- **`qtsurfer-java-strategy`: in a backtest the strategy sees only one instrument.** The
  cross-instrument section showed how to read every instrument a strategy accepts, and said nothing about the
  other half: a backtest feeds the strategy the ticks of the instrument it was prepared for and no other, so
  `getInstruments()` lists only it, another accepted instrument never ticks, and a strategy that trades only that
  other instrument ends `Completed` with no trades and no metrics. The section, in the skill and in
  `references/patterns.md`, now says so, and that a cross-instrument strategy cannot be backtested the way it runs
  live, while a live run takes several instruments.

- **`qtsurfer-java-strategy`: what `updateIndicators(...)` returns, and the warning that contradicted the
  examples.** It returns the instrument's indicator map, an `InstrumentMapRTIndicator`, not an indicator. The
  skill now says so, with the import, and why typing it `RichRTIndicator` is rejected with `incompatible types`
  followed by a `cannot find symbol` for `getExisting(String)`, a consequence that the answer marks as such, and
  that a Java diagnostic begins with `Line N, Column M:`. The "Common
  mistakes" entry told readers to use `getReadOnlyExisting()` instead of `getExisting()`, while the skill's own
  examples called `getExisting(...)`; the examples now read through `getReadOnlyExisting(...)`. The skill also
  says what each one is: the view reads the live value and ignores `update(...)` without an error, `getExisting`
  is the live indicator, and `getRTIndicator(...)` returns the live indicator too, which `references/patterns.md`
  had called read-only.
- **`qtsurfer-java-strategy`: the `InfoStrategySignal` import.** The examples named the type without its import.
  It is in `com.wualabs.qtsurfer.engine.strategy.event.signal`, next to `BuySignal`.
- **`qtsurfer-java-strategy`: the `pro` example no longer reads as copyable.** `references/indicators.md` showed
  `statistics.pro.ZScoreRTIndicator` imported into a strategy. A strategy that is submitted cannot import a `pro`
  class (`400`, `package … does not exist`); the example says so and marks the line.
- **`qtsurfer-java-strategy`: a command's `properties` land as top-level entries on `CommandRequest`,
  not nested under their own `properties` key.** The `getStateStore(...)` example read
  `Map<String, Object> properties = request.get("properties"); properties.get("instrument")` — a real
  design error, not wording: the runner puts every property directly on the request's own map, so the
  correct read is `request.get("instrument")`. Corrected, along with a note that a value keeps its
  JSON type (so assigning a non-string one to a `String` throws `ClassCastException`). The command's
  own text is kept as its own field, separate from `properties` entirely, so no property name is off
  limits — `cmd` included. `qtsurfer-qtscript-strategy` needed no change: its `$command.<key>` section
  was already written abstractly enough to stay correct.
- **`qtsurfer-java-strategy` and `qtsurfer-qtscript-strategy`: a kline run can be prepared at any of the fifteen
  cadence labels, not eight.** Both skills listed `1s`, `1m`, `5m`, `15m`, `30m`, `1h`, `4h` and `1d` as the
  cadences of a kline run and implied the rest are refused. The service accepts the same labels for klines as
  for tickers (`1s` up to `1q`: `5s`, `3m`, `8h` and `1w` among them) and refuses only a label that is not a
  whole number of seconds. Both skills now say so, in the same words.

### Added ✨

- **`qtsurfer-qtscript-strategy` 1.2.0: keeping state between windows, `store`.** The skill named the `StateStore` and
  sent the reader to the Java skill for it, so an agent writing QTScript saw flags and counters and nothing else. It
  either refused to keep a price between windows or guessed methods that do not exist (`getDouble`, `getInt`,
  `set(key, number)`). A section in `SKILL.md` now lists the four kinds of key (value, flag, counter, sum), their
  methods, and the ones that do not exist. It also says how to read a value. Use a cast and a default,
  `(Double) store.getState("entry", 0.0)`, because Janino, the compiler the platform tries first, erases the
  generic type of `getState`, and an uncast read goes on to the slower javac fallback. Write a value with the type
  you read it as, and use one kind per key: a type mismatch or a counter read as a value is a
  `ClassCastException` on the server. Three examples use it: an entry price with a stop and a target, the highest
  high of the last N bars kept as a ring of keys, and a cooldown counted in bars. Reserved names now list the bar's
  fields (`high`, `close`…), so a level is not called `high`.

- **`qtsurfer-qtscript-strategy` 1.2.0: `references/laboratory.md`, QTScript in the browser.** The QTSurfer
  Laboratory runs a `.qtscript` file in the browser with its own translation of the bodies. The new file says what
  runs there (`ticker` and `kline`, not `funding`; every section; every indicator, pro included), the subset of Java
  a body has (no arrays, collections, lambdas, `try` or `String.format`), that `System` is refused by the platform
  even where the Laboratory prints it, what runs there but fails on the platform (reads of the store the Laboratory
  does not check), and that registering, validating, plans and sizing are the platform's and do not apply.
  `SKILL.md` points to it from the top and from "More".

- **`qtsurfer-qtscript-strategy`: `references/indicators.md`, the indicators QTScript can call.** The Java skill had a
  catalogue of its indicators and the QTScript skill had none. The new file groups the 39 free names (averages,
  oscillators, bands, volatility, distance and change, counting and extremes, arithmetic and comparisons) and the 12 pro
  ones, says what each computes and which register a name of their own, and says that `atr` reads whole bars and belongs
  in a `kline` strategy. The forms of each name stay in `SKILL.md`, in one place; the file points there. It also says what
  QTScript cannot call: the Java-only builder methods and the many indicator classes that are not builder names.

- **`qtsurfer-qtscript-strategy` and `qtsurfer-java-strategy`: the window hands you the previous value.** `prev` is
  the value the indicator had when the previous window closed, so a crossing or a true range needs nothing kept in
  the store. A section and two examples in each skill — the RSI climbing back through a level, and the true range of
  a kline strategy from the previous bar's close — and, for QTScript, the same two as examples 4 and 5. It says what
  `prev` is on a window's first firing.
- **`qtsurfer-qtscript-strategy` and `qtsurfer-java-strategy`: sizing.** A strategy emits a price and no quantity;
  the size of an entry is `percentAmountToLock`, a share of the free balance set in the run's configuration, and
  left out it is the whole balance in a backtest and 10% in a live run's paper account.
- **`qtsurfer-qtscript-strategy`: the names that work under `setup:`.** The builder methods a line can call, how a
  call with the wrong arguments is answered (it lists the forms that exist), and that any other name — `atr`, `wma`,
  `adx`, `zscore` — is rejected as `unknown indicator`.
- **`qtsurfer-java-strategy`: receiving commands.** A live run's owner can now tell it a command from outside
  (`POST /live/{runId}/commands`) without restarting it. A new "Receiving commands" section shows implementing
  `CommandRequestHandler`, when `handle` runs relative to `update()`, and says a command is always a plain string
  and is transient — not replayed to a replica across a restart, unlike a `@StrategyProperty` value. A strategy that
  does not implement the interface answers every command with a `409`.
- **`qtsurfer-java-strategy`: an example for `getStateStore(...)` from inside a command.** A second code example
  in "Receiving commands" shows reading `request.get("properties")` for an instrument name and reaching that
  instrument's store with `getStateStore(String)` — the same example `docs/strategy_coding.md` (qtsurfer-api)
  already carries, so the two stay in sync.
- **`qtsurfer-qtscript-strategy`: `onCommand { }`, handling a command.** A new section, at most one per file, lets a
  QTScript strategy implement `CommandRequestHandler` the same way a Java strategy does: `$command` holds the
  command's text inside its body, nothing a window body has (`actual`, `$indicator`, `value(...)`, `store`) is in
  scope, and every `param` stays readable and settable. Added to the reserved-names list and the frontmatter
  description. A strategy with no `onCommand { }` answers every command with a `409`, same as Java.
- **`qtsurfer-qtscript-strategy`: `$command.<key>`, reading a command's own `properties`.** A command may carry a
  `properties` object alongside its text; `$command.<key>` reads a value from it as a `String` (`null` when
  absent), and only fires when `<key>` is not itself a call, so `$command.equals(...)` and the like still read as
  real `String` methods. `getStateStore("<symbol>")` is now reachable from `onCommand`, which has no instrument of
  its own the way a window body does — a command whose properties name one can still reach its store.
- **`qtsurfer-java-strategy`: a "Language level" section.** Strategy code is ordinary modern Java: lambdas, method
  references, `var`, records, switch expressions, pattern matching for `instanceof`, text blocks and `+` between
  strings compile and run. Checked on a running platform with a strategy that uses a lambda listener, `var` and a
  record through a backtest, and with one-method strategies for each of the others.
- **`qtsurfer-java-strategy`: a window listener can be a lambda.** `window(...)` takes the engine's
  `OnChangeListener`, a functional interface with the same `onChange(store, prev, actual)`, so a listener that only
  needs the `StateStore` is a lambda; `AbstractWindowListener` is for the helpers (`emitBuy(price)`,
  `getPrevInstant()`, …). A short example (consecutive minutes a long EMA rose) and what `prev` and `actual` are.
- **`qtsurfer-java-strategy`: keeping the stored signals when `update()` is overridden.** A strategy that replaces
  `super.update(ticker)` with `updateInstrument` plus `updateIndicators` trades normally, but a backtest run with
  `storeSignals` comes back with no signals (`signalCount: 0`) — no indicator series and no buy/sell markers. The
  section "Reading indicator values outside a listener" now says so and shows the form that keeps them: call
  `super.update(ticker)` and read the indicators with `getRTIndicator(instrument, name)`.
- **`qtsurfer-java-strategy`: `min`, `max` and `step` written as decimals.** They are `double` annotation elements;
  an integer literal (`min = 1`) registers without an error, drops the range from the declared properties, fails
  `validate` and makes a backtest of the strategy fail without a message. Documented in "Configurable properties"
  and "Common mistakes".
- **`qtsurfer-qtscript-strategy`: the pro indicators (`uses pro.*`), the forms of the free ones, and the `402` of a plan
  that lacks them.** A `uses` line brings thirteen more indicators into a file (ADX, ATR, SuperTrend, Ichimoku, VWAP and the
  rest), with their forms, the ids they register and the errors of a malformed line. They come with the Pro and Elite plans:
  `POST /strategy` registers on every plan and answers `requires`, and validating, running a backtest, a sweep or a live
  run on a plan without them is refused with `402 Payment Required`. The skill also lists the forms of each of the
  free names, and `atr` and `adx` are no longer among the names that are always unknown. A new example, 9, uses bands and
  a cloud.
- **`qtsurfer-java-strategy`: a strategy can use the pro indicators.** The catalogue said that a `pro` class cannot be
  imported by a submitted strategy and is rejected with a `400`; that is no longer so. A new section, "The pro
  indicators", has `Pro.on(indicators)` and an example that compiles, the same as the Java guide of the API: the
  indicators come with the Pro and Elite plans, a strategy that uses them is registered on every plan, and running it on a
  plan without them is refused with `402 Payment Required`. The paragraph on the `pro` packages now says that any mention
  of one of their classes counts. `qtsurfer-qtscript-strategy` no longer says that the catalogue lists what a submitted
  strategy cannot use.

### Changed 🔄

- **`qtsurfer-qtscript-strategy` 1.2.1: code blocks are tagged `qtscript`.** Every QTScript program and fragment in
  `SKILL.md` and `references/examples.md` was in an untagged block. The two compile and run-time messages were also
  untagged. An agent asked to answer with a block tagged `qtscript` copied the untagged form from the skill instead,
  and a reader that picks the program out by its tag missed it. In the QTSurfer web app's assistant test, 7 replies
  out of 77 carried a program in an untagged block. The 28 QTScript blocks are now tagged `qtscript` and the two
  messages `text`; no content changed.

- **`qtsurfer-qtscript-strategy`: the pro indicators of the catalogue, by group and with what each reads.** The list gave
  one line per indicator and said that all twelve read whole bars. It now groups them (trend, volume, statistics, volatility
  estimators), names the inputs of the four volatility estimators (the high and the low for Parkinson, the open, high, low
  and close for the other three), says that `kurtosis` is excess kurtosis of the price, and says that eleven of the twelve
  read whole bars and `kurtosis` reads one value, so it is the one that makes sense on a `ticker` strategy.

- **`qtsurfer-java-strategy`: the Midpoint trailing pattern no longer carries a performance figure in its
  heading.** The heading of the pattern in `references/patterns.md` read "production proven, ~7% avg", a claim about
  results that the example beneath it does not show and that a reader could take for a promise. The heading is
  now just the name of the pattern; the code and its explanation are unchanged.

- **`qtsurfer-java-strategy`: the indicator catalogue lists every class, with its package.** The table of classes had a
  fraction of the pro indicators and no package, which is the part a Java import needs. It now lists each free and pro class
  of the engine by category, with the package it lives in (`averages`, `averages.pro`, `statistics.pro.ratios`...), and it
  tells apart the free and the pro `StandardDeviation` and `Variance`. `Atr` joins the free volatility classes, `Wma`
  gets its incremental twin `WmaIncremental` (the class `wma(...)` registers), and `cci`, `macd` and `stochRsi` get their
  builder calls, which the file named nowhere. The indicators of the onchain, ta4j and talib modules are not listed:
  strategies sent to the platform cannot use them.

- **`qtsurfer-qtscript-strategy` and `qtsurfer-java-strategy`: `atr` and `wma` are free, with nine more, and `pro.atr` is
  gone.** The builder now has `wma`, `tema`, `hma`, `mma`, `kama`, `stdDev`, `variance`, `volatility`,
  `percentVolatility`, `bollingerPercentB` and `atr` on every plan, so the free names under `setup:` go from 28 to 39 and
  the pro set from thirteen to twelve (`adx`, `cmf`, `garmanKlass`, `ichimoku`, `kurtosis`, `mfi`, `obv`, `parkinson`,
  `rogersSatchell`, `superTrend`, `vwap`, `yangZhang`). `uses pro.atr` is answered with `unknown pro indicator 'atr'` and
  that list, and a strategy that uses only `atr` needs no pro plan. The QTScript skill lists the eleven names with their
  forms and default registered names, says that `atr` reads whole bars and belongs in a kline strategy, and drops `wma`
  and `atr` from the names that are `unknown indicator` (`zscore`, and `adx` or `kurtosis` unless a `uses` line brings
  them in, now stand for them). The examples that said `uses pro.adx, pro.atr` say `uses pro.adx`. The Java skill's
  catalogue gets the eleven builder calls, and `Atr` and the O(1) `Wma` leave its pro table. The entries below that name
  `atr` or `wma` as unknown, or count thirteen pro indicators, describe what was true when they were written.

- **`qtsurfer-qtscript-strategy`: `conditional` can only be written in Java.** The skill listed it among the names that a
  `setup:` line can write; it takes a function and indicators as objects, so it joins the methods that take a function.
  The skill now says how to compare an indicator with a number (`equal`, `notEqual`, `greatThan`, `greatOrEqual`,
  `lessThan`, `lessOrEqual`).
- **`qtsurfer-java-strategy`: "Common mistakes" no longer says to prefer an inner class over a lambda for a listener.**
  Replaced by when each fits, and two new entries for the two traps above (`updateIndicators` instead of
  `super.update`, `min = 1`). The `README.md` line that said inner classes must extend `AbstractWindowListener` now
  describes both forms.
- **`qtsurfer-java-strategy`: "Receiving commands" now says QTScript can do it too.** A one-paragraph
  cross-reference: a QTScript strategy implements `CommandRequestHandler` through its own `onCommand { }`
  section (see `qtsurfer-qtscript-strategy`), recognized by the platform the same way a hand-written Java
  class is.
- **`qtsurfer-java-strategy`: "Receiving commands" documents `properties`, and corrects a durability claim.**
  A command may now carry a `properties` object (`request.get("properties")`, a `Map<String, Object>` or
  `null`). The skill previously said a value a command sets belongs "in a parameter it sets from inside
  `handle`" to survive a restart — wrong: assigning a `@StrategyProperty` field from inside `handle` only
  changes this replica's in-memory value, the same as a `StateStore` write, and neither is written to the
  run's stored parameter set. Only a real `PUT /live/{runId}/params` call, from outside the run, is durable.
- **`qtsurfer-qtscript-strategy`: the same durability correction.** "Handling a command" no longer implies a
  `StateStore` survives a restart; it does not (plain memory, same as a field) — only
  `PUT /live/{runId}/params` does.

- **`qtsurfer-java-strategy`: what goes in a signal's `data` is public on a public run, and is bounded.** A short paragraph in
  "Data / analytics signals" says that everything set on a signal is its `data` and is published with it, so whoever may read a run
  may read it (on a `public` run, anyone), and that a signal whose `data` is over 8 KiB is not pushed on the WebSocket channel
  but is still returned whole by the history route.
- **`qtsurfer-qtscript-strategy` 1.1.0: windows on a call that publishes several names, `$indicator`, and what a `200` means.**
  The skill said an inline window could not be written on `bollinger(20, 2)`; it can: the window attaches to the
  middle band and `actual` is its value. It now documents `$indicator`, the name of the indicator a window is attached to (how a
  body reaches the outer bands its line registered), and that a window on a name that is not registered is found at validation, not
  when registering. "When something is wrong" now says that a `200` from registering means the source parsed and compiled, not that it
  will run, so a strategy just written should be validated before it is run, and that the source is capped at 32 KiB (a larger body
  is refused with `413`, the cap named in the JSON error).
- **`qtsurfer-qtscript-strategy`: kline runs, and the bar width is yours.** A kline strategy can now
  be executed, swept and walk-forward validated; the skill no longer says candles are one-second. The
  width comes from the `cadence` the data is prepared at (`1s`, `1m`, `5m`, `15m`, `30m`, `1h`, `4h`
  or `1d`), so one file runs at several. It also says what does not run yet: a funding strategy
  registers and its data can be prepared, but a run or a sweep over funding data is rejected with a
  `400`. And it notes that whitespace and comments before `strategy` do not change how a file is
  recognised.
- **`qtsurfer-java-strategy`: two statements in "Strategy base classes" brought in line with what the
  platform runs.** `AbstractKlineStrategy` no longer "subscribes to candles for `getInterval()`": in a
  backtest the bar width is the `cadence` the data was prepared at (`1s`, `1m`, `5m`, `15m`, `30m`,
  `1h`, `4h`, `1d`), whatever `getInterval()` returns. And `AbstractFundingRateStrategy` is no longer
  marked runnable through `submit_backtest`: funding data can be prepared, but a run or a sweep over it
  is rejected with a `400` for now. Nothing was removed; the rest of the skill is untouched.

### Added ✨

- **New skill `qtsurfer-qtscript-strategy` 1.0.0 — QTScript (`.qtscript`), in beta.** A second way to
  write a strategy, alongside the Java one: a compact language of sections (`strategy`, `param`,
  `init`, `instruments`, `setup:`, five window forms) that compiles to a single Java class, where
  **every braced body is plain Java**. The skill documents the language, what is in scope inside a
  body (`actual`, `prev`, `store`, the per-source value variables, `value("name")`, signal emission),
  the declarative instrument filter and its regular-expression form, how compile and run-time errors
  are reported against the line the author wrote, and — explicitly — what QTScript does not do
  (`update()`, cross-instrument logic, custom indicators, helper types), each being a reason to write
  the strategy in Java instead. `references/examples.md` carries complete files for the ticker, kline
  and funding sources.
- **`qtsurfer-java-strategy`: a pointer to the new skill**, after the opening paragraph — one
  paragraph naming QTScript as the beta alternative and stating that the Java route remains the one
  with the full engine API. Nothing else in the skill changed: the Java guidance, references and
  examples are untouched.
- **Repository index entries for the second skill** — `README.md` (a "Two ways to write a strategy"
  table, the skill's own section, install lines, roadmap), `AGENTS.md` (the file map) and
  `.claude-plugin/marketplace.json` (a second plugin entry at 1.0.0).

### Removed 🗑️

- **"Language level" section in `SKILL.md`**, added in 1.4.0 — the skill no longer documents a reduced Java language subset, and the examples in `SKILL.md`, `references/indicators.md`, `references/patterns.md` and `references/examples.md` read as they did before that release: `var` and lambdas, not explicit types and anonymous inner classes. A skill for writing strategies should describe what the author writes rather than the shape of the compilation behind it, and a language-level claim in prose goes stale without anyone noticing. The two `Common mistakes` entries that existed only to point at that section went with it, and the third is back to its earlier wording — preferring an inner class for a listener is a preference about helper access, not a compilation constraint.

### Changed 🔄

- **"Allowed imports" trimmed to the list itself** — which packages a strategy may import, and the failure mode when it reaches outside them (execution time, bare "class could not be found"), both stay: an author needs those. The paragraph about how the list is enforced and why it is not configurable is gone; it describes the platform rather than the strategy.

Unrelated API facts introduced alongside the removed material stay: `emitBuy`/`emitSell` taking the instrument explicitly outside a window listener, the signal-emission overload table, and the `Instrument` package move.

## [1.4.0] — 2026-08-19

### Added ✨

- **"Allowed imports" section in `SKILL.md`** — the sandbox classloader enforces a package whitelist, and an import outside it fails at *execution* time with a bare "class could not be found" and no hint as to why, which is a long way from the import that caused it. The section names what is allowed (`com.wualabs.qtsurfer.engine.*`, `java.lang`, `java.util`, `java.math`, `java.time`, `java.text`) and what is blocked regardless of package (`System`, `Runtime`, `Thread`, `Executor`/`ExecutorService`, and `java.io` outright). Also documents that the list is compiled into the platform rather than configurable — a sandbox for untrusted code should not be extensible through a weaker channel than a reviewed change.
- **"Language level" section in `SKILL.md`** — strategy code compiles against a language base well behind the JDK the platform runs on, and targeting it like modern Java fails with an error that points at the syntax rather than the cause. `var` and lambdas/method references are called out specifically: lambdas do not compile in any position, so an anonymous inner class is the substitute.

### Changed 🔄

- **A `@StrategyProperty` field no longer needs a JavaBean setter** — the annotation and the field are the whole declaration, and the engine writes the field directly. The previous guidance (added after the platform threw `NoSuchMethodException: setFastPeriod` mid-sweep) is removed from `SKILL.md`, and `references/examples.md`'s configurable-EMA strategy drops the three hand-written pass-through setters it carried for that reason alone. Declare a setter only when the property needs validating, clamping, or something derived recomputed: when one exists every injection channel still goes through it, so the guard is never bypassed. The field must not be `static` — its value would be shared across sweep trials running in parallel — or `final`, which nothing can assign after construction; either needs a setter, and a property with neither is reported as a notice rather than silently skipped.
- **The default is declared once, on `defaultValue`** — examples no longer repeat it as a field initializer. An initializer runs *after* the annotation's default has been applied and overwrites it, so if the two disagree the strategy runs on the initializer while the platform records the annotation's value against the results. Writing it in one place removes the question.

### Fixed 🐛

- **`Instrument` moved packages and the docs sample never followed** — the override is `acceptInstrument(Instrument)` from `com.wualabs.qtsurfer.engine.core.instrument`, not `acceptCurrencyPair(CurrencyPair)` from `org.knowm.xchange.*`; the XChange import would not even load under the sandbox whitelist. `ExecutionMode`'s third value is `LONG_MULTI`, not `LONG_SHORT`. Also notes that the *default* `acceptInstrument` is not unconditional — it gates on the strategy's output currency, so accepting everything means overriding it with `return true`.
- **Examples used language features the compiler rejects** — `var` and lambdas removed from `SKILL.md` and all three `references/` files, in favour of explicit types and anonymous inner classes.

### Note

Versions 1.2.0 and 1.3.0 bumped `SKILL.md` but not `.claude-plugin/marketplace.json`, which stayed at 1.2.0; this release brings all three (manifest, skill frontmatter, changelog) back into the lockstep `CONTRIBUTING.md` requires.

## [1.3.0] — 2026-07-26

### Added ✨

- **"Engine version" section in `SKILL.md`** — `getEngineVersion()`, `getEngineVersionMajor()` and `getEngineVersionMinor()` report the version of the engine jar actually loaded (read from that jar's own metadata, not a constant baked in at compile time). They need no import: all three are available on the strategy base classes and inside an `AbstractWindowListener`, which is where most strategy logic lives. The patch component stays on the engine class, `EngineVersion.getPatch()` — the class lives in `com.wualabs.qtsurfer.engine`, which the strategy sandbox allows wholesale, so importing it works. Nothing here throws: an unresolvable version degrades to `EngineVersion.UNKNOWN` (`"unknown"`) and `EngineVersion.UNKNOWN_COMPONENT` (`-1`), the latter negative on purpose so a version gate fails closed rather than matching by accident; the components resolve all-or-nothing, never a half-parsed mix. Documented with the recommendation to emit or log the version from strategies that are stored and re-run later: engine APIs do change between versions and recording the engine a run happened on is what makes that class of break diagnosable rather than mysterious.
- **The engine-version accessors listed in the `AbstractWindowListener` helper list** — next to `emitBuy`/`emitSell`, the window instants, `this.instrument` and `this.indicators`.

## [1.2.0] — 2026-07-25

### Changed 🔄

- **`AbstractOnChangeListener` renamed to `AbstractWindowListener`** — the class became window-specific once instant sugar moved onto it (see Added below), and the old name collided with `java.awt.event.WindowListener` in auto-import-heavy AI-generated code. `SKILL.md`, `references/examples.md`, `references/patterns.md`, and `README.md` all updated.
- **`onChange`'s store parameter is now `StateStore`, not `StateStoreSupport`** — `StateStoreSupport` is gone; the store is handed to `onChange` already resolved. The `initStore(storeSupport)` ritual and the `this.store` field are both gone — use the `store` parameter directly.
- **"Shared StateStore between windows" pattern simplified** — all windows built on the same `InstrumentGroupRTIndicator` already share one instrument-level store by default; the old example's `getStateStore(instrument)` / `globalStateStore()` dance documented a call that doesn't exist. Renamed to "Shared state between windows" with a two-line example.
- **`detectCrossAbove`/`detectCrossBelow` replaced by `CrossDetector`** — the two methods are gone from the base classes entirely; crossover tracking is now a standalone `CrossDetector` you construct as a field (`new CrossDetector()`) and query with one `check(left, right)` call returning `Cross(above, below)`. See Fixed below for why the old shape had to go, not just get renamed.

### Added ✨

- **`getPrevInstant()` / `getCurrInstant()` on `AbstractWindowListener`** — when a listener is registered on a window (`.window(...)`), it now reports that window's own boundaries (when it opened / when it closed) directly, without going through the state store. Fixes the addressability gap in the old pattern: `window("rsi14", WindowTime.m1, new SignalListener(...))` builds an auto-named window, so there was never a way to reach the instant keys the old approach wrote into the store under a window-name prefix.
- **"Indicator metadata" section in `references/indicators.md`** — documents `RTIndicator#getMeta()` / `getId()` / `getDisplayHint()` / `isHidden()` and the `AbstractRTIndicator#withMeta(...)` / `withDisplayHint(...)` builder setters for custom indicators, with the write-only-descriptor constraint spelled out. Gives an agent a way to introspect what an indicator carries (e.g. "is this value already a percentage?") without parsing its name.
- **`getStateStore(instrument)` usage example in `update()`** — the "State management" section described the accessor in prose but never showed it called; added a worked `update(Ticker)` snippet plus a note that it always resolves the store immediately (unlike a window listener's lazily-resolved one) and is safe to `.orElseThrow()` on the documented base classes.

### Fixed 🐛

- **Crossover detection helper silently broke its second direction** — `SKILL.md`'s "Crossover detection helper" and `references/examples.md` example 5 both called `detectCrossAbove(cross, 0, ...)` then `detectCrossBelow(cross, 0, ...)` on the *same* array slot, in the same tick. Both methods unconditionally overwrote that slot with the current tick's value on every call, so the first call always clobbered the value the second one needed — meaning whichever direction was checked second could never fire, on any strategy copied from these examples. Root-caused and fixed in the engine by replacing the shape entirely with `CrossDetector`, which computes both directions from one read-then-write; docs updated to match.
- **Internal planning reference in `references/patterns.md`** — the "Names carry no `%`" note cited an internal engine planning document, which does not exist outside the private engine repo and is meaningless to a reader of this public skill. Removed; the explanation stands on its own without it.

## [1.1.1] — 2026-07-24

### Fixed 🐛

- **Stale indicator package references (engine package refactor)** — `references/indicators.md` still described the pro tier as one flat `com.wualabs.qtsurfer.engine.indicators.pro` package; the engine now categorizes it into `<category>.pro` sub-packages (`averages.pro`, `trend.pro`, `momentum.pro`, `volatility.pro`, `volume.pro`, plus the pre-existing `statistics.pro`), mirroring the free tier's own category packages (`averages`, `momentum`, `distance`, `bollinger`, `statistics`). The advanced-catalogue table now carries a **Tier** column (Free / Pro / Pro only) so free-vs-paid is explicit instead of silently mixed within a category row.
- **Reintroduced `%`-suffixed indicator names** — `references/patterns.md` had several examples (`"distemas%"`, `"chgDistemas%"`, `"smoothDistemas%"`, `"vlts%"`, …) smuggling percent-display metadata into the indicator name string, the exact convention the engine eliminated (percent-ness now lives in the indicator's `DisplayHint` metadata, set automatically by `distance()`/`percentChange()`). Names are now clean; a note explains why.
- **`getExecutionMode` example comment listed a non-existent enum value** — `SKILL.md`'s minimal template said `// LONG, SHORT, or LONG_SHORT`; the engine's `ExecutionMode` enum value is `LONG_MULTI`, not `LONG_SHORT`.

## [1.1.0] — 2026-06-30

### Added ✨

- **Strategy base-class family documented** — beyond `AbstractTickerStrategy`, the skill now covers the sibling base classes confirmed in the engine: `AbstractKlineStrategy` (`Kline` source) and `AbstractFundingRateStrategy` (`FundingRate` source) — both backtestable via `submit_backtest` — plus `AbstractMultiSourceStrategy` (combined sources). All single-source bases extend `AbstractSubscriptionStrategy<T>` and share the same indicator / window / signal model. New "Strategy base classes" section with a source → handler → availability table.

### Fixed 🐛

- **Corrected the multi-source claim** — the previous *"`AbstractMultiStrategy` (coming soon) — do not attempt"* note was inaccurate. The engine class is `AbstractMultiSourceStrategy`; it already compiles and registers (declaring `getRequiredSources()` and dispatching to `onTicker` / `onKline` / `onFundingRate`), but is **not yet runnable via the public `submit_backtest`** — now documented as such instead of "coming soon".

### Changed 🔄

- **Skill restructured for tighter context** — cross-instrument (market-wide) strategies moved out of `SKILL.md` into `references/patterns.md` (where the 1.0.0 changelog already documented them); the model-facing `description` was trimmed to triggers and broadened to the strategy family.
- **De-duplicated guidance** — the `Ticker` accessor-vs-getter rule and the `_`-prefix hidden-indicator convention each now live in a single source instead of being restated across sections.

### Removed 🗑️

- **"Building a Ticker in tests" section** — strategies compile and run server-side via remote submission; there is no public Java engine/SDK to construct a `Ticker` or run JUnit against locally, so the section described a workflow that isn't available.

## [1.0.1] — 2026-06-18

### Fixed 🐛

- **Wrong import in `@StrategyProperty` example** — `references/examples.md` imported `com.wualabs.qtsurfer.engine.strategy.annotation.StrategyProperty`, but the annotation lives in `com.wualabs.qtsurfer.engine.strategy.StrategyProperty`. Strategies copied from the example failed to compile. The import now matches the rest of the skill (`SKILL.md`, `references/patterns.md`).

## [1.0.0] — 2026-05-18

### Added ✨

- **Initial release of the `qtsurfer-java-strategy` skill.** Covers writing, reviewing, and debugging QTSurfer Java trading strategies:
  - `AbstractTickerStrategy` lifecycle, the indicator builder API, window listeners, state management, and signal emission.
  - Submission via the MCP server or the SDK.
  - Reference material: indicator catalogue (`references/indicators.md`), advanced patterns including custom `RTIndicator`s and cross-instrument strategies (`references/patterns.md`), and worked examples (`references/examples.md`).
  - Distributed both as a Claude Code plugin (`.claude-plugin/marketplace.json`) and via `npx skills add QTSurfer/strategy-skills`.
