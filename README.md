# test-scratch-repo

Scratch repo that Pullfrog runs against to check its behavior end to end. It is used for:

- **Trigger testing** — exercising the GitHub events and `workflow_dispatch` runs that start Pullfrog (`.github/workflows/pullfrog.yml`).
- **Release smoke tests** — quick runs against a known, tiny codebase before a Pullfrog release.
- **Linear integration checks** — Linear issues delegated to Pullfrog land here, so the issue → branch → pull request flow can be verified.

The code is deliberately minimal so agent runs stay fast and predictable:

- `index.js` — exports `add` and `subtract`.
- `test.js` — plain `assert` checks, run with `npm test`.
- `.github/workflows/ci.yml` — runs the tests and a stub lint step on pushes and pull requests to `main`.

Nothing here is production code; issues, branches, and pull requests are expected to be throwaway.

The Linear integration checks rely on this repo, so keep it in place even though its contents are disposable.
