# Contributing to NexQL-OSS

Thanks for helping. This is the default guide for NexQL-OSS repositories that do not have their own `CONTRIBUTING.md`. A repository's own guide wins over this one.

## Before you start

- For anything bigger than a small fix, open an issue first so we can agree on the shape of it.
- Questions are welcome in [SUPPORT.md](SUPPORT.md) channels, not in issues.
- Security problems go through [SECURITY.md](SECURITY.md), never a public issue.

## Pull requests

- Branch from `main` and open the pull request against `main`.
- Keep a pull request to one change. Say what changed and why, and how you checked it.
- CI must be green before a pull request is merged. Run the repository's own checks first; its README, `CLAUDE.md` or `CONTRIBUTING.md` lists them.
- Add or update tests with the change. Do not skip, disable or loosen a test to get green.
- Do not add a dependency without saying why in the description. Check that its license fits the repository's license.
- Do not commit secrets, connection strings or real customer data, including in tests and screenshots.

## Licenses

Each repository has its own license; look at its `LICENSE` file. By contributing you agree that your contribution is released under that license.

## Conduct

Be kind and be specific. See the [code of conduct](CODE_OF_CONDUCT.md).
