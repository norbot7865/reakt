# reakt

Standalone reactive engine: auto-dependency-discovering reactions, cursors,
batching, and weak subscriptions over plain atoms.

## Tests

    bb test
    jolt test

The JVM suite uses `clojure -M:test`.

## ClojureNative

`src/kmet/reakt/core.jank` is the jank host's engine. It mirrors `core.clj`
function for function (cell states, queue dedup, mid-run staleness checks,
reentrancy-guarded `flush!`, isolated watchers and hooks); only the object
model differs:

- Reactions and cursors are map handles, so read them with
  `(kmet.reakt.core/deref-ref r)` instead of `@r`. `deref-ref` also derefs
  plain refs, so porting is mechanical. `tracked-deref` is unchanged.
- There is no weak-reference registry: a reaction's dependency watches hold
  it until `dispose!`. Owners dispose; nothing is auto-collected.

  Retention rules (tested in `native_reakt.jank`, "lifetimes" section):
  - An atom's watch holds the reaction strongly, so a reaction you merely
    drop **stays alive and keeps running** on every change. Always `dispose!`.
  - `dispose!` unwatches every dependency, leaves the queue, runs the
    `:on-dispose` hook once, and drops the cached value; it is idempotent
    and later callbacks never fire. Chained reactions release in any order.
  - A manual-track reaction disposes itself when its last watcher leaves.
  - An owner that creates many reactions should collect them and dispose
    them together (`doseq ... dispose!`); 200 create/dispose cycles leave
    zero watches and zero registry entries.
  - Anything that stores reactions in a cache (hikap's per-width render
    cache) pins them until the cache entry is disposed.
  - Native weak references are not available: a Boehm GC disappearing link
    on a jank object crashed the collector (`GC_is_marked` in `GC_finalize`)
    in a probe, so do not build on that (kmetia-tdz).
- Only atoms are plain trackable refs (jank vars take no watches).

    jank --module-path src:test run test/native_reakt.jank

The native suite ports `test_reakt.clj` and `test_reakt_features.clj`;
`test_weak.clj` has no native counterpart; the lifetime tests replace it.

## License

Copyright © 2026 — present Marko Kocic <marko@euptera.com>

Licensed under the Eclipse Public License 2.0 ([EPL-2.0](LICENSE)).
