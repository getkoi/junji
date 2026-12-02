# Contributing to junji

Thanks for helping. This repository holds the Junji method skill: `skills/junji/` plus the plugin
manifests. The Yokai runtime lives in [getkoi/koi](https://github.com/getkoi/koi) and the guides in
[getkoi/site](https://github.com/getkoi/site).

- Check the package before pushing:
  `cargo run --locked --manifest-path scripts/Cargo.toml -- check-package` (CI runs the same check,
  plus `cargo test`, `cargo fmt --check` and `cargo clippy` on `scripts/`).
- Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat(junji): ...`,
  `fix: ...`, `docs: ...`); the changelog and version are generated from them.
- Record method packaging decisions as ADRs in `skills/junji/docs/adr/`.
- Keep the verb list, `SKILL.md`, the README and the manifests' versions in agreement.
- Open pull requests against `main`. For larger changes, open an issue first.

The full contributor guide, including the ADR convention, is in
[getkoi/koi's CONTRIBUTING.md](https://github.com/getkoi/koi/blob/main/CONTRIBUTING.md).
By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
