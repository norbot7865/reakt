# reakt

Standalone reactive engine: auto-dependency-discovering reactions, cursors,
batching, and weak subscriptions over plain atoms.

## Tests

    bb test
    jolt test

The JVM suite uses `clojure -M:test`.

## ClojureNative

`src/kmet/reakt/core.jank` is the jank host's engine: the same semantics
over map handles instead of reify'd IDeref refs.

- Read a reaction or cursor with `(kmet.reakt.core/deref-ref r)` — `@r`
  does not compile against a handle, because jank has no protocols or
  records for a custom deref. `tracked-deref` is unchanged in shape.
- There is no weak-reference registry on jank: a reaction's dependency
  watches hold it until `dispose!`. Owners dispose (the engine was already
  owned-liveness-first); nothing is auto-collected.
- A disposed ref answers nil on reads and refuses cursor writes (nil), the
  Babashka engine's inert-cursor contract.

    jank --module-path src:test run test/native_reakt.jank

## License

Copyright © 2026 — present Marko Kocic <marko@euptera.com>

Licensed under the Eclipse Public License 2.0 ([EPL-2.0](LICENSE)).
