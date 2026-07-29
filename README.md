# DiffDuet Agent Skill

This public repository contains the `diff-duet` agent skill. It is managed by
`npx skills` and is intentionally separate from the proprietary DiffDuet CLI.

Install it in a repository with:

```sh
npx skills add AvandarLabs/diff-duet-skill
```

The skill requires the `diff-duet` CLI. Install the CLI with Homebrew when
available:

```sh
brew tap AvandarLabs/diff-duet
brew install diff-duet
```

See [skills/diff-duet/SKILL.md](skills/diff-duet/SKILL.md) for the complete
agent contract.
