<p align="center">
  <img src="assets/icon.png" alt="NSGo Kubai Icons" width="128">
</p>

<h1 align="center">NSGo Kubai Icons</h1>

<p align="center">
  <strong>English</strong> |
  <a href="docs/readme/README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://nsgo.dev"><img alt="Website" src="https://img.shields.io/badge/Website-nsgo.dev-0969da"></a>
  <a href="https://nsgo.dev/sponsors/"><img alt="Sponsors" src="https://img.shields.io/badge/Sponsors-nsgo.dev-ea4aaa?logo=githubsponsors&logoColor=white"></a>
</p>

<p align="center">
  3,136 <a href="https://github.com/kubai087/kubai-icons">Kubai Icons</a> for <a href="https://github.com/nsgo-dev/nsgo">NSGo</a> apps: layered, tinted with your accent, and moving on hover, with no JavaScript at run time.
</p>

> [!IMPORTANT]
> This repository is archived. NSGo support is now implemented directly upstream by [Kubai Icons](https://icons.kubai.design/) ([`packages/nsgo`](https://github.com/kubai087/kubai-icons/tree/main/packages/nsgo)); use the upstream package instead.

<p align="center">
  <img src="website/assets/gallery.png" alt="NSGo Kubai Icons">
</p>

## Install

```sh
go get github.com/nsgo-dev/nsgo-icons-kubai@v0.1.0
```

Requires Go 1.27.3 or later and NSGo v0.3.4 or later.

## Usage

```go
import kubai "github.com/nsgo-dev/nsgo-icons-kubai"

kubai.Icon{Symbol: kubai.FolderPlus(), Size: 32, Label: "Folder plus"}
```

Each icon has an accessor named after upstream's in PascalCase (`folder-plus` is `FolderPlus`). `Icon` also takes an accent in `Color`, a `Variant` and a `BadgeColor`. Set `Click` to play the motion once on a press.

To find an icon and copy the code that draws it, run the gallery:

```sh
go tool nsgo dev examples/gallery
```

## Documentation

- [Website](https://nsgo-dev.github.io/nsgo-icons-kubai/)
- [Architecture](ARCHITECTURE.md): how the icons are compiled and drawn, and the usage statistics the gallery sends
- [API reference](doc.go) and [`Icon`](icon.go)

## Development

From the repository root:

```sh
go tool nsgo check
go tool nsgo test
go tool nsgo test -target macos examples/gallery
```

Regenerate the icons from a clean upstream checkout at a commit:

```sh
go run ./tools/kubaigen -upstream /path/to/kubai-icons -commit <40-character-commit>
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the layout and [AGENTS.md](AGENTS.md) for the working rules.

See [GitHub Releases](https://github.com/nsgo-dev/nsgo-icons-kubai/releases) for what changed.

## License

The code is licensed under the [MIT License](LICENSE).

The icons are compiled from [Kubai Icons](https://github.com/kubai087/kubai-icons), Copyright (c) 2026 Kubai087 and the Kubai Icons contributors, under the MIT License in [LICENSE-ICONS](LICENSE-ICONS).
