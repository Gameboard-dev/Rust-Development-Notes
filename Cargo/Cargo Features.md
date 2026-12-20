---
title: Cargo features and the feature resolver
aliases:
  - Cargo features
  - Feature unification
references:
  - https://doc.rust-lang.org/cargo/reference/features.html
  - https://doc.rust-lang.org/cargo/reference/resolver.html#features
  - https://rusthacks.dev/library/cargo-resolver-explained
tags:
  - rust
  - cargo
  - features
created: 2026-12-20
---
## How Cargo resolves features


A *feature* is a named, optional part of a crate, declared in that crate's `[features]` table. 
Enabling a feature compiles extra code into the crate, and it may also pull in optional dependencies. 

Features are resolved separately from versions. The resolver first chooses one version of each crate, and then decides which features each crate is compiled with.

```toml
[dependencies]
# The crate's default features, plus the "serde" feature
geometry = { version = "0.7.3", features = ["serde"] }

# Only the "std" feature; the crate's default features are switched off
parser = { version = "1.4.2", default-features = false, features = ["std"] }

# Resolved for every platform, but compiled only when building for Windows
[target.'cfg(windows)'.dependencies]
win-console = { version = "2.1.0", features = ["colors"] }
```

Most crates switch on a set of `default` features automatically. Writing `default-features = false` turns that off, and the `features` list then names exactly the features you need. Doing so keeps unneeded code, and the dependencies it would pull in, out of the build, which reduces compile time and binary size.

### Features you did not ask for can still be compiled back in

Cargo builds only one copy of a crate per compatible range, so that single copy must serve every crate that depends on it. Cargo therefore compiles it with the *union of all features* that any dependency enables. This is called *feature unification*, and it has three practical consequences.

- **Disabling default features is a request, not a guarantee.** If `my-app` sets `default-features = false` on `parser`, but `lib-a` depends on `parser` with its defaults, then `parser` is compiled with its default features for everyone, including `my-app`.

- **Workspace members can affect each other.** When several workspace members are built together, for example with `cargo build --workspace`, the features of their shared dependencies are unified across all of them. A member may therefore be compiled with more features than when it is built on its own.

- **Missing feature declarations can go unnoticed.** If your code uses functionality behind a feature that you never enabled, it still compiles as long as another crate in the graph happens to enable that feature. The build then breaks unexpectedly when that other crate is removed or changes its own feature list.

For these reasons, the Cargo Book requires features to be *additive*. Enabling a feature should never remove functionality, and any combination of features should still compile. Mutually exclusive features, such as two backends that cannot both be enabled, should be avoided, because unification can switch both of them on.

### Features you did ask for can still be compiled out

A feature listed in `Cargo.toml` does not guarantee that its code reaches the final binary, because some code applies only to particular target platforms.

- **Platform-specific dependencies are compiled only for their platform.** The resolver chooses versions for dependencies under a `[target.'cfg(...)']` table as if every platform were enabled, so they appear in `Cargo.lock` on every machine. However, Cargo compiles them only when building for a matching target. A build for Linux never compiles `win-console`, so its `colors` feature never reaches the binary.

- **Features requested for other platforms are ignored.** Under feature resolver version 2, which is the default from edition 2021 onwards and is kept by resolver `"3"`, features enabled through a platform-specific dependency apply only when building for that platform. If a Windows-only dependency enables a feature of a crate that all platforms share, a Linux build of that shared crate does not receive the feature. The older resolver version 1 would have enabled it on every platform.

- **Code inside a crate can be conditional on the platform.** A crate can mark code with attributes such as `#[cfg(windows)]`, or `#[cfg(all(windows, target_arch = "x86"))]` for 32-bit Windows only. Code marked this way is compiled only for matching targets, even when the feature that contains it is enabled.

Feature resolver version 2 also keeps features apart for two other kinds of dependency. Features enabled for build dependencies and procedural macros, which run on the build machine, are not unified with the same crates used as normal dependencies. Features enabled for development dependencies apply only when tests, examples or benchmarks are being built. As a result, a feature that only the test suite needs does not leak into the release binary.

> [!tip] Inspecting the resolved features
> Running `cargo tree -e features` shows every enabled feature and which crate enabled it. Running `cargo tree -f "{p} {f}"` gives a compact list of the features enabled on each crate. Adding `-i parser` (short for `--invert parser`) shows how features flow into one crate, and adding `--target x86_64-pc-windows-msvc` shows the graph as it would be built for 64-bit Windows instead of the current machine.

## Recommended Practices

- **Enable every feature your code uses, and only those.** Declare each feature you rely on explicitly, rather than depending on another crate to enable it through unification. Where a crate's defaults include code you do not need, set `default-features = false` and list the features you want.

- **Keep features additive.** Because feature unification can switch on any combination of a crate's features, design each feature so that enabling it only adds functionality, and make sure every combination compiles.

## Questions and Answers

> [!question]- Why might a crate be compiled with features that `Cargo.toml` disabled, or without features that it enabled?
> Cargo compiles one copy of each crate with the union of the features that every dependent requests, so another crate can switch on features you turned off with `default-features = false`. In the other direction, dependencies and code that are specific to a platform are compiled only when building for that platform, so their features never reach a binary built for a different one.

## Glossary

Terms used in this note are defined in the shared [[Glossary]].

## References

- The Cargo Book, "Features". https://doc.rust-lang.org/cargo/reference/features.html

- The Cargo Book, "Dependency resolution", section "Features". https://doc.rust-lang.org/cargo/reference/resolver.html#features
