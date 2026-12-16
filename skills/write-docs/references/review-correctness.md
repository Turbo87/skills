# Correctness

Every claim in a comment matches what the code and the tests do now.

## Method

For each claim, find the code that decides it and read that code. Follow calls into helpers, trait implementations and callers when the claim depends on them. Use the tests as a second source. A test that asserts the behavior confirms the claim. A claim that neither the code nor a test settles is a finding with low confidence, and its fix is a question for the user.

## Check

- **Conditions:** when an error, a skip, a fallback or a branch happens. Compare each condition word by word with the code.
- **Quantifiers and anchors:** words such as "every", "only", "first", "latest", "before" and "until". Check what each one counts and since when. "The first item" and "the first item since the last reset" are different claims, and so are "the latest item" and "the latest value of the items".
- **Which setting does what:** each option, flag or field changes the behavior that the comment says, and no other.
- **Failure docs:** every failure the code can produce is listed, with its real cause. Nothing listed is impossible.
- **Values:** units, ranges, defaults, limits, rounding, and whether a position or index counts from 0 or 1.
- **Order and state:** the order of results, what a call mutates, and what holds after a failure.
- **Panics and unsafe:** every panic that caller input can trigger, and every safety obligation.
- **Examples:** each example compiles or runs and shows the output it claims.
- **Links:** each link or reference points at the item the text means.
- **Staleness:** names, parameters and behavior that the comment mentions still exist.
