---
title: Semantic versioning in Rust and Cargo
aliases:
  - Rust versioning
  - Cargo version requirements
references:
  - https://semver.org/
  - https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html
  - https://doc.rust-lang.org/cargo/reference/semver.html
  - https://doc.rust-lang.org/cargo/reference/resolver.html
  - https://doc.rust-lang.org/cargo/reference/publishing.html
  - https://doc.rust-lang.org/cargo/faq.html#why-have-cargolock-in-version-control
  - https://blog.rust-lang.org/2023/08/29/committing-lockfiles.html
  - https://rustsec.org/
tags:
  - rust
  - cargo
  - semver
created: 2026-12-20
---

# Semantic versioning in Rust and Cargo

## 1. The problems Cargo's versioning solves

| Hazard                                     | Implication                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Always taking the latest release           | An upstream release changes an API, and code that compiled yesterday fails today without any change of its own.                                                                                                                                                                                                  |
| Pinning exact versions everywhere with `=` | Bug patches and security fixes never arrive, and two libraries that pin different exact versions of a shared dependency cannot be combined.                                                                                                                                                                      |
| Different machines resolving differently   | A developer and the [[Glossary#^ci|CI]] server build on different days and silently receive different patch releases. A regression in one patch causes a bug that only some machines reproduce. |
| Diamond dependencies                       | Two libraries need incompatible versions of a third.                                                                                                                                                                                                                                                             |
| Ambiguity of version compatibility         | Nothing indicates whether moving from 2.3 to 2.4 is safe except reading the changelog.                                                                                                                                                                                                                           |
| Releases that change or disappear          | A published package is deleted or replaced, breaking every project that depends on it for backwards compatibility.                                                                                                                                                                                               |

Cargo answers these hazards with four cooperating mechanisms, each explained below.

- **Semantic versioning** gives every version number an agreed meaning, so the resolver can tell a safe change from an incompatible one.

- **Version requirements** express a *range* of acceptable versions rather than a single one (unless written with `=`), which lets patches flow in automatically while keeping breaking releases out.

- **The lockfile** records the exact version chosen for every crate, so that a range does not produce different builds at different times.

- **An immutable [[Glossary#^registry|registry]]** guarantees that a published version always refers to the same code and never disappears. The registry is the server that crates are published to and downloaded from, which for most projects is crates.io. It is separate from `Cargo.lock`, which is a file inside each project.

## 2. Reading the version numbers

The manifest below belongs to a hypothetical application. It depends on three hypothetical crates, chosen to show a stable crate, a crate early in development, and an experimental crate.

```toml
[package]
name = "my-app"
version = "0.1.0"
edition = "2024"

[dependencies]
parser = "1.4.2"
geometry = { version = "0.7.3", features = ["serde"] }
prototype = "0.0.5"
```

A manifest contains two kinds of version string, although they look alike.

- **[package] version**: The line `version = "0.1.0"` in `[package]` is the version of `my-app`. The field is optional and defaults to `0.0.0`, but it is required before a crate can be published.

- **[dependencies] version.** Every string under `[dependencies]` is a requirement. The string `"1.4.2"` means "1.4.2 *or any later compatible release*", not "exactly 1.4.2".

### SemVer (Semantic Versioning): Major, Minor and Patch

Each version has the form `MAJOR.MINOR.PATCH`, and each component carries a promise to the crate's users (SemVer 2.0.0, §6–§8).

| Component | Incremented when                                                                                         | Next version after `1.4.2` |
| --------- | -------------------------------------------------------------------------------------------------------- | -------------------------- |
| Major     | A change breaks existing users of the public API, such as removing a function or changing its signature. | `2.0.0`                    |
| Minor     | Functionality is added or deprecated without becoming incompatible.                                      | `1.5.0`                    |
| Patch     | A bug is patched without changing the API.                                                               | `1.4.3`                    |

Incrementing a component resets every component to its right to zero. The implication for a user is that an upgrade that changes only the minor or patch number should require no code changes, while a change to the major version may require some.

A version may also carry two optional suffixes.

- **A pre-release suffix** follows a hyphen, as in `2.0.0-beta.1`. It marks an unfinished release and ranks *below* the release it precedes, so `2.0.0-alpha < 2.0.0-beta.1 < 2.0.0-rc.1 < 2.0.0` (§9, §11).

- **Build metadata** follows a plus sign, as in `1.0.0+21AF26D3`. It is ignored entirely when comparing versions (§10).

### The zero-major rule and requirement ranges

SemVer reserves major version zero for initial development. Under clause §4, *"anything MAY change at any time"*, so strict SemVer offers no compatibility promise between any two pre-1.0 releases. This matters because many widely used Rust crates remain below 1.0 for years. If Cargo followed SemVer literally, no `0.y.z` dependency could ever receive an automatic bug fix.

Cargo therefore applies a narrower rule:

> [!quote] The Cargo Book
> Versions are considered compatible if their left-most non-zero major/minor/patch component is the same.

In effect, each component's role shifts one place to the right while the leading components are zero. A bare requirement such as `"1.4.2"` is a *default* (caret) requirement, identical to `"^1.4.2"`, and it admits the stated version plus every later version that this rule treats as compatible.

| Requirement | Breaking change is signalled by | Admitted range | Upgrades accepted automatically |
| ----------- | ------------------------------- | -------------- | ------------------------------- |
| `parser = "1.4.2"` (stable) | Major | `>=1.4.2, <2.0.0` | `1.4.3`, `1.5.0`, `1.9.12` |
| `geometry = "0.7.3"` (early development) | Minor | `>=0.7.3, <0.8.0` | `0.7.4`, `0.7.20` |
| `prototype = "0.0.5"` (experimental) | Patch; every release is breaking | `>=0.0.5, <0.0.6` | None |

The implication for publishers is that a `0.y.z` crate has only two signals available, "breaking" and "everything else", so users cannot tell a new feature from a bug fix by the number alone. A `0.0.z` crate makes no compatibility promise at all, so its users effectively pin one exact release.

- **Omitted components count as zero.** The requirement `"1.4"` means `>=1.4.0, <2.0.0`, and `"1"` means `>=1.0.0, <2.0.0`. The upper bound is unchanged, but the lower bound is more flexible.

- **Pre-releases are opt-in.** Requirements never match a pre-release unless they name one. If `parser 2.0.0-beta.1` is published, neither `"1.4.2"` nor `"2.0"` selects it; only a requirement such as `"2.0.0-beta.1"` does.

- **Features do not affect the range.** The `features = ["serde"]` key enables optional code in `geometry` without changing which versions are admitted. Features are resolved separately, as explained in [[Cargo Features#How Cargo resolves features]].

- **Other operators exist but are rarely needed.** Cargo also accepts tilde (`~1.4.2`, meaning `>=1.4.2, <1.5.0`), wildcard (`1.4.*`), comparison (`>= 1.4, < 1.6`) and exact (`= 1.4.2`) requirements. The recommended practices below explain why the default form is almost always the better choice.

### How Cargo chooses a version

A requirement only defines a range; the *resolver* picks one version from it. For each crate in the [[Glossary#^dependency-graph|dependency graph]], Cargo selects the newest published version that satisfies every requirement placed on that crate, and it records the result in `Cargo.lock`.

Two consequences follow, and they explain most of the recommended practices at the end of this note.

- **Compatible requirements are merged into one copy.** If `lib-a` requires `shared = "1.2"` and `lib-b` requires `shared = "1.5"`, Cargo builds a single `shared 1.x` (at least `1.5.0`) for both. Cargo does not allow two versions of a crate from the same compatible range in one graph, so requirements that no single compatible version can satisfy, such as `= 1.2.0` alongside `1.5`, cause a resolution error.

- **Incompatible requirements produce separate copies.** If `lib-a` requires `shared = "0.4"` and `lib-b` requires `shared = "0.5"`, the two ranges cannot overlap, so Cargo builds both versions side by side. This is how Cargo solves the diamond-dependency problem from Section 1.

> [!example] Duplicate Versions
> Running `cargo tree --duplicates` lists every crate that appears in more than one version:
>
> ```text
> shared v0.4.1
> └── lib-a v1.2.0
>     └── my-app v0.1.0
>
> shared v0.5.0
> └── lib-b v2.0.3
>     └── my-app v0.1.0
> ```
>
> The build succeeds, but the two copies have costs. Each is compiled separately, which adds build time and binary size bloat. More importantly, the compiler's type checker identifies every type by the crate that defines it, not only by its name, and each copy of `shared` is compiled as a separate crate. A `shared::Color` from version 0.4 and a `shared::Color` from version 0.5 are therefore (confusingly) two unrelated types, even if their source code is identical, so a value produced by `lib-a` *cannot be passed to a function in `lib-b`* that expects a `shared::Color`. 
> 
> The same applies to traits: implementing one copy's trait does not implement the other's. Compilation fails with a *mismatched-types error ([[Glossary#^error-codes|E0308]])* that names the same path on both sides, and the compiler adds a note suggesting that two versions of `shared` are in use. The borrow checker plays no part in this error, because it analyses only ownership and lifetimes, in code that has already passed type checking.

## `Cargo.lock` and Reproducible Builds

A requirement in `Cargo.toml` states which versions may be used; `Cargo.lock` then pins which versions *are* used. It lists every crate in the dependency graph, including indirect dependencies that the manifest never names, together with its source and a checksum for attestation.

```toml
[[package]]
name = "parser"
version = "1.4.7"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "<sha256 of the published package>"
dependencies = [
 "memchr",
]
```

Each `[[package]]` entry is one node of the [[Glossary#^dependency-graph|dependency graph]], and its `dependencies` list holds the edges to the crates it depends on. `Cargo.lock` is therefore the resolved dependency graph saved to disk. Every time a command such as `cargo build` runs, Cargo loads this saved graph into memory, checks that it still satisfies the requirements in `Cargo.toml`, and uses it to decide what to compile and in which order. Running `cargo tree` prints the graph in the terminal.

Two details are never saved in the lockfile, so Cargo works them out in memory on every build.

- **Enabled features.** Which optional features of each crate are switched on is decided at build time, as described in [[Cargo Features#How Cargo resolves features]].

- **Platform-specific dependencies.** The lockfile lists dependencies for every platform, such as Windows-only and Linux-only crates, and each build compiles only those needed for the platform it is compiling for.

The `source` and `checksum` fields depend on the registry being immutable. Because a published version can never change, a given name, version and checksum always identify the same code. If a downloaded crate ever failed to match its checksum, Cargo would refuse to build it.

Cargo creates the lockfile on the first build and changes it only when it must. Adding a dependency, or editing a requirement so that the locked version no longer satisfies it, causes Cargo to resolve just the affected crates. Every other entry stays exactly as it was until someone runs `cargo update`. In a workspace, all member crates share a single `Cargo.lock` at the workspace root, so they always build against the same versions.

### Why a lockfile is committed

Rust encourages committing `Cargo.lock` to git version control, and `cargo new` sets projects up to do so. A natural question is why this is necessary when SemVer already promises that compatible releases are safe. The answer is that SemVer is a promise made by people, not a guarantee enforced by the compiler.

- **Mistakes happen.** A maintainer can publish a patch release that accidentally breaks an API or introduces a regression.

- **Fixes change behaviour.** A bug fix is, by definition, a change in behaviour, and code somewhere may depend on the old behaviour, deliberately or not.

- **Requirements beyond the API change too.** A minor release may raise the minimum supported Rust version or add a new transitive dependency, either of which can break a build that compiled before.

Committing the lockfile turns each of these risks into a controlled event, and brings further benefits.

- **Updates are deliberate and reviewable.** Every machine builds the tested versions until someone runs `cargo update`. The change then appears as a diff in a commit with removed and added lines, so it can be reviewed, tested and reverted like any other change.

- **[[Glossary#^bisecting|Bisecting]] works.** Because every historical commit records its exact dependency versions, checking out an old commit rebuilds the old program, and tools such as `git bisect` can locate the commit that introduced a bug.

- **Downloads are verified.** The checksums ensure that the code downloaded on every machine is byte-for-byte identical to the code that was originally locked.

- **Auditing is possible.** Security scanners such as `cargo audit` and `cargo deny` compare the exact versions in `Cargo.lock` against the [[Glossary#^rustsec|RustSec]] advisory database, and report any crate in use that has a known vulnerability.

### When a Lockfile is Ignored

Cargo ignores the lockfile in two situations.

(1) The first situation is when a library is used as a dependency of another project. In that case, Cargo reads only the library's requirements in `Cargo.toml` and resolves them as part of the downstream project's dependency graph. The library's lockfile therefore controls only the library's own development and [[Glossary#^ci|CI]] builds. Its users may receive newer versions of its dependencies than the ones it was tested with. 

> For this reason, the official guidance before 2023 was that libraries should *not* commit their lockfile. The current guidance is to commit it by default. Library maintainers are then advised to run an additional CI job that subsequently runs `cargo update`, so that the library is tested against the newest compatible versions its users will actually receive.

(2) The second situation is when a tool is installed for command use with `cargo install`. By default, `cargo install` ignores the tool's lockfile in its repository and resolves the newest compatible versions at installation time. As a result, the installed tool may be built against dependency versions that its authors never tested. Passing `--locked` makes `cargo install` use the versions recorded in the tool's lockfile instead.

### Working with the lockfile

- **Updating within the allowable range.** Running `cargo update` moves every locked version to the newest release that satisfies the dependencies in `Cargo.toml`. The new versions are written to `Cargo.lock`, replacing the saved dependency graph. Running `cargo update parser` updates only the `parser` crate.

- **Pinning an exact version.** Running `cargo update parser --precise 1.4.5` locks a chosen version, provided it satisfies the requirement in `Cargo.toml`. With `parser = "1.4.2"`, the command `cargo update parser --precise 1.3.0` fails, because `1.3.0` falls below the minimum `SemVer` bound.

- **Crossing a breaking boundary.** No `cargo update` invocation moves `geometry` from `0.7` to `0.8`, because the new version lies outside the admitted range given implicitly in `Cargo.toml`.

- **Enforcing the lockfile in CI Workflows.** Passing `--locked` to `cargo build` or `cargo test` makes the command fail if `Cargo.lock` is missing or would need to change, rather than silently rewriting it. This catches a manifest edit that was committed without a matching lockfile.

## SemVer Recommended Practices

### Depending on crates

- **Write default requirements with all three components.** The resolver documentation recommends the form `"1.2.3"` for most dependencies. A full version states precisely which release your code was written against. Avoid `"*"` wildcard which accepts every version including breaking ones on `cargo update`.

- **Set the lower bound to the oldest version you actually need.** The lower bound is a claim that your code works with that version. Running `cargo add` records the newest release, which is fine for an application, but a library that raises its floor without reason forces every user to upgrade. Because the resolver always picks the newest version, the lower bound itself is rarely tested; the unstable nightly flag `-Z minimal-versions` resolves to the oldest permitted versions so that the claim can be checked.

- **Leave the upper bound to Cargo.** Caps such as `">=1.2, <1.5"` and exact `=` pins in a library cause the resolution errors described in Section 2. Control exact versions through `Cargo.lock` instead, which affects only your own builds.

- **Make breaking upgrades deliberate.** Consider pinning a pre-release with `=`, because once a pre-release is named, Cargo may move to a later pre-release of the same version, and pre-releases are allowed to break each other. Move across a breaking boundary in one focused change: read the changelog, edit the requirement and fix the resulting errors.

- **Reduce duplicate versions.** Run `cargo tree --duplicates` (or `cargo tree -d`) periodically. Where your own requirements cause a duplicate, **upgrading them to the version the rest of the graph uses removes a copy and avoids the type mismatches** described in Section 2. See [Version Incompatibility Hazards](https://doc.rust-lang.org/cargo/reference/resolver.html#version-incompatibility-hazards).

- **Declare a minimum supported Rust version.** Setting `rust-version` in `[package]` documents the oldest toolchain the crate supports. Under resolver `"3"`, the default from edition 2024 onwards, Cargo prefers dependency versions whose own `rust-version` is compatible, which prevents a dependency update from silently requiring a newer compiler.

### Publishing crates

- **Start at `0.1.0` and reach `1.0.0` when the API is finally stable.** Follow the zero-major rule while the API is unsettled. Releasing `1.0.0` is a commitment to stability.

- **Treat public dependencies as part of your API.** If a public function accepts or returns a type from a dependency, upgrading that dependency across a breaking boundary changes your API too, so it is a major change. For that same reason, the Rust API Guidelines state that a crate should not be stable if its public dependencies aren't.

- **Classify every change before releasing.** The Cargo SemVer compatibility guide lists concrete cases. Removing or renaming a public item, adding a trait method without a default, adding a variant to an enum not marked `#[non_exhaustive]`, and removing a Cargo feature are major changes. Adding a public item or a new Cargo feature is minor, and raising the minimum supported Rust version is classed as possibly breaking. 
	
	Classifying changes by hand is error-prone, and a mistake is costly. If a breaking change is published as a minor or patch release, every project whose requirement admits the new version receives it automatically on its next `cargo update`. The community tool `cargo-semver-checks` guards against this by comparing the public API of the release about to be published with that of the previously published version, catching any change that requires a larger version bump than the one chosen. Running it before `cargo publish`, or as a [[Glossary#^ci|CI]] job, catches many of these mistakes before release.
	
- **Keep internal crates unpublishable.** For a crate that should never reach crates.io, setting `publish = false` in `[package]` prevents accidental publication.

- **Yank rather than replace.** If a release is faulty, publish a fixed version first, then yank the bad one. Yanking prevents new projects from resolving to it, but projects whose lockfiles already contain it continue to build, so **yanking alone does not remove a vulnerable version from existing projects**. For a security flaw, also file a [[Glossary#^rustsec|RustSec]] advisory, so that `cargo audit` warns the projects using the vulnerable version.

	To yank a version, an owner of the crate runs `cargo yank` with the crate name and version, after authenticating once with `cargo login`. For example, `cargo yank parser --version 1.4.3` yanks `parser 1.4.3`, and adding `--undo` reverses the yank if it was a mistake. Owners can also yank a version from the crate's page on crates.io.

## Questions and Answers

> [!question]- Does `parser = "1.4.2"` mean the project always uses version 1.4.2?
> No. It is a default (caret) requirement, so it admits `>=1.4.2, <2.0.0`. The exact version actually used is whichever one `Cargo.lock` records. A version can however be pinned in `Cargo.toml` using `=1.4.2` in which case `Cargo.lock` uses that specific version.

> [!question]- Why is `0.7.3` → `0.8.0` a breaking change when `1.4.2` → `1.5.0` is not?
> Cargo treats versions as compatible only when their leftmost non-zero component matches. Below 1.0, the minor component is the left-most non-zero one, so it takes on the role of breaking changes that the major component plays in a stable crate.

> [!question]- If a requirement admits a range, why doesn't the build change every time a new patch is published?
> Because `Cargo.lock` pins the version chosen at its first resolution. Cargo changes a locked version only when a requirement no longer allows it and `--locked` isn't used, or when someone runs `cargo update`.

> [!question]- Why commit `Cargo.lock` when SemVer already promises that compatible releases are safe?
> SemVer is *a promise* made by people based on trust, not a guarantee enforced by the toolsets. Patch releases can contain regressions, and minor releases can raise the minimum Rust version. A committed lockfile ensures every machine builds the same tested versions, turns each update into a reviewable commit, and keeps `git bisect` reliable.

> [!question]- Why should a library avoid upper-bound caps and exact `=` pins?
> Cargo allows only one version of a crate per compatible range in a dependency graph. If one library pins `= 1.2.0` and another needs `1.5`, no single version satisfies both, and resolution fails for every project that uses the two libraries together.

> [!question]- Why can two versions of the same crate appear in a build, and why does it matter?
> Requirements on incompatible versions, such as `0.4` and `0.5`, cannot be merged, so Cargo builds both. The build succeeds, but compile time and binary size grow, and the compiler's type checker treats each copy as a separate crate. A type from one copy therefore cannot be used where the other copy's type of the same name is expected.

> [!question]- A library at `1.4.2` adds a trait method without a default implementation. What should its next version be?
> It should be `2.0.0`. Every existing implementor of the trait would fail to compile, so the change is major, and the minor and patch components reset to zero.

> [!question]- When should a crate release `1.0.0`?
> When its public API is stable and its public dependencies are stable too. From then on, the major component signals breaking changes and the minor and patch components can distinguish new features from fixes.

> [!question]- A published release contains a serious bug. Can it be deleted or replaced?
> No. Published versions are permanent. The correct response is to publish a fixed version and yank the faulty one. Yanking stops new projects from resolving to it, but projects that have already locked it continue to use it until they update.

## Glossary

Terms used in this note are defined in the shared [[Glossary]].

## References

- Preston-Werner, T. *Semantic Versioning 2.0.0.* https://semver.org/

- The Cargo Book, "Specifying dependencies". https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html

- The Cargo Book, "SemVer compatibility". https://doc.rust-lang.org/cargo/reference/semver.html

- The Cargo Book, "Dependency resolution". https://doc.rust-lang.org/cargo/reference/resolver.html

- The Cargo Book, "Publishing on crates.io". https://doc.rust-lang.org/cargo/reference/publishing.html

- The Cargo Book, "Frequently asked questions". https://doc.rust-lang.org/cargo/faq.html

- The Rust Blog, "Change in guidance on committing lockfiles" (2023). https://blog.rust-lang.org/2023/08/29/committing-lockfiles.html

- Rust API Guidelines, "Necessities" (C-STABLE). https://rust-lang.github.io/api-guidelines/necessities.html

- Rust Secure Code Working Group, *RustSec Advisory Database*. https://rustsec.org/
