# Changelog

## [Unreleased]

- Require NSGo v0.6.0 and Go 1.27.5.
- Add 191 icons from upstream, 3,136 in all, with its redrawn shapes and smoother hover motion.
- Draw icons such as Door, FileText, FirstAid, LogIn and Microwave whole through their hover; their layers swapped shapes or lost an outline.
- Generate the same icons on every machine: kubaigen no longer lets arm64 fuse a multiply and an add, which moved points of Igloo, Locomotive, Mop, Submarine, Tractor and YogaMat by a thousandth of a unit.

## [0.1.0] - 2026-11-26

- Require NSGo v0.3.4 and Go 1.27.3, so an app that adds the icons stays on a released NSGo.
- Add Kubai Icons for NSGo: 2,945 layered icons in an accent's tints, with badges, that move on hover on the platform's frame clock.
- Add `Icon.Click` to play the motion once on a press.
- Add a website on GitHub Pages.
- Add a gallery that finds icons by name in English or Chinese and shows the code that draws the chosen one, ready to copy.
- Send anonymous visit counts from the gallery and the website; the gallery can turn them off.
- Give the gallery a macOS Liquid Glass app icon, a layered Icon Composer project of SVG that its builds and its web icon take.
