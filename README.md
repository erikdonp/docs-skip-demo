# docs-skip-demo

Test repository. It shows how a pull request that changes documents only can skip the slow CI job, while both CI jobs stay required on `main`.

- `.github/workflows/ci.yml` has three jobs: `detect`, `fast` and `slow`.
- `fast` and `slow` are required checks on `main`. `detect` is not.
- Documents = anything under `docs/` and any `*.md` file.

All content here is made up.
