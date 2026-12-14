# Native weak references (kmetia-tdz)

Question: can reakt's JVM weak registry (reactions collected when the
caller drops them) be restored natively with Boehm GC disappearing links?

## The crash was the probe's pointer

`object_ref::raw()` is a NaN-boxed pointer: the high 16 bits are `0xFFFA`
(`jank/runtime/oref.hpp`, `pointer_nan_tag`), the low 48 the address. Passing
it to `GC_general_register_disappearing_link` registered an address outside
the heap, and the next collection crashed in `GC_is_marked` (from
`GC_finalize`). Masking it, `raw() & 0x0000ffffffffffff`, gives the real heap
pointer: `GC_base(p) == p`, the registration works, no crash.

## But clearing is not deterministic

With a correct pointer, a slot (`GC_malloc_atomic`, so it does not keep the
target alive) is cleared when its target is otherwise unreachable, and stays
set while the target is reachable from a var, a map or a vector (all
checked). Dropped objects are cleared unreliably, though: of 50 dropped
atoms usually 0 or 1 were cleared after three `GC_gcollect` calls, and one run
cleared all 50. Boehm scans the stack and registers conservatively, and
jank's JIT frames leave stale references that keep a dropped object alive for
an unpredictable time.

## Decision

A weak registry would be best-effort at most: a dropped reaction could stay
registered (watching its sources) for an unbounded time, which is the leak
explicit `dispose!` exists to prevent. reakt and hikap keep the explicit
ownership rules in their READMEs (always `dispose!`; collect and dispose by
owner). Revisit if jank ships first-class weak references.

`weak_slot_probe.jank` reproduces both findings. It is not an upstream bug:
`raw()` is documented as the tagged representation.
