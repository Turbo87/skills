# Rust

How the writing rules in `SKILL.md` map to Rust, and the checks that prove a Rust docs change.

## Writing

- **Summary:** rustdoc shows everything before the first blank line as the summary in search results and module overviews. Keep it to one sentence.
- **Order:** summary, then details, then `# Examples`, then advanced notes.
- **Failure sections:** a fallible public function has `# Errors`, which names each error variant and its cause. A function that can panic on caller input has `# Panics`. An `unsafe fn` has `# Safety` with every obligation the caller must meet.
- **Examples:** use `?` and not `unwrap()` or `expect()`. Hide the `fn main() -> Result<(), Box<dyn std::error::Error>>` wrapper and other setup with `#` lines. Assert the result the example is about.
- **Comments in examples:** a `//` comment inside a doctest renders as code, so it uses no backticks.
- **Links:** link items with intra-doc links such as ``[`Parser`]``, ``[`Self::finish()`]`` or ``[the timeout](Client::timeout)``. Prefer them over backticks alone. Add a disambiguator such as `fn@` or `struct@` only when rustdoc reports ambiguity.
- **Placement:** docs.rs renders only items that are reachable from the public API. When a module is private and its items are re-exported, its `//!` docs never render, so each concept belongs on the public type that owns it.
- **Coverage:** `#![warn(missing_docs)]` at the crate root reports public items without docs. Suggest it when the crate lacks it, as a proposed code change.
- **Unsafe blocks:** a `// SAFETY:` comment before each `unsafe` block shows why its preconditions hold.

## Checks

Use the project's own commands when it defines them. Otherwise run:

```sh
cargo fmt --check
cargo clippy --all-targets --all-features
cargo test --all-targets --all-features
cargo test --doc --all-features
RUSTDOCFLAGS=-Dwarnings cargo doc --no-deps --all-features
RUSTDOCFLAGS=-Dwarnings cargo doc --no-deps --all-features --document-private-items
```

In a workspace, add `--workspace`. The `cargo doc` runs catch broken intra-doc links, also on private items.

When the run is comments only, the diff may change nothing outside comments. This command prints every changed line that isn't a comment or blank. It must print nothing, apart from lines inside added doctest examples:

```sh
git diff -U0 -- '*.rs' \
  | grep -E '^[+-]' | grep -vE '^(\+\+\+|---)' \
  | grep -vE '^[+-][[:space:]]*(//|$)'
```

## Renamed tests

Snapshot tools such as `insta` derive the snapshot file name from the test name. Renaming a test therefore renames its snapshot. Move the snapshot file with `git mv` together with the rename, so that its reviewed content stays. Then run `cargo insta test --unreferenced=reject` to catch a snapshot that no test uses.
