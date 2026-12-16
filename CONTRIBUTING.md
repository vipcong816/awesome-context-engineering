# Contributing to Awesome Context Engineering

Thanks for helping keep this list a reading path rather than a link dump.

## What belongs here

A source is in scope if it changes a **design choice about the next context window**:

1. **Assemble** — what tokens go in, and in what order.
2. **Compress** — how tokens that stay in the window are reduced (pruning, summarization, compaction).
3. **Offload** — how bulk state leaves the window but stays recoverable (files, handles, sub-agent returns), or how the KV cache is offloaded without changing the visible tokens.
4. **Remember** — how facts persist across sessions and are selected back in.
5. **Retrieve** — how external evidence is injected, including when *not* to inject it.
6. **Describe tools** — how tool names, descriptions, and schemas occupy the window.

Surveys, production write-ups, and runnable libraries count. So do negative results.

Out of scope: generic prompt-trick collections, long-context *architecture* papers (RoPE scaling, attention variants) unless the result is about the payload rather than the model, and papers you cannot link to a public abstract page.

## How to contribute

- Open an issue to suggest a source or report a dead link.
- Open a pull request to add or fix entries.

Update **both** [README.md](README.md) and [README_CN.md](README_CN.md). Keep the same sources, the same numbers, and the same order.

## Entry format

One bullet, newest-or-most-useful first is fine, but do not bury a foundational paper under a pile of variants:

```markdown
- [**Paper Title**](https://arxiv.org/abs/XXXX.XXXXX) - Venue (YYYY-MM). One sentence: what a reader should change in their design. ([GitHub](https://github.com/org/repo))
```

- Link the title to the abstract page (arXiv, ACL Anthology, or the canonical essay). Not a PDF mirror.
- `Venue` is `ICLR`, `EMNLP`, `arXiv`, `Anthropic`, `blog`, and so on.
- The sentence must state a finding or a design consequence. "A novel framework for context" is not a summary.
- Quote a number only if it appears in the abstract or the primary write-up, and keep the comparison it was measured against.
- Code links: official repositories only.

## Quality bar

- Open the link before you add it.
- Do not add your own work unless the abstract page is already public.
- Keep the tone factual. This list already points at the 1,400-paper survey companion; do not paste that bibliography in.

By contributing, you agree that your contributions are released under the [CC0 1.0 Universal](LICENSE) dedication.
