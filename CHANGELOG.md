# Changelog

## [0.7.4](https://github.com/seuros/journal_machines/compare/journal_machines/v0.7.3...journal_machines/v0.7.4) (2026-12-31)


### Bug Fixes

* **deps:** raise the offset-machines floor to 0.6.1 ([d170c81](https://github.com/seuros/journal_machines/commit/d170c8108c89776e57fb257bf5260e7aa1795841))
* **deps:** require magnus 0.10 and matryona-machines 0.8 ([ce70f4d](https://github.com/seuros/journal_machines/commit/ce70f4d2e88bbef038311a0e743e632ca0cc725f))

## [0.7.3](https://github.com/seuros/journal_machines/compare/journal_machines/v0.7.2...journal_machines/v0.7.3) (2026-12-28)


### Bug Fixes

* scan reader pins once per iterator ([8c77e8e](https://github.com/seuros/journal_machines/commit/8c77e8ec01b48ba50caec8c0feb555c91bee8b53))

## [0.7.2](https://github.com/seuros/journal_machines/compare/journal_machines/v0.7.1...journal_machines/v0.7.2) (2026-11-16)


### Features

* bounded replay window over a caller-stored log ([30c71d3](https://github.com/seuros/journal_machines/commit/30c71d3669ee40d755783422178b2de05144657f))

## [0.7.1](https://github.com/seuros/journal_machines/compare/journal_machines/v0.7.0...journal_machines/v0.7.1) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a handle runs no Ruby ([f87e049](https://github.com/seuros/journal_machines/commit/f87e049d521da4c49f9b160a5247c2a94307aaf5))

## [0.7.0](https://github.com/seuros/journal_machines/compare/journal_machines/v0.6.1...journal_machines/v0.7.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* replace Segment pinned bool with a Retention enum

### Features

* replace Segment pinned bool with a Retention enum ([98d6904](https://github.com/seuros/journal_machines/commit/98d690430cea94988b5ceb7389d7238999896dcd))

## [0.6.1](https://github.com/seuros/journal_machines/compare/journal_machines/v0.6.0...journal_machines/v0.6.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4 and read the Segment replacement with optional_typed ([f318c31](https://github.com/seuros/journal_machines/commit/f318c317503a121503ce9865fd51f0289e6398c0))

## [0.6.0](https://github.com/seuros/journal_machines/compare/journal_machines/v0.5.0...journal_machines/v0.6.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona 0.3: optional_positive, integer_in and boolean readers, names_only refusal table

### Features

* adopt matryona 0.3: optional_positive, integer_in and boolean readers, names_only refusal table ([ab0f05d](https://github.com/seuros/journal_machines/commit/ab0f05dc11b473e24308f7696af71be55674ee11))

## [0.5.0](https://github.com/seuros/journal_machines/compare/journal_machines/v0.4.0...journal_machines/v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2: exact-class Pin/Replacement handles, positive thresholds, compiler-checked symbol tables

### Features

* adopt matryona-machines 0.2: exact-class Pin/Replacement handles, positive thresholds, compiler-checked symbol tables ([53ef3b1](https://github.com/seuros/journal_machines/commit/53ef3b10ded3b1b994e2da14f04ecd5dcf5c7a7c))

## [0.4.0](https://github.com/seuros/journal_machines/compare/journal_machines/v0.3.0...journal_machines/v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* validate values through the core, value handles, native answers, read Policy by exact class, clone-then-keep roll/reclaim

### Features

* validate values through the core, value handles, native answers, read Policy by exact class, clone-then-keep roll/reclaim ([5b00d40](https://github.com/seuros/journal_machines/commit/5b00d406d92bdfb6f1ec331b60c61243ec013994))

## [0.3.0](https://github.com/seuros/journal_machines/compare/journal_machines/v0.2.0...journal_machines/v0.3.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* handles are issued through periscope-machines. Every instance can be built with a scope; a handle from another scope is refused before any lookup; all handle kinds of an instance share one sequence; resumed restores the sequence after a restart. Handles of a journal no longer share raw values; release of a pin that is not held is Stale; the Ruby owner tag is gone.

### Features

* draw segment ids, pin generations and attempts from one scoped periscope sequence; add Journal::resumed ([6a9b959](https://github.com/seuros/journal_machines/commit/6a9b9597aceffa452dee5d74903f99b184a15d2e))

## [0.2.0](https://github.com/seuros/journal_machines/compare/journal_machines/v0.1.2...journal_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats only when provable, Duration time, Ruby mirrors the core. No compatibility aliases. Requires offset-machines >= 0.3. A repeated confirm with another payload is Mismatch; releasing a pin that is not held is Stale.

### Features

* one Refusal enum with Result everywhere, provable repeats only, Duration time, Ruby Policy and _from pin calls ([f820899](https://github.com/seuros/journal_machines/commit/f8208990722b8407f206f8714c5708720f72dc74))

## [0.1.2](https://github.com/seuros/journal_machines/compare/journal_machines/v0.1.1...journal_machines/v0.1.2) (2026-11-13)


### Features

* add pin_checkpoint_from and checkpoint_from to the Ruby journal ([a42f1da](https://github.com/seuros/journal_machines/commit/a42f1dace271d39d47264133d63bcd3d1101e441))

## [0.1.1](https://github.com/seuros/journal_machines/compare/journal_machines-v0.1.0...journal_machines/v0.1.1) (2026-11-12)


### Features

* initial extraction ([1e4f7a9](https://github.com/seuros/journal_machines/commit/1e4f7a9c3344bd27293fc3f51ee66e22d266e183))
