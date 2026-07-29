# diff-duet skill

This skill prepares and updates the difit transcript used by the standalone
`diff-duet` CLI. Install and update the skill through `npx skills`; it does
not ship the CLI, a browser shell, or a difit runtime.

## CLI prerequisite

Install DiffDuet before using the skill. Homebrew is the recommended local
installation path:

```sh
brew tap AvandarLabs/diff-duet
brew install diff-duet
```

The npm and Cargo binary distributions are also supported when available:

```sh
npm install --global @avandar/diff-duet
```

```sh
cargo install diff-duet
```

The CLI bundles the browser shell and difit runtime. Do not install either
separately. The CLI source is private, and the public installation and command
contract are documented in the [DiffDuet repository](https://github.com/AvandarLabs/diff-duet).

Install this skill into the repository under review with:

```sh
npx skills add AvandarLabs/diff-duet-skill
```

The CLI detects repository-managed and `npx skills`-managed installations. It
does not replace the skill manager or create its own symlinks.

The skill calls `diff-duet artifacts [comparison]` before accessing
environment-owned files. The CLI is the sole authority for exact transcript,
guide, reviewed-state, live-session, and preferred-port identity. The skill
does not derive those values from branch or comparison slugs.
