Third-party cargo subcommands
=============================

Cargo is designed to be extensible with new subcommands without having to modify Cargo itself. This is achieved by translating a `cargo` invocation of the form `cargo (?<command>[^ ]+)` into an invocation of an external tool `cargo-${command}` that then needs to be present in the `~/.cargo/bin/` or one of the user's `$PATH` directories.

Known third-party subcommands
-----------------------------

Below is a list of known community-developed subcommands. Please add your own if it's intended and ready for general use.

* [cargo-audit](https://github.com/RustSec/cargo-audit) - Audit Cargo.lock for crates with security vulnerabilities
* [cargo-auditable](https://github.com/rust-secure-code/cargo-auditable) - Embed dependency lists into compiled binaries so you could audit them for vulnerabilities later
* [cargo-asm, cargo-llvm-ir](https://github.com/gnzlbg/cargo-asm) / [cargo show-asm](https://github.com/pacak/cargo-show-asm) - Shows generates assembly or LLVM IR of Rust code
* [cargo-benchcmp](https://github.com/BurntSushi/cargo-benchcmp) - Compare output of `cargo bench` output, both runs over time and same benchmarks in multiple modules (e.g. for comparing multiple implementations)
* [cargo-bitbake](https://github.com/cardoe/cargo-bitbake) - Generate Yocto's bitbake recipes from your Cargo.toml
* [cargo-bloat](https://github.com/RazrFalcon/cargo-bloat) - Find out what takes most of the space in your executable.
* [cargo-bundle](https://github.com/burtonageo/cargo-bundle) - Wrap Rust executables in OS-specific app bundles (linux, apple, windows, etc.)
* [cargo-cache](https://github.com/matthiaskrgr/cargo-cache) - Helps you manage the cargo cache (`~/.cargo`), print sizes and clear directories
* [cargo-check](https://github.com/rsolomo/cargo-check) - This is a wrapper around `cargo rustc -- -Zno-trans`. It can be helpful for running a faster compile if you only need correctness checks.
* [cargo-cook](https://github.com/vityafx/cargo-cook) - Cooks your crate (packaging & deploying).
* [clippy](https://github.com/Manishearth/rust-clippy#as-a-cargo-subcommand-cargo-clippy) - Lint your project using Clippy.
* [cargo-cln](https://gitlab.com/pwoolcoc/cargo-cln) - Alternative to `cargo-clean`, allows running arbitrary commands in addition to wiping out `target/` directory.
* [cargo-clone](https://github.com/janlikar/cargo-clone) - Fetch source code of a crate
* [cargo-config](https://github.com/wesleywiser/cargo-config) - Print info about the current crate.
* [cargo-count](https://github.com/kbknapp/cargo-count) - counts lines of code in cargo projects, including giving naive unsafe statistics
* [cargo-deadlinks](https://github.com/deadlinks/cargo-deadlinks) - Check your `cargo doc` documentation for broken links
* [cargo-deb](https://github.com/mmstick/cargo-deb) - Generates & builds Debian packages from cargo projects.
* [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) - Lint your dependencies
* [cargo-deps](https://github.com/m-cat/cargo-deps) - Create dependency diagrams for your Rust projects.
* [cargo-diet](https://github.com/the-lean-crate/cargo-diet) - Make your crate lean by computing size-optimal include directives for Cargo manifests.
* [cargo-dist](https://github.com/rust-lang/cargo/wiki/Third-party-cargo-subcommands) - `cargo build` but For Building Final Distributable Artifacts and uploading them to an archive.
* [cargo-dinghy](https://github.com/sonos/dinghy) - Easier cross-compilation for phones and single boards computers.
* [cargo-do](https://github.com/pwoolcoc/cargo-do) - Run multiple cargo subcommands in sequence (e.g., `cargo do clean, build`)
* [dors](https://github.com/aklitzke/dors) - Task runner for cargo. Deploy, load, or run other scripts from your cargo project
* [cargo-edit](https://github.com/killercup/cargo-edit) - A utility for adding (`cargo-add`), removing (`cargo-rm`), and upgrading (`cargo-upgrade`) cargo dependencies from the command line.
* [cargo-expand](https://github.com/dtolnay/cargo-expand) - Print the result of macro expansion and `#[derive]` expansion.
* [rustfmt](https://github.com/rust-lang-nursery/rustfmt) - Format Rust code according to style guidelines.
* [cargo-free](https://github.com/SirWindfield/cargo-free) - Check whether a crate name is available on crates.io.
* [cargo-function-history](https://github.com/mendelsshop/git_function_history/tree/main/cargo-function-history) - search the files in your git history for fumctions with a certain name.
* [cargo-funnel](https://github.com/TomPridham/cargo-funnel) - Sorts and formats your Cargo.toml
* [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) - Command-line wrapper for using libFuzzer
* [cargo-generate](https://github.com/cargo-generate/cargo-generate) - Create a new Rust project by leveraging a pre-existing git repository as a template.
* [cargo-grammarly](https://github.com/vityafx/cargo-grammarly) - Use the [grammarly](https://grammarly.com/) service for checking English grammar in your crate's documentation.
* [cargo-graph](https://github.com/kbknapp/cargo-graph) - Build GraphViz DOT files of dependency graphs. Unmaintained, consider using [cargo-deps](https://github.com/m-cat/cargo-deps).
* [cargo-info](https://gitlab.com/imp/cargo-info) - Get crate information and details from crates.io
* [cargo-lambda](https://github.com/cargo-lambda/cargo-lambda) - Build and deploy AWS Lambda functions built with Rust
* [cargo-license](https://github.com/onur/cargo-license) - List licensing info for the project's dependencies.
* [cargo-linked](https://github.com/JojiiOfficial/cargo-linked) - List Linked packages for a rust binary.
* [cargo-lipo](https://github.com/TimNN/cargo-lipo) - Automatically create universal libraries for iOS.
* [cargo-lock](https://github.com/RustSec/cargo-lock) - List packages, show dependency trees, and translate formats for `Cargo.lock` files.
* [cargo-make](https://github.com/sagiegurari/cargo-make) - Rust task runner and build tool.
* [cargo-modules](https://github.com/regexident/cargo-modules) - List a project's modules in a tree-like format. 
* [cargo-multi](https://github.com/imp/cargo-multi) - Run a cargo command on multiple crates.
* [cargo-next](https://github.com/conventional-commits-rs/cargo-next) - Query or set the version of a crate.
* [cargo-open](https://github.com/carols10cents/cargo-open) - Quickly open your crate in your editor.
* [cargo-outdated](https://github.com/kbknapp/cargo-outdated) - A cargo subcommand for displaying when Rust dependencies are out of date
* [cargo-patch](https://github.com/mettke/cargo-patch) - Cargo Subcommand for patching dependencies using patch files.
* [cargo-pgo](https://github.com/Kobzol/cargo-pgo) - Cargo subcommand for optimizing Rust binaries with PGO (profile-guided optimization) and BOLT (post-link binary optimizer).
* [cargo-pkgbuild](https://github.com/kstep/cargo-pkgbuild) - Generate an Arch PKGBUILD for your crate.
* [cargo-profiler](https://github.com/svenstaro/cargo-profiler) - A cargo subcommand to profile your applications.
* [cargo-release](https://github.com/sunng87/cargo-release) - Standardizes the release process of a cargo project.
* [cargo-repro](https://github.com/rust-secure-code/cargo-repro) - Build and verify byte-for-byte reproducible Rust packages using a Cargo-based workflow (project discontinued).
* [cargo-rpm](https://github.com/rustrpm/cargo-rpm) - Build RPM releases of Rust projects using cargo.
* [cargo-sandbox](https://github.com/rust-secure-code/cargo-sandbox) - Perform Cargo builds inside of a sandboxed environment (WIP).
* [cargo-script](https://github.com/DanielKeep/cargo-script) - designed to let people quickly and easily run Rust "scripts" which can make use of Cargo's package ecosystem.
* [cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks) - Scan your Rust crate for semver violations.
* [cargo-sort-ck](https://github.com/DevinR528/cargo-sort-ck) - Checks that your Cargo.toml dependencies are sorted alphabetically.
* [cargo-supply-chain](https://github.com/rust-secure-code/cargo-supply-chain/) - Gather author, contributor and publisher data on crates in your dependency graph.
* [cargo-tarpaulin](https://github.com/xd009642/tarpaulin) - Code coverage tool for your Rust projects
* [cargo-tomlfmt](https://github.com/tbrand/cargo-tomlfmt) - Formatting Cargo.toml
* [cargo-trend](https://github.com/dalance/cargo-trend) - Generate trend graph of dependent crates
* [cargo-update](https://github.com/nabijaczleweli/cargo-update) - Check for `cargo install`ed executables' newer versions and update as needed.
* [cargo-urlcrate](https://github.com/Aaron1011/cargo-urlcrate) - Adds URLs of installing/downloading crates to Cargo output
* [cargo-valgrind](https://github.com/jfrimmel/cargo-valgrind) - Runs a binary, example, bench, ... inside `valgrind` to check for memory leaks. Helpful in FFI contexts.
* [cargo-watch](https://github.com/passcod/cargo-watch) - Watch your repo for changes and build automatically.
* [cargo-whereis](https://github.com/coriolinus/whereis) - Locate a particular crate within a workspace.
* [cargo-with](https://github.com/cbourjau/cargo-with) - A cargo-subcommand making it easy to run the build artifacts produced by `cargo run` or `cargo build` through other tools such as `gdb`, `strace`, `valgrind`, `rr`, etc.
* [cargo-wix](https://github.com/volks73/cargo-wix) - Builds a Windows installer (msi) using the Wix Toolset based on the contents of a package's manifest (Cargo.toml)
* [cargo-workspaces](https://github.com/pksunkara/cargo-workspaces) - Workspace management (create, version, publish) tool.
* [cargo-x](https://github.com/liuchong/cargo-x) - A very simple third-party cargo subcommand to execute a custom command.
