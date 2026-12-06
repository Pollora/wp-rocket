# Changelog

All notable changes to `pollora/wp-rocket` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-06

Before 1.0 a minor version may break: read the first line of *Changed*.

### Changed

- **BREAKING**: `WpRocketServiceProvider` is now `final` (CONV-08). A class that is not an extension point can no longer be subclassed: compose it instead
- The architecture rules (`tests/Arch.php`) now run as the `Architecture` suite of `phpunit.xml.dist`.
- PHPStan runs at level 10 (was 5). `illuminate/contracts`, which already came with `illuminate/support`, is now a direct requirement. A container that binds `config` to anything else than a configuration repository now throws `BindingResolutionException`.

### Fixed

- Development only: `antecedent/patchwork` 2.2.6 is required, the release that fixes directory iteration under Pest's stream wrapper (antecedent/patchwork#235), so that Pest mutants are no longer counted as caught when tests hang

## [0.1.0] - 2026-10-28

### Added

- `WpRocketServiceProvider`, moved out of the framework (`Pollora\ThirdParty\WpRocket`): it answers WP Rocket's `rocket_init_cache_dir_generate_htaccess` and `rocket_set_wp_cache_constant` filters from `wordpress.wprocket.generate_htaccess` and `wordpress.wprocket.set_cache_constant`, both off by default
- The two settings now have their defaults registered (`false`), a project's own values winning
- The old class name `Pollora\ThirdParty\WpRocket\WpRocketServiceProvider` still resolves, to the new class; it is removed in the next major release
