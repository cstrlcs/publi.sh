# publi.sh

Sends the staged diff to an AI CLI, proposes a Conventional Commit message and the next version, then commits, tags `v<version>` and pushes after you approve.

## Install

Requires `bash`, `git`, `jq`, a signed-in `claude` (default), `codex` or `gemini` CLI, and a branch with an upstream.

```sh
ln -s "$PWD/publi.sh" ~/.local/bin/publi.sh
```

## Usage

```sh
git add src/auth.ts
publi.sh
```

```text
commit: feat(auth.ts): add jwt signing
version: 1.4.2 => 1.5.0

enter to approve
esc to cancel
m to bump major
p to bump patch
```

- Nothing staged: everything is staged.
- Version: from `package.json`, else the highest `vX.Y.Z` tag, else `1.0.0`. A prerelease such as `0.1.0-alpha.0` bumps to `0.1.0-alpha.1`; `r` returns to that bump.
- With `package.json`, the bump goes in a separate `chore: bump to <version>` commit.
- Cancelling or any failure before the commit leaves staging as it was.

Options, such as `--yes`, `--bump`, `--provider` and `--model`: `publi.sh --help`.

> [!IMPORTANT]
> The staged diff, up to 100,000 characters, is sent to the provider, which runs without tools.

## License

[MIT](LICENSE)
