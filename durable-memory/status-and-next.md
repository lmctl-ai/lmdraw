# Status and next steps

At the initial durable-memory update, all 38 public examples passed `lmscript --check` locally, on a machine that already had lmdraw's host schema cached. The README check passed for 45 link and image references and 28 raw autorun URLs.

- End-to-end rendering is unknown for this check. The released `lmdraw` executable was absent from the local PATH. When changing a render, exercise the affected example with the [documented autorun command](build-and-test.md) and inspect its output.
- The most recent hosted CI result is unknown. The [public workflow](../.github/workflows/public-ci.yml) is manually dispatched.
- The README's host build instructions reference `CMakeLists.txt` and `test.sh`, both absent from this public tree. Use the public example checks for changes here and keep gallery links and example paths in sync.
