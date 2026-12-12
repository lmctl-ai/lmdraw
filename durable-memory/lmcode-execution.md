# Example execution with lmcode

Commit `da4cc9e` migrated examples and documentation to `run_lmcode`. The [script guide](../docs/LLM_GUIDE.md#self-running-scripts-lmctl-autorun) documents the resulting self-running pattern.

Bind an `_lmcode_` block to the host with `cli="lmdraw"` and the release install reference, then execute the block with `run_lmcode` and check its result. Use this pattern for new examples and when updating existing gallery scripts.
