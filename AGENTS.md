# publi.sh

A single bash script, `publi.sh`.

## Commands

- Tests: `bats test/publi.bats`, or `npx --yes bats test/publi.bats` without bats.

## Architecture

- The `EXIT` trap restores the index from `index_before` while it is set; clear it only after the change commit exists, so any earlier exit leaves staging as it was.
- Rewrite `package.json` with `awk`, not `jq`, so only the version string changes; a test asserts the exact file.
- The change commit holds the diff and the bump commit only `package.json`; without `package.json` there is no bump commit and the tag goes on the change commit.

## Testing

- Provider CLIs are stubbed on `PATH` and record their stdin in `$BATS_TEST_TMPDIR/<provider>-stdin`; assert on that file to check what is sent to the model.
