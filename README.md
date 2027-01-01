# repository-template

The files that every new repository of [syllik](https://github.com/syllik) starts with.

[![CI](https://github.com/syllik/repository-template/actions/workflows/ci.yml/badge.svg)](https://github.com/syllik/repository-template/actions/workflows/ci.yml)

## What is inside

- Protection against secrets in git: `.gitignore` and rules for [gitleaks](https://github.com/gitleaks/gitleaks).
- One CI check named `ci`, ready to be a required check.
- Monthly updates of GitHub Actions by Dependabot.
- Rules for AI agents: `AGENTS.md`, `CLAUDE.md` and `.ai/context.md`.
- The same line ends and indents everywhere: `.gitattributes` and `.editorconfig`.

## Use it

Press **Use this template** on GitHub, or:

```sh
gh repo create <name> --template syllik/repository-template --private --clone
```

Then replace this README, the licence, `.ai/context.md` and the links in `AGENTS.md`: they lead to the rules of syllik. What to set up next is
in the [checklist for a new repository](https://github.com/syllik/ai-workflow/blob/master/docs/new-repository.md).

## Status

Works. Repositories that were made from it do not get later changes by themselves.

## Links

[How to help](https://github.com/syllik/.github/blob/master/CONTRIBUTING.md) ·
[Security](https://github.com/syllik/.github/blob/master/SECURITY.md) ·
[Author](https://syllik.dev)

## License

[MIT](LICENSE). Copyright (c) 2027 Syllik.
