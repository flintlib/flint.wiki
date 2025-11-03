*October 27­–31, 2025*

https://flintlib.github.io/workshop2025_october.html

# Zulip chat

https://sagemath.zulipchat.com/#narrow/stream/408539-flint

# Topics

## Mod p arithmetic (small-prime FFTs etc.)

People: Vincent, Fredrik, Albin, Dimitri, Maël

* Faster and sparser construction of irreducible polynomials over GF(p) [#2417](https://github.com/flintlib/flint/pull/2417)
* Add fast nmod_vec_invert: [#2432](https://github.com/flintlib/flint/pull/2432)
* Preconditioned modular multiplication for nmod_poly [#2444](https://github.com/flintlib/flint/pull/2444)
* First version of multipoint evaluation at points in geometric progression for `nmod_poly`: close to ready [#2449](https://github.com/flintlib/flint/pull/2449)
* Many additions of randomisation functions [#2448](https://github.com/flintlib/flint/pull/2448), [#2430](https://github.com/flintlib/flint/pull/2430), minor documentation improvements [#2425](https://github.com/flintlib/flint/pull/2425)
* First version of truncated FFT in `n_fft` in progress, [#2107](https://github.com/flintlib/flint/pull/2107) will be updated soon

## Polynomial root-finding

People: Guillaume, Fredrik

* Fixing initial value selection [#2422](https://github.com/flintlib/flint/pull/2422)

## p-adic arithmetic

People: Rubén, Fredrik

* Plans for new implementations: [#2447](https://github.com/flintlib/flint/issues/2447)

## Generic polynomials

People: Ricardo, Fredrik, Marc

* Complex multiplication for generics and fmpzi [#2440](https://github.com/flintlib/flint/pull/2440)
* Kronecker substitution multiplication for ``gr_poly`` with polynomial coefficients [#2441](https://github.com/flintlib/flint/pull/2441)
* Add ``gr_mpoly_derivative`` and ``gr_mpoly_integral`` [#2431](https://github.com/flintlib/flint/pull/2431)
* Access to generator names [#2314](https://github.com/flintlib/flint/pull/2314)
* Add ``_gr_mpoly_normalise`` to remove zero coefficients [#2439](https://github.com/flintlib/flint/pull/2439)
* Minor fixes [#2450](https://github.com/flintlib/flint/pull/2450)

## Ordinary differential equations

People: Marc

* Some progress on the implementation of error bounds (part of [#2186](https://github.com/flintlib/flint/pull/2186))

## Arb

People: Joel
* Improve `arb_min/max/minmax` for non-overlapping input [#2456](https://github.com/flintlib/flint/pull/2456)

## Miscellaneous

People: Ricardo, Andrii

* Add ``jet_poly`` example with total derivative [#2451](https://github.com/flintlib/flint/pull/2451) (draft)
* Add ``fmpz_mod_mpoly_set_fmpz_mpoly`` and ``fmpz_mod_mpoly_get_fmpz_mpoly`` [#2445](https://github.com/flintlib/flint/pull/2445)

## Ideals and Gröbner bases

People: Andrii

* Add ``fmpz_mod_mpoly_buchberger_naive`` [#2445](https://github.com/flintlib/flint/pull/2445)

## Maintenance

People: Albin, Fredrik

* Provide `inlines.c` for `acb_theta` [#2413](https://github.com/flintlib/flint/issues/2413)
* Trigger CI only when necessary [#2433](https://github.com/flintlib/flint/pull/2433)
* Test documentation on CI without building PDF on pull requests [#2435](https://github.com/flintlib/flint/pull/2435)
* Fix some compiler warnings [#2429](https://github.com/flintlib/flint/pull/2429)
* Push `-Wmissing-prototypes` by default to CFLAGS [#2438](https://github.com/flintlib/flint/pull/2438)
* General CI updates [#2453](https://github.com/flintlib/flint/pull/2453), [#2454](https://github.com/flintlib/flint/pull/2454), [#2463](https://github.com/flintlib/flint/pull/2463) (and more incoming)
* Fix inline assembly for x86 processors [#2460](https://github.com/flintlib/flint/pull/2460)
* Fix linking of symbol `d_randtest` in tests as this messes with static libraries [#2459](https://github.com/flintlib/flint/pull/2459)
* Declare a lot of internal functions as `static`, and (temporarily) declare some other internal functions in `*/impl.h` headers [#2452](https://github.com/flintlib/flint/pull/2452)
* Started investigating issue [#2340](https://github.com/flintlib/flint/pull/2340)