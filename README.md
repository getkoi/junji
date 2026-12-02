# junji

Junji is a method skill for long, multi-session engineering projects. Plans, decisions, and progress live in the repository under `.koi/run/`. The context window is disposable. The folder is the memory.

Junji needs no CLI. The optional Yokai driver lives in [getkoi/koi](https://github.com/getkoi/koi) and reads those repository files without this skill installed.

## Install

```bash
npx skills add getkoi/junji
```

In the project you want to work on:

```text
/junji begin
/junji plan
/junji refine
/junji next
```

`begin` creates the working folder and surveys the repository. `plan` defines the work and runnable verification commands. `refine` decomposes it into phases. Repeat `next` to implement, verify, and commit one phase at a time. `goal` can ask the harness to repeat `next --subagent` until a halt or `--until`. It does not run `consolidate`. `review` reads the PR diff against its base and the spec on disk, writes a review note, and schedules Critical / Required findings as ordinary fix phases; `goal --review` alternates draining phases and reviewing for up to three rounds. When every phase is done, `consolidate` writes the durable deliverable. Use `iterate` first when there is more work to add.

New runs store ordered phases and the next command in `.koi/run/BOARD.json` and carry-forward decisions in `NOTES.md`. Existing `BACKLOG.md` runs continue in their original format.

Markdown is the default plan format. Install `getkoi/html-artifact` with `npx skills add getkoi/html-artifact --skill html-artifact` and use `/junji plan --html` to create one offline `PLAN.html`. Read it beside the coding agent and answer questions in chat. Later verbs edit that same file.

The guide is at <https://koi.deno.dev/junji/docs/guide>.

## Package

- [`skills/junji/SKILL.md`](skills/junji/SKILL.md): the skill.
- [`skills/junji/verbs/`](skills/junji/verbs/): the twelve verbs (`begin`, `research`, `design`, `plan`, `grill`, `brief`, `refine`, `next`, `goal`, `review`, `iterate`, `consolidate`).
- [`skills/junji/templates/`](skills/junji/templates/): files `begin` copies.
- [`skills/junji/CONTEXT.md`](skills/junji/CONTEXT.md): method glossary.
- [`skills/junji/docs/adr/`](skills/junji/docs/adr/): method packaging decisions.
- [`plugin.json`](plugin.json): portable plugin manifest.
- [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json): Claude Code plugin.
- [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json): Codex compatibility manifest.

The shared Rust CLI, `junji-tools`, includes the package validator and the JSON board prototype. To check a Junji checkout from source, run this command at the repository root.

```bash
cargo run --locked --manifest-path scripts/Cargo.toml -- check-package
```

With the compiled binary on your path, run `junji-tools check-package` from the checkout or pass `--root PATH`. Use `junji-tools board status` to read progress and the full selected card. Use `junji-tools board move` to record one workflow step.

## Releases

Releases come from [release-please](https://github.com/googleapis/release-please). It reads conventional commits on `main` (`feat:`, `fix:`, `docs:`, ...) and keeps a `chore: release X.Y.Z` pull request open. That PR bumps the `junji-tools` crate (and its `Cargo.lock` entry), the skill's `metadata.version`, all three plugin manifests, and `CHANGELOG.md`. The first release is forced to `1.0.0`. Once it ships, delete `"release-as"` from `release-please-config.json`.

Merging the release PR tags `vX.Y.Z` and creates the GitHub Release. The Release Please workflow then dispatches `release.yml` on that tag, because a tag created with `GITHUB_TOKEN` does not start other workflows. `release.yml` tests on every platform, then attaches the complete skill archive and each native `junji-tools` binary to the release. A hand-pushed `v*` tag still works and creates the release itself. To rebuild assets for an existing tag, run **Release Junji** from that tag with the same `tag` input.

Download the archive for your host from [Junji releases](https://github.com/getkoi/junji/releases) and put `junji-tools` on your path. For a local dry run, use `scripts/package-release.sh v1.0.0 /tmp/junji-release` (the versions must already match).

Repository settings: allow GitHub Actions to create pull requests (Settings → Actions → General). Optionally add a `RELEASE_PLEASE_TOKEN` secret, a fine-grained PAT with contents and pull-request write access, so CI runs on the release PR.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
