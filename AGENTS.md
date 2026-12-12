# AGENTS.md

lmdraw is a scripted 2D diagram host for lmscript (PNG output, or numbered frames for GIFs). This repository is the public face only: README, docs, images, and `examples/*.lms`. Implementation source is private (`lmctlhq/lmdraw`); binaries are released from there.

## Relationships

```repo-map
repo: lmctl-ai/lmdraw
depends_on: lmctl-ai/lmctl
docs_for: lmctlhq/lmdraw
dependents: lmctl-ai/lmaudio, lmctl-ai/lmhtml, lmctl-ai/lmimg, lmctl-ai/lmphysics, lmctl-ai/lmplot, lmctl-ai/lmspace, lmctl-ai/lmtorch, lmctlhq/lmaudio, lmctlhq/lmimg
```


## Layout

- `README.md`: gallery and usage; the gallery commands point at `examples/`.
- `examples/`: runnable `.lms` programs (run with `lmctl autorun <file or raw URL>`).
- `docs/`: images and `LLM_GUIDE.md`; `scripts/install-hosts.sh` installs released hosts for examples.
- `.github/workflows/public-ci.yml`: manual (workflow_dispatch) check of README links, images and autorun targets.

## Rules for agents

- Docs and examples only; there is no host source here. Do not add implementation code.
- Keep README image links and example file names in sync; do not rename examples without updating the README.
- Licences: README, docs, images and examples are MIT (`LICENSE-examples`); binaries use `LICENSE`.
- Do not edit CI unless asked. Never commit secrets.
- This repo is small (about 95 files), so there is no `durable-memory/`; see `docs/LLM_GUIDE.md` and the README.

## Check

Needs Node 24 and `npm install -g @lmctl-ai/lmctl`, then run an example: `lmctl autorun examples/<name>.lms`.
