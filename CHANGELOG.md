# Changelog

All notable changes to this project are documented here.

## [Unreleased]

### Changed
- `StateAlchemist.Hosting` depends on Microsoft.Extensions.Hosting.Abstractions 11.0.1 on `net10.0` and `net11.0`,
  and `StateAlchemist` on Microsoft.Bcl.AsyncInterfaces and Microsoft.Bcl.TimeProvider 11.0.1 on `netstandard2.0`.
  `net8.0` keeps the 10.0 line, at 10.0.16, because the 11.0 packages do not support it. With Microsoft.Extensions.Hosting 11.0, a
  hosted machine whose firing throws makes the host's `RunAsync` and `StopAsync` throw that exception.

### Fixed
- Under runtime async (`runtime-async=on`, .NET 11) a suspending call allocates nothing in steady state again. The
  compiler ignores `[AsyncMethodBuilder]` there, so the generated pooled methods ran as runtime async and allocated
  on every suspension: 455 B per suspending `FireAsync` through the sample machine. On `net11.0` and later they now
  carry `[RuntimeAsyncMethodGeneration(false)]` and stay pooled state machines. The generator declares that
  attribute, internally, in a project that writes a machine and cannot already see one; .NET 11 has it only
  internally. A pooled action of your own needs the same attribute (see [actions](docs/concepts/actions.md#what-async-costs)).

## [1.5.0] — 2026-11-10

### Changed
- Built with the .NET 11 GA SDK (11.0.100), no longer a release candidate.
- The `net11.0` builds use runtime async: the compiler marks async methods `MethodImplOptions.Async` and the runtime
  runs them, with no compiler-generated state machine. This covers `StateAlchemist.Hosting` and the samples.
  `net8.0`, `net10.0` and `netstandard2.0` are unchanged. Native AOT publishing still works without warnings.
- Package validation diffs every pack of `StateAlchemist` and `StateAlchemist.Hosting` against 1.4.0, the latest
  release.

## [1.4.0] — 2026-11-06

### Added
- `IStatechart<TValue>`, which every generated machine and the reference interpreter implement, alongside
  `IMachine<TValue>`: `PermittedTriggers()` lists the values and events that would fire a transition now,
  `StartAsync<TState>()` (and the generated `StartAsync(StateId)`) starts a machine in a chosen state for tests,
  `Completion` completes when the machine completes or stops, `Observer` takes an `IMachineObserver<TValue>` that is
  told of every transition and unhandled trigger, and `Pause()` and `Resume()` refuse triggers and hold the timers,
  each keeping the time it had left. `MachineStatus` gains `Paused` and `Completed`.
- Final states and completion: `[Final]` marks a leaf. Entering a final child of the root completes the machine,
  which then refuses triggers; entering one under another state fires that state's `[OnDone]` transitions.
  `[Always]` makes a transition eventless: it fires as soon as its source is active and its guard passes, before the
  call that led there returns, and a chain of them stops after 64. `SALCH0005`, `SALCH0110` and `SALCH0111` report
  a final state that is not a leaf or has transitions, an eventless transition that stays or loops unguarded, and a
  done transition that can never fire. See [statecharts](docs/concepts/statecharts.md).
- Deferred events: `[Defer(typeof(E))]` on a state keeps an `E` that arrives while it is active, unless a nearer
  state handles it, and queues it again when the machine next moves. `TransitionPlan.IsDeferred` says a plan would
  defer, a snapshot holds the kept events, and `SALCH0112` reports a state that both defers and handles one.
- Internal events: `[Internal]` on an event type means only the machine raises it, with `Enqueue`. The generator
  writes no `FireAsync` or `Fire` for it, `FireAsync<TEvent>` faults, and `SALCH0602` reports a call that fires one.
- Invoked machines and parallel regions: `[Invoke(typeof(S))]` on a module method runs the machine it returns while
  `S` is active, started after the transition into `S` and stopped at the commit of the transition out. When every
  machine a state invokes has completed, its `[OnDone]` transitions fire. With `Forward = true`, what the parent
  leaves unhandled goes to its running children. Several `[Invoke]` methods on one state run their machines side by
  side, which is how a machine runs parallel regions: each region is a machine with its own active leaf. A snapshot
  cannot be taken while a child runs. `SALCH0113` reports an invoke method with the wrong signature, and
  `SALCH0501` does not report a leaf whose unhandled values are forwarded, or a final child of the root.
- `MachinePaths.Covering(definition)`: for every transition and decision outcome, the shortest sequence of triggers
  from the start that fires it, computed from the `MachineDefinition`, so a test can drive a machine through every
  transition. See [testing a machine](docs/guides/testing.md#4-a-path-to-every-transition).
- `MachineSet<TKey, TMachine, TValue>` in `StateAlchemist.Hosting`: machines by key, each created and started on
  first use, once even under concurrent callers, and stopped when removed, when it completes, or by `StopAllAsync`.
  `AddMachineSet` registers one with a hosted service that stops its machines when the host stops. See
  [machines by key](docs/guides/hosting.md#machines-by-key).
- The AOT sample runs an order that invokes two machines, forwards to them, defers an event, raises an internal
  one and completes, and a `MachineSet` of orders; it still publishes native with no warnings.
- Timers that belong to a state: `[After(Seconds = 30)]` fires a transition when its source state has been active
  that long, and a `Delay` method sets a delay known only at runtime. The timer starts when the state is entered,
  is cancelled when it is exited or the machine stops, and fires through the machine's inbox, so it never races a
  caller. A machine with a timer takes an optional `TimeProvider`, and reports what a timer's transition throws to
  a new `OnTimerException` hook. `TriggerKind.Timer`, `TriggerDefinition.ForTimer` and `TriggerDefinition.Delay`
  describe one in `MachineDefinition`. The `netstandard2.0` build of the package now depends on
  `Microsoft.Bcl.TimeProvider`. A snapshot records when each running timer is due, and the machine restored from it
  fires the timer then. See [timers](docs/concepts/timers.md).
  ([#19](https://github.com/HarryCordewener/StateAlchemist/issues/19))
- Snapshot and restore. The generator adds `TakeSnapshot()`, which copies the active leaf, the data of each active
  state, what each history state recorded and what each active join has received into a generated `Snapshot` class
  of settable properties, and `Restore(snapshot)`, which puts a machine that has not been started into that state
  without running anything; the `StartAsync` that follows runs no `[Entered]` actions. States are named, not
  numbered, so a snapshot survives states being added or reordered. `TakeSnapshot` throws while a decision is
  pending or the machine is processing input. See [snapshots](docs/concepts/snapshots.md).
  ([#20](https://github.com/HarryCordewener/StateAlchemist/issues/20))
- Joins: `[OnAll(typeof(A), typeof(B))]` fires a transition once each listed event has arrived while its `From`
  state is active, in any order. The arrivals and the latest payload of each event live with the `From` state's
  data, and the transform and `Completed` may take every listed event's payload. `TransitionDefinition.Joins` and
  `TransitionPlan.IsJoinArrival` describe them. See
  [joins](docs/concepts/triggers.md#joins). ([#24](https://github.com/HarryCordewener/StateAlchemist/issues/24))
- History states. `History = History.Deep` on a `[Transition]` or a decision's `[To]` enters the leaf that was
  active when the target was last exited; `History.Shallow` enters the child that was, then its `[Initial]` path.
  Before the target has been exited, and on any move without `History`, the `[Initial]` path is entered as before.
  History restores which state is active, not its data. The machine keeps one `StateId` per parent some move enters
  by history; recording it is a field store and recalling it a `switch`, so nothing allocates. `Plan` names the leaf
  the move would enter, `TransitionDefinition.History` and `OutcomeDefinition.History` say which moves use it, and
  the diagrams draw an `H` or `H*` node. `SALCH0210` reports history on a stay, a leaf or the root. See
  [going back with history](docs/concepts/states.md#going-back-with-history).
  ([#23](https://github.com/HarryCordewener/StateAlchemist/issues/23))
- `TransitionPlan.Refused`: the guarded transitions whose guard returned `false` while `Plan` looked for one to
  fire, in the order they were tried. A plan for a trigger nothing handles lists them too, so an interface can say
  why a trigger would not fire. The generated `Plan` returns a static plan for each combination, so it still
  allocates nothing. ([#22](https://github.com/HarryCordewener/StateAlchemist/issues/22))
- `[Machine(Telemetry = true)]`: the generator writes an `ActivitySource` and a `Meter`, both named
  `StateAlchemist`, into the machine. Each transition and each decision is an activity and a duration, and
  completed transitions and unhandled triggers are counted; see [telemetry](docs/guides/telemetry.md). A machine
  without the option is generated as before. A `netstandard2.0` application that sets it references the
  `System.Diagnostics.DiagnosticSource` package, or gets `SALCH0107`.
  ([#21](https://github.com/HarryCordewener/StateAlchemist/issues/21))
- `StateAlchemist.Hosting`, a companion package that runs a machine for the lifetime of a .NET Generic Host
  ([#28](https://github.com/HarryCordewener/StateAlchemist/issues/28)). `AddHostedMachine` registers the machine,
  a `MachineInbox` to write inputs to, and a `BackgroundService` that starts the machine with the host, fires each
  input in turn, and on shutdown fires what is still queued before stopping the machine. A `capacity` bounds the
  inbox, so the machine's backpressure reaches whoever writes to it. The core package still has no dependencies;
  this one depends on `Microsoft.Extensions.Hosting.Abstractions`. See [hosting a machine](docs/guides/hosting.md).
- [Coming from Stateless](docs/guides/coming-from-stateless.md): each Stateless configuration call, action and
  member, and its StateAlchemist counterpart, with the places where the two work differently.
- An acknowledgements section in the README, crediting the libraries the design specification names as sources:
  Stateless, FunctionalStateMachine, StrongInject, Jab, Pure.DI, `Dictionary`, Channels and Orleans.

### Changed
- The documentation's code is compiled. Eighteen blocks that were written into the prose, and only checked to
  parse, are now snippets of the samples and the tests, so a renamed member or a changed signature fails the build
  instead of leaving a page that shows code which no longer works. The usage blocks — getting started, the
  lifecycle, the testing guide, the phone and door examples — are tests, and run. The six that cannot compile, such
  as the mistake `SALCH0702` reports, say why above the block, and a test fails on any block that does neither.
- `MudTelnet`, the machine the module guide and the generated API reference describe, is a real sample machine.
  The reference's constructor row now shows it without a `Config`, and says what a `Config` adds.
- Package validation diffs every build against 1.3.0, the latest release, rather than 1.0.0.
- The inbox of a `Serialized` machine, or of one with an async decision, locks a `System.Threading.Lock` when the
  application's framework has the type and its language is C# 13 or later, and an `object` otherwise. On net11.0
  the `Serialized` benchmark measured 88–93 ns per call with it against 98–103 ns without.
- The benchmarks run the suspending action, a suspending `FireAsync` and a suspending async decision under two
  net11.0 jobs, one compiled with `runtime-async=on`. BenchmarkDotNet is 0.16.0-preview.2: 0.15.8 has no
  net11.0 runtime and stops before running an out-of-process job on it.

## [1.3.0] — 2026-09-14

### Added
- `FireUntilBoundaryAsync` and `RequestBatchBoundary`: an action or hook can return a consumption-reporting batch
  after its current transition and queued events. The caller receives the consumed count and retains the suffix,
  for stream protocols where a transition changes how following bytes must be decoded. Existing `FireAsync`
  batches continue through such requests and retain their complete-consumption contract.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): how to build the repository, where each kind of test belongs, and what a
  change has to do before it can merge. Issue and pull request templates go with it, and
  [`docs/releasing.md`](docs/releasing.md) now states that a release fixing a publicly known vulnerability names
  it in the changelog. Together these are the [OpenSSF Best Practices](https://www.bestpractices.dev/) criteria
  the repository did not yet meet.

- `TransitionDefinition.Outcomes`: a decision's outcome cases and the state each one moves to, as
  `OutcomeDefinition`. A decision has no target — which one it takes is not known when the trigger arrives — so
  without these the states only a decision reaches were named by nothing in `MachineDefinition`. Purely additive;
  the existing constructor still works and makes a transition with no outcomes.

### Fixed
- **A decision's outcomes were missing from the generated diagrams.** `Mermaid` and `Dot` drew a decision as one
  self-arrow, so a state only an outcome reaches had no arrow into it and read as unreachable — the door sample's
  `Unlocked`, whose only way in is a decision, among them. A decision is now one arrow per outcome, labelled
  `<trigger> decide / <Outcome>`.
- **The generated `Mermaid` constant did not always parse.** Mermaid reads a bare `state X` written immediately
  before a nested `state Y {` as a single state name and refuses the whole diagram, which is what happened to any
  machine with a leaf sibling ahead of a composite one — the telnet machine the documentation uses among them.
  Composite children are now written first. `Dot` was never affected.

### Changed
- [Examples](docs/guides/examples.md) opens each machine with a diagram of its own: every state, every parent,
  every `[Initial]` child and every transition, each arrow labelled with its trigger and what that step does.
  A test reconciles each diagram against the machine's `MachineDefinition`, so an arrow that is not a transition,
  or a transition with no arrow, fails the build.
- The phone example counts the seconds of a call, so the lesson its prose draws — that holding the call leaves
  `Talking` and loses what `Talking` was counting — is something the example actually shows.

## [1.2.0] — 2026-09-12

There is no 1.1.0.

### Added
- `SALCH0702`: a run that shadows a value one of its ancestors handles. A state's trigger beats an ancestor's,
  which is what makes `[OnAny]` a state's "or else" — but a run takes a stretch of input in one call, so the
  ancestor's value is swallowed by the run rather than ending it, and the machine never leaves the state. Found by
  declaring TelnetNegotiationCore's core framing as a machine, where it ate every newline.

### Fixed
- **The package works on the .NET 8 SDK again.** A dependency update had compiled the generator, the analyzers and
  the code fixes against Roslyn 5.9, and a compiler refuses an analyzer built against a newer Roslyn than its own
  (`CS9057`): every consumer on an older SDK would have got no generated machine at all. They are built against
  Roslyn 4.8 once more, which runs on every compiler from the .NET 8 SDK upwards. This never reached a release.

### Changed
- The documentation says what a stay is where the word is first used, and every other page links to it.
- `eng/check-package.sh` consumes the package on the .NET 8 SDK when one is installed, so the floor is tested
  rather than asserted.

## [1.0.1] — 2026-09-11

Four races in the inbox, each found by review and each now covered by a test that fails without its fix.

### Fixed
- **`Fire` on a machine with an inbox threw instead of waiting.** A pooled `IValueTaskSource` cannot be waited on
  with `GetResult`: on a call another thread was still pumping it threw `InvalidOperationException` and returned a
  queued input to the pool, which then served two callers at once. It blocks, as its documentation said.
- **A stop could strand a caller forever.** `FireAsync` read the status outside the lock, so a call that started
  while the machine was running could join the inbox after `StopAsync` had drained it, and wait for a pump that
  would never come. Joining now happens under the same lock that stops the machine, and a call that loses the race
  throws `MachineNotRunningException`.
- **A bounded inbox leaked room.** An event a pending decision handles is taken out of the inbox by the pump, and
  the slot it held was never released — after `InboxCapacity` of them every `FireAsync` parked forever. Only a
  machine that is `Serialized` with an `InboxCapacity` and has an async decision was affected.
- **Stopping and disposing at once ran the exit actions twice.** The check and the stop are now one claim.
- **A pooled input could be settled after it had been re-used**, completing a different caller's `FireAsync` before
  its trigger had run. Inputs carry a generation, and a decision only settles the caller it actually belongs to.
- **The generator threw on an attribute written with a property it does not have** (`[Exited(Of = typeof(X))]`),
  which suppressed the whole machine and buried the mistake under a `CS0246` for every state. A malformed
  attribute is reported and the rest of the machine is still written.

## [1.0.0] — 2026-09-11

The first release. One package: the runtime under `lib/`, the generator, the analyzers and the code fixes under
`analyzers/`.

### Added
- **States and transitions.** States are structs in a tree (`IRootState`, `IState<TParent>`, `[Initial]`); entering
  one resets its data and leaving one clears it. Transitions are declared apart from the states they connect, so a
  module can add a transition out of a state it did not write. A transition's parameters are checked against the
  tree: a state being left is readable (`in`), one that stays or is entered is writable (`ref`).
- **Triggers.** A value matched exactly or by range, `[OnAny]` for the rest, and typed `IEvent`s with their own
  payload. `[Run]` takes a whole stretch of matching input in one call, scanned with `SearchValues`.
- **Actions.** `[Entered]` and `[Exited]` run after the state commits, and may be async. One that completes
  synchronously allocates nothing.
- **Decisions.** When outside code chooses the outcome, the machine parks in a generated pending state until it
  answers, accepting only what the decision `Handle`s meanwhile. Leaving the pending state cancels the decision;
  a reader that throws becomes a `DecisionFailed` the machine can recover from.
- **Concurrency.** `Checked`, `Unchecked` and `Serialized`, an inbox with an inline fast path for an idle machine,
  and `InboxCapacity` for backpressure. `FireAsync` completes when the input has been processed, so a `Pipe` read
  loop pushes back on the sender; `Fire` is the synchronous overload for callers that know it cannot suspend.
- **Modules.** `[Machine]` with `[Include]` names what an application wants. A library offers a module with
  `[assembly: ExportsModule(typeof(M))]` and a machine takes what its references offer with `[IncludeExported]`,
  optionally `Except` some — so adding a protocol is adding a package reference.
- **Compile-time checks.** Diagnostics for conflicts between modules, role violations, unreachable states and
  uncovered decision outcomes, with code fixes for the ones a fix can write.
- **The machine as data.** A plan layer that answers what a trigger would do without running it, and Mermaid and
  DOT diagrams as generated constants.
- **No reflection**, so AOT- and trim-clean. Targets `netstandard2.0`, `net8.0`, `net10.0` and `net11.0`.
- **Packaging.** MinVer decides the version from the git tag, the package carries a `.snupkg` and Source Link,
  package validation runs on every build, and `.github/workflows/release.yml` publishes to GitHub Packages and
  nuget.org through trusted publishing. See [docs/releasing.md](docs/releasing.md).
