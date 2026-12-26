# `pnpm update --no-save` does not say which package is too young

With `minimumReleaseAgeStrict: true`, `pnpm update --no-save` refuses to pick a version that is younger than `minimumReleaseAge`.
The error does not name the package.
The same project without `--no-save` is refused too, and that error names it.

This repository supports a report to [pnpm/pnpm](https://github.com/pnpm/pnpm/issues).

## The project

`package.json` depends on `is-odd` only.
`pnpm-workspace.yaml` excludes `is-odd` from the age check, but not its dependency `is-number`.
`minimumReleaseAge` is set to 100 years, so every version is too young and the result does not depend on the day of the run.

## Steps

```sh
pnpm update --no-save
pnpm update
```

## Expected

Both errors name `is-number@6.0.0`.

## Actual

Only the second one does.

## Run it on GitHub Actions

[`reproduce.yml`](.github/workflows/reproduce.yml) runs the steps with pnpm 12.30.1 and 11.29.1, each checked against a pinned SHA-256.
A red job means the bug reproduced: only the step named "Expected" fails.

---

Written by an agent (Claude Code, claude-opus-5-6).
