# Changelog

All notable changes to `laranail/license-kit` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Changed

- **`paragonie/paseto` moves from `^3.5` to `^4.0`.** Version 4 requires the PHP `gmp` extension, so installing
  this package now needs `ext-gmp` as well as `ext-sodium`. The CI jobs that set up PHP name `gmp`, and the
  installation page lists it as required. `PasetoTokenService` and its 309-test suite needed no code change.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.
- **The sluggable trait choice now has its precondition under a test.** `LicenseTemplate` resolves
  the collision between `spatie/laravel-sluggable` 6 and `HasUlids` with
  `HasUlids::resolveRouteBindingQuery insteadof HasSlug`, which is the right choice only while the
  model does not use sluggable's self-healing URLs — sluggable's version of that method is what
  rebuilds a stale slug, so enabling the feature while the trait choice stands would disable it
  **silently**: no error, just URLs that never heal. A comment said the model does not use them and
  nothing enforced it. A test now asserts `getSlugOptions()->selfHealingUrls` is false, proven red
  by adding `->selfHealing()` to the model, so the `insteadof` has to be revisited in the same
  change rather than discovered later.

- **`keys.issue-signing --kid=` issued a signing key with an empty key id.** The default was applied
  with `??`, which substitutes for `null` only; an option supplied without a value arrives as `''`
  and passed straight through. The empty string was then persisted as the key's `kid`, used when
  signing, and returned to the caller -- and a `kid` is how a key is found again, so rotation and
  lookup silently had nothing to match on.

- **`check-expirations --expiring-within=<non-numeric>` reported no expiring licences.** `(int)` on
  a typo is `0`, so the window became `[now, now]` and the query could not match anything. The
  command then said zero licences were expiring, which is indistinguishable from the good news.

### Changed

- **Requires `spatie/laravel-sluggable` `^6.0`** (was `^4.0`). Sluggable 6 adds its own
  `resolveRouteBindingQuery()`, which collided with `HasUlids`' and stopped `LicenseTemplate` from
  loading at all. The model now keeps `HasUlids`' version, so route binding behaves as before: a
  malformed ULID is rejected before any query runs.

- Test credentials are generated at run time with `TestCredentials` instead of being written into
  the tests, and `tests/Architecture/NoLiteralCredentialsTest.php` fails the suite on any literal
  credential left behind, so secret scanning has nothing to report. A second test there keeps
  every generated credential's purpose a single plain word, because secret scanning reads a
  compound purpose as the password itself. The `laranail/package-tools` floor is now `^0.1.10`,
  the first release shipping that check.

- The base `Commands\Command` applies `laranail/package-tools`' `Commands\Concerns\ReadsOptions`,
  whose accessors report an absent and an empty option alike.

- **The API route names, rate limiters and token binding are vendor-scoped.** Route names
  `licensing.*` are now `laranail-license-kit.*` (10 routes), the rate limiters
  `licensing-{validate,register,token}` are `laranail-license-kit.{validate,register,token}`, and
  the offline-token service is bound as `laranail.license-kit.token`. Each lived in a flat,
  host-owned registry, where a sibling package or the application claiming the same key silently
  replaces it. URL paths and the `licensing` config key are unchanged. Requires
  `laranail/package-tools ^0.1.3` for `hasDeprecatedRouteNames()`.

### Added

- **`tests/Feature/NamingConventionTest.php`** reads the live router, rate limiter and container
  registries through package-tools' `AssertsRegisteredNames`, and checks every deprecated alias
  still resolves and announces itself once.

- **`assertNoNullOnlyOptionGuards()` is enforced over `src/`.** One read is exempt, annotated on its
  own line: `IssueSigningKeyCommand`'s `--days` branch tests `!== null` but validates `is_numeric()`
  and `> 0` inside, so an empty value fails closed with a message.

### Deprecated

- **Route names `licensing.*`.** They still generate the same URLs, through package-tools'
  `BareRouteNameAliases`, with one `E_USER_DEPRECATED` notice per name. `Route::has()` answers
  false for them, as for any alias. Use `laranail-license-kit.*`.
- **Rate limiters `licensing-validate`, `licensing-register`, `licensing-token`.** Still registered;
  each announces itself once and delegates to its scoped limiter. Use
  `laranail-license-kit.{validate,register,token}`.
- **Container key `licensing.token`.** An alias of `laranail.license-kit.token`, resolving the same
  instance. A container alias cannot raise a notice, so this is documented only.

All three are removed no earlier than the next minor after 0.1.

## [0.1.0] - 2026-07-11

Initial public release.

[Unreleased]: https://github.com/laranail/license-kit/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/laranail/license-kit/compare/v0.1.0...v0.2.0
