<p align="center"><img src=".github/header.svg" alt="blood-icons: Vector icons as shapes to paint or as SVG" width="100%"></p>

# blood-icons

[![CI](https://github.com/msalexms/blood-icons/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-icons/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-icons?color=d3202f)](https://github.com/msalexms/blood-icons/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-icons.svg)](https://bloodpkg.org/pkg/msalexms/blood-icons/)

**Vector icons for Blood apps: 43 icons in two styles, and one for each of 18 kinds of file.**

For terminals, file browsers and editors. You get the shapes, to paint with your own painter at any size and colour, or an SVG file. The library draws nothing itself, has no dependencies and does no I/O.

![Every icon in both styles](icons.svg)

## Features

- 43 icons, each in two styles: `Signal` (one weight, with a dot as signature) and `Soft` (rounder, with its own colours for folders, files and shells).
- 18 kinds of file told by name, from `README.md` to `docker-compose.yml`, each with a silhouette of its own that is still told apart at 15 points.
- Shapes (lines, loops, fills, rings, dots and rectangles) on a square of 24 by 24.
- Any shape as points, for a painter that only draws lines and triangles.
- SVG output with the tint you choose.
- A stroke width for each size, never too thin to be seen in a small icon.
- Names for icons and styles that can be read back, for settings files.

## Install

Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.2.4`](https://github.com/msalexms/blood-icons/tree/v0.2.4). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "icons", source: .Git { url: "https://github.com/msalexms/blood-icons", tag: "v0.2.5" } }
]
```

Then run `blood pkg lock`.

## Quick start

An icon as an SVG file:

```blood
let file: str = icons.Icon.Folder.svg(.Soft, 24, "currentColor")
```

## Guide

### Painting it yourself

With lines and triangles only:

```blood
let size: f32 = 20.0
let width: f32 = icons.Style.Signal.stroke(size)
for part in icons.Icon.Server.parts(.Signal) {
    let edge: Vec<icons.Point> = part.outline()
    // Scale each point by size / icons.GRID. Join them with lines of that width, or fill a fan
    // of triangles from their middle when part.filled().
}
```

- Coordinates are in a square of 24 by 24, from its top left corner.
- `parts` reads the drawing each time: keep the result if you paint on every frame.
- When a part has an `ink`, use it; otherwise use your own colour. Paint a `faint` one with `FAINT` of its opacity.
- A `square` part is a flat line with straight ends: in a small icon paint it as a rectangle on whole pixels, so that it is sharp.

### The picture above

[`examples/sheet`](examples/sheet) writes it: `blood run . > icons.svg` in that folder.

## API

| API | What it does |
| --- | --- |
| `Icon`, `ALL` | The icons |
| `Icon.name`, `Icon.parse` | Their names, such as `remote_folder` |
| `Style`: `Signal`, `Soft`; `STYLES` | The two styles |
| `Style.name`, `Style.parse` | `signal` or `soft` |
| `Icon.parts(style)` | The shapes, in the order to paint them |
| `Part.shape`, `Part.ink` | A `Shape`, and `0xRRGGBB` when the part has a colour of its own |
| `Part.filled`, `Part.outline` | Whether it is painted inside, and its edge as points |
| `Style.stroke(size)` | How wide to draw the lines |
| `Icon.svg(style, size, tint)` | An SVG file of `size` pixels |
| `FileKind`, `FILE_KINDS`, `FileKind.name` | What a file can be: `Code`, `Shell`, `Image`... |
| `FileKind.of(name)` | The kind of a file, by its name alone |
| `FileKind.parts()`, `FileKind.svg(style, size, tint)` | As those of `Icon`; the drawing is the same in both styles |
| `FileKind.stroke(size)` | How wide to draw the lines of a file |
| `Part.square` | Whether it is a flat line with straight ends |
| `Part.faint`, `FAINT` | The soft body behind an outline, and its opacity |
| `GRID` | The side of the square of the coordinates |

## Platforms

Linux and Windows. It is plain Blood with no calls to the system; CI runs the tests on Linux.

## Limits

- `svg` writes `tint` as it is, so don't pass text that comes from others.

## Development

```sh
blood test
```

## Related

- [blood-backdrop](https://github.com/msalexms/blood-backdrop): soft coloured glows to put behind an interface.
- [blood-highlight](https://github.com/msalexms/blood-highlight): syntax highlighting for the text of an editor.
- [blood-settings](https://github.com/msalexms/blood-settings): settings and terminal themes as data.

## Licence

MIT, see [LICENSE](LICENSE).
