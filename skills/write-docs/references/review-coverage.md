# Coverage

Every item in scope has the docs it needs, in the right place, once.

## Check

- **Missing docs:** every public item has docs. Private items have docs when the run includes them.
- **Failure sections:** each fallible public item documents its failures, each item that can panic or throw unexpectedly documents that, and each unsafe item documents its obligations.
- **Examples:** an item whose use isn't obvious from its signature has an example, or links to one that readers can find, unless the example would outweigh the item. Judge by the item's size and complexity and the example's length.
- **Units:** every value with a unit or a reference frame states it.
- **Non-obvious code:** code whose intent, constraint or reason a reader would otherwise have to work out has a comment.
- **Obvious code:** code that reads clearly on its own has no comment.
- **Placement:** each concept is explained on the item that owns it. In Rust, that is a public type, because docs on private modules don't render.
- **Repetition:** a concept explained in full in two places. The fix keeps the owner's explanation and links to it from the other place.
- **Overviews:** the crate or package, and each public module, have docs that orient the reader.
