# Contributing to Light OS

Thanks for your interest in contributing to Light OS.

## How to contribute

### Reporting bugs

Open an issue using the **Bug report** template. Include:
- The exact command you ran
- The ISO version and USB stick model
- Output of `dmesg | tail -30` if the issue is boot-related
- Whether the problem reproduces on another machine or stick

### Suggesting improvements

Open an issue using the **Feature request** template. Keep proposals scoped to the USB live use case — Light OS is intentionally minimal.

### Submitting a pull request

1. Fork the repo and create a branch from `main`.
2. Make your change. Keep commits focused: one logical change per commit.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages (`fix:`, `feat:`, `docs:`, `chore:`, etc.).
4. Test your change by running the relevant script against a real or virtual USB device.
5. Open a PR with a short description of what changed and why.

### Shell script style

- Target `bash` (the scripts use bashisms intentionally, see README).
- Quote all variable expansions: `"$var"` not `$var`.
- Use `set -euo pipefail` at the top of new scripts.
- Prefer `local` variables inside functions.

### Commit message format

```
type(scope): short description

Optional longer body. Wrap at 72 chars.
```

Types: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `style`, `perf`.

## License

By contributing you agree your work is licensed under the BSD 3-Clause license already covering this project.
