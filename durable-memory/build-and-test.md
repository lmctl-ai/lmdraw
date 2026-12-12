# Build and test

Use Node.js 24 and the published lmctl toolchain for the public examples. The [public workflow](../.github/workflows/public-ci.yml) specifies the compiler pin and runs the README and example checks.

`lmscript --check` needs lmdraw's host schema in the local cache. On a fresh machine, first run one example for real, which downloads the host and discovers the schema: `lmscript examples/hohmann-transfer.lms` (writes `images/hohmann-transfer.png`). CI installs released hosts first with `scripts/install-hosts.sh`.

With that cache present, the following command passed for every `.lms` file under `examples/` with the installed compiler.

```bash
lmscript --check examples/hohmann-transfer.lms
```

The workflow's embedded Python check also passed locally with `GITHUB_REPOSITORY=lmctl-ai/lmdraw`. It validates local README links and images and raw URLs for this repository's autorun examples.

The [README quick start](../README.md#quick-start-1-minute) documents installation and autorun. Use the local example path to exercise changes in this checkout.

```bash
npm install -g @lmctl-ai/lmctl
lmctl autorun examples/hohmann-transfer.lms
```

The install and render commands were verified against repository documentation. Execution was limited to compiler and README checks. See [current status](status-and-next.md) for the remaining verification.
