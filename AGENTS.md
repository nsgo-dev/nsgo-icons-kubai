# NSGo Kubai Icons

NSGo Kubai Icons is Kubai Icons for NSGo as a library of its own: layered icons that move on hover. Read [ARCHITECTURE.md](ARCHITECTURE.md) before changing code.

## Principles

- NSGo comes from the release `go.mod` requires; never require an untagged NSGo commit. When the pack needs a change in NSGo, land it on NSGo's `main` first, following that repository's own instructions, then run `go get github.com/nsgo-dev/nsgo@<version>` once a release includes it.
- Keep the [boundaries](ARCHITECTURE.md#boundaries): NSGo's public packages only, no runtime registry, generated files only from `tools/kubaigen`.
- Keep `LICENSE` for this repository's code and `LICENSE-ICONS` for upstream's icons.

## Working with the user

- Never create sub-Agents or Git worktrees; work directly in the current checkout.
- Do not commit, tag, push or publish without explicit authorization.

## Verification

Run the checks in [Verification](ARCHITECTURE.md#verification) from the repository root. After changing the gallery's look, refresh `website/assets/gallery.png` from its new screenshot. A green headless run does not prove motion: review changes to drawing or hover in a desktop session.

## Documentation

- Update a document only when a fact its reader needs changes, and write only what the code cannot show.
- Keep each document within its budget and written for its reader; repair a document you touch instead of appending to it.
- Record completed user-visible outcomes as one-sentence bullets, crediting each pull request's author, in a kebab-case fragment under `changelog.d/`, never directly in `CHANGELOG.md`. A release rewrites `CHANGELOG.md` from the fragments.
- Track planned work in GitHub Issues, not roadmap files.
- Keep `README.md` and `docs/readme/README.zh-CN.md` equivalent; everything else, including code comments, is English.
