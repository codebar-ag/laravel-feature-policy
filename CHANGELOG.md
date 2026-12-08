# Changelog

All notable changes to `laravel-feature-policy` will be documented in this file.

## Unreleased

- PHP 8.6 and later are supported (`require.php` `^8.5`).

## v14.0.0 - 2026-12-08

### Breaking

- PHP 8.5 and Laravel 13 are required; older versions are no longer supported. PHP 8.3 and 8.4
  support is dropped (`"php": "8.5.*|8.6.*"`); applications on PHP 8.3/8.4 stay on v13.x.

### Dependencies

- `require.php` narrowed from `8.3.*|8.4.*|8.5.*|8.6.*` to `8.5.*|8.6.*`; the `illuminate/*` packages stay `^13.0`.
  `composer.lock` only gets the new platform constraint and content hash: no package version changed.
- CI tests PHP 8.5 and 8.6.
