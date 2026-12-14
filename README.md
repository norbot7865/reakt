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
- Only atoms are plain trackable refs (jank vars take no watches).

    jank --module-path src:test run test/native_reakt.jank

The native suite ports `test_reakt.clj` and `test_reakt_features.clj`;
`test_weak.clj` has no native counterpart.

## License

Copyright © 2026 — present Marko Kocic <marko@euptera.com>

Licensed under the Eclipse Public License 2.0 ([EPL-2.0](LICENSE)).
