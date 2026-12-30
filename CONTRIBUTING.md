# Contributing to Spoiled Leaves

Thanks for your interest in contributing! This guide covers where to send
changes, what standards pull requests must meet, and how to test locally.

## Where to Contribute

Issues and pull requests are welcome on both platforms:

- **Tangled** (primary staging & development):
  `https://tangled.org/fabricatedtechnobabble.com/spoiled-leaves`
- **GitHub** (mirror & releases):
  `https://github.com/darylducharme/Spoiled-Leaves`

## Out of Scope

To keep the add-on reliable and lightweight, pull requests that introduce the
following will not be accepted:

- Experimental `@minecraft/server` APIs or anything requiring experimental world
  toggles.
- Changes that break bounded per-tick performance budgets or introduce tick
  spikes.

## Development Setup

Spoiled Leaves uses **Deno 2**, TypeScript, and the **Dash compiler**
(`dash_compiler`):

```sh
deno task install_dash   # Install dash_compiler globally
deno task watch          # Development build + watch mode
deno task build          # Production build into builds/
```

## Standards & Requirements

Every pull request must meet these checks (enforced by CI in
[`.github/workflows/deno.yml`](.github/workflows/deno.yml) and
[`.tangled/workflows/deno.yml`](.tangled/workflows/deno.yml)):

1. **Stable APIs only:** Use only stable `@minecraft/server` APIs—no
   experimental toggles.
2. **Formatting:** Run `deno fmt` (`deno fmt --check` must pass).
3. **Linting:** Run `deno lint`.
4. **Unit tests:** Run `deno test -A`. Core logic changes (such as `VectorSet`
   or BFS traversal) must include unit tests.
5. **Build:** Verify `dash_compiler build` completes cleanly.
6. **In-game verification:** Test your change in a current stable Minecraft
   Bedrock world with no experimental toggles enabled.

## Commit & Pull Request Style

- Keep pull requests small and focused on a single change.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit
  messages (e.g., `feat:`, `fix:`, `docs:`, `test:`, `refactor:`).
- Describe what changed, why, and how you tested it (including the Minecraft
  Bedrock version you verified on).

## AI-Assisted Contributions

AI-assisted contributions are allowed with **disclosure and human review**. If
you used AI tools to draft or modify code, note that in the pull request
description. You remain responsible for understanding, verifying, and testing
every line you submit.

## Code of Conduct

Be respectful, constructive, and assume good intent in issues and reviews. This
project follows the
[Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

## License

By contributing to Spoiled Leaves, you agree that your contributions will be
licensed under the project's [BSD 3-Clause License](LICENSE).
