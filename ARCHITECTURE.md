# Build architecture

How a libbitcoin source file becomes a signed, packaged release: the generator in this repository, the build files it writes into each library, the GitHub Actions workflows that run on those files, and the keys that sign the result.

This document describes `libbitcoin-build` at commit `8764fa0` and the `master` branches of the six generated repositories on 2026-12-31. The workflow and script names are those of the generated files. Settings that live on GitHub and not in a repository (environments, variables, secrets, reviewers) are listed in [section 8](#8-secrets-variables-and-who-can-sign) with the date they were read.

## Contents

1. [Overview](#1-overview)
2. [Repositories](#2-repositories)
3. [The generator](#3-the-generator)
4. [Generated build files](#4-generated-build-files)
5. [What runs on GitHub, and when](#5-what-runs-on-github-and-when)
6. [Release](#6-release)
7. [Packaging and distribution](#7-packaging-and-distribution)
8. [Secrets, variables and who can sign](#8-secrets-variables-and-who-can-sign)
9. [Maintenance](#9-maintenance)
10. [Not wired up](#10-not-wired-up)

## 1. Overview

```mermaid
flowchart LR
    subgraph build["libbitcoin-build"]
        xml["version4.xml<br/>manifest"]
        gsl["templates/**/*.gsl"]
        static["props/ workflow/ github/<br/>static files"]
    end

    subgraph repo["each libbitcoin-* repository"]
        src["include/ src/ test/ console/"]
        builds["builds/gnu<br/>builds/cmake<br/>builds/msvc"]
        gh[".github/workflows<br/>.github/guix<br/>.github/packaging"]
    end

    subgraph actions["GitHub Actions"]
        ci["Continuous Integration<br/>push, pull request"]
        rel["Release - Build<br/>by hand"]
        pkg["Package Release<br/>by hand"]
    end

    subgraph out["Published"]
        release["GitHub release<br/>binaries, .asc, .pkg"]
        packages[".deb, formula, image,<br/>Umbrel, StartOS"]
        feeds["apt repository<br/>Homebrew tap<br/>ghcr.io"]
    end

    xml --> gen(["generate4.sh<br/>(gsl)"])
    gsl --> gen
    static --> gen
    src -. "file lists" .-> gen
    gen --> builds
    gen --> gh
    builds --> ci
    gh --> ci
    gh --> rel
    rel --> release
    release --> pkg
    pkg --> packages
    packages --> feeds
```

Three properties hold throughout:

- **Everything generated is committed.** Building a library or `bs` needs only its own repository; `libbitcoin-build` and GSL are maintainer tools.
- **Nothing is released automatically.** A push or pull request runs tests. Tags, release builds, signing, packaging and distribution are each started by a maintainer.
- **Each signing key sits behind its own approval.** A release build stops three times and waits for the reviewer of the environment that holds the key.

## 2. Repositories

| Repository | Produces | Depends on | Release workflows |
| ---------- | -------- | ---------- | ----------------- |
| [libbitcoin-system](https://github.com/libbitcoin/libbitcoin-system) | library, `selector` | (optionally external secp256k1) | yes (`selector-*`) |
| [libbitcoin-database](https://github.com/libbitcoin/libbitcoin-database) | library | system | no |
| [libbitcoin-network](https://github.com/libbitcoin/libbitcoin-network) | library | system | no |
| [libbitcoin-node](https://github.com/libbitcoin/libbitcoin-node) | library | database, network | no |
| [libbitcoin-server](https://github.com/libbitcoin/libbitcoin-server) | library, `bs` | node | yes (`bs-*`) |
| [libbitcoin-explorer](https://github.com/libbitcoin/libbitcoin-explorer) | library, `bx` | network | yes (`bx-*`) |
| [libbitcoin-build](https://github.com/libbitcoin/libbitcoin-build) | the files above | | |
| [apt](https://github.com/libbitcoin/apt) | signed apt repository | releases of system, server, explorer | |
| [homebrew-tap](https://github.com/libbitcoin/homebrew-tap) | Homebrew formulae | releases of system, server, explorer | |

```mermaid
flowchart BT
    system["libbitcoin-system<br/>selector"]
    database["libbitcoin-database"] --> system
    network["libbitcoin-network"] --> system
    node["libbitcoin-node"] --> database
    node --> network
    server["libbitcoin-server<br/>bs"] --> node
    explorer["libbitcoin-explorer<br/>bx"] --> network
```

A repository gets the release workflows when its `<ci>` element in the manifest has at least one `<job release="true">`. At this commit that is system (6 entries), server (39) and explorer (6).

## 3. The generator

### 3.1 Layout of this repository

| Path | Content |
| ---- | ------- |
| `version4.xml` | The manifest: every repository, target, option, dependency, CI entry and template. |
| `generate4.sh`, `generate4.cmd` | Entry point. Removes `output/` and calls `generate.sh version4.xml`. |
| `generate.sh`, `generate.cmd` | Generates and runs the three process scripts for a manifest. Extra arguments select repositories by substring. |
| `process/*.gsl` | Templates of the process scripts: `generate_artifacts`, `copy_statics`, `copy_projects` (each as `.sh` and `.cmd`). |
| `templates/` | One GSL template per kind of generated file ([3.4](#34-templates)). |
| `lib/`, `library/` | GSL function libraries: manifest queries (`lib/xml.gsl`), file discovery (`lib/filesystem.gsl`), per-format emitters (`*-output.gsl`), MSBuild helpers, UUIDs; strings, math and collections with their tests. |
| `props/version4/` | Static MSBuild files copied into `builds/msvc`. |
| `workflow/version4/` | Static release files copied into `.github/guix` and `.github/actions`. |
| `github/version4/<repository>/` | Static packaging files and hand-written workflows of one repository. |
| `m4/` | Autoconf macros used by `configure.ac`. The copies in each `builds/gnu/m4` are not written by the generator. |
| `maintenance/` | `create-version-tag.sh`, copyright updaters. |
| `diagnostics/`, `docker/`, `examples/`, `sandbox/`, `cmake/` | Profiling scripts, standalone Docker builds, examples and scratch files. None is used by the generator. |
| `bin/winx64/gsl.exe` | GSL for Windows. |
| `MAINTAINED.md` | List of generated files with links. |

### 3.2 The manifest

`version4.xml` has nine top-level sections.

| Element | Lines (about) | Describes |
| ------- | ------------- | --------- |
| `<repository>` ×6 | 4–3820 | One per generated repository: version, languages, targets, options, compiler flags, `<ci>`. |
| `<canonical>` | 3821 | What is common to all: languages and file suffixes, warning flags for GCC/clang, the MSVC front end settings. |
| `<registrar id="build">` | 4097 | Axes of the build matrix: configuration, linkage, OS, platform, optimizations, runner images, toolchains, libc, compilers and versions. |
| `<registrar id="dependency">` | 4279 | Every dependency: GitHub owner and ref, how to build it with each method, its CMake and pkg-config names. |
| `<registrar id="presets">` | 4431 | The CMake presets as a property tree. |
| `<registrar id="build-options">` | 4710 | Options of the install scripts: canonical variable, data type, command line symbol. |
| `<registrar id="actions">` | 4983 | Every GitHub Action in use with its intended version and commit SHA, and the paths of the reusable workflows. |
| `<toolchain name="msbuild">` | 5023 | Visual Studio toolset, configurations (`StaticDebug` … `DynamicRelease`) and platforms (`Win32`, `x64`, `ARM64`). |
| `<templates>` | 5076 | Which template runs, where its output goes, and which static files accompany it. |
| `<files name="release-workflow">` | 5730 | Static files copied only to repositories that have release jobs. |

A `<repository>` contains:

```xml
<repository name="libbitcoin-server" email="…" description="…">
  <version major="4" minor="0" />
  <language id="c" /> <language id="c++" />

  <library name="libbitcoin-server" uuid="…" symbol="BCS">
    <configurable input="version.hpp.in" output="version.hpp" path="include/bitcoin/server" type="headers" />
    <sources path="src" recursive="true" />
    <headers path="include" recursive="true" root="true" />
    <option name="self-tests" type="with" default="no" comment="…" />
    <dependency name="libbitcoin-node" version="4.0.0" />
    <compiler standard="20"> … flags, defines, warnings … </compiler>
  </library>

  <test name="libbitcoin-server-test" uuid="…"> … </test>
  <binary name="bitcoin-server" …> … </binary>

  <ci>
    <coverage> <exclude path="…" /> </coverage>
    <entry image="ubuntu-24.04">
      <compiler lang="c" name="gcc" version="13" />
      <option name="gnu" value="--enable-isystem" />
      <job name="gnu" config="debug" link="static" coverage="lcov" gate="true" />
      <job name="cmake" config="release" link="static" />
    </entry>
    <entry>
      <option name="cmake" value="-Denable-avx2=ON" />
      <job name="cmake" config="release" link="static" release="true"
           basename="bs-linux-x64-avx2" host="x86_64-linux-gnu" />
    </entry>
  </ci>
</repository>
```

Source files are not listed in the manifest. A target names directories (`<sources path="src" recursive="true" />`) and the templates read the directory tree of the sibling checkout at generation time. Adding or removing a `.cpp`, `.hpp` or `.ipp` therefore requires a regeneration but no manifest change.

Three attributes of `<job>` decide where a CI job appears:

| Attribute | Effect |
| --------- | ------ |
| `gate="true"` | The job is in `ci.yml` (the check-in gate). Every job is in `ci-expanded.yml`. |
| `release="true"` | The job is a release build: it is in `release-build.yml` and in neither CI workflow. |
| `coverage="lcov"` | The job builds with coverage flags and uploads to Coveralls. |

### 3.3 A run

GSL (`gsl`, from [zeromq/gsl](https://github.com/zeromq/gsl)) must be on `PATH`, and the six repositories must be checked out beside `libbitcoin-build`, because the templates read their directory trees and the result is copied into them.

```
parent/
  libbitcoin-build/      <- run ./generate4.sh here
  libbitcoin-system/
  libbitcoin-database/
  libbitcoin-network/
  libbitcoin-node/
  libbitcoin-server/
  libbitcoin-explorer/
```

```mermaid
flowchart TD
    g4["generate4.sh"] -->|"rm -rf output"| g["generate.sh version4.xml"]

    g --> p1["gsl process/generate_artifacts.sh.gsl"]
    g --> p2["gsl process/copy_statics.sh.gsl"]
    g --> p3["gsl process/copy_projects.sh.gsl"]
    p1 --> s1["process/generate_artifacts.sh"]
    p2 --> s2["process/copy_statics.sh"]
    p3 --> s3["process/copy_projects.sh"]

    s1 -->|"gsl -script:templates/… version4.xml<br/>once per template"| o["output/version4/&lt;repository&gt;/…"]
    s1 -->|"chmod +x *.sh"| o
    s2 -->|"cp props/ workflow/ github/"| o
    o --> s3
    s3 -->|"cp -r"| r["../libbitcoin-*/"]
    r --> c["maintainer reviews the diff<br/>and commits in each repository"]
```

The generator is itself generated in the first step: `process/*.gsl` read `<templates>` and write the three shell scripts, which are not committed. Then:

1. **`generate_artifacts.sh`** runs GSL once for each `<template>`, in manifest order. Each template loops over the repositories and writes under `output/version4/<repository>/<outpath>/`.
2. **`copy_statics.sh`** copies the `<file>` children of each template, and of `<files name="release-workflow">` for repositories with release jobs. Three tokens are expanded in source and destination: `%repository%`, `%repository_dependency%` (once for every dependency, transitively) and `%target%` (once for every library, test and binary). A file marked `optional="true"` is skipped where its source does not exist; this is how `github/version4/libbitcoin-server/packaging/…` reaches only the server.
3. **`copy_projects.sh`** copies each `output/version4/<repository>` over the sibling checkout of that name. With arguments it copies only the repositories whose names contain one of them: `./generate.sh version4.xml server node`.

Nothing is committed or pushed by the generator. Files are overwritten, never deleted: a file that is no longer generated stays in the repository until it is removed by hand.

### 3.4 Templates

| Template | Output in each repository | From the manifest |
| -------- | ------------------------- | ----------------- |
| `cmake/CMakeLists.txt.gsl` | `builds/cmake/CMakeLists.txt` | targets, options, flags, dependencies, file lists |
| `cmake/CMakePresets.json.gsl` | `builds/cmake/CMakePresets.json` | `<registrar id="presets">` |
| `cmake/config.cmake.in.gsl` | `builds/cmake/<repository>-config.cmake.in` | dependencies |
| `gnu/configure.ac.gsl` | `builds/gnu/configure.ac` | options, flags and their test programs, dependencies |
| `gnu/Makefile.am.gsl` | `builds/gnu/Makefile.am` | targets, file lists |
| `gnu/pc.in.gsl` | `builds/gnu/<repository>.pc.in` | dependencies, public flags |
| `shell/runner.sh.gsl` | `builds/gnu/test_runner.sh` | tests |
| `shell/install-gnu.sh.gsl` | `builds/gnu/install-gnu.sh` | dependency registrar, build options |
| `shell/install-cmake.sh.gsl` | `builds/cmake/install-cmake.sh` | same |
| `shell/install-presets.sh.gsl` | `builds/cmake/install-presets.sh` | same |
| `shell/build-msvc.cmd.gsl` | `builds/msvc/build-msvc.cmd` | same, MSBuild toolchain |
| `msbuild/sln.gsl` | `builds/msvc/vs2026/<repository>.sln` | targets, UUIDs, configurations |
| `msbuild/vcxproj.gsl`, `vcxproj.filters.gsl` | `builds/msvc/vs2026/<target>/<target>.vcxproj[.filters]` | targets, file lists |
| `msbuild/project.props.gsl` | `builds/msvc/vs2026/<target>/<target>.props`, `<repository>.import.props` | flags, defines, options |
| `msbuild/properties.props.gsl` | `builds/msvc/properties/*.props` | `<canonical><msvc>` |
| `msbuild/packages.config.gsl` | `builds/msvc/vs2026/<target>/packages.config` | NuGet dependencies (none at this commit) |
| `msbuild/debug.natvis.gsl` | `builds/msvc/debug.natvis` | |
| `src/include.hpp.gsl` | `include/bitcoin/<name>.hpp` | every header under `include/bitcoin/<name>/` |
| `src/version.hpp.in.gsl`, `version.cpp.in.gsl` | `include/bitcoin/<name>/version.hpp.in`, `src/version.cpp.in` | version, library symbol |
| `git/gitignore.gsl` | `.gitignore` | `<ignore>` of the template and of the repository |
| `git/CODEOWNERS.gsl` | `.github/CODEOWNERS` | `<review>` of the template and of the repository |
| `vscode/*.gsl` | `builds/vscode/<name>.code-workspace`, `.vscode/settings.json` | |
| `yml/ci.yml.gsl`, `ci-expanded.yml.gsl` | `.github/workflows/ci.yml`, `ci-expanded.yml` | `<ci>`, action registrar (both through `base_ci_workflow.yml.gsl`) |
| `yml/release-build.yml.gsl` | `.github/workflows/release-build.yml` | release jobs |
| `yml/guix-*.yml.gsl` (5) | `.github/workflows/guix-*.yml` | release jobs, dependencies |
| `yml/sign_artifacts-*.yml.gsl` (3) | `.github/workflows/sign_artifacts-{azure,apple,pgp}.yml` | action registrar |
| `yml/macos-pkgbuild.yml.gsl`, `macos-staple.yml.gsl`, `release-append-pkg.yml.gsl` | `.github/workflows/…` | binaries of the repository |

The workflow templates below `release-build` are emitted only for repositories with release jobs.

Static files, copied unchanged:

| Source | Destination | Repositories |
| ------ | ----------- | ------------ |
| `props/version4/base/{Git,Messages,Output}.props` | `builds/msvc/properties/` | all |
| `props/version4/build/build_base.bat`, `nuget.config` | `builds/msvc/build/`, `builds/msvc/` | all |
| `props/version4/import/<repository>.import.xml` | `builds/msvc/vs2026/` | itself and every dependent |
| `props/version4/project/<repository>/<target>/<target>.xml` | `builds/msvc/vs2026/<target>/` | where present |
| `workflow/version4/guix/*` | `.github/guix/` | with release jobs |
| `workflow/version4/actions/setup-guix/action.yml` | `.github/actions/setup-guix/` | with release jobs |
| `github/version4/<repository>/packaging/**` | `.github/packaging/` | system, server, explorer |
| `github/version4/<repository>/workflows/*.yml` | `.github/workflows/` | system, server, explorer |

Generated text files carry the banner `GENERATED SOURCE CODE, DO NOT EDIT EXCEPT EXPERIMENTALLY`. The static files do not, and are edited here in `workflow/` and `github/`.

### 3.5 CI of this repository

`.github/workflows/ci.yml` runs on every push and pull request, and on demand. On `ubuntu-24.04` and `macos-latest` it builds GSL from `zeromq/gsl`, checks out the six repositories of the same owner at `master`, and runs `generate4.sh`. The job passes when generation completes; the output is not compared with what the repositories hold.

## 4. Generated build files

Each repository carries three independent build systems and one install script per system. All are generated from the same targets, options and file lists, so a source file, option or warning added in the manifest appears in all three.

### 4.1 From a header to a target

```mermaid
flowchart LR
    hpp["include/bitcoin/server/**/*.hpp<br/>**/*.ipp"]
    cpp["src/**/*.cpp"]
    test["test/**/*.cpp"]
    console["console/**"]

    hpp --> agg["include/bitcoin/server.hpp<br/>aggregate header"]
    hpp --> am["Makefile.am<br/>include_…_HEADERS"]
    hpp --> cm["CMakeLists.txt<br/>target_sources / install"]
    hpp --> vc["libbitcoin-server.vcxproj<br/>ClInclude / None"]
    cpp --> am
    cpp --> cm
    cpp --> vc
    test --> am
    test --> cm
    test --> vct["libbitcoin-server-test.vcxproj"]
    console --> am
    console --> cm
    console --> vcb["bs.vcxproj"]
```

- **`include/bitcoin/<name>.hpp`** includes every `.hpp` and `.h` below `include/bitcoin/<name>/`, and `version.hpp` (generated at build time from `version.hpp.in`). A new public header is reachable through `<bitcoin/server.hpp>` after a regeneration.
- **`.ipp`** files are installed with the headers and listed in the projects, but are not in the aggregate header; they are included by the header they implement.
- **`.vcxproj.filters`** reproduces the directory tree as Visual Studio filters. The server's `web/` sources are listed in `bs.vcxproj` by the `<web>` rule (`.css`, `.html`, `.js`, `.json`, `.mjs`, `.svg`, `.ts`, `.tsx`, excluding `dist` and `node_modules`).

### 4.2 GNU autotools (`builds/gnu`)

| File | Role |
| ---- | ---- |
| `configure.ac` | Options (`--enable-*`, `--with-*`), a compile-and-run test for each instruction set option, warning flags tested one by one, `pkg-config` checks for each dependency. |
| `Makefile.am` | `lib_LTLIBRARIES`, the test program (run by `make check`), `bin_PROGRAMS`, installed headers. |
| `<repository>.pc.in` | pkg-config file; carries the public flags and `Requires`. |
| `test_runner.sh` | Runs the test program for `make check`. |
| `install-gnu.sh` | Builds the dependencies and the repository ([4.5](#45-install-scripts)). |
| `m4/` | Autoconf macros (`ax_cxx_compile_stdcxx`, `ax_check_compile_flag`, …). |

`AUTHORS`, `COPYING`, `ChangeLog`, `INSTALL`, `NEWS` and `README` in `builds/gnu` exist because automake requires them. They are excluded from the CI path filters.

### 4.3 CMake (`builds/cmake`)

| File | Role |
| ---- | ---- |
| `CMakeLists.txt` | The same options as `-Denable-*=ON` and `-Dwith-*=ON`, `find_package` for each dependency, targets, tests (`ctest`), install and export rules. Requires CMake 3.30. |
| `CMakePresets.json` | Configure, build and test presets: `nix-gnu-{debug,release}-{static,shared}[-native]`, `win-{msvc,clangcl}-{debug,release}-{static,shared}`. |
| `<repository>-config.cmake.in` | Package configuration, found by dependents with `find_package( libbitcoin-node 4.0.0 REQUIRED )`. |
| `install-cmake.sh`, `install-presets.sh` | Install scripts for plain CMake and for presets. |

The release builds use `install-cmake.sh` ([6.3](#63-guix-verified-build)).

### 4.4 Visual Studio (`builds/msvc`)

| File | Role |
| ---- | ---- |
| `vs2026/<repository>.sln` | Solution with the library, test and binary projects of the repository. |
| `vs2026/<target>/<target>.vcxproj`, `.filters` | Project with file lists. Configurations `{Static,Dynamic}{Debug,Release}` (and hidden `LTCG*`), platforms `Win32`, `x64`, `ARM64`. |
| `vs2026/<target>/<target>.props` | Everything specific to the target: defines, include paths, options (`/p:Option-avx2=true` …), warning overrides. |
| `vs2026/<repository>.import.props`, `.import.xml` | What a dependent project needs in order to link this repository. Copied into each dependent. |
| `properties/*.props` | Shared property sheets by configuration and platform (`DebugLIB.props`, `ReleaseSEXE.props`, `x64.props`, …), plus `Git.props`, `Output.props`, `Messages.props`. |
| `build-msvc.cmd` | Runs `nuget restore` and MSBuild on the solution of each dependency in order, then on the repository's. |

`Git.props` adds a `ConfigureFiles` target that substitutes the version tokens ([4.6](#46-version)) before compilation, as `configure` and CMake do.

### 4.5 Install scripts

`install-gnu.sh`, `install-cmake.sh`, `install-presets.sh` and `build-msvc.cmd` have the same shape. Each one is specific to its repository: it knows the dependency chain and builds it in order into one prefix.

```mermaid
flowchart LR
    secp["secp256k1 v0.8.0<br/>only with --build-libsecp256k1"]
    secp -.-> sys["libbitcoin-system"]
    sys --> db["libbitcoin-database"]
    sys --> net["libbitcoin-network"]
    db --> node["libbitcoin-node"]
    net --> node
    node --> srv["libbitcoin-server<br/>+ tests"]
```

For each step the script obtains the source, configures, builds, installs, and for the last step also runs the tests.

| Option | Effect |
| ------ | ------ |
| `--prefix=<path>` | Install destination. |
| `--build-src-dir=<path>` | Where sources are, or are cloned to. |
| `--build-use-local-src` | Use a directory that already exists in `build-src-dir` instead of cloning. |
| `--build-limit=<none\|target\|dependencies\|external>` | Stop after the external dependencies, after the libbitcoin dependencies, or build only the repository itself. |
| `--build-config=<debug\|release>`, `--build-link=<dynamic\|static>` | Configuration and linkage. |
| `--build-obj-dir=<path>`, `--build-obj-dir-relative` | Out-of-tree object directory. |
| `--build-skip-tests`, `--build-skip-test-run` | Do not build tests; build but do not run them. |
| `--build-parallel=<n>` | Jobs. |
| `--hardware-optimized`, `--hardware-<name>` | Enable the instruction set options the processor supports, or one by name. |
| `--enable-*`, `--with-*`, `-D…` | Passed to every configure step. |

Without `--build-use-local-src` each dependency is cloned with `git clone --depth 1 --single-branch --branch master` from the `libbitcoin` organization (`<github owner="libbitcoin" tag="master" />` in the dependency registrar). An install script therefore builds the current `master` of every dependency, not a pinned version. The release builds avoid this by checking out every repository at a tag and passing `--build-use-local-src`.

### 4.6 Version

```mermaid
flowchart LR
    m["version4.xml<br/>&lt;version major=4 minor=0&gt;"] --> files["CMakeLists.txt<br/>configure.ac<br/>&lt;target&gt;.props"]
    git["git rev-list --count HEAD<br/>git rev-parse HEAD<br/>git status --porcelain"] --> cfg
    files --> cfg["configure step"]
    cfg --> hpp["version.hpp<br/>LIBBITCOIN_&lt;NAME&gt;_VERSION 4.0"]
    cfg --> cpp["version.cpp<br/>4.0.&lt;count&gt;, hash, dirty"]
    cpp --> bin["bs --version"]
```

- Major and minor come from the manifest and are written into the build files.
- Patch is the number of commits reachable from `HEAD`, read at configure time by all three build systems. So are the commit hash and whether the tree is modified.
- A release tag is `v<major>.<minor>.<patch>` with the same count ([6.1](#61-tags)), so a binary built from a full clone at a tag reports the version of that tag.
- A shallow clone has one commit, and reports patch `1`. CI checks out with `fetch-depth: 1`; the release builds check out with `fetch-depth: 0`.

## 5. What runs on GitHub, and when

### 5.1 By event

| Event | Runs | Where |
| ----- | ---- | ----- |
| Push to any branch, touching `builds/{cmake,gnu,msvc}`, `include`, `src`, `test` (and `console` where present) | **Continuous Integration** (`ci.yml`) | all six repositories |
| Pull request opened, updated, reopened or closed, same paths | **Continuous Integration** | all six |
| Push or pull request in `libbitcoin-build` | **Continuous Integration** (generation only, [3.5](#35-ci-of-this-repository)) | libbitcoin-build |
| Push of a tag | nothing (`tags-ignore: '**'`) | |
| Push that touches only documentation, `.github/` or other paths | nothing from the generated workflows | |
| As configured in repository settings | **CodeQL** (GitHub default setup) in all; **Dependabot Updates** and **Dependency Graph** in the server. None is generated. | |
| A maintainer presses *Run workflow* | everything else, see below | |

Workflows started only by hand (`workflow_dispatch`):

| Workflow | File | Purpose |
| -------- | ---- | ------- |
| Continuous Integration | `ci.yml` | The gate at chosen refs: inputs `ref-<name>` take a branch, tag or commit of each repository. |
| Expanded Continuous Integration | `ci-expanded.yml` | Every job of the manifest, not only the gate. |
| Guix Cache Prewarm | `guix-prewarm.yml` | Fill the toolchain and SDK caches. |
| Guix Ensure Toolchain / Ensure SDK | `guix-ensure-toolchain.yml`, `guix-ensure-sdk.yml` | One toolchain or one SDK into the cache. |
| Guix Verified Build | `guix-verified-build.yml` | One binary, built twice and compared, filling caches as needed. |
| Guix Trusted-Cache Verified Build | `guix-assume-cache-verified-build.yml` | The same, requiring the caches. |
| Release - Build | `release-build.yml` | All binaries, signed, into a draft release. |
| Release - append MacOS .pkg files | `release-append-pkg.yml` | Installer packages for the macOS binaries of a release. |
| Package Release | `package-release.yml` | `.deb`, container image, formula, Umbrel and StartOS packages. |
| Distribute Release | `distribute.yml` | Move the `latest` image tag. |

The signing and packaging workflows `sign_artifacts-*.yml`, `macos-pkgbuild.yml` and `macos-staple.yml` have only `workflow_call`: they run as part of the workflows above and cannot be started alone.

### 5.2 Continuous Integration

```mermaid
flowchart TD
    ev["push / pull_request / workflow_dispatch"] --> conc{"concurrency group<br/>cancel-in-progress"}
    conc --> info["information<br/>print event state"]
    conc --> res["resolve<br/>branch and commit of each repository"]
    res --> gnu["gnu<br/>install-gnu.sh<br/>10 jobs"]
    res --> cmake["cmake<br/>install-cmake.sh<br/>2 jobs"]
    res --> presets["presets<br/>install-presets.sh<br/>3 jobs"]
    res --> msvc["msvc<br/>build-msvc.cmd<br/>5 jobs"]
    gnu --> cov["coverage job:<br/>lcov -> Coveralls"]
    gnu --> warn["warnings<br/>push only: count annotations"]
    cmake --> warn
    presets --> warn
    msvc --> warn
```

The numbers are those of the gate at this commit, the same in all six repositories. `ci-expanded.yml` has about 110 jobs per repository (gnu 39–43, cmake 31, presets 28, msvc 12, and one `musl` job in an `alpine:3.24` container).

**Concurrency.** The group is `<workflow>-<pull request number or run id>` in the `libbitcoin` organization and `<workflow>-<ref>` in a fork, with `cancel-in-progress: true`. A new push to a pull request cancels the run of the previous push. The `closed` pull request type exists for the same reason: closing or merging starts a run in the same group, which cancels a run still in progress; its build jobs are skipped by `if: github.event.action != 'closed'`.

**Resolve.** A library is tested against its dependencies, so each job checks out all of them. The `resolve` job decides at which commit:

| Event | The repository itself | Each dependency |
| ----- | --------------------- | --------------- |
| push, pull request | the commit of the event | the branch of the same name in `<owner>/libbitcoin-<dependency>`; if there is none, the install script clones `libbitcoin/…` `master` |
| workflow_dispatch | input `ref-<name>`, else the default branch | input `ref-<name>`, else the default branch |

A change that spans repositories is tested by pushing branches of one name to each of them. A dependency checkout that fails is removed (`continue-on-error` and a cleanup step), and the install script then clones `master`.

**A job.**

1. Check out the dependencies and the repository side by side.
2. Install the toolchain: `apt-get` packages (with a PPA where the entry names one), Homebrew packages, or the Visual Studio environment (`vcvarsall`, and the LLVM that ships with Visual Studio).
3. For cross-compiled entries (`host="s390x-linux-gnu"`, `powerpc64le`, `arm-linux-gnueabihf`, `x86_64-w64-mingw32`): verify that a trivial program compiles, and runs under `qemu-user-static` unless tests are skipped.
4. Register a problem matcher so compiler warnings become annotations.
5. Run the install script with `--build-limit=dependencies`, then again with `--build-limit=target`. Coverage flags are applied only to the second run, so they cover only the repository under test.
6. With `coverage="lcov"`: capture with `lcov`, keep `include/` and `src/`, and upload with the Coveralls reporter (pinned by SHA-256) using the job's `GITHUB_TOKEN`.
7. On failure: collect `test-suite.log`, `test.log` and `LastTest.log` of every repository and upload them as the `testlogs` artifact.

The server adds entries that pass `--build-web` (test, regenerate and compare the embedded web pages) and `--build-smoke` (sync each network and smoke test the nodes) to its install script.

**Warnings.** After a successful push run, the `warnings` job counts the warning annotations of the run and uploads the count as an artifact named `warnings-<count>`, kept for `ARTIFACT_RETENTION_PERSISTENT` days (default 90). It has `continue-on-error`, and nothing fails on a count.

**Permissions.** The workflow has `contents: read`. The `warnings` job adds `actions: read` and `checks: read`. No job in CI uses a secret other than `GITHUB_TOKEN` or an environment.

**Code owners.** `.github/CODEOWNERS` requests a review from the owners of the paths a pull request changes.

### 5.3 Self-hosted runner

A CI entry can name a self-hosted runner with a hosted fallback:

```xml
<entry image="macos-self-hosted" fallback="macos-latest" heartbeat="https://…/seen">
```

The `resolve` job then reads the heartbeat URL, a public file that holds the Unix time at which the runner last reported. If it is less than 300 seconds old the output `self-hosted` is `online`, and the job runs on the runner; otherwise on the fallback:

```yaml
runs-on: ${{ matrix.fallback && needs.resolve.outputs.self-hosted != 'online' && matrix.fallback || matrix.image }}
```

The heartbeat is a public file and not an organization variable because a pull request from a fork receives no `vars`. A job for an offline self-hosted runner would otherwise queue until it times out.

A self-hosted runner is used for CI only; no release, signing or packaging job names it.

## 6. Release

A release is a sequence of manual steps. Each arrow below is a person starting something.

```mermaid
sequenceDiagram
    actor M as Maintainer
    participant R as Repositories
    participant A as GitHub Actions
    actor P as Environment reviewer
    participant G as GitHub release

    M->>R: create-version-tag.sh in each repository (tag pushed)
    M->>A: Guix Cache Prewarm (if toolchain or SDK changed)
    M->>A: Release - Build (tags as inputs)
    A->>A: validate tags, build twice, compare
    A-->>P: wait: environment azure
    P->>A: approve
    A-->>P: wait: environment apple-application-developer
    P->>A: approve
    A-->>P: wait: environment pgp
    P->>A: approve
    A->>G: draft prerelease: binaries, .asc, public_key.asc
    M->>A: Release - append MacOS .pkg files (tag)
    A-->>P: wait: environment apple-installer-developer
    P->>A: approve
    A->>G: add .pkg files
    M->>G: publish the draft
    M->>A: Package Release (tag)
    A->>G: add .deb, .rb, .s9pk, Umbrel archive, packages-sha256.txt
    A->>A: push image to ghcr.io
    M->>A: Distribute Release (tag): image tag latest
    M->>A: Populate Apt Repository, Populate Tap (in apt, homebrew-tap)
```

### 6.1 Tags

`maintenance/create-version-tag.sh` creates the tag in a local clone:

```sh
maintenance/create-version-tag.sh -p ../libbitcoin-server -s -r upstream
```

It checks out the branch (`master` by default), reads major and minor from `builds/cmake/CMakeLists.txt`, counts the commits, and creates the annotated tag `v<major>.<minor>.<count><suffix>`; `-s` signs it with the maintainer's own key, `-r` pushes it. No workflow creates tags.

Each repository has its own count, so one release names a different tag in each: the server release `v4.0.4740` was built from system `v4.0.10883`, database `v4.0.5183`, network `v4.0.7744`, node `v4.0.4740` and server `v4.0.4740`. The release notes record the set.

### 6.2 Release - Build

Inputs: one tag for the repository and each dependency (`tag-system`, `tag-database`, `tag-network`, `tag-node`, `tag-server` for the server; only `tag-system` for system; `tag-system`, `tag-network`, `tag-explorer` for explorer), `release-suffix`, `include-symbols` (`matrix-declared`, `true`, `false`; default `false`) and `trust-cache` (default `true`).

```mermaid
flowchart TD
    d["workflow_dispatch<br/>tags"] --> v["validate-tags<br/>each tag -> commit SHA"]
    v --> pw{"trust-cache?"}
    pw -->|false| prewarm["prewarm-cache<br/>guix-prewarm.yml"]
    pw -->|true| build
    prewarm --> build["guix-verified-build<br/>matrix: one per binary<br/>principle + cross-verify + compare"]
    build --> az{{"approval: azure"}}
    build --> ap{{"approval: apple-application-developer"}}
    az --> saz["sign-azure<br/>Authenticode on *.exe"]
    ap --> sap["sign-apple<br/>codesign + notarize Mach-O"]
    saz --> comb["combine-artifacts<br/>signed files overwrite unsigned"]
    sap --> comb
    build --> comb
    comb --> pg{{"approval: pgp"}}
    pg --> spg["sign-pgp<br/>detached .asc for every file"]
    spg --> pub["publish<br/>contents: write"]
    pub --> rel["draft prerelease at the tag"]
```

**validate-tags** resolves each input with `git ls-remote` against `refs/tags/<tag>` and fails if one does not exist. The commit SHAs, not the tag names, are passed on, so a tag moved during the run does not change what is built.

**guix-verified-build** is a matrix with one entry for each `<job release="true">`. The entry gives the binary name, the host triplet, the CMake options and the compiler target, which follows from the options:

| Options | x64 `-march` | | Options | arm64 `-march` |
| ------- | ------------ | - | ------- | -------------- |
| none, `sse41` | `x86-64` | | none | `armv8-a` |
| `shani` | `x86-64-v2` | | `sha2` | `armv8-a+aes+sha2` |
| `avx2`, `avxifma` (with or without `shani`) | `x86-64-v3` | | `sha3` | `armv8.2-a+aes+sha2+sha3` |
| any `avx512*` | `x86-64-v4` | | | |

`-mtune` is `generic`, and `apple-m1` for macOS arm64. The server builds ten x64 and three arm64 variants for each of Linux, macOS and Windows (39 binaries); system and explorer build one for each of the six hosts.

**sign-azure** and **sign-apple** run in parallel. Each is skipped without failing where its environment is not configured (`AZURE_CLIENT_ID`, `APPLE_SIGNING_ENABLED` unset), and so is `sign-pgp` (`PGP_SIGNING_ENABLED`); the workflow then completes with unsigned files.

**combine-artifacts** downloads every unsigned binary and then the two signed sets over them into one tree, uploaded as `combined-release`.

**sign-pgp** signs every file of that tree, so the `.asc` of a Windows or macOS binary covers the platform-signed file.

**publish** is the only job with `contents: write`. It creates or fills the release for the repository's tag plus suffix with `draft: true`, `prerelease: true` and `overwrite_files: false`. The notes link the tag of each repository the release was built from.

A draft is visible only to people with write access. Publishing it is a manual step in the GitHub interface.

### 6.3 Guix verified build

Every release binary is built twice, on two runners, inside a pinned [GNU Guix](https://guix.gnu.org) container, and is accepted only if both results are bit-identical.

```mermaid
flowchart TD
    subgraph b1["builder: principle (image-principle)"]
        c1["checkout all repositories at the SHAs<br/>fetch-depth 0"] --> t1["restore toolchain cache<br/>fail on miss"]
        t1 --> g1["setup-guix<br/>install Guix 1.5.0, import closure"]
        g1 --> s1["restore and unpack SDK<br/>macOS, Windows only"]
        s1 --> x1["guix-build.sh -> build.sh"]
        x1 --> h1["SHA256SUMS, toolchain.txt"]
    end
    subgraph b2["builder: cross-verify (image-cross-verify)"]
        c2["same steps"] --> h2["SHA256SUMS, toolchain.txt"]
    end
    h1 --> cmp{"compare<br/>SHA256SUMS equal?"}
    h2 --> cmp
    cmp -->|yes| ok["principle binary is the artifact<br/>&lt;basename&gt;"]
    cmp -->|no| dif["diffoscope report uploaded<br/>job fails"]
```

| Target | Principle runner | Cross-verify runner | Compiler in the container |
| ------ | ---------------- | ------------------- | ------------------------- |
| `*-linux-gnu` | `ubuntu-24.04` (x64) | `ubuntu-24.04-arm` (arm64) | GCC 16 cross toolchain, glibc 2.31, Linux 6.1 headers, binutils 2.46 |
| `*-apple-darwin` | `ubuntu-24.04` | `ubuntu-24.04` | clang 23, lld, Apple SDK |
| `*-pc-windows-msvc` | `ubuntu-24.04` | `ubuntu-24.04` | clang-cl 23, lld-link, MSVC and Windows SDK headers and libraries |

All three platforms are cross-compiled on Linux. The Linux pair runs on two processor architectures, so its two builders use different native compilers to build the same cross toolchain.

**The container.** `guix-build.sh` runs

```sh
guix time-machine --channels=channels.scm -- \
    shell --container --pure --no-cwd --no-grafts \
          --load-path=. --manifest=manifest.scm \
          --share=<sources>=/distsrc --share=<output>=/output --expose=<guix dir>=/guix \
          [--expose=<sdk>=/sdk | /winsdk] -- bash /guix/build.sh
```

| File in `.github/guix` | Role |
| ---------------------- | ---- |
| `channels.scm` | The Guix commit, with the channel introduction (commit and OpenPGP fingerprint) that authenticates it. |
| `manifest.scm` | Packages in the container: shell tools, CMake, make, git, and by `HOST` the cross toolchain or clang with lld. |
| `toolchains.scm` | Definition of the Linux cross toolchain: GCC 16 with hardening defaults (PIE, SSP, CET, bind-now), glibc 2.31. |
| `patches/*.patch` | `-ffile-prefix-map` for the Guix store in libgcc and glibc, so paths do not depend on the builder. |
| `guix-build.sh` | Starts the container. |
| `build.sh` | Runs inside: sets compiler and flags for the platform, calls `builds/cmake/install-cmake.sh`, separates symbols, writes `SHA256SUMS`. |
| `package-sdk.sh` | Packs the platform SDK on a macOS or Windows runner. |

Inside the container the build is

```sh
install-cmake.sh -DCMAKE_SYSTEM_NAME=… --build-use-local-src --build-src-dir=/distsrc \
    --prefix=/distsrc/prefix --build-config=release --build-link=static --build-skip-tests ${OPTIONS}
```

so the release binary comes from the same generated `CMakeLists.txt` and install script that CI tests.

What makes the result reproducible:

- the Guix commit fixes every tool and library, built from source definitions;
- the container has no network, no host environment and a fixed `HOME`, `TZ` and locale;
- source and store paths are mapped away (`-ffile-prefix-map`, `-oso_prefix`, `-pdbaltpath`), timestamps are fixed (`-Brepro`, archive entries at a fixed epoch);
- Linux binaries link libstdc++ and libgcc statically and need only glibc 2.31 or later.

Symbols are separated from each binary (`<name>.debug`, `<name>.dSYM.zip`, `<name>.pdb.zip`) and compared as well. They are uploaded and published only when `include-symbols` is true.

### 6.4 Toolchain and SDK caches

Building a toolchain from source takes hours, so its Guix store closure is kept in the Actions cache. The cache is filled by the same two-builders rule.

| Cache key | Content | Invalidated by |
| --------- | ------- | -------------- |
| `guix-binary-1.5.0-<arch>` | Guix binary tarball and installer, both checked against SHA-256 values in `setup-guix/action.yml` | a new Guix release in the action |
| `guix-<arch>-<toolchain>-<hash>` | `store.nar.zst` (exported closure), its signing key, the inferior link | any change to `.github/guix/*.scm` or `.github/guix/patches/*` |
| `sdk-<apple\|windows>-<hash>` | `sdk.tar.zst`, `sdk.txt` (Xcode and SDK, or MSVC and Windows SDK versions) | a change to `package-sdk.sh` |

`<toolchain>` is `x86_64-linux-gnu`, `aarch64-linux-gnu`, `darwin` or `windows`.

```mermaid
flowchart LR
    probe["probe<br/>cache hit?"] -->|hit| done["nothing to do"]
    probe -->|miss| a["build: principle"]
    probe -->|miss| b["build: cross-verify"]
    a --> c{"compare"}
    b --> c
    c -->|"equal"| save["save cache"]
    c -->|"differ"| fail["fail, cache unchanged"]
```

- **Toolchain** (`guix-ensure-toolchain.yml`): both builders build the manifest and hash every file of the resulting environment; the hashes of the two must match. (The exported archives are signed with a key generated per job, so the archives themselves differ.)
- **SDK** (`guix-ensure-sdk.yml`): both builders run `package-sdk.sh` on `macos-latest` or `windows-latest`, which copies the SDK from the runner image into a normalized tar (sorted, fixed times and owners). The two tarballs must hash the same. The SDK version is whatever the runner image has at that time; `sdk.txt` records it, and `toolchain.txt` of each build repeats it.

`guix-prewarm.yml` runs both for every combination the release needs. `release-build.yml` runs it first when `trust-cache` is false; with the default `true` it is skipped and a missing toolchain cache fails the build.

Actions caches are scoped by branch: a cache saved by a run on the default branch can be restored by a run on any ref, and a cache saved on another ref cannot. The prewarm is therefore run on `master`. GitHub evicts caches that are not read for seven days.

### 6.5 Signing

```mermaid
flowchart LR
    subgraph gha["GitHub environments"]
        e1["azure<br/>variables only"]
        e2["apple-application-developer<br/>p12 + API key"]
        e3["apple-installer-developer<br/>p12 + API key"]
        e4["pgp<br/>private key + passphrase"]
    end
    e1 -->|"OIDC token"| az["Azure Trusted Signing<br/>key stays in Azure"]
    az --> exe["*.exe<br/>Authenticode + RFC 3161 timestamp"]
    e2 --> mach["Mach-O binaries<br/>Developer ID Application<br/>hardened runtime, notarized"]
    e3 --> pkgf["*.pkg<br/>Developer ID Installer<br/>notarized, stapled"]
    e4 --> asc["*.asc<br/>detached signature of every file"]
```

All signing jobs run on `ubuntu-latest`. No signing happens on a macOS or Windows machine; only `pkgbuild` and `stapler` need macOS, and they use no key.

| Workflow | Tool (pinned by SHA-256) | What it does |
| -------- | ------------------------ | ------------ |
| `sign_artifacts-azure.yml` | [jsign](https://github.com/ebourg/jsign) 7.6 | Logs in to Azure with the job's OIDC token (`id-token: write`, `azure/login`), obtains an access token for `codesigning.azure.net`, and signs every `.exe` with the Trusted Signing account and certificate profile, timestamped by `timestamp.acs.microsoft.com`. GitHub holds no Azure secret; the private key never leaves Azure. |
| `sign_artifacts-apple.yml` | [rcodesign](https://github.com/indygreg/apple-platform-rs) 0.29.0 | Writes the certificate (`.p12`) and its passphrase to a `0700` temporary directory, signs each file (`--for-notarization` for binaries), encodes the App Store Connect API key, submits the files to the Apple notary service and waits (`APPLE_WAIT_TIMEOUT`, default 600 s). The directory is removed on exit. The input `artifact-kind` (`macho`, `pkg`, `bundle`, `dsym`) checks that only files of that kind are signed. |
| `sign_artifacts-pgp.yml` | GnuPG of the runner | Imports the private key into a new keyring, caches the passphrase in `gpg-agent`, writes `gpg --detach-sign --armor` beside every file, kills the agent and deletes the keyring (`if: always()`), then imports `PGP_PUBLIC_KEY`, verifies every signature and adds the key as `public_key.asc`. |

Secrets reach a script only through `env:`, never by interpolation into the script text.

The certificates and keys in use, as shown by published files:

| Signature | Identity |
| --------- | -------- |
| Authenticode | `CN=Phillip Mienk, O=Phillip Mienk`, issued by `Microsoft ID Verified CS EOC CA 04` (short-lived certificates; the timestamp keeps a signature valid after expiry) |
| macOS code signature | `Developer ID Application: Phillip Mienk (4BXGU349P5)` |
| PGP | key `C403 5023 488B 666D B69C 0BD9 F37D D79D E971 BD9B` (`Libbitcoin`, ed25519, expires 2028-02-22), signing subkey `5CD7 1772 5B99 0005 2D6A DD60 2767 5F8F D8B5 F425` |
| Release tags | the tagger's own key, when created with `-s` |

### 6.6 macOS packages

A notarization ticket cannot be stapled to a bare command line binary; an installer package can carry one. `release-append-pkg.yml` wraps each macOS binary of an existing release in an installer package.

```mermaid
flowchart LR
    st["stage<br/>download *-macos-* from the release<br/>one directory per asset, binary named bs"] --> pk["package<br/>macos-pkgbuild.yml<br/>pkgbuild on macos-latest"]
    pk --> ap{{"approval:<br/>apple-installer-developer"}}
    ap --> sg["sign<br/>sign_artifacts-apple.yml<br/>kind pkg, notarize, required"]
    sg --> sp["staple<br/>macos-staple.yml<br/>xcrun stapler on macos-latest"]
    sp --> up["append-release<br/>gh release upload --clobber"]
```

- Input: the release tag (draft, prerelease or published; `stage` has `contents: write` so that it can read a draft).
- Each package installs one file, `/usr/local/bin/bs`, with identifier `org.libbitcoin.server.macos.<arch>[.<variant>]` and the release version. The package is named after the binary: `bs-macos-arm64-sha3.pkg`.
- Signing is required here (`require-signing: true`): the run fails if the environment is not configured.
- The stapled packages are added to the release. They have no `.asc`.

### 6.7 What a release contains

For the server (`v4.0.4740`, 92 assets):

| Asset | Count | Signed by |
| ----- | ----- | --------- |
| `bs-linux-<arch>[-<variant>]` | 13 | PGP |
| `bs-macos-<arch>[-<variant>]` | 13 | Apple (notarized), PGP |
| `bs-windows-<arch>[-<variant>].exe` | 13 | Authenticode, PGP |
| `<binary>.asc` | 39 | |
| `bs-macos-<arch>[-<variant>].pkg` | 13 | Apple installer certificate (notarized, stapled) |
| `public_key.asc` | 1 | |
| symbols, when requested | | not signed |
| after Package Release: `.deb` ×2, `libbitcoin-server.rb`, Umbrel archive, `.s9pk` ×2, `packages-sha256.txt` | | covered by `packages-sha256.txt` |

To verify a download: `gpg --import public_key.asc` (compare the fingerprint above, which is also published at [libbitcoin.org/download](https://libbitcoin.org/download/index.html)), then `gpg --verify bs-linux-x64.asc bs-linux-x64`.

## 7. Packaging and distribution

### 7.1 Package Release

`package-release.yml` is hand-written (`github/version4/<repository>/workflows/`), not generated. Input: a published release tag, and for the server optionally the system release whose `selector` to include (default: the latest).

```mermaid
flowchart TD
    f["fetch<br/>fetch.sh: download binaries and .asc,<br/>gpg --verify each against PGP_PUBLIC_KEY"] --> deb["debian (amd64, arm64)<br/>dpkg-deb"]
    deb --> dock["docker<br/>buildx linux/amd64, linux/arm64<br/>push ghcr.io/&lt;owner&gt;/libbitcoin-server:&lt;version&gt;"]
    f --> man["manifests<br/>Homebrew formula, Umbrel app"]
    dock --> man
    dock --> s9["startos (x86, arm)<br/>start-cli, .s9pk"]
    deb --> pub["publish<br/>packages-sha256.txt<br/>gh release upload --clobber"]
    man --> pub
    s9 --> pub
```

Every package is assembled from the signed release binaries, after their PGP signatures are verified. Nothing is compiled.

A package ships more than one build of `bs` and picks one on the machine, using `selector` from libbitcoin-system, which prints the instruction set tags of the processor:

| Package | Contains | Selection |
| ------- | -------- | --------- |
| `.deb` (`amd64`, `arm64`) | `selector`, a baseline and an optimized `bs` in `/usr/lib/libbitcoin-server`, systemd unit, sysusers, tmpfiles, `/etc/libbitcoin-server/bs.cfg` | `postinst` links the best supported build as `/usr/bin/bs`. The unit is installed, not enabled. |
| Container image | `selector`, both builds, `entrypoint`, `bs.cfg` on `ubuntu:24.04`, user `1000:1000`, volume `/data` | `entrypoint` starts the first build in `variants` that the processor supports. |
| Homebrew formula | URLs and SHA-256 of `bs-macos-arm64-sha3` and `bs-macos-x64-avx2` | by `on_arm` / `on_intel` |
| Umbrel app | `umbrel-app.yml`, `docker-compose.yml` with the image pinned by digest | image |
| StartOS `.s9pk` | package built with `start-cli` around the same image by digest | image |

The builds packaged are `bs-linux-x64` / `-avx2-shani` and `bs-linux-arm64` / `-sha2`.

`docker` and `publish` are the jobs with write permissions (`packages: write`, `contents: write`). No job of this workflow runs in an environment, and none waits for approval.

### 7.2 Distribute Release

`distribute.yml` (server) re-tags the image of a version as `latest` with `docker buildx imagetools create`. Its `winget` job is disabled (`if: false`).

### 7.3 apt and Homebrew

The `apt` and `homebrew-tap` repositories pull. Their workflows (`populate-apt.yml`, `populate-tap.yml`) are started by hand, and for each of system, server and explorer take the newest release that is neither draft nor prerelease and has `packages-sha256.txt` with a `.deb` or `.rb` asset, or a tag given as input.

- **apt**: downloads the `.deb` files, builds the repository metadata with `apt-ftparchive`, signs it in the `release` environment of the `apt` repository (`PGP_SIGNING_KEY`), and pushes the result to the branch `apt`.
- **homebrew-tap**: checks each formula against `packages-sha256.txt` and commits the formulae to the branch `tap`.

The source repositories do not trigger them.

## 8. Secrets, variables and who can sign

Read from the GitHub API on 2026-12-31. The same four signing environments exist, with the same contents, in libbitcoin-system, libbitcoin-server and libbitcoin-explorer.

### 8.1 Where each value is

| Scope | Name | Kind | Used by |
| ----- | ---- | ---- | ------- |
| Organization | `PGP_PUBLIC_KEY` | variable | verification after signing, `public_key.asc`, `fetch.sh`, apt |
| Organization | `ARTIFACT_RETENTION` (3), `ARTIFACT_RETENTION_PERSISTENT` (90) | variable | artifact retention days |
| Environment `azure` | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_TRUSTED_SIGNING_ENDPOINT`, `AZURE_TRUSTED_SIGNING_ACCOUNT`, `AZURE_TRUSTED_SIGNING_PROFILE` | variables | `sign_artifacts-azure.yml` |
| Environment `apple-application-developer` | `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSPHRASE`, `APPLE_API_ISSUER`, `APPLE_API_KEY_ID`, `APPLE_API_KEY` | secrets | `sign_artifacts-apple.yml` for binaries |
| | `APPLE_SIGNING_ENABLED`, `APPLE_WAIT_TIMEOUT` | variables | |
| Environment `apple-installer-developer` | the same names, holding the installer certificate | secrets, variables | `sign_artifacts-apple.yml` for `.pkg` |
| Environment `pgp` | `PGP_SIGNING_KEY`, `PGP_SIGNING_PASSPHRASE` | secrets | `sign_artifacts-pgp.yml` |
| | `PGP_SIGNING_ENABLED` | variable | |
| Every job | `GITHUB_TOKEN` | automatic | checkout, Coveralls, release upload, `ghcr.io` login |

The Azure environment holds identifiers, not credentials. Signing is authorized by the OIDC token GitHub issues to the job, which Azure accepts according to the federated credential configured on the Azure identity. That configuration, the Trusted Signing account, the Apple Developer account and the master copy of the PGP key are outside GitHub and outside these repositories.

Referenced by a workflow and not set: `STARTOS_DEV_KEY` (the StartOS job then generates a key for the build), `UMBREL_SUBMISSION` (a warning is printed), `WINGET_TOKEN` (job disabled).

### 8.2 Who can do what

| Action | Who |
| ------ | --- |
| Open a pull request, have CI run on it | anyone (GitHub can hold the run of an outside contributor until someone with write access approves it) |
| Push to `master`, merge, push a tag | collaborators with write access |
| Start any `workflow_dispatch` workflow | collaborators with write access |
| Let a job use `azure`, `apple-application-developer`, `apple-installer-developer` or `pgp` | the required reviewer of that environment |
| Publish a draft release, run Package Release | collaborators with write access |
| Change environments, reviewers, secrets and variables | repository administrators and organization owners |
| Read a secret | nobody through GitHub; a secret is available only to a job in its environment after approval |

So a signature is made when someone with write access starts a release workflow **and** the environment reviewer approves the waiting job. The reviewer approves a job of a specific run; the run page shows the workflow file, the ref it was started from and the inputs.

### 8.3 What the release trusts

| Component | Pinned by | Protects against |
| --------- | --------- | ---------------- |
| GitHub Actions (`actions/checkout`, `upload-artifact`, `download-artifact`, `cache`, `azure/login`, `softprops/action-gh-release`, `docker/*`, `setup-node`, `setup-msbuild`, Start9 `install-start-cli`) | full commit SHA, from `<registrar id="actions">` | a moved tag |
| Guix | binary and installer by SHA-256; channel by commit with authenticated introduction | a changed download |
| jsign, rcodesign, Coveralls reporter, wingetcreate | SHA-256 in the workflow | a changed download |
| Sources | commit SHAs resolved from the tags at the start of the run | a tag moved during the run |
| Compiler output | two builders, bit-identical result | one faulty or compromised runner |
| Toolchain and SDK | two builders before the cache is written | one faulty or compromised runner |

A pull request from a fork runs CI with a read-only token and receives no secrets and no variables.

## 9. Maintenance

| Task | Change | Then |
| ---- | ------ | ---- |
| Add, move or remove a source or header file | nothing here | regenerate; commit the changed build files with the source change |
| Add a build option | `<option>` and its `<define>`/`<flag>` in the repository's target | regenerate that repository and its dependents |
| Add a CI job | `<job>` in an `<entry>` of the repository's `<ci>`; `gate="true"` to put it in `ci.yml` | regenerate |
| Add a release binary | `<entry>` with `<job … release="true" basename="…" host="…">` | regenerate; extend `package-release.yml` if it should be packaged |
| Update a GitHub Action | `intended` and `sha` in `<registrar id="actions">`; the hand-written workflows under `github/` separately | regenerate all |
| Update Guix or a toolchain | `workflow/version4/guix/channels.scm`, `manifest.scm`, `toolchains.scm` | regenerate, commit, run **Guix Cache Prewarm** on `master` of each releasing repository (the cache key changes) |
| Update the Guix binary | version, URLs and SHA-256 values in `workflow/version4/actions/setup-guix/action.yml` | regenerate |
| Pick up a new platform SDK | change `package-sdk.sh` (its hash is the cache key) or delete the `sdk-*` cache | run **Guix Ensure SDK** |
| Change packaging | files under `github/version4/<repository>/packaging/` | regenerate that repository |
| Bump major or minor | `<version>` of each repository | regenerate all |

Regenerate and review:

```sh
cd libbitcoin-build
./generate4.sh                       # all repositories
./generate.sh version4.xml server    # only repositories matching "server"
git -C ../libbitcoin-server status
```

A generated file is changed by changing its template or the manifest. An edit made directly in a repository is overwritten by the next regeneration.

## 10. Not wired up

Present at this commit and without effect:

| Item | State |
| ---- | ----- |
| `templates/yml/version-tag.yml.gsl` | Disabled in `<templates>`. Tags are created with `maintenance/create-version-tag.sh`. |
| `templates/debian/control.in.gsl`, `templates/src/version.hpp.gsl` | Disabled in `<templates>`. |
| `workflow/version4/actions/build-binary/action.yml` | Not in `<files name="release-workflow">`. |
| `xml/ci-matrix.xml` | Not read by any template. |
| `packaging/windows/bs.iss`, `packaging/winget/*` | Copied to the server; no workflow builds the installer, and the `winget` job is disabled. |
| `macos-self-hosted` entries | In the manifest; the repositories were last regenerated before they were added. |
| `inputs.skip-ensure-sdk` in `guix-assume-cache-verified-build.yml` | The input is not declared there, so `fail-on-cache-miss` of the SDK restore is false; a missing SDK cache fails one step later, at *Unpack SDK*. |
| `FAIL_FAST` in `macos-staple.yml` | Read under `set -u` and never set. |
| `distribute.yml` in libbitcoin-system and libbitcoin-explorer | In those repositories without a source here. |
| `MAINTAINED.md` | Lists `version-tag.yml`, `double-build.yml`, `manual-release.yml`, `build-binary` and `gcc-ssa-generation.patch`, which are no longer generated, and not the signing and package workflows. |

## See also

- [Building from source](https://libbitcoin.org/building/index.html)
- [Download and verification](https://libbitcoin.org/download/index.html)
- [Generated files](MAINTAINED.md)
- [iMatix GSL](https://github.com/zeromq/gsl)
