---
name: write-pretty-code
description: Make changed code easier to read and shorter without changing behavior. Use for a readability or line-count pass, or when a formatter such as rustfmt or Prettier wraps expressions awkwardly. Accept clear multiline code.
---

# Write Pretty Code

This skill has two goals: code that is easy to read, and code with fewer lines. Fewer lines usually make code easier to read. When the two goals conflict, readability wins.

The skill applies to any language. When the project uses a formatter such as rustfmt or Prettier, treat its output as a design signal. Reshape code when a small semantic improvement lets the formatter produce a clearer and shorter layout. Without a formatter, apply the same principles to long lines, deep nesting, and hand-wrapped expressions.

## Workflow

1. Read the surrounding code and preserve its established style. For a review, inspect the complete changed diff, not only the block that first looked awkward.
2. If the project has a formatter, run it, for example `cargo fmt` or `prettier --write`, before judging layout.
3. Inspect each added or modified expression that spans multiple lines. Identify the specific argument, receiver, subexpression, or name that forces the wrapping.
4. Apply the smallest behavior-preserving improvement.
5. Run the formatter again, compare the result for readability, and rescan the complete changed diff. Do not stop after fixing the first obvious expressions.
6. Run focused tests or checks appropriate to the change.

## Prefer semantic extraction

Extract a local variable when it gives a long subexpression a useful domain name and makes the main operation easier to scan.

Before:

```rust
assert_eq!(
    parse_transport_message(&input_buffer[..received_byte_count])?
        .payload()
        .message_type(),
    MessageType::Position,
);
```

After:

```rust
let message = parse_transport_message(&input_buffer[..received_byte_count])?;
assert_eq!(message.payload().message_type(), MessageType::Position);
```

Prefer this over keeping a deeply nested call inside the assertion merely because the value is used once. Choose a name that explains the value's role. Keep the binding close to its use.

Do not extract every intermediate mechanically. Reject an extraction when it only moves complexity, obscures control flow, or gives the value a vague name such as `result`, `value`, or `data` without adding meaning.

## Inspect wrapped call sites systematically

During a review, consider every changed call, method chain, assertion, parser invocation, and constructor that spans multiple lines. For each one, check whether naming a stable input or intermediate value would let the main operation remain on one readable line.

A single-use extraction is worthwhile when its name describes a domain role and simplifies the call site. This includes literals or expressions used as a URL, path, query, request body, pattern, command, or configuration value. Do not dismiss such an extraction merely because it also reduces the line count.

Before:

```ts
let response = await client.get(
  `/api/v1/users/${userId}?include=linked_accounts`,
);
```

After:

```ts
let url = `/api/v1/users/${userId}?include=linked_accounts`;
let response = await client.get(url);
```

Still reject the extraction when the local name only repeats the called function, hides important control flow, or leaves the main expression equally difficult to scan.

## Improve new names carefully

When writing new code, choose concise names that remain unambiguous in their local scope. A shorter parameter or type name can let a simple expression remain on one line and can improve the code independently of formatting.

Use surrounding context to carry meaning. Prefer `name` over `requestedFeatureName` when the function and type already establish that the value is a requested feature name. Do not use abbreviations or remove domain distinctions merely to avoid wrapping.

For new code, let the method name provide context.

Before:

```rust
fn has_owner(&self, requested_repository_owner_canonical_name: &str) -> bool {
    self.owner().map(RepositoryOwner::canonical_name)
        == Some(requested_repository_owner_canonical_name)
}
```

After:

```rust
fn has_owner(&self, canonical_name: &str) -> bool {
    self.owner().map(RepositoryOwner::canonical_name) == Some(canonical_name)
}
```

Do not rename existing variables, arguments, types, functions, modules, or public API solely for layout unless the user explicitly authorizes the rename. Avoid unrelated churn. If existing naming causes awkward wrapping, prefer a local binding or accept the multiline form.

## Consider other small refactorings

Try these only when they improve the code independently of line count:

- Name a repeated or deeply nested receiver, such as `let connection = configuration.databaseConnection;`.
- Destructure a struct, object, or tuple when several nearby expressions use its fields.
- Import a long, repeated type, constant, or module path when the shorter name stays unambiguous and matches project import style.
- Replace a trivial closure or callback with a function reference when type inference and `this` binding stay clear.
- Use early returns, `?`, `let ... else`, optional chaining, or an existing combinator to flatten nested control flow when it preserves the same error and early-return behavior.
- Replace a long compound condition with one or more well-named boolean locals.
- Remove redundant qualification, explicit generic arguments, or type annotations when inference is obvious to readers and the compiler.
- Use shorthand properties, field-init shorthand, captured format arguments, template literals, or an existing domain helper when they express the same operation more directly.
- Prefer a suitable standard-library predicate such as Rust's `is_some_and()` over a longer equivalent chain only after checking the project's minimum supported language or runtime version.
- Extract a private helper only when it represents a reusable concept. Do not create a one-off helper merely to move wrapped code elsewhere.

Long qualification can be worth removing even for a single construction when both names belong to the same clear module.

Before:

```rust
let decoder = protocol::transport::frames::MessageDecoder::with_configuration(
    protocol::transport::frames::DecoderConfiguration::strict(),
);
```

After:

```rust
use protocol::transport::frames::{DecoderConfiguration, MessageDecoder};

let decoder = MessageDecoder::with_configuration(DecoderConfiguration::strict());
```

Do not introduce a type alias, wrapper, macro, trait, or new abstraction solely to shorten an expression. Those constructs increase the reader's conceptual workload and should justify themselves at the design level.

## Guard behavior

- Preserve evaluation order, error propagation, and control flow. In Rust, also preserve temporary lifetimes, borrow scopes, and drop timing. In JavaScript and TypeScript, also preserve `this` binding, `await` placement, and short-circuit evaluation.
- Do not add cloning, copying, allocation, collection, or conversion only to obtain a shorter layout.
- Do not change an API, type, visibility, or error behavior for aesthetics.
- Keep comments with the code they explain.
- Do not use formatter suppressions such as `#[rustfmt::skip]` or `// prettier-ignore`, manual alignment, or formatter configuration changes to force a preferred shape unless the project explicitly requires them.
- Accept multiline code when compact alternatives reduce clarity or change behavior.

## Review the result

Prefer code whose structure communicates intent before formatting is considered. A successful rewrite usually introduces a meaningful concept, removes redundant qualification, or improves a new name, and often removes lines as a result. Revert a rewrite that reduces lines at the cost of clarity.
