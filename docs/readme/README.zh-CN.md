<p align="center">
  <img src="../../assets/icon.png" alt="NSGo Kubai Icons" width="128">
</p>

<h1 align="center">NSGo Kubai Icons</h1>

<p align="center">
  <a href="../../README.md">English</a> |
  <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://nsgo.dev"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-nsgo.dev-0969da"></a>
  <a href="https://nsgo.dev/sponsors/"><img alt="赞助" src="https://img.shields.io/badge/%E8%B5%9E%E5%8A%A9-nsgo.dev-ea4aaa?logo=githubsponsors&logoColor=white"></a>
</p>

<p align="center">
  为 <a href="https://github.com/nsgo-dev/nsgo">NSGo</a> 应用提供的 3,136 个 <a href="https://github.com/kubai087/kubai-icons">Kubai Icons</a>：分层绘制，随强调色着色，悬停时会动，运行时不需要 JavaScript。
</p>

> [!IMPORTANT]
> 本仓库已归档。上游 [Kubai Icons](https://icons.kubai.design/) 已直接实现 NSGo 支持（[`packages/nsgo`](https://github.com/kubai087/kubai-icons/tree/main/packages/nsgo)），请改用上游包。

<p align="center">
  <img src="../../website/assets/gallery.png" alt="NSGo Kubai Icons">
</p>

## 安装

```sh
go get github.com/nsgo-dev/nsgo-icons-kubai@v0.1.0
```

需要 Go 1.27.3 及以上版本和 NSGo v0.3.4 及以上版本。

## 使用

```go
import kubai "github.com/nsgo-dev/nsgo-icons-kubai"

kubai.Icon{Symbol: kubai.FolderPlus(), Size: 32, Label: "Folder plus"}
```

每个图标都有一个访问函数，名称是上游名称的 PascalCase 形式（`folder-plus` 即 `FolderPlus`）。`Icon` 还可以通过 `Color` 指定强调色，以及 `Variant` 和 `BadgeColor`。设置 `Click` 可在点击时播放一次动画。

要查找图标并复制绘制它的代码，运行 gallery：

```sh
go tool nsgo dev examples/gallery
```

## 文档

- [网站](https://nsgo-dev.github.io/nsgo-icons-kubai/zh/)
- [架构](../../ARCHITECTURE.md)：图标如何编译和绘制，以及 gallery 发送的使用统计
- [API 参考](../../doc.go)与 [`Icon`](../../icon.go)

## 开发

在仓库根目录运行：

```sh
go tool nsgo check
go tool nsgo test
go tool nsgo test -target macos examples/gallery
```

从某个提交的干净上游检出重新生成图标：

```sh
go run ./tools/kubaigen -upstream /path/to/kubai-icons -commit <40-character-commit>
```

目录结构见 [ARCHITECTURE.md](../../ARCHITECTURE.md)，协作规则见 [AGENTS.md](../../AGENTS.md)。

变更见 [GitHub Releases](https://github.com/nsgo-dev/nsgo-icons-kubai/releases)。

## 许可证

代码采用 [MIT 许可证](../../LICENSE)。

图标编译自 [Kubai Icons](https://github.com/kubai087/kubai-icons)，Copyright (c) 2026 Kubai087 and the Kubai Icons contributors，采用 [LICENSE-ICONS](../../LICENSE-ICONS) 中的 MIT 许可证。
