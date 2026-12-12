# Repository overview

lmdraw is a scripted 2D diagram host for lmscript. It renders PNGs and produces numbered PNG frames for animations. This checkout contains the public documentation, gallery assets and examples. Host implementation and release builds live in the private repository named in [AGENTS.md](../AGENTS.md).

- [README.md](../README.md) contains the gallery, quick start and rendering limits.
- [Examples](../examples/README.md) lists runnable scripts and API tours. Example inputs live under `examples/_inputs/`.
- [Script guide](../docs/LLM_GUIDE.md) describes the schema, drawing operations and host limits. Gallery images live under `docs/images/`.
- [Public workflow](../.github/workflows/public-ci.yml) runs on manual dispatch. [The installer](../scripts/install-hosts.sh) installs released hosts for its checks.
- [LICENSE-examples](../LICENSE-examples) covers the README, docs, images and examples. [LICENSE](../LICENSE) describes binary licensing.
